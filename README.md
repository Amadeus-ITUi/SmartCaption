# SmartCaption · 中英日实时语音翻译字幕

Windows 桌面端中英日实时字幕系统，包含三条功能链路：

- **实时语音字幕**：视频音频 → 语音识别（A）→ 翻译（B）→ 字幕显示（C）
- **截图字幕翻译**：字幕截图 → OCR（A）→ 翻译（B）→ 原字幕覆盖（C）
- **文本翻译**：输入文本 → 翻译（B）→ 显示译文（C）

第一阶段目标为 Windows 桌面端 MVP。A、B 后端分别运行在两台 Ubuntu 游戏本上，通过 Tailscale 与 C 的桌面客户端联调。

## 团队与工作区

| 成员 | 负责模块 | 工作区 | 开发环境 |
| :--- | :--- | :--- | :--- |
| **A** | 语音识别与 OCR 后端 | `backend-recognition/` | Ubuntu · FastAPI · Whisper · PaddleOCR |
| **B** | 传统机器翻译后端 | `backend-translation/` | Ubuntu · FastAPI · SQLite |
| **C** | 桌面客户端与系统整合 | `desktop-client/` | Windows · PySide6 · FFmpeg |

> 每人只修改自己的工作目录；`contracts/`、`docs/` 与根目录文件属于公共区域，改动需提前沟通。

## 目录结构

```text
SmartCaption/
├── backend-recognition/   # A：ASR / OCR 服务（暂行端口 8001）
│   ├── app/api/           # 接口路由（待实现）
│   ├── app/services/      # Whisper / PaddleOCR 封装（待实现）
│   └── tests/
├── backend-translation/   # B：传统机器翻译服务（暂行端口 8002）
│   ├── app/api/           # 翻译接口（待实现）
│   ├── app/pipeline/      # 词法 → 句法 → 语义 → 转换 → 生成（待实现）
│   ├── app/db/            # 词典与规则库访问层（待实现）
│   ├── data/              # 词典、规则等源数据
│   └── tests/
├── desktop-client/        # C：Windows 桌面客户端
│   ├── app/ui/            # 主界面、字幕悬浮窗（待实现）
│   ├── app/media/         # 视频播放、音频提取、截图（待实现）
│   ├── app/services/      # 调用 A / B 的 HTTP 客户端（待实现）
│   └── tests/
├── contracts/             # 三人共用：接口约定与示例
├── docs/                  # 项目方案与协作规范
├── .gitignore
└── README.md
```

当前仓库**只包含目录骨架和文档，不包含任何业务代码**。空目录中的 `.gitkeep` 仅用于占位，开始开发后可删除。

## 文档

| 文档 | 内容 |
| :--- | :--- |
| [详细方案-实时字幕.md](docs/详细方案-实时字幕.md) | 完整开发方案、分工、进度与验收标准 |
| [协作指南](docs/协作指南.md) | 分支、提交、PR、合并、接口变更与版本发布规则 |
| [接口约定](contracts/README.md) | 字段级接口草案、错误码、OpenAPI 与请求 / 响应示例 |

## 里程碑

| 时间 | 目标 | 版本标记 |
| :--- | :--- | :--- |
| 第 2–3 天 | 接口、数据格式、Tailscale 连通确认 | 接口冻结 |
| 第 7 天 | 三个模块可独立运行 | — |
| 第 12–14 天 | 端到端可运行 MVP | `v0.1.0-mvp` |
| 第 21 天 | 标准版本验收 | `v0.2.0` |
| 第 25–28 天 | 部署、展示与最终交付 | `v1.0.0` |

## 共同约定

- 所有通信使用 HTTP API + JSON，文件上传使用 `multipart/form-data`，时间单位为秒。
- 接口字段以 `contracts/` 为唯一依据；当前为 v1.0 草案，第 2–3 天联调确认后冻结，冻结后不得单方面修改。
- 模型权重、虚拟环境、生成的数据库、`.env`、大体积音视频不进入仓库。
- 联调地址使用 Tailscale IP，不写公网地址；本机地址通过环境变量配置。
- `main` 始终保持可运行，所有改动通过 PR 合入。

详细规则见 [docs/协作指南.md](docs/协作指南.md)。
