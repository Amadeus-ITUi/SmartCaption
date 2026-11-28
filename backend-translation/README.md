# B · 传统机器翻译后端

> 负责人：B ｜ 工作区：`backend-translation/` ｜ 暂行端口：8002

实现不依赖大语言模型的传统机器翻译系统，通过 FastAPI 向 C 提供 `/translate` 接口。

## 负责内容

- 中英日基础词典、词性库、句型规则库、结构转换规则库。
- 词法分析、句法分析、语义分析、结构转换、目标语言生成五个阶段。
- SQLite 词典与规则库的查询、更新。
- FastAPI 服务：`/translate`、`/health`。
- 翻译测试样例、分析信息输出与说明文档。

## 预留目录

```text
backend-translation/
├── app/
│   ├── api/         # /translate 路由
│   ├── pipeline/    # 词法 → 句法 → 语义 → 转换 → 生成
│   └── db/          # SQLite 词典与规则访问层
├── data/            # 词典、规则等源数据
├── tests/
└── README.md
```

当前只有目录占位，具体代码由 B 按此结构补充；如结构需要调整，可自行更新本说明。

## 接口规范

> 以 [contracts/README.md](../contracts/README.md) 为唯一依据；本节是 B 的实现说明与联调速查。端口 8002 为暂行值，基础地址 `http://<Tailscale IP>:8002`。

### GET /health

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `status` | string | `ok` / `degraded` |
| `service` | string | 固定 `translation` |
| `version` | string | 服务版本号 |
| `models` | object | `dictionary`、`rules` → `ready` / `loading` / `error` |

- 词典与规则库加载完成返回 200，否则 503，响应结构相同。
- 服务启动时完成数据库加载与自检，`/health` 返回 `ok` 前不接受业务请求。

```bash
curl "http://100.x.x.x:8002/health"
```

```json
{
  "status": "ok",
  "service": "translation",
  "version": "0.1.0",
  "models": { "dictionary": "ready", "rules": "ready" }
}
```

### POST /translate

`application/json`：

| 字段 | 类型 | 必填 | 默认 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `text` | string | 是 | — | 原文，1–1000 字符，可含换行 |
| `source_language` | string | 否 | `auto` | `auto` / `zh` / `en` / `ja` |
| `target_language` | string | 是 | — | `zh` / `en` / `ja`，不允许 `auto` |
| `with_analysis` | boolean | 否 | `false` | 是否返回各阶段分析信息 |

响应 200：

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `source_language` | string | 解析后的源语言；`auto` 时由服务端判断 |
| `target_language` | string | 与请求一致 |
| `translated_text` | string | 译文，非空；未登录词保留原文 |
| `analysis` | object \| null | `with_analysis=false` 时为 `null` |
| `warnings` | array[string] | 未登录词、未匹配句型、源目标语言相等等提示 |

`analysis` 字段：

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `tokens` | array | `{word, pos, dict_form?}`，词法分析结果 |
| `syntax` | object \| null | 句法结构，结构由 B 定义，C 原样展示 |
| `matched_rules` | array | `{id, description}`，匹配到的句型 / 转换规则 |
| `conversion_steps` | array[string] | 结构转换与目标语言生成过程说明 |

```bash
curl -X POST "http://100.x.x.x:8002/translate" \
  -H "Content-Type: application/json" \
  -d '{"text":"Hello world","source_language":"auto","target_language":"zh","with_analysis":false}'
```

```json
{
  "source_language": "en",
  "target_language": "zh",
  "translated_text": "你好，世界",
  "analysis": null,
  "warnings": []
}
```

实现要求：

- `auto` 语言判断规则：包含假名判为 `ja`；否则包含汉字判为 `zh`；否则拉丁字母判为 `en`；混合文本以占比最高的文字系统为准。
- 含换行的原文按行分别走完五个阶段，输出保留换行与行数。
- 五阶段（词法 → 句法 → 语义 → 转换 → 生成）必须可分别调用和单测，`analysis` 直接由各阶段中间结果组装。
- 未登录词保留原文并写入 `warnings`；无法匹配句型时逐词直译并在 `warnings` 中说明，不得返回 500。
- `source_language == target_language` 时原样返回，`warnings` 说明未翻译。
- 同一词典 / 规则库版本下，相同请求必须返回相同结果。
- 长度检查放在业务层并返回 `400 text_too_long`，不要依赖 Pydantic 的 `max_length`（否则会先变成 422 `validation_error`）。
- 词典与规则源文件放在 `data/`（CSV / JSON 入库），SQLite 为生成物；请求只读查询，更新走离线导入脚本。

