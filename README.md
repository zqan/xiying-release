# 汐影 · 公开成品仓库

影视点播聚合 + 电视直播（Windows 安装版 / Android 手机版 / Android TV 电视版）的成品发布仓库：成品与校验文件通过 GitHub Releases 发布，自动更新清单随仓库维护；源码在私有仓库 `zqan/xiying`，不在本仓库公开。

## 最新版本 v0.2.11

| 平台 | 下载 | 说明 |
| --- | --- | --- |
| Windows x64 安装版 | 代理：[xiying-0.2.11-win64-setup.exe](https://ghproxy.io/https://github.com/zqan/xiying-release/releases/download/xiying-0.2.11/xiying-0.2.11-win64-setup.exe)<br>直链：[xiying-0.2.11-win64-setup.exe](https://github.com/zqan/xiying-release/releases/download/xiying-0.2.11/xiying-0.2.11-win64-setup.exe) | per-user 当前用户安装到 `%LOCALAPPDATA%\Programs\汐影\`，自动创建当前用户桌面/开始菜单快捷方式，无需管理员权限与 UAC |
| Android arm64 手机版 | 代理：[xiying-android-0.2.11-arm64.apk](https://ghproxy.io/https://github.com/zqan/xiying-release/releases/download/xiying-android-0.2.11/xiying-android-0.2.11-arm64.apk)<br>直链：[xiying-android-0.2.11-arm64.apk](https://github.com/zqan/xiying-release/releases/download/xiying-android-0.2.11/xiying-android-0.2.11-arm64.apk) | 仅 arm64（versionName 0.2.11，versionCode 2013，minSdk 24），版本号与电脑版统一 |
| Android TV 通用版 | 代理：[xiying-tv-0.2.11-universal.apk](https://ghproxy.io/https://github.com/zqan/xiying-release/releases/download/xiying-tv-0.2.11/xiying-tv-0.2.11-universal.apk)<br>直链：[xiying-tv-0.2.11-universal.apk](https://github.com/zqan/xiying-release/releases/download/xiying-tv-0.2.11/xiying-tv-0.2.11-universal.apk) | 兼容 Android 4.4+（minSdk 19 / targetSdk 34），含 armv7 + x86，包名 `com.dopt.player.tv`，与手机版并存（versionName 0.2.11，versionCode 2013） |

校验值见对应 Release 的 `.sha256` 附件或下方自动更新清单。

- Windows SHA256：`63d07dbc5f995f01e5dcbbfbdd393ef1c27c5a1df5faffb75a9b8ef31c86c271`
- Android 手机版 SHA256：`c9667c219e5e460904fb4f590ee7f9aac20fcbb2be772d7364326ef28a24e42f`
- Android TV 版 SHA256：`71ff1238f9ec8d1e72324f91b0e5e829ec80b003e2ceb1e0c654f22b3628675a`

## 自动更新清单

版本清单统一托管在 GitHub Pages 升级站 `zqan/xiaogongju`（`main` 分支）：

- Windows：<https://zqan.github.io/xiaogongju/update-win.json>（镜像：<https://zqan.pages.dev/update-win.json>）
- Android 手机版：<https://zqan.github.io/xiaogongju/update-android.json>（镜像：<https://zqan.pages.dev/update-android.json>）

清单中的成品下载地址指向 `https://ghproxy.io/https://github.com/zqan/xiying-release/releases/download/...`，并保留 GitHub 原始直链。客户端「关于 → 自动更新」读取清单，下载成品并校验 SHA256 后覆盖安装；安卓端下载 APK 后调起系统安装器。Android TV 版暂无内置自动更新，后续版本请从本页 Release 下载覆盖安装。

## 本版更新（0.2.11）

- **恢复 17 个 TVBox 预设**：首次启动向导与设置页恢复为 17 条内置预设（13 条社区源 + 4 条 GitHub 聚合源），配合已支持的规则爬虫、JS 站点、B 站与外部解析，旧社区源可重新选择导入。
- **新增 Android TV 原生客户端**：独立「汐影 TV」（`com.dopt.player.tv`），minSdk 19 兼容 Android 4.4、targetSdk 34，armv7 + x86 通用包，与手机版并存；纯 ES5 + XHR 遥控器焦点界面，支持点播首页、搜索、详情、收藏、电视直播、EPG、设置与 TVBox 导入；内置 17 个 TVBox 预设。
- **老系统播放兼容**：TV 网关内置 HLS→连续 MPEG-TS 中转（点播按 ENDLIST 结束，直播动态轮询新分片），绕过 Android 4.4 对 `m3u8` 强制走 NuPlayer 的黑屏；MP4 直通播放，公网 HTTPS HLS 已实测输出 MPEG-TS。
- **统一片源接口与 TVBox 能力**：支持苹果 CMS、规则爬虫 `csp_XBPQ` / `csp_XYQHiker` / `csp_XYQ*`、原生 `csp_Bili*`、JS 站点（QuickJS，drpy2 / 单文件 / dual / catvod）与 `parses[]` 外部解析；播放请求头透传至上游与 HLS 子分片；后续新增片源只需实现统一接口并注册。
- **边界**：仍不支持需要自定义 JAR/DEX 的 `csp_*` Java 类爬虫与依赖浏览器 JS/验证码的解析页；TV 版 `ysp://` 分片经中转可能 403（未用真实央视频实测），真实互联网 IPTV 防盗链头/音频输出尚未全面实测。

## 工具索引

工具索引与全部工具直链：<https://zqan.github.io/xiaogongju/>（镜像：<https://zqan.pages.dev/>）
