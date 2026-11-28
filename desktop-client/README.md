# C · 桌面客户端与系统整合

> 负责人：C ｜ 工作区：`desktop-client/` ｜ 运行环境：Windows

开发 PySide6 桌面客户端，完成视频处理、A / B 接口调用、字幕显示与截图翻译覆盖。

## 负责内容

- Windows 桌面客户端主界面。
- 本地视频播放（MVP 验证用）；后续支持监听系统音频输出。
- FFmpeg 音频提取与分段、字幕区域截图。
- 调用 A 的 `/asr`、`/ocr` 和 B 的 `/translate`。
- 实时字幕悬浮窗、截图翻译覆盖、文本翻译界面。
- 三个模块的最终整合与联调。

## 预留目录

```text
desktop-client/
├── app/
│   ├── ui/          # 主界面、字幕悬浮窗
│   ├── media/       # 视频播放、音频提取、截图
│   └── services/    # A / B 的 HTTP 客户端、数据模型、字幕流水线
├── tests/
└── README.md
```

当前只有目录占位，具体代码由 C 按此结构补充；如结构需要调整，可自行更新本说明。

## 对外接口调用规范

> 接口字段以 [contracts/README.md](../contracts/README.md) 为唯一依据；本节规定 C 作为客户端的行为。

### 配置

| 环境变量 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `SC_RECOGNITION_BASE_URL` | `http://127.0.0.1:8001` | A 的地址，联调时改为 Tailscale IP，不提交 |
| `SC_TRANSLATION_BASE_URL` | `http://127.0.0.1:8002` | B 的地址，同上 |
| `SC_ASR_CHUNK_SECONDS` | `4` | 音频切块时长，允许 3–10 s |

- 启动时读取环境变量；缺失时使用默认值并在设置界面提示。
- Tailscale IP、密钥、本机路径只放环境变量或本地 `.env`（不入库）。

### 传输方式（C → A / B）

音频和图片都通过 HTTP `multipart/form-data` 上传：二进制字段名固定为 `file`，语言、时间偏移等参数作为普通表单字段放在 `data` 中。请求体直接使用内存字节，不必先写临时文件。

音频块由 FFmpeg 输出到标准输出：

```bash
ffmpeg -ss 10.0 -t 4.0 -i input.mp4 -vn -ac 1 -ar 16000 -c:a pcm_s16le -f wav pipe:1
```

```python
import requests

resp = requests.post(
    f"{recognition_base_url}/asr",
    files={"file": ("chunk_0010.000.wav", wav_bytes, "audio/wav")},
    data={"language": "auto", "time_offset": "10.0"},
    timeout=30,
)
resp.raise_for_status()
asr = resp.json()
```

字幕截图（PNG 字节）：

```python
resp = requests.post(
    f"{recognition_base_url}/ocr",
    files={"file": ("subtitle.png", png_bytes, "image/png")},
    data={"language": "ja"},
    timeout=15,
)
```

- `filename` 仅用于日志，服务端以字段名 `file` 为准。
- 表单字段值都是字符串；`time_offset` 传十进制字符串，服务端解析为浮点数。
- 不要手动设置 `Content-Type: application/json`，否则 `requests` 不会按 multipart 编码。
- 不需要三台机器做时钟同步：块起点由 C 按播放器时钟给出，返回的时间戳就是视频时间轴时间。

### 超时、重试与并发

| 调用 | 超时 | 重试 | 并发 |
| :--- | :--- | :--- | :--- |
| `GET /health` | 3 s | 失败隔 2 s 重试 1 次 | 两个服务并行检查 |
| `POST /asr` | 30 s | 仅网络错误重试 1 次 | 最多 2 个在途 |
| `POST /ocr` | 15 s | 仅网络错误重试 1 次 | 1 个 |
| `POST /translate` | 10 s | 网络错误 / 超时重试 1 次 | 最多 2 个在途 |

- 4xx 不重试；记录 `error.code` 与 `error.message` 到日志，UI 只给简短提示。
- 重试前确认请求体已缓存可重放。
- 启动检查失败或运行中连续失败：禁用对应功能入口并在状态栏提示，不影响另外两条链路。
- 实时链路积压超过 3 个待识别块时，丢弃最旧的块并提示“字幕处理滞后”，避免无限排队。

### 三条链路时序

