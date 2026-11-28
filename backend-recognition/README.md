# A · 语音识别与 OCR 后端

> 负责人：A ｜ 工作区：`backend-recognition/` ｜ 暂行端口：8001

把音频和字幕图片转换为源语言文本，通过 FastAPI 向 C 提供识别接口。

## 负责内容

- Whisper / faster-whisper 本地部署，完成中英日语音识别（带时间戳）。
- PaddleOCR 本地部署，完成中英日字幕图片识别。
- FastAPI 服务：`/asr`、`/ocr`、`/health`。
- 接口说明、测试样例和测试结果。
- 保证 C 能通过 Tailscale 正常调用。

## 预留目录

```text
backend-recognition/
├── app/
│   ├── api/         # /asr、/ocr 路由
│   └── services/    # Whisper、PaddleOCR 推理封装
├── tests/
└── README.md
```

当前只有目录占位，具体代码由 A 按此结构补充；如结构需要调整，可自行更新本说明。

## 接口规范

> 以 [contracts/README.md](../contracts/README.md) 为唯一依据；本节是 A 的实现说明与联调速查。端口 8001 为暂行值，基础地址 `http://<Tailscale IP>:8001`。

### GET /health

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `status` | string | `ok` / `degraded` |
| `service` | string | 固定 `recognition` |
| `version` | string | 服务版本号 |
| `models` | object | `asr`、`ocr` → `ready` / `loading` / `error` |

- 模型全部 `ready` 返回 200，否则 503，响应结构相同。
- 服务启动时预热模型，`/health` 返回 `ok` 前不接受业务请求。

```bash
curl "http://100.x.x.x:8001/health"
```

```json
{
  "status": "ok",
  "service": "recognition",
  "version": "0.1.0",
  "models": { "asr": "ready", "ocr": "ready" }
}
```

### POST /asr

`multipart/form-data`：

| 字段 | 类型 | 必填 | 默认 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `file` | 文件 | 是 | — | wav / mp3 / m4a / flac，≤ 20 MB，≤ 60 s |
| `language` | string | 否 | `auto` | `auto` / `zh` / `en` / `ja` |
| `time_offset` | number | 否 | `0` | 音频块在视频时间轴上的起点（秒） |

响应 200：

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `source_language` | string | `zh` / `en` / `ja` / `unknown` |
| `text` | string | 分段拼接摘要（zh / ja 不加分隔，en 加空格） |
| `duration` | number | 上传音频时长（秒） |
| `segments` | array | 按 `start` 升序；无语音时为空数组 |
| `segments[].start` / `end` | number | 绝对时间（秒，已叠加 `time_offset`），`end ≤ time_offset + duration` |
| `segments[].text` | string | 该段文本，已去除首尾空白 |
| `segments[].confidence` | number \| null | 0–1 |

```bash
curl -X POST "http://100.x.x.x:8001/asr" \
  -F "file=@chunk_0010s.wav;type=audio/wav" \
  -F "language=auto" \
  -F "time_offset=10.0"
```

```json
{
  "source_language": "en",
  "text": "Hello world. How are you?",
  "duration": 5.0,
  "segments": [
    { "start": 10.0, "end": 11.8, "text": "Hello world.", "confidence": 0.95 },
    { "start": 12.0, "end": 13.5, "text": "How are you?", "confidence": 0.91 }
  ]
}
```

实现要求：

- `language=auto` 时不传语言参数给 Whisper，由模型检测；返回具体语言。
- 时间戳换算：Whisper 输出相对音频块的时间，服务端叠加 `time_offset`；`end` 截断到 `time_offset + duration`。
- 无语音或静音返回 200、`segments: []`、`text: ""`、`source_language` 为 `unknown`（或请求指定的语言）。
- 推理串行执行：Whisper 实例全局单例，用锁保护，避免 GPU 并发导致显存问题；C 侧并发请求会排队。
- 超过 60 s 或 20 MB 的请求直接拒绝，先校验大小再解码音频。
- 建议在 `app/services/` 中封装 `transcribe(wav_path, language, time_offset) -> dict`，路由只做参数校验与错误映射。

### POST /ocr

`multipart/form-data`：

| 字段 | 类型 | 必填 | 默认 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `file` | 文件 | 是 | — | jpg / png / webp / bmp，≤ 10 MB |
| `language` | string | 否 | `auto` | `auto` / `zh` / `en` / `ja` |

响应 200：

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `source_language` | string | `zh` / `en` / `ja` / `unknown` |
| `text` | string | 所有区域从上到下、从左到右以 `\n` 拼接 |
| `regions` | array | 无文字时为空数组 |
| `regions[].text` | string | 区域内文字 |
| `regions[].bbox` | array[4] | `[left, top, width, height]`，图片像素坐标，原点左上 |
| `regions[].confidence` | number \| null | 0–1 |

