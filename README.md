# 汐影 · 公开成品仓库

影视点播聚合 + 电视直播（Windows 安装版 / Android 版）的成品发布仓库：成品与校验文件通过 GitHub Releases 发布，自动更新清单随仓库维护；源码在私有仓库 `zqan/xiying`，不在本仓库公开。

## 最新版本 v0.2.8

| 平台 | 下载 | 说明 |
| --- | --- | --- |
| Windows x64 安装版 | 代理：[xiying-0.2.8-win64-setup.exe](https://ghproxy.io/https://github.com/zqan/xiying-release/releases/download/xiying-0.2.8/xiying-0.2.8-win64-setup.exe)<br>直链：[xiying-0.2.8-win64-setup.exe](https://github.com/zqan/xiying-release/releases/download/xiying-0.2.8/xiying-0.2.8-win64-setup.exe) | 默认安装到 `D:\Program Files\汐影\`，自动创建桌面/开始菜单快捷方式 |
| Android arm64 | 代理：[xiying-android-0.2.8-arm64.apk](https://ghproxy.io/https://github.com/zqan/xiying-release/releases/download/xiying-android-0.2.8/xiying-android-0.2.8-arm64.apk)<br>直链：[xiying-android-0.2.8-arm64.apk](https://github.com/zqan/xiying-release/releases/download/xiying-android-0.2.8/xiying-android-0.2.8-arm64.apk) | 仅 arm64（versionCode 2010），版本号与电脑版统一 |

校验值见对应 Release 的 `.sha256` 附件或下方自动更新清单。

## 自动更新清单

版本清单统一托管在本仓库，客户端经 ghproxy.io 代理读取 GitHub raw（Gitee 已废弃）：

- Windows：<https://ghproxy.io/https://raw.githubusercontent.com/zqan/xiying-release/master/update-win.json>（GitHub 直链：<https://raw.githubusercontent.com/zqan/xiying-release/master/update-win.json>）
- Android：<https://ghproxy.io/https://raw.githubusercontent.com/zqan/xiying-release/master/update-android.json>（GitHub 直链：<https://raw.githubusercontent.com/zqan/xiying-release/master/update-android.json>）
清单中的成品下载地址指向 `https://ghproxy.io/https://github.com/zqan/xiying-release/releases/download/...`。客户端「关于 → 自动更新」读取清单，下载成品并校验 SHA256 后覆盖安装；安卓端下载 APK 后调起系统安装器。

## 本版更新（0.2.8）

- **双端界面重设计**：桌面采用 macOS 深色风格（毛玻璃侧栏、大标题、海报墙首页、胶囊按钮），手机采用 iOS 风格（三列海报、两列直播网格、底部悬浮标签栏与底部抽屉向导）。
- **首次启动向导**：可多选内置 TVBox 源或填写多个自定义订阅地址一次导入；TVBox 预设移除失效地址。
- **点播增强**：聚合搜索与搜索历史、独立收藏/历史页、分集进度记忆与已看/未看筛选、时间点书签、字幕偏移/样式/位置/外挂拖放、画面比例/旋转/镜像/亮度/对比度/饱和度、截图/复制画面/画中画、单集循环/自动连播倒计时/防误触锁定、线路测速一键切最快、HLS 多音轨/内嵌字幕/多码率、下载管理搜索/排序/筛选/批量重试/暂停恢复与本地播放。
- **直播增强**：收藏/最近/排序/智能搜索/只切收藏切台/当前频道高亮/完整 EPG 与自动换档/断流重连。
- **设置增强**：本机偏好备份导入与清空、云端更新检测。

## 工具索引

工具索引与全部工具直链：<https://zqan.github.io/xiaogongju/>（镜像：<https://zqan.pages.dev/>）