# 接口约定

> **状态：v1.0 草案（draft）**
> 第 2–3 天第一次联调会上逐项确认后冻结为 v1.0。冻结后本目录是接口的唯一依据，字段名、类型、单位与错误格式均以此为准。

## 服务总览

| 服务 | 负责人 | 暂行端口 | 业务接口 | 健康检查 | Swagger |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 识别后端 | A | 8001 | `POST /asr`、`POST /ocr` | `GET /health` | `http://<IP>:8001/docs` |
| 翻译后端 | B | 8002 | `POST /translate` | `GET /health` | `http://<IP>:8002/docs` |

- 基础地址：`http://<Tailscale IP 或设备名>:<端口>`，不使用公网地址。
- 机器可读定义：[openapi/recognition.yaml](openapi/recognition.yaml)、[openapi/translation.yaml](openapi/translation.yaml)。
- 请求 / 响应示例与 curl 命令：[examples/README.md](examples/README.md)。
- 各模块实现说明：[backend-recognition](../backend-recognition/README.md)、[backend-translation](../backend-translation/README.md)、[desktop-client](../desktop-client/README.md)。

## 开发需求与接口覆盖

| 开发需求 | 使用的接口 | 说明 |
| :--- | :--- | :--- |
| C 启动检查服务可用性 | `GET /health`（A、B） | 并行调用，3 s 超时 |
| 实时语音字幕 | `POST /asr` → `POST /translate` | 音频块带 `time_offset` |
| 截图字幕翻译 | `POST /ocr` → `POST /translate` | 图片 multipart 上传 |
| 文本翻译 | `POST /translate` | 可带 `with_analysis` |
| 词典 / 规则库查询与更新 | B 的离线导入脚本 | 不属于对外 HTTP 接口，见 B 的 README |
| 错误处理与重试 | 统一 `error` 结构 | 见通用约定 |

## 通用约定

### 传输与编码

- 结构化数据：HTTP + JSON，`Content-Type: application/json`，UTF-8。
- 文件上传：`multipart/form-data`，二进制字段统一命名为 `file`。
- JSON 字段统一使用 `snake_case`。
- 请求中的未知字段由服务端忽略；客户端必须忽略响应中的新增字段，保证向后兼容。
- 接口文档由 FastAPI 自动生成的 Swagger（`/docs`）提供。
- 鉴权：第一阶段仅在 Tailscale 内网运行，接口不做应用层鉴权；如后续公网部署，再补充 Token / HTTPS 方案。

### 语言代码

| 代码 | 含义 | 允许出现的位置 |
| :--- | :--- | :--- |
| `zh` | 中文 | 所有语言字段 |
| `en` | 英文 | 所有语言字段 |
| `ja` | 日文 | 所有语言字段 |
| `auto` | 自动判断 | 仅请求中的 `source_language` |
| `unknown` | 无法判断 | 仅识别服务响应中的 `source_language` |

- `target_language` 必须显式指定，不允许 `auto`。
- 响应中的 `source_language` 不使用 `auto`；无语音或无法判断时返回 `unknown`，C 应跳过该结果或向 B 传 `auto`。

### 时间

- 单位统一为**秒**，浮点数，精确到毫秒（3 位小数）。
- ASR 返回的时间戳以提交的音频块为基准；请求带 `time_offset` 时，服务端已把该值叠加到返回的时间戳上，C 可直接用于视频时间轴。

### 文件限制

| 接口 | 允许格式 | 大小上限 | 内容限制 |
| :--- | :--- | :--- | :--- |
| `/asr` | wav、mp3、m4a、flac | 20 MB | 建议 ≤ 30 s，硬上限 60 s |
| `/ocr` | jpg、png、webp、bmp | 10 MB | 建议截图高度 ≤ 1080 px |

- 音频推荐 16 kHz、单声道、16-bit PCM WAV，由 C 使用 FFmpeg 统一转换。
- 超出限制返回 `413 file_too_large` 或 `415 unsupported_media_type`。

### 错误响应

所有非 2xx 响应使用统一结构：

```json
{
  "error": {
    "code": "unsupported_language",
    "message": "不支持的语言代码：fr",
    "detail": null
  }
}
```

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `error.code` | string | 是 | 稳定的机器可读错误码，见下表 |
| `error.message` | string | 是 | 面向开发者的中文说明，不含堆栈 |
| `error.detail` | any | 否 | 可选补充信息（字段名、上限值等） |

| HTTP | `error.code` | 含义 |
| :--- | :--- | :--- |
| 400 | `invalid_request` | 参数缺失、格式错误或业务规则不满足 |
| 400 | `unsupported_language` | 语言代码不在允许范围 |
| 400 | `text_too_long` | 翻译文本超过 1000 字符 |
| 413 | `file_too_large` | 上传文件超过大小上限 |
| 415 | `unsupported_media_type` | 文件格式不在允许范围 |
| 422 | `validation_error` | 字段级校验失败（FastAPI 默认 422 需包装为本结构） |
| 500 | `internal_error` | 服务内部错误 |
| 503 | `model_not_ready` | 模型未加载或不可用，稍后重试 |

