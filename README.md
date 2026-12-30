# PEIQI 性能客户端 · 自动更新清单

当前版本：**3.0.6**（2026-12-31，第三十七轮 v3.0.6 选关修复 + 在线版 + 六套发布）

## 客户端自动更新地址
- 完整版-单开：`https://raw.githubusercontent.com/tihaowei/peiqi-update/main/stable/full-single.json`
- 完整版-多开：`https://raw.githubusercontent.com/tihaowei/peiqi-update/main/stable/full-multi.json`
- 精简版-单开：`https://raw.githubusercontent.com/tihaowei/peiqi-update/main/stable/lite-single.json`
- 精简版-多开：`https://raw.githubusercontent.com/tihaowei/peiqi-update/main/stable/lite-multi.json`

## 发布包（Release v3.0.6）
- 自动更新包：`PEIQI-v3.0.6-full-single.zip`、`PEIQI-v3.0.6-full-multi.zip`、`PEIQI-v3.0.6-lite-single.zip`、`PEIQI-v3.0.6-lite-multi.zip`
- 测试版：`PEIQI-v3.0.6-test-single.zip`、`PEIQI-v3.0.6-test-multi.zip`
- 在线版（默认强制在线，不依赖 assets.zip）：`PEIQI-v3.0.6-online-single.zip`、`PEIQI-v3.0.6-online-multi.zip`

## 清单字段
`version`（要比客户端 BuildInfo.Version 大才会弹更新）、`url`（zip 下载地址）、`sha256`（zip 的 SHA-256，小写十六进制）、`notes`（弹窗里显示的更新说明）、`file`、`size`。
本地测试可把 `update\peiq-update.json` 放到 exe 旁边，或设置项 `UpdateFeedUrl` 填本地路径 / `file:` URL。