1. **实时语音字幕**
   1. 以播放器时钟为准，每 `SC_ASR_CHUNK_SECONDS` 秒从当前位置切一个音频块。
   2. FFmpeg 输出 16 kHz、单声道、16-bit PCM WAV。
   3. `POST /asr`，`language` 取用户选择（默认 `auto`），`time_offset` 传块起点。
   4. 对每个 `segments[]`（`text` 非空）调用 `POST /translate`，`source_language` 用响应值（`unknown` 时传 `auto`）。
   5. 组装 `SubtitleSegment`，按 `start` 排序后交给字幕调度器。
   6. 到达 `start` 显示、到达 `end` 隐藏；相邻段重叠时后一段优先。
2. **截图字幕翻译**
   1. 用户框选屏幕字幕区域，记录屏幕坐标与大小。
   2. 截取该区域为 PNG。
   3. `POST /ocr`，`language` 取用户选择。
   4. `text` 非空时 `POST /translate`，`source_language` 用响应值或 `auto`。
   5. 覆盖显示：MVP 在整体区域上显示译文（透明背景、字号自适应）；逐行覆盖作为可选优化。
3. **文本翻译**
   1. 用户输入文本、选择目标语言。
   2. `POST /translate`，`with_analysis` 由“显示分析信息”复选框决定。
   3. 展示译文；勾选分析时用只读面板展示 `tokens`、`matched_rules`、`conversion_steps`。

### 时间轴与过期结果

- ASR 返回的时间戳已是视频绝对时间（A 已叠加 `time_offset`），C 不再二次加偏移。
- 暂停、拖动进度条、重新开始：清空待显示队列，递增“播放会话号”；收到旧会话的识别 / 翻译结果直接丢弃。
- `text` 为空或 `source_language == unknown` 的分段跳过，不发翻译请求。
- 单段显示时长不足 0.5 s 时按 0.5 s 显示，避免字幕闪烁。

## 内部模块接口（计划）

> 以下为 C 内部约定的类与方法签名，实现时可调整；调整后同步更新本节。

### 目录规划

```text
desktop-client/app/
├── services/
│   ├── models.py             # 数据模型
│   ├── errors.py             # ServiceError
│   ├── recognition_client.py # 调用 A
│   ├── translation_client.py # 调用 B
│   └── pipeline.py           # 实时字幕流水线编排
├── media/
│   ├── audio.py              # AudioChunker：FFmpeg 切块
│   ├── capture.py            # ScreenCapturer：区域截图
│   └── player.py             # VideoPlayer：本地视频播放
└── ui/
    ├── main_window.py        # 主界面
    ├── subtitle_overlay.py   # 字幕悬浮窗
    └── translate_panel.py    # 文本翻译面板
```

### 数据模型（`app/services/models.py`）

```python
from dataclasses import dataclass, field


@dataclass(frozen=True)
class ServiceHealth:
    status: str                      # ok / degraded
    version: str
    models: dict[str, str]


@dataclass(frozen=True)
class AsrSegment:
    start: float                     # 秒，已含 time_offset
    end: float
    text: str
    confidence: float | None = None


@dataclass(frozen=True)
class AsrResult:
    source_language: str             # zh / en / ja / unknown
    text: str
    duration: float
    segments: list[AsrSegment]


@dataclass(frozen=True)
class OcrRegion:
    text: str
    bbox: tuple[int, int, int, int]  # left, top, width, height
    confidence: float | None = None


@dataclass(frozen=True)
class OcrResult:
    source_language: str
    text: str
    regions: list[OcrRegion]


@dataclass(frozen=True)
class TranslationResult:
    source_language: str
    target_language: str
    translated_text: str
    analysis: dict | None = None
    warnings: list[str] = field(default_factory=list)


@dataclass(frozen=True)
class SubtitleSegment:
    start: float
    end: float
    source_text: str
    translated_text: str
```

### HTTP 客户端（`app/services/`）

```python
class RecognitionClient:
    def __init__(self, base_url: str, timeout: float = 30.0) -> None: ...
    def health(self) -> ServiceHealth: ...
    def transcribe(
        self, wav: bytes, language: str = "auto", time_offset: float = 0.0
    ) -> AsrResult: ...
    def recognize_image(self, image: bytes, language: str = "auto") -> OcrResult: ...


class TranslationClient:
    def __init__(self, base_url: str, timeout: float = 10.0) -> None: ...
    def health(self) -> ServiceHealth: ...
    def translate(
        self,
        text: str,
        target_language: str,
        source_language: str = "auto",
        with_analysis: bool = False,
    ) -> TranslationResult: ...
```

