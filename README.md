# 随意录 · 发布仓库（suishoulu-releases）

本仓库只放「随意录」Android App 的安装包与更新清单，供 App 内「检查更新」使用。

- 更新清单：`update.json`（App 默认读取 `https://raw.githubusercontent.com/Mackxin/suishoulu-releases/main/update.json`）
- 字段：`versionCode` / `versionName` / `apkUrl`（相对清单地址）/ `notes` / `size` / `apkSha256` / `certSha256`
- 源码仓库：https://github.com/Mackxin/suishoulu

## 发新版本怎么做

1. 改源码仓库的 `versionCode`（必须比上一个大）和 `versionName`，编译 `gradle assembleRelease`（默认 arm64-v8a 正式签名）。
2. 把新 APK 拷到本仓库，文件名如 `suishoulu-1.1.0-release.apk`。
3. 改 `update.json` 的 `versionCode`、`versionName`、`apkUrl`、`notes`、`size`、`apkSha256`（`shasum -a 256`）、`certSha256`（`apksigner verify --print-certs`），提交并推送。

> 1.0.0 起使用正式发布签名证书（SHA-256 `fe3b0c2c…f75dc`）；App 安装前会校验 APK 的 SHA-256、包名、签名证书与当前已安装应用一致。
> 0.9.x 为 debug 签名，与 1.0.0 证书不同，需卸载旧版后全新安装。

## 版本列表
- 1.7.0（versionCode 20，5,541,274 字节）：骑行待命改为后台拍摄（状态页显示正在后台拍摄 + 缓存进度 + 一键保存/退出待命，不显示相机画面）；播放页与记录支持手动指定视频方向（自动/竖屏/横屏 + 再转 180°，缩略图与全屏同步）；设置页子页返回保留滚动位置；照片快拍闪光开关即时生效（预览补光 + 震动）；同 1.6.0 证书可覆盖安装。
- 1.6.0（versionCode 19，5,524,890 字节）：UI v2.0 翻新首页/记录/设置/播放四页（参数条、图标瓦片、单行筛选+排序菜单、友好时间标题、墨黑开关、长说明折叠、自绘进度条），文字对比度提升；视频编辑页默认纸感浅色（深色可切）；同 1.5.0 证书可覆盖安装。
- 1.5.0（versionCode 18，5,524,890 字节）：视频编辑页改版为剪辑台式四区布局（顶栏/弹性预览/帧缩略带红柄裁剪/参数托盘/8 项工具架），导出面板 4 档单选卡带预计大小，⋯ 菜单重命名/存封面/参数信息，深色与纸感两套皮肤可切换；同 1.4.0 证书可覆盖安装。
- 1.4.0（versionCode 17，5,475,738 字节）：录制中途暂停（计时冻结）/ 撤销本次录制（不保存、删分段与预录、不进相册）；同 1.3.0 证书可覆盖安装。
- 1.3.0（versionCode 16，5,475,738 字节）：充电 / 蓝牙自动启停（插电开录、断电停录、蓝牙连上开录、断开停录，可指定蓝牙设备）；同 1.2.0 证书可覆盖安装。
- 1.2.0（versionCode 15，5,458,978 字节）：GPS/速度动态轨迹水印、定时录制、应用锁 + 图标伪装成计算器 + 隐藏视频、视频证据信息（SHA-256）、断电修复、照片快拍；同 1.1.0 证书可覆盖安装。
- 1.1.0（versionCode 14，5,277,626 字节）：隐秘拍摄、视频参数信息、编辑器实时预览、界面打磨；同 1.0.0 证书可覆盖安装。
- 1.0.0（versionCode 13，5,243,998 字节）：首版正式签名包。
