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
- [ ] 提供测试样例与测试结果。