### 错误处理

统一使用 [contracts/README.md](../contracts/README.md#错误响应) 的 `error` 结构，本服务涉及的错误码：

| HTTP | `error.code` | 触发条件 |
| :--- | :--- | :--- |
| 400 | `invalid_request` | 请求体不是合法 JSON、缺少必要字段、`text` 去空白后为空 |
| 400 | `unsupported_language` | 语言代码不在允许范围，或 `target_language=auto` |
| 400 | `text_too_long` | `text` 超过 1000 字符 |
| 422 | `validation_error` | 字段类型错误等，用异常处理器包装 FastAPI 默认 422 |
| 500 | `internal_error` | 词典 / 规则库查询或流水线异常，message 不含堆栈 |
| 503 | `model_not_ready` | 数据库未加载完成或加载失败 |

### 测试样例与自测

建议 `tests/` 结构：

```text
tests/
├── samples/
│   ├── texts/        # zh_*.txt、en_*.txt、ja_*.txt
│   └── expected/     # 对应期望译文与关键分析字段
└── test_api.py       # FastAPI TestClient 接口测试
```

联调前自测：

- 六组语言方向（zh↔en、zh↔ja、en↔ja）各至少 5 句常见句型的翻译。
- `auto` 检测：三种语言文本各 3 条，返回的 `source_language` 正确。
- 同语言、空文本、超长文本、含换行文本、未登录词分别验证行为与错误码。
- `with_analysis=true` 时 `tokens`、`matched_rules`、`conversion_steps` 非空，`syntax` 可解析。
- 同一请求连续调用 10 次结果一致。

## 内部模块接口（计划）

> 供分阶段开发与单测参考，类名与文件可按实现调整；调整后同步更新本节。

```python
# app/pipeline/lexer.py
@dataclass
class Token:
    word: str
    pos: str
    dict_form: str | None = None


class Lexer:
    def analyze(self, text: str, source_language: str) -> list[Token]: ...


# app/pipeline/parser.py
class Parser:
    def parse(self, tokens: list[Token]) -> dict: ...      # 句法树，结构由 B 定义


# app/pipeline/semantic.py
class SemanticAnalyzer:
    def analyze(self, tokens: list[Token], syntax: dict) -> dict: ...


# app/pipeline/converter.py
class StructureConverter:
    def convert(
        self, semantics: dict, source_language: str, target_language: str
    ) -> dict: ...


# app/pipeline/generator.py
class Generator:
    def generate(self, converted: dict, target_language: str) -> list[str]: ...


# app/pipeline/pipeline.py
class TranslationPipeline:
    def translate(
        self,
        text: str,
        source_language: str,
        target_language: str,
        with_analysis: bool,
    ) -> dict: ...    # 结构与 /translate 响应一致


# app/db/dictionary.py
class DictionaryDB:
    def lookup(
        self, word: str, source_language: str, target_language: str
    ) -> dict | None: ...
    def search(self, prefix: str, source_language: str) -> list[dict]: ...
    def upsert(self, entries: list[dict]) -> int: ...


# app/db/rules.py
class RuleDB:
    def match(
        self, tokens: list[Token], source_language: str, target_language: str
    ) -> list[dict]: ...
```

- `TranslationPipeline` 只负责阶段编排与 `analysis` 组装，五个阶段各自可单测。
- `upsert` 仅供离线导入脚本使用，HTTP 服务不暴露写接口。

## 开发约定

- 核心翻译不依赖大语言模型。
- 接口字段以 `contracts/` 为准；第 2–3 天冻结后不得单方面修改。
- 词典、规则等源文件建议使用 CSV / JSON 并纳入版本管理；生成的 SQLite 数据库不入库。
- 服务监听 `0.0.0.0`，联调时开放防火墙端口，地址使用本机 Tailscale IP。
- 每个阶段应可单独测试，便于展示完整传统机器翻译流程。
- 启动方式、依赖安装和数据库说明由 B 在本 README 中补充。

## 交付验收

- [ ] 支持中英日三种语言输入，并可选择目标语言。
- [ ] 能完成常见句型的翻译。
- [ ] 能展示分词、句法、规则匹配和结构转换的分析信息。
- [ ] 词典与规则库可查询、可更新。
- [ ] 模块可独立启动，Swagger 文档可访问。
- [ ] C 可通过 Tailscale 调用 `/translate`。
- [ ] 接口字段、语言枚举、错误结构与 `contracts/` 一致。
- [ ] `analysis` 在 `with_analysis=true` 时返回五阶段信息，可直接用于演示。
- [ ] 提供翻译测试样例与测试结果。
