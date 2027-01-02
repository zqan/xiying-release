# 汐影 · 公开成品仓库

影视点播聚合 + 电视直播（Windows 安装版 / Android 手机版 / Android TV 电视版）的成品发布仓库：成品与校验文件通过 GitHub Releases 发布，自动更新清单随仓库维护；源码在私有仓库 `zqan/xiying`，不在本仓库公开。

## 最新版本（Windows / Android 手机版 / Android TV 均为 v0.2.14）

| 平台 | 下载 | 说明 |
| --- | --- | --- |
| Windows x64 安装版 | 代理：[xiying-0.2.14-win64-setup.exe](https://ghproxy.io/https://github.com/zqan/xiying-release/releases/download/xiying-0.2.14/xiying-0.2.14-win64-setup.exe)<br>直链：[xiying-0.2.14-win64-setup.exe](https://github.com/zqan/xiying-release/releases/download/xiying-0.2.14/xiying-0.2.14-win64-setup.exe) | per-user 当前用户安装到 `%LOCALAPPDATA%\Programs\汐影\`，自动创建当前用户桌面/开始菜单快捷方式，无需管理员权限与 UAC；version 0.2.14 |
| Android arm64 手机版 | 代理：[xiying-android-0.2.14-arm64.apk](https://ghproxy.io/https://github.com/zqan/xiying-release/releases/download/xiying-android-0.2.14/xiying-android-0.2.14-arm64.apk)<br>直链：[xiying-android-0.2.14-arm64.apk](https://github.com/zqan/xiying-release/releases/download/xiying-android-0.2.14/xiying-android-0.2.14-arm64.apk) | 仅 arm64（arm64-v8a，minSdk 24 / Android 7.0+），versionName 0.2.14，versionCode 2016 |
| Android TV 通用版 | 代理：[xiying-tv-0.2.14-universal.apk](https://ghproxy.io/https://github.com/zqan/xiying-release/releases/download/xiying-tv-0.2.14/xiying-tv-0.2.14-universal.apk)<br>直链：[xiying-tv-0.2.14-universal.apk](https://github.com/zqan/xiying-release/releases/download/xiying-tv-0.2.14/xiying-tv-0.2.14-universal.apk) | 兼容 Android 4.4+（minSdk 19 / targetSdk 34），含 armv7 + x86，包名 `com.dopt.player.tv`，与手机版并存；versionName 0.2.14，versionCode 2016 |

校验值见对应 Release 的 `.sha256` 附件或下方自动更新清单。

- Windows 安装包（9,354,444 字节）SHA256：`1e351543dd60bad11bdeb026e286b1eb297da985bcdc6bc70519e3b0a58249ab`
- Android 手机版（32,626,870 字节）SHA256：`7b5fdea5ecd0d36f2b5ad3d39a0943ec3d1ca7c0ea56af4a2693fe7826da5696`
- Android TV 版（39,899,837 字节）SHA256：`aeb7b890132e37bf7bbf4bee80171b83a4d15ec745d2d8e73e790cae3db35596`

## 自动更新清单

版本清单统一托管在 GitHub Pages 升级站 `zqan/xiaogongju`（`main` 分支）：

- Windows：<https://zqan.github.io/xiaogongju/update-win.json>（镜像：<https://zqan.pages.dev/update-win.json>）
- Android 手机版：<https://zqan.github.io/xiaogongju/update-android.json>（镜像：<https://zqan.pages.dev/update-android.json>）

清单中的成品下载地址指向 `https://ghproxy.io/https://github.com/zqan/xiying-release/releases/download/...`，并保留 GitHub 原始直链。客户端「关于 → 自动更新」读取清单，下载成品并校验 SHA256 后覆盖安装；安卓端下载 APK 后调起系统安装器。Android TV 版暂无内置自动更新，后续版本请从本页 Release 下载覆盖安装。

## 本版更新（0.2.14：Windows / Android / Android TV 三端）

- **配置导入直播源拆为独立直播源**：TVBox `lives[]` 逐条按源名称新建独立自定义直播源，不再并入内置直播源；重复导入按 URL 更新内容并保留已有名称；旧版无 id 的导入订阅在启动/导入时自动迁移为独立源并保留源内 `group-title` 分组。
- **三端直播源切换**：手机端、电脑端与 TV 端直播页均提供「直播源」下拉/选择行，可在内置直播源与各独立导入源之间切换，默认仍选内置直播源。
- **手机版播放全屏与旋转**：播放页新增「全屏/退出全屏」与左上角 ↺/↻ 90° 旋转按钮（四向循环、忽略系统竖屏锁定），全屏隐藏页面 chrome 与系统栏并适配挖孔屏横屏；离开播放页或返回自动恢复系统方向。
- **Android TV 0.2.14**：直播页新增多直播源选择行，延续 Android 4.4（API19）兼容、HLS→连续 MPEG-TS 中转、手机/电脑局域网网页推送 TVBox 配置与二维码、直播巡检与探活、遥控器 ES5 界面。
- **延续能力**：17 个 TVBox 预设源（13 条社区源 + 4 条 GitHub 聚合源）；统一 VodProvider 片源接口支持苹果 CMS、规则爬虫 `csp_XBPQ` / `csp_XYQHiker` / `csp_XYQ*`、原生 `csp_Bili*`、JS 站点（drpy2 / 单文件 / dual / catvod）与 `parses[]` 外部解析；直播巡检与探活（双通道、代理金丝雀、错误页识别、默认只标记不删除、阈值清理与计划）；聚合搜索、跨站换源续播、字幕、下载管理与断流重连。
- **本次发布范围**：Windows、Android 手机版、Android TV 三端统一升到 0.2.14 / versionCode 2016；旧版 0.2.13 可在 Release 中查看。
- **边界**：仍不支持需要自定义 JAR/DEX 的 `csp_*` Java 类爬虫与依赖浏览器 JS/验证码的解析页；TV 版 `ysp://` 分片经中转可能 403（未用真实央视频全面实测），真实互联网 IPTV 防盗链头/音频输出尚未全面实测。

## 工具索引

工具索引与全部工具直链：<https://zqan.github.io/xiaogongju/>（镜像：<https://zqan.pages.dev/>）