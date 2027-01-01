# 汐影 · 公开成品仓库

影视点播聚合 + 电视直播（Windows 安装版 / Android 手机版 / Android TV 电视版）的成品发布仓库：成品与校验文件通过 GitHub Releases 发布，自动更新清单随仓库维护；源码在私有仓库 `zqan/xiying`，不在本仓库公开。

## 最新版本（Android TV v0.2.12 / Windows、Android 手机版 v0.2.11）

| 平台 | 下载 | 说明 |
| --- | --- | --- |
| Windows x64 安装版 | 代理：[xiying-0.2.11-win64-setup.exe](https://ghproxy.io/https://github.com/zqan/xiying-release/releases/download/xiying-0.2.11/xiying-0.2.11-win64-setup.exe)<br>直链：[xiying-0.2.11-win64-setup.exe](https://github.com/zqan/xiying-release/releases/download/xiying-0.2.11/xiying-0.2.11-win64-setup.exe) | per-user 当前用户安装到 `%LOCALAPPDATA%\Programs\汐影\`，自动创建当前用户桌面/开始菜单快捷方式，无需管理员权限与 UAC |
| Android arm64 手机版 | 代理：[xiying-android-0.2.11-arm64.apk](https://ghproxy.io/https://github.com/zqan/xiying-release/releases/download/xiying-android-0.2.11/xiying-android-0.2.11-arm64.apk)<br>直链：[xiying-android-0.2.11-arm64.apk](https://github.com/zqan/xiying-release/releases/download/xiying-android-0.2.11/xiying-android-0.2.11-arm64.apk) | 仅 arm64（versionName 0.2.11，versionCode 2013，minSdk 24），版本号与电脑版统一 |
| Android TV 通用版 | 代理：[xiying-tv-0.2.12-universal.apk](https://ghproxy.io/https://github.com/zqan/xiying-release/releases/download/xiying-tv-0.2.12/xiying-tv-0.2.12-universal.apk)<br>直链：[xiying-tv-0.2.12-universal.apk](https://github.com/zqan/xiying-release/releases/download/xiying-tv-0.2.12/xiying-tv-0.2.12-universal.apk) | 兼容 Android 4.4+（minSdk 19 / targetSdk 34），含 armv7 + x86，包名 `com.dopt.player.tv`，与手机版并存；新增手机 / 电脑局域网网页推送 TVBox 配置与二维码（versionName 0.2.12，versionCode 2014） |

校验值见对应 Release 的 `.sha256` 附件或下方自动更新清单。

- Windows SHA256：`63d07dbc5f995f01e5dcbbfbdd393ef1c27c5a1df5faffb75a9b8ef31c86c271`
- Android 手机版 SHA256：`c9667c219e5e460904fb4f590ee7f9aac20fcbb2be772d7364326ef28a24e42f`
- Android TV 版 SHA256：`7081a8ec92cdde29d52846d35c3c5027aef03e945fc35c82c1dd3a1109dd6d36`

## 自动更新清单

版本清单统一托管在 GitHub Pages 升级站 `zqan/xiaogongju`（`main` 分支）：

- Windows：<https://zqan.github.io/xiaogongju/update-win.json>（镜像：<https://zqan.pages.dev/update-win.json>）
- Android 手机版：<https://zqan.github.io/xiaogongju/update-android.json>（镜像：<https://zqan.pages.dev/update-android.json>）

清单中的成品下载地址指向 `https://ghproxy.io/https://github.com/zqan/xiying-release/releases/download/...`，并保留 GitHub 原始直链。客户端「关于 → 自动更新」读取清单，下载成品并校验 SHA256 后覆盖安装；安卓端下载 APK 后调起系统安装器。Android TV 版暂无内置自动更新，后续版本请从本页 Release 下载覆盖安装。

## 本版更新（Android TV 0.2.12）

- **手机 / 电脑网页推送 TVBox 配置**：TV 设置页顶部显示局域网推送地址与二维码（默认 `http://<电视IP>:38767`），手机或电脑连接同一 Wi-Fi 后扫码或直接打开该地址，粘贴 TVBox 配置地址即可推送到电视；电视每 2.5 秒轮询并自动导入，弹出「导入完成，直播源 +N，点播站 +N」提示，免去用遥控器逐字输入长链接。
- **独立局域网监听，不暴露主网关**：推送服务使用独立端口（被占用时自动回退随机端口），仅提供推送页、`/api/ping` 与 `POST /api/push`；主网关继续仅监听本机回环，不把点播、直播与设置接口开放到局域网。
- **Android 4.4 兼容**：独立原生电视客户端「汐影 TV」（`com.dopt.player.tv`），minSdk 19 兼容 Android 4.4、targetSdk 34，armv7 + x86 通用包；纯 ES5 + XHR 遥控器焦点界面，支持点播首页、搜索、详情、收藏、电视直播、EPG、设置与 TVBox 导入。
- **延续 0.2.11 能力**：17 个 TVBox 预设源（13 条社区源 + 4 条 GitHub 聚合源）；支持苹果 CMS、规则爬虫 `csp_XBPQ` / `csp_XYQHiker` / `csp_XYQ*`、原生 `csp_Bili*`、JS 站点与 `parses[]` 外部解析；网关内置 HLS→连续 MPEG-TS 中转，绕过 Android 4.4 播放 HLS 黑屏，MP4 直通播放，直播动态分片持续轮询。
- **本次发布范围**：本次仅更新 Android TV 版到 0.2.12；Windows 与 Android 手机版保持 0.2.11 不变。旧版 TV 0.2.11 仍可在 Release 中查看。
- **边界**：仍不支持需要自定义 JAR/DEX 的 `csp_*` Java 类爬虫与依赖浏览器 JS/验证码的解析页；TV 版 `ysp://` 分片经中转可能 403（未用真实央视频实测），真实互联网 IPTV 防盗链头/音频输出尚未全面实测。

## 工具索引

工具索引与全部工具直链：<https://zqan.github.io/xiaogongju/>（镜像：<https://zqan.pages.dev/>）