```bash
curl -X POST "http://100.x.x.x:8001/ocr" \
  -F "file=@subtitle_region.png;type=image/png" \
  -F "language=ja"
```

```json
{
  "source_language": "ja",
  "text": "こんにちは世界",
  "regions": [
    { "text": "こんにちは世界", "bbox": [120, 900, 480, 64], "confidence": 0.98 }
  ]
}
```

实现要求：

- 语言与 PaddleOCR 模型的映射：`zh` / `en` / `auto` 使用中英模型（中文模型同时识别英文），`ja` 使用日文模型；`auto` 需要按识别结果中的假名判断是否改用日文模型。
- `regions` 顺序固定为从上到下、从左到右，便于 C 逐行覆盖。
- PaddleOCR 返回的四点多边形需换算为轴对齐矩形 `[left, top, width, height]`，并四舍五入为整数像素。
- 无文字返回 200 与空数组，不抛错。

### 错误处理

统一使用 [contracts/README.md](../contracts/README.md#错误响应) 的 `error` 结构，本服务涉及的错误码：

| HTTP | `error.code` | 触发条件 |
| :--- | :--- | :--- |
| 400 | `unsupported_language` | `language` 不在 `auto` / `zh` / `en` / `ja` |
| 413 | `file_too_large` | 超过 20 MB（音频）或 10 MB（图片） |
| 415 | `unsupported_media_type` | 扩展名 / MIME 不在允许列表 |
| 422 | `validation_error` | 缺少 `file` 等字段校验失败，用异常处理器包装 |
| 500 | `internal_error` | 推理或文件解码异常，message 不含堆栈 |
| 503 | `model_not_ready` | 模型未加载完成或加载失败 |

- 自定义 `RequestValidationError` 处理器，把 FastAPI 默认 422 转成统一结构。
- 记录日志时保留原始异常，响应中只给稳定错误码和简短说明。

### 测试样例与自测

建议 `tests/` 结构：

```text
tests/
├── samples/
│   ├── audio/        # zh_5s.wav、en_5s.wav、ja_5s.wav、silence_3s.wav
│   ├── images/       # zh_subtitle.png、en_subtitle.png、ja_subtitle.png、blank.png
│   └── expected/     # 对应期望输出的 JSON
└── test_api.py       # FastAPI TestClient 接口测试
```

联调前自测：

- 三种语言音频各返回非空 `segments`，时间戳单调递增且在 `[time_offset, time_offset + duration]` 内。
- 静音音频返回 `segments: []`，HTTP 200。
- 三种语言字幕图各返回非空 `regions`，`bbox` 在图片范围内。
- 超限文件、错误格式、非法语言分别返回对应错误码与统一错误结构。
- `/health` 在模型加载完成前返回 503，完成后返回 200。

## 内部模块接口（计划）

> 供独立开发与单测参考，类名可按实现调整；调整后同步更新本节。

```python
# app/services/asr_service.py
class AsrService:
    def transcribe(
        self, audio_path: str, language: str = "auto", time_offset: float = 0.0
    ) -> dict: ...    # 结构与 /asr 响应一致


# app/services/ocr_service.py
class OcrService:
    def recognize(self, image_path: str, language: str = "auto") -> dict: ...
    # 结构与 /ocr 响应一致
```

- 路由层只负责参数校验、临时文件管理与错误映射；推理逻辑放在服务层。
- 模型在服务层初始化一次并常驻，禁止每个请求重复加载。

## 开发约定

- 接口字段以 `contracts/` 为准；第 2–3 天冻结后不得单方面修改。
- 模型权重、缓存、测试音视频不入库，由本机单独部署或从外部获取。
- 服务监听 `0.0.0.0`，联调时开放防火墙端口，地址使用本机 Tailscale IP。
- 先保证模块独立启动、独立测试，再参与整体联调。
- 启动方式、依赖安装和接口说明由 A 在本 README 中补充。

## 交付验收

- [ ] 中英日音频能够识别，返回文本、源语言和时间戳。
- [ ] 中英日字幕图片能够识别，返回文本和文字区域。
- [ ] 模块可独立启动，Swagger 文档可访问。
- [ ] C 可通过 Tailscale 调用 `/asr`、`/ocr`。
- [ ] 接口字段、语言枚举、错误结构与 `contracts/` 一致。
- [ ] `/health` 在模型预热完成后才返回 200，未就绪返回 503。
- [ ] 提供测试样例与测试结果。