- 两个客户端负责：构造 multipart / JSON 请求、解析响应为数据模型、把非 2xx 与网络异常统一转成 `ServiceError`。
- 不负责重试与并发控制，由调用方（pipeline / UI）决定。
- 使用 `requests` 或 `httpx` 均可，同一项目内保持一种。

### 异常（`app/services/errors.py`）

```python
class ServiceError(Exception):
    code: str            # 错误码；网络异常用 "network_error"、超时用 "timeout"
    message: str
    status_code: int | None = None
```

### 媒体处理（`app/media/`）

```python
@dataclass(frozen=True)
class AudioChunk:
    offset: float        # 块起点（秒）
    wav: bytes           # 16 kHz 单声道 PCM WAV


class AudioChunker:
    def __init__(
        self, video_path: str, chunk_seconds: float = 4.0, sample_rate: int = 16000
    ) -> None: ...
    def iter_chunks(self) -> Iterator[AudioChunk]: ...


@dataclass(frozen=True)
class ScreenRegion:
    left: int
    top: int
    width: int
    height: int


class ScreenCapturer:
    def select_region(self) -> ScreenRegion: ...
    def capture(self, region: ScreenRegion, fmt: str = "png") -> bytes: ...


class VideoPlayer(QObject):
    position_changed = Signal(float)     # 当前播放位置（秒）

    def load(self, path: str) -> None: ...
    def play(self) -> None: ...
    def pause(self) -> None: ...
    def seek(self, seconds: float) -> None: ...
    def position(self) -> float: ...
```

### 流水线与界面（`app/services/pipeline.py`、`app/ui/`）

```python
class SubtitlePipeline(QObject):
    segment_ready = Signal(SubtitleSegment)
    chunk_skipped = Signal(float, str)   # 块起点, 原因
    status_changed = Signal(str)

    def __init__(
        self, recognition: RecognitionClient, translation: TranslationClient
    ) -> None: ...
    def start(self, video_path: str, source_language: str, target_language: str) -> None: ...
    def pause(self) -> None: ...
    def stop(self) -> None: ...


class SubtitleOverlay(QWidget):
    def show_segment(self, segment: SubtitleSegment) -> None: ...
    def clear(self) -> None: ...


class TranslatePanel(QWidget):
    translate_requested = Signal(str, str, bool)   # 原文, 目标语言, 是否带分析
    def show_result(self, result: TranslationResult) -> None: ...
```

- HTTP 请求与 FFmpeg 调用放在工作线程（`QThreadPool` / worker），不得阻塞 GUI 线程；结果通过信号回主线程更新界面。
- UI 不直接调用 `requests`，只依赖客户端与 pipeline。

## 测试与联调

- 客户端单测：用本地 mock 或 `responses` 拦截 HTTP，响应样本取自 [contracts/examples](../contracts/examples/)，确保字段解析与 `contracts/` 一致。
- 流水线单测：用 `FakeRecognitionClient` / `FakeTranslationClient` 注入固定结果，验证排序、去重、过期结果丢弃与积压策略。
- A、B 未就绪时，用 examples 中的 JSON 作为假响应完成界面开发。
- 联调顺序：先 `/health` → 再文本翻译 → 再截图翻译 → 最后实时字幕；每步单独验证后再串联。

## 开发约定

- A、B 的地址和端口通过环境变量或本地配置提供，**不要把 Tailscale IP 写死并提交**。
- 接口字段以 `contracts/` 为准；第 2–3 天冻结后不得单方面修改。
- FFmpeg 由本机安装，不提交可执行文件和测试视频。
- A、B 尚未就绪时，可按 `contracts/` 中的示例先做界面和调用逻辑。
- 启动方式、依赖安装和环境变量说明由 C 在本 README 中补充。

## 交付验收

- [ ] 能播放本地视频并提取音频发送给 A。
- [ ] 能截取字幕图片发送给 A。
- [ ] 能将识别文本发送给 B 并接收译文。
- [ ] 能按时间戳显示翻译字幕。
- [ ] 能完成截图识别、翻译与原字幕覆盖。
- [ ] 实时字幕、截图翻译、文本翻译三项功能可独立使用。
- [ ] 请求字段、错误处理、超时与重试符合 `contracts/` 与本文档规范。
- [ ] 暂停、拖动进度条后不显示过期字幕。
- [ ] 最终整合程序连续运行 10 分钟无崩溃。