- FastAPI 默认的 422 校验响应必须通过 `RequestValidationError` 异常处理器包装成上述结构，不要直接暴露默认格式。
- `/health` 的 503 是健康状态而非错误结构：返回与 200 相同的 `Health` 结构，`status` 为 `degraded`。

### 超时与重试（C 侧执行）

| 调用 | 连接 / 读取超时 | 重试策略 |
| :--- | :--- | :--- |
| `GET /health` | 3 s | 启动检查失败后间隔 2 s 重试 1 次 |
| `POST /asr` | 30 s | 仅网络错误重试 1 次，间隔 0.5 s |
| `POST /ocr` | 15 s | 仅网络错误重试 1 次，间隔 0.5 s |
| `POST /translate` | 10 s | 网络错误或超时重试 1 次，间隔 0.5 s |

- 4xx 不重试；503 仅对 `/health` 重试。
- 重试只在请求体已完整缓存、可重放时进行，避免服务器重复处理半截数据。

### 时延目标

| 接口 | 目标（局域网，模型已预热） |
| :--- | :--- |
| `GET /health` | < 100 ms |
| `POST /asr` | 5 s 音频 p95 < 3 s |
| `POST /ocr` | 单张字幕图 p95 < 2 s |
| `POST /translate` | 单句（≤ 100 字符）p95 < 0.5 s |

A、B 必须在服务启动时预热模型；`/health` 返回 `ok` 之前不保证业务请求可用。

## A 的接口（识别后端，端口 8001）

### GET /health

无参数。

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `status` | string | `ok` / `degraded` |
| `service` | string | 固定 `recognition` |
| `version` | string | 服务版本号，如 `0.1.0` |
| `models` | object | 模型名 → `ready` / `loading` / `error` |

- 全部模型 `ready` 时返回 200；任一项未就绪返回 503，响应结构相同。
- C 据此决定是否启用实时字幕、截图翻译功能。

### POST /asr

`multipart/form-data`：

| 字段 | 类型 | 必填 | 默认 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `file` | 文件 | 是 | — | 音频，格式与大小见通用文件限制 |
| `language` | string | 否 | `auto` | `auto` / `zh` / `en` / `ja` |
| `time_offset` | number | 否 | `0` | 音频块在原始视频时间轴上的起点（秒） |

响应 200：

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `source_language` | string | `zh` / `en` / `ja` / `unknown` |
| `text` | string | 全部分段拼接的摘要：中文、日文不加分隔，英文以空格分隔 |
| `duration` | number | 上传音频的时长（秒） |
| `segments` | array | 分段识别结果，按 `start` 升序；无语音时为空数组 |
| `segments[].start` | number | 绝对起点（秒，已含 `time_offset`） |
| `segments[].end` | number | 绝对终点（秒），不超过 `time_offset + duration` |
| `segments[].text` | string | 该段文本，已去除首尾空白 |
| `segments[].confidence` | number \| null | 0–1，模型无法给出时为 `null` |

请求与响应示例：[examples/README.md](examples/README.md)、[examples/asr-response.json](examples/asr-response.json)。

行为约定：

- `language=auto` 时由 Whisper 检测语言；无语音或检测失败时返回 `unknown`。
- 无语音或静音：返回 200、`segments: []`、`text: ""`，不视为错误。
- 分段粒度由服务端决定（通常 1–5 s），C 必须按 `segments` 逐段处理，不假设固定粒度。
- 同一服务实例的推理串行执行（GPU 模型单例），并发请求会排队；C 最多保持 2 个在途 `/asr` 请求。
- 超过 60 s 的音频直接拒绝，避免长任务阻塞队列。

### POST /ocr

`multipart/form-data`：

| 字段 | 类型 | 必填 | 默认 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `file` | 文件 | 是 | — | 字幕区域截图，格式与大小见通用文件限制 |
| `language` | string | 否 | `auto` | `auto` / `zh` / `en` / `ja` |

响应 200：

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `source_language` | string | `zh` / `en` / `ja` / `unknown` |
| `text` | string | 所有区域按从上到下、从左到右以 `\n` 拼接 |
| `regions` | array | 文字区域；无文字时为空数组 |
| `regions[].text` | string | 区域内文字 |
| `regions[].bbox` | array[4] | `[left, top, width, height]`，单位为被识别图片的像素，原点左上 |
| `regions[].confidence` | number \| null | 0–1 |

示例：[examples/ocr-response.json](examples/ocr-response.json)。

行为约定：

- `language=auto`：服务端按脚本特征选择中文（含英文）或日文模型；无法判断时 `source_language` 为 `unknown`。
- 图片中无文字：返回 200、`regions: []`、`text: ""`。
- 区域顺序固定，C 可依赖该顺序做整体覆盖或逐行覆盖。

