# 请求 / 响应示例

与 [../README.md](../README.md) 和 [../openapi/](../openapi/) 保持同步；修改接口时同步更新本目录。

地址中的 `100.x.x.x` 为 Tailscale IP 占位，实际联调时替换为对应成员设备的 IP。

## ASR

```bash
curl -X POST "http://100.x.x.x:8001/asr" \
  -F "file=@chunk_0010s.wav;type=audio/wav" \
  -F "language=auto" \
  -F "time_offset=10.0"
```

响应见 [asr-response.json](asr-response.json)。

## OCR

```bash
curl -X POST "http://100.x.x.x:8001/ocr" \
  -F "file=@subtitle_region.png;type=image/png" \
  -F "language=ja"
```

响应见 [ocr-response.json](ocr-response.json)。

## 翻译

```bash
curl -X POST "http://100.x.x.x:8002/translate" \
  -H "Content-Type: application/json" \
  -d @translate-request.json
```

响应见 [translate-response.json](translate-response.json)。
请求 `with_analysis=true` 时响应见 [translate-analysis-response.json](translate-analysis-response.json)；其中 `syntax`、`matched_rules` 为示例，具体结构由 B 定义，C 只做原样展示。

## 健康检查

```bash
curl "http://100.x.x.x:8001/health"
curl "http://100.x.x.x:8002/health"
```

响应见 [health-recognition.json](health-recognition.json)、[health-translation.json](health-translation.json)。

## 错误响应

示例见 [error-response.json](error-response.json)，错误码表见 [../README.md](../README.md#错误响应)。
