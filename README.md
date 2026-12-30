# PEIQI 性能客户端 · 自动更新清单

当前版本：**3.0.3**（2026-12-30，第二十四至三十四轮汇总）

## 客户端自动更新地址
- 完整版-单开：`https://raw.githubusercontent.com/tihaowei/peiqi-update/main/stable/full-single.json`
- 完整版-多开：`https://raw.githubusercontent.com/tihaowei/peiqi-update/main/stable/full-multi.json`
- 精简版-单开：`https://raw.githubusercontent.com/tihaowei/peiqi-update/main/stable/lite-single.json`
- 精简版-多开：`https://raw.githubusercontent.com/tihaowei/peiqi-update/main/stable/lite-multi.json`

## 发布包（Release v3.0.3）
- 完整版-单开：`PEIQI-v3.0.3-full-single.zip`
- 完整版-多开：`PEIQI-v3.0.3-full-multi.zip`
- 精简版-单开：`PEIQI-v3.0.3-lite-single.zip`
- 精简版-多开：`PEIQI-v3.0.3-lite-multi.zip`

## 清单字段
`version`（要比客户端 BuildInfo.Version 大才会弹更新）、`url`（zip 下载地址）、`sha256`（zip 的 SHA-256，小写十六进制）、`notes`（弹窗里显示的更新说明）、`file`、`size`。
本地测试可把 `update\peiq-update.json` 放到 exe 旁边，或设置项 `UpdateFeedUrl` 填本地路径 / `file:` URL。