## B 的接口（翻译后端，端口 8002）

### GET /health

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `status` | string | `ok` / `degraded` |
| `service` | string | 固定 `translation` |
| `version` | string | 服务版本号，如 `0.1.0` |
| `models` | object | 组件名（如 `dictionary`、`rules`）→ `ready` / `loading` / `error` |

- 词典与规则库加载完成时返回 200，否则 503，响应结构相同。

### POST /translate

`application/json`：

| 字段 | 类型 | 必填 | 默认 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `text` | string | 是 | — | 原文，1–1000 字符，可含换行 |
| `source_language` | string | 否 | `auto` | `auto` / `zh` / `en` / `ja` |
| `target_language` | string | 是 | — | `zh` / `en` / `ja`，不允许 `auto` |
| `with_analysis` | boolean | 否 | `false` | 是否返回传统机器翻译各阶段分析信息 |

响应 200：

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `source_language` | string | 解析后的源语言；`auto` 时由服务端判断 |
| `target_language` | string | 与请求一致 |
| `translated_text` | string | 译文，非空；未登录词保留原文 |
| `analysis` | object \| null | `with_analysis=false` 时为 `null`，结构见下 |
| `warnings` | array[string] | 提示信息，如未登录词、未匹配句型、源目标语言相同 |

`analysis`（`with_analysis=true` 时）：

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `tokens` | array | 词法分析结果：`{word, pos, dict_form?}` |
| `syntax` | object \| null | 句法结构，由 B 定义，C 原样展示 |
| `matched_rules` | array | 匹配到的规则：`{id, description}` |
| `conversion_steps` | array[string] | 结构转换与目标语言生成过程说明 |

示例：[examples/translate-request.json](examples/translate-request.json)、[examples/translate-response.json](examples/translate-response.json)、[examples/translate-analysis-response.json](examples/translate-analysis-response.json)。

行为约定：

- `text` 含换行时按行处理并保留换行。
- `source_language == target_language`：不报错，原样返回，并在 `warnings` 中说明。
- 无法匹配句型时逐词直译，并在 `warnings` 中提示，不得返回 500。
- 超过 1000 字符返回 400 `text_too_long`。
- 翻译结果可复现：词典与规则库未更新时，同一请求返回相同结果。

## C 的调用约定

C 不对外提供 HTTP 服务，只作为客户端调用 A、B。三条功能链路：

1. **实时语音字幕**：FFmpeg 按固定时长切块 → `POST /asr`（带 `time_offset`）→ 按 `segments[].start` 排序 → 逐段 `POST /translate` → 按时间轴显示字幕。
2. **截图字幕翻译**：截取字幕区域 → `POST /ocr` → 拼接后的 `text` 送 `POST /translate` → 覆盖显示。
3. **文本翻译**：用户输入 → `POST /translate` → 展示译文，可选展示分析信息。

C 侧的配置、超时、重试、降级策略与内部模块接口见 [desktop-client/README.md](../desktop-client/README.md#对外接口调用规范)。

## 目录规划

```text
contracts/
├── README.md              # 本文件：接口总览与约定（唯一依据）
├── openapi/
│   ├── recognition.yaml   # A 的 OpenAPI 3.0 草案
│   └── translation.yaml   # B 的 OpenAPI 3.0 草案
└── examples/
    ├── README.md          # curl 请求示例
    ├── asr-response.json
    ├── ocr-response.json
    ├── translate-request.json
    ├── translate-response.json
    ├── translate-analysis-response.json
    ├── error-response.json
    ├── health-recognition.json
    └── health-translation.json
```

## 冻结与变更

1. 第 2–3 天第一次联调会逐项确认：端口、字段名、字段类型、枚举、错误结构、示例。
2. 确认后在本目录标记 **v1.0（冻结）**，OpenAPI 与示例同步更新。
3. 冻结后如需修改：群内说明 → 新建 `docs/contract-xxx` 分支 → PR 由三人全部 approve → 合入后三端同步实现。
4. 不允许单方面改字段、类型或时间单位；优先新增可选字段，保持向后兼容。

## 第一次联调会待确认清单

- [ ] 端口 8001 / 8002 是否可用。
- [ ] 音频格式：是否接受 mp3 / m4a，或要求 C 统一转 16 kHz 单声道 WAV。
- [ ] 分块时长：默认 4 s，允许 3–10 s 可配置。
- [ ] `time_offset` 语义：A 在返回时间戳上叠加块起点。
- [ ] `auto` 语言检测策略与 `unknown` 的处理方式。
- [ ] 错误结构与错误码表是否三人认可。
- [ ] 模型预热与 `/health` 的 200 / 503 语义。
- [ ] 词典 / 规则库的“查询与更新”是否需要 HTTP 管理接口（当前设计为 B 的离线脚本，不对外暴露）。
