# PEIQI 性能客户端 · 自动更新清单

当前版本：**3.0.8**（2026-12-31，第四十三轮 v3.0.8：版本精简为完整版 + 在线版、在线更新保留修复/自用助手、数据继承修复、内挂 10× 修复）

## 客户端自动更新地址
- 完整版-单开：`https://raw.githubusercontent.com/tihaowei/peiqi-update/main/stable/full-single.json`
- 完整版-多开：`https://raw.githubusercontent.com/tihaowei/peiqi-update/main/stable/full-multi.json`
- 在线版-单开：`https://raw.githubusercontent.com/tihaowei/peiqi-update/main/stable/online-single.json`
- 在线版-多开：`https://raw.githubusercontent.com/tihaowei/peiqi-update/main/stable/online-multi.json`

## 发布包（Release v3.0.8）
- 完整版：`PEIQI-v3.0.8-full-single.zip`、`PEIQI-v3.0.8-full-multi.zip`
- 在线版（默认强制在线，不依赖 assets.zip）：`PEIQI-v3.0.8-online-single.zip`、`PEIQI-v3.0.8-online-multi.zip`

## 版本说明
- 自 v3.0.8 起只发布完整版与在线版（各单开 / 多开）；精简版与测试版停止发布，`lite-*.json` 旧清单保留在 v3.0.7。
- 在线版读取 `online-*` 清单；完整版读取 `full-*` 清单。
- 在线更新会保留本机带 `__peiqKHookInstall` hook 修复或「PEIQI 自用增强」的 `assistant\jerry-assistant.js`（旧文件备份到 `update\assistant-backup\`）。

## 清单字段
`version`（要比客户端 BuildInfo.Version 大才会弹更新）、`url`（zip 下载地址）、`sha256`（zip 的 SHA-256，小写十六进制）、`notes`（弹窗里显示的更新说明）、`file`、`size`。
本地测试可把 `update\peiq-update.json` 放到 exe 旁边，或设置项 `UpdateFeedUrl` 填本地路径 / `file:` URL。