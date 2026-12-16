# 随意录 · 发布仓库（suishoulu-releases）

本仓库只放「随意录」Android App 的安装包与更新清单，供 App 内「检查更新」使用。

- 更新清单：`update.json`（App 默认读取 `https://raw.githubusercontent.com/Mackxin/suishoulu-releases/main/update.json`）
- 字段：`versionCode` / `versionName` / `apkUrl`（相对清单地址）/ `notes` / `size`
- 源码仓库：https://github.com/Mackxin/suishoulu

## 发新版本怎么做

1. 改源码仓库的 `versionCode`（必须比上一个大）和 `versionName`，编译 `assembleDebug`。
2. 把新 APK 拷到本仓库，文件名如 `suishoulu-0.6.0-debug.apk`。
3. 改 `update.json` 的 `versionCode`、`versionName`、`apkUrl`、`notes`、`size`，提交并推送。
