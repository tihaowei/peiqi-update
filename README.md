# PEIQI 性能客户端 · 自动更新清单

当前版本：**3.0.9**（2027-01-01）

## 客户端自动更新地址
- 完整版-单开：`https://raw.githubusercontent.com/tihaowei/peiqi-update/main/stable/full-single.json`
- 完整版-多开：`https://raw.githubusercontent.com/tihaowei/peiqi-update/main/stable/full-multi.json`
- 在线版-单开：`https://raw.githubusercontent.com/tihaowei/peiqi-update/main/stable/online-single.json`
- 在线版-多开：`https://raw.githubusercontent.com/tihaowei/peiqi-update/main/stable/online-multi.json`

## 发布包（Release v3.0.9）
- 完整版：`PEIQI-v3.0.9-full-single.zip`、`PEIQI-v3.0.9-full-multi.zip`
- 在线版：`PEIQI-v3.0.9-online-single.zip`、`PEIQI-v3.0.9-online-multi.zip`

## 版本说明
- v3.0.9：修复静默选牌失效与清单顺序；无际篇章支持官方「我很强」；第6章选关默认列出全部 13 张地图；自动副本多点守点、放逐/专注按钮识别、结算后回到角色再开下一把与面板降载；沿用新版邮件与末日副本适配、性能设置中文名与一键省心模式。
- 自 v3.0.8 起只发布完整版与在线版（各单开/多开）；自用版不在本仓库发布。
- 在线版读取 `online-*` 清单；完整版读取 `full-*` 清单。
- 在线更新保留本机带 hook 修复或「PEIQI 自用增强」的 `assistant\jerry-assistant.js`。

## 清单字段
`version`、`url`、`sha256`、`notes`、`file`、`size`；`sha256` 为 zip 的 SHA-256（小写十六进制）。