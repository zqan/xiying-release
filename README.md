# 汐影 · 公开成品仓库

影视点播聚合 + 电视直播（Windows 安装版 / Android 手机版 / Android TV 电视版）的成品发布仓库：成品与校验文件通过 GitHub Releases 发布，自动更新清单随仓库维护；源码在私有仓库 `zqan/xiying`，不在本仓库公开。

## 最新版本（Windows / Android 手机版 / Android TV 均为 v0.2.13）

| 平台 | 下载 | 说明 |
| --- | --- | --- |
| Windows x64 安装版 | 代理：[xiying-0.2.13-win64-setup.exe](https://ghproxy.io/https://github.com/zqan/xiying-release/releases/download/xiying-0.2.13/xiying-0.2.13-win64-setup.exe)<br>直链：[xiying-0.2.13-win64-setup.exe](https://github.com/zqan/xiying-release/releases/download/xiying-0.2.13/xiying-0.2.13-win64-setup.exe) | per-user 当前用户安装到 `%LOCALAPPDATA%\Programs\汐影\`，自动创建当前用户桌面/开始菜单快捷方式，无需管理员权限与 UAC；version 0.2.13 |
| Android arm64 手机版 | 代理：[xiying-android-0.2.13-arm64.apk](https://ghproxy.io/https://github.com/zqan/xiying-release/releases/download/xiying-android-0.2.13/xiying-android-0.2.13-arm64.apk)<br>直链：[xiying-android-0.2.13-arm64.apk](https://github.com/zqan/xiying-release/releases/download/xiying-android-0.2.13/xiying-android-0.2.13-arm64.apk) | 仅 arm64（arm64-v8a，minSdk 24 / Android 7.0+），versionName 0.2.13，versionCode 2015 |
| Android TV 通用版 | 代理：[xiying-tv-0.2.13-universal.apk](https://ghproxy.io/https://github.com/zqan/xiying-release/releases/download/xiying-tv-0.2.13/xiying-tv-0.2.13-universal.apk)<br>直链：[xiying-tv-0.2.13-universal.apk](https://github.com/zqan/xiying-release/releases/download/xiying-tv-0.2.13/xiying-tv-0.2.13-universal.apk) | 兼容 Android 4.4+（minSdk 19 / targetSdk 34），含 armv7 + x86，包名 `com.dopt.player.tv`，与手机版并存；versionName 0.2.13，versionCode 2015 |

校验值见对应 Release 的 `.sha256` 附件或下方自动更新清单。

- Windows 安装包（9,345,457 字节）SHA256：`e8c474ff4480cc360e98883a98bcfdd8d732ab41049aaf1b3da42f924d51e4b0`
- Android 手机版（32,598,198 字节）SHA256：`3e80587a473298812a383da53bf37ab1954f70978cd8bd88d88ad9ecf2d899c6`
- Android TV 版（39,797,437 字节）SHA256：`5f90a662ae9a7b4ff403c65f90c6c7951b142a1409b7f08135342e0c1b55b042`

## 自动更新清单

版本清单统一托管在 GitHub Pages 升级站 `zqan/xiaogongju`（`main` 分支）：

- Windows：<https://zqan.github.io/xiaogongju/update-win.json>（镜像：<https://zqan.pages.dev/update-win.json>）
- Android 手机版：<https://zqan.github.io/xiaogongju/update-android.json>（镜像：<https://zqan.pages.dev/update-android.json>）

清单中的成品下载地址指向 `https://ghproxy.io/https://github.com/zqan/xiying-release/releases/download/...`，并保留 GitHub 原始直链。客户端「关于 → 自动更新」读取清单，下载成品并校验 SHA256 后覆盖安装；安卓端下载 APK 后调起系统安装器。Android TV 版暂无内置自动更新，后续版本请从本页 Release 下载覆盖安装。

## 本版更新（0.2.13：Windows / Android / Android TV 三端）

- **直播巡检与探活体系**：设置页提供「立即巡检」全源巡检，并可配置巡检计划（关闭 / 每天 / 按间隔）、巡检时间、间隔、连续失败阈值、HTTP 代理与金丝雀地址、是否自动清理；显示各直播源健康摘要（可用 / 未知 / 失败、延迟、直连或代理通道、错误信息）。
- **双通道探活与错误页识别**：直连失败且 HTTP 代理金丝雀通过时自动回退代理；代理不可用或超时只记为未知，不累计失败；识别 m3u8 / HTML / 文本 / JSON / XML 错误页，失败阈值状态机避免误删。
- **默认只标记不删除**：默认按可用 → 未知 → 失败排序，不自动删除频道；连续达到失败阈值才清理；自定义源全灭时清空并停用但保留源配置，内置源全灭时保留列表。
- **定时计划默认关闭**：巡检计划 `off / daily / interval` 可选，默认关闭；自动清理默认关闭；各设备设置保存在本机 SQLite，不跨设备同步。
- **Android TV 0.2.13**：设置页新增「巡检直播源」按钮，可手动执行全源巡检并共用后端巡检调度；延续 0.2.12 的手机 / 电脑局域网网页推送 TVBox 配置、二维码与独立端口（不暴露主网关），以及遥控器方向键界面、HLS→连续 MPEG-TS 中转。
- **延续能力**：17 个 TVBox 预设源（13 条社区源 + 4 条 GitHub 聚合源）；统一 VodProvider 片源接口支持苹果 CMS、规则爬虫 `csp_XBPQ` / `csp_XYQHiker` / `csp_XYQ*`、原生 `csp_Bili*`、JS 站点（drpy2 / 单文件 / dual / catvod）与 `parses[]` 外部解析；聚合搜索、跨站换源续播、字幕、下载管理与断流重连。
- **本次发布范围**：Windows、Android 手机版、Android TV 三端统一升到 0.2.13 / versionCode 2015；旧版 0.2.11 与 TV 0.2.12 仍可在 Release 中查看。
- **边界**：仍不支持需要自定义 JAR/DEX 的 `csp_*` Java 类爬虫与依赖浏览器 JS/验证码的解析页；TV 版 `ysp://` 分片经中转可能 403（未用真实央视频实测），真实互联网 IPTV 防盗链头/音频输出尚未全面实测。

## 工具索引

工具索引与全部工具直链：<https://zqan.github.io/xiaogongju/>（镜像：<https://zqan.pages.dev/>）
