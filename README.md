# 汐影 · 公开成品仓库

影视点播聚合 + 电视直播（Windows 安装版 / Android 版）的成品发布仓库：成品与校验文件通过 GitHub Releases 发布，自动更新清单随仓库维护；源码在私有仓库 `zqan/xiying`，不在本仓库公开。

## 最新版本 v0.2.9

| 平台 | 下载 | 说明 |
| --- | --- | --- |
| Windows x64 安装版 | 代理：[xiying-0.2.9-win64-setup.exe](https://ghproxy.io/https://github.com/zqan/xiying-release/releases/download/xiying-0.2.9/xiying-0.2.9-win64-setup.exe)<br>直链：[xiying-0.2.9-win64-setup.exe](https://github.com/zqan/xiying-release/releases/download/xiying-0.2.9/xiying-0.2.9-win64-setup.exe) | per-user 当前用户安装到 `%LOCALAPPDATA%\Programs\汐影\`，自动创建当前用户桌面/开始菜单快捷方式，无需管理员权限与 UAC |
| Android arm64 | 代理：[xiying-android-0.2.9-arm64.apk](https://ghproxy.io/https://github.com/zqan/xiying-release/releases/download/xiying-android-0.2.9/xiying-android-0.2.9-arm64.apk)<br>直链：[xiying-android-0.2.9-arm64.apk](https://github.com/zqan/xiying-release/releases/download/xiying-android-0.2.9/xiying-android-0.2.9-arm64.apk) | 仅 arm64（versionCode 2011），版本号与电脑版统一 |

校验值见对应 Release 的 `.sha256` 附件或下方自动更新清单。

- Windows SHA256：`3b59a31f74d6045f6bffed4e678b0fccbcf4fd9e26476104b54c20e4c5e629d7`
- Android SHA256：`a73bc0a2f7aae6184f4ec7da584dd150c159afbe71e54a03a4ede088bdef8f6a`

## 自动更新清单

版本清单统一托管在 GitHub Pages 升级站 `zqan/xiaogongju`（`main` 分支）：

- Windows：<https://zqan.github.io/xiaogongju/update-win.json>（镜像：<https://zqan.pages.dev/update-win.json>）
- Android：<https://zqan.github.io/xiaogongju/update-android.json>（镜像：<https://zqan.pages.dev/update-android.json>）

清单中的成品下载地址指向 `https://ghproxy.io/https://github.com/zqan/xiying-release/releases/download/...`，并保留 GitHub 原始直链。客户端「关于 → 自动更新」读取清单，下载成品并校验 SHA256 后覆盖安装；安卓端下载 APK 后调起系统安装器。

## 本版更新（0.2.9）

- **页面记忆与缓存**：双端页面记住返回滚动位置、筛选与已加载内容；首页 DOM 缓存、详情 5 分钟缓存、直播频道与 EPG 缓存及预取去重，返回秒开；首页支持手动刷新。
- **点播增强**：流式聚合搜索（NDJSON 边收边渲染与进度）、首页缓存 TTL 5 分钟 + 过期后台刷新 + 并发合并、静态资源 ETag/304；观看记录自动清理（`vod.history_max`）；默认片头/片尾跳过、中段跳过与撤销、快捷键、同名资源同步、边界微调、试跳与进度轨道着色；收藏追更检查；搜索海报/列表视图；跨站自动换源续播；内置 HLS 广告分片过滤及设置开关；HLS 预缓冲优化。
- **直播增强**：直播源探测提速（96 并发、同 host 熔断、目标去重、专用探测客户端）；修复刷新互斥、全失败保留旧频道、间隔钳制、HLS 子清单识别、请求头透传、BOM、EPG 多地址与节目截断等问题；直播分组自定义排序与隐藏；直播观看历史开关。
- **主题与界面**：新增浅色/跟随系统主题（首屏防闪烁）与完整浅色样式；界面去品牌并新增开源借鉴声明；直播与点播细节优化。
- **首页与配置**：点播首页持久化缓存与启动预热，首次抓取 3.5 秒上限并提前结束；TVBox 预设更新至 17 条（新增易明TVBox、Lightconer单仓、Jovian聚合、SubHub聚合），修复导入刷新等待锁与 `sites_total`；配置导入白名单加入 `vod.*`，可恢复 `vod.history_max`；播放页复用详情缓存，失败重试并提示，收藏状态同步写回缓存。
- **更新通道**：自动更新默认清单切换至 GitHub Pages 升级站 `zqan/xiaogongju`（`update-win.json` / `update-android.json`），下载走 ghproxy.io 代理的 GitHub 成品直链并保留原始直链明文。
- **Windows 安装器**：改为 per-user 当前用户安装，默认 `%LOCALAPPDATA%\Programs\汐影\`，`PrivilegesRequired=lowest`、仅当前用户快捷方式与 HKCU 卸载项，安装/覆盖更新零 UAC。

## 工具索引

工具索引与全部工具直链：<https://zqan.github.io/xiaogongju/>（镜像：<https://zqan.pages.dev/>）