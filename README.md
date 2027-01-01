# 汐影 · 公开成品仓库

影视点播聚合 + 电视直播（Windows 安装版 / Android 版）的成品发布仓库：成品与校验文件通过 GitHub Releases 发布，自动更新清单随仓库维护；源码在私有仓库 `zqan/xiying`，不在本仓库公开。

## 最新版本 v0.2.10

| 平台 | 下载 | 说明 |
| --- | --- | --- |
| Windows x64 安装版 | 代理：[xiying-0.2.10-win64-setup.exe](https://ghproxy.io/https://github.com/zqan/xiying-release/releases/download/xiying-0.2.10/xiying-0.2.10-win64-setup.exe)<br>直链：[xiying-0.2.10-win64-setup.exe](https://github.com/zqan/xiying-release/releases/download/xiying-0.2.10/xiying-0.2.10-win64-setup.exe) | per-user 当前用户安装到 `%LOCALAPPDATA%\Programs\汐影\`，自动创建当前用户桌面/开始菜单快捷方式，无需管理员权限与 UAC |
| Android arm64 | 代理：[xiying-android-0.2.10-arm64.apk](https://ghproxy.io/https://github.com/zqan/xiying-release/releases/download/xiying-android-0.2.10/xiying-android-0.2.10-arm64.apk)<br>直链：[xiying-android-0.2.10-arm64.apk](https://github.com/zqan/xiying-release/releases/download/xiying-android-0.2.10/xiying-android-0.2.10-arm64.apk) | 仅 arm64（versionName 0.2.10，versionCode 2012），版本号与电脑版统一 |

校验值见对应 Release 的 `.sha256` 附件或下方自动更新清单。

- Windows SHA256：`e769377eb843b25ba38b244045451becd1bd01d8d677469d34292a56ac5f74c8`
- Android SHA256：`33028a4ab4d7030673257d6eb251ba8e68685c8370b931cacabc6bea382260fb`

## 自动更新清单

版本清单统一托管在 GitHub Pages 升级站 `zqan/xiaogongju`（`main` 分支）：

- Windows：<https://zqan.github.io/xiaogongju/update-win.json>（镜像：<https://zqan.pages.dev/update-win.json>）
- Android：<https://zqan.github.io/xiaogongju/update-android.json>（镜像：<https://zqan.pages.dev/update-android.json>）

清单中的成品下载地址指向 `https://ghproxy.io/https://github.com/zqan/xiying-release/releases/download/...`，并保留 GitHub 原始直链。客户端「关于 → 自动更新」读取清单，下载成品并校验 SHA256 后覆盖安装；安卓端下载 APK 后调起系统安装器。

## 本版更新（0.2.10）

- **TVBox 导入修复**：修正仅含不支持的爬虫站点时仍误报导入成功的问题；拦截 TVBox 本机代理（`127.0.0.1`/`localhost`）直播地址，仅有可用直播无点播站点时返回 `warning` 并在前端提示，避免「导入成功但无配置」。
- **TVBox 规则爬虫**：新增 `csp_XBPQ` 字符串截取规则、`csp_XYQHiker` / `csp_XYQ*` CSS 选择器规则，支持分类、列表、搜索、详情与播放解析；规则中的 `请求头参数`/`Headers` 与站点 headers 透传到上游及 HLS 子分片。
- **原生 B 站爬虫**：新增 `csp_Bili*`（`kind: bili`），支持 ext JSON/URL/内联配置，分类、搜索、视频分 P 详情与播放走 Bilibili 公开 API，自动缓存游客 buvid Cookie 防 412，并支持 B 站热门作为首页内容。
- **JS 站点兼容层**：新增 QuickJS（`rquickjs`）运行时，支持 drpy2 规则、单文件/`dual` ES 模块与 `catvod` 模块，提供 `pdfh`/`pdfa` 宿主、`spider://play` 解析、播放请求头透传与静态模块 HTTP/1.1 + 重试；静态模块走 IPv4 出口。
- **外部解析接口**：导入 TVBox `parses[]` 为 `vod.parse_apis`，`/api/proxy/vod` 遇到需要外部解析的播放页时并发尝试解析接口（最多 12 个、整体 12 秒）。
- **统一片源接口**：新增 `VodProvider` 抽象与注册表，Bili/Js/Xbpq/Xyq/Cms 统一经 `provider_for` 分派，方法语义对齐 TVBox 接口，后续新增片源只需实现 trait 并加入注册表。
- **界面与提示**：设置页 TVBox 导入说明同步支持范围，明确仍跳过需自定义 JAR/DEX 的爬虫并提示；Android 端完成 rquickjs bindgen 构建适配。
- **边界**：仍不支持需要自定义 JAR/DEX 的 `csp_*` Java 类爬虫与依赖浏览器 JS/验证码的解析页；旧配置需重新导入一次 TVBox 配置以写入解析接口。

## 工具索引

工具索引与全部工具直链：<https://zqan.github.io/xiaogongju/>（镜像：<https://zqan.pages.dev/>）
