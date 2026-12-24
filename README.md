# 汐影 · 公开成品仓库

影视点播聚合 + 电视直播（Windows 安装版 / Android 版）的成品发布仓库，只存放可执行成品、校验值与自动更新清单；源码不在本仓库公开。

## 最新版本 v0.2.7

| 平台 | 下载 | 说明 |
| --- | --- | --- |
| Windows x64 安装版 | [xiying-0.2.7-win64-setup.exe](https://gitee.com/zqan/xiying-release/releases/download/xiying-0.2.7/xiying-0.2.7-win64-setup.exe) | 默认安装到 `D:\Program Files\汐影\`，自动创建桌面/开始菜单快捷方式 |
| Android arm64 | [xiying-android-0.2.7-arm64.apk](https://gitee.com/zqan/xiying-release/releases/download/xiying-android-0.2.7/xiying-android-0.2.7-arm64.apk) | 仅 arm64，版本号与电脑版统一 |

校验值见对应 Release 的 `.sha256` 附件或下载页说明。

## 自动更新清单

- Windows：<https://gitee.com/zqan/xiying-release/raw/master/update-win.json>
- Android：<https://gitee.com/zqan/xiying-release/raw/master/update-android.json>

客户端「关于 → 自动更新」会读取上述清单，下载成品并校验 SHA256 后覆盖安装；安卓端下载 APK 后调起系统安装器。

## 本版更新（0.2.7）

- 点播新增智能适配与多线程缓存：HLS 分片 4 路并发预取并写入本机 LRU 磁盘缓存（桌面默认上限 1GB，安卓 512MB），支持多码率自动适配清晰度上限。
- 当前播放线路加载失败或缓冲 12 秒无进展时，自动切换同剧集其他可用线路，并从原时间点续播；手动换源也会保留当前播放进度。
- 含 0.2.6 的播放页恢复（切到设置/直播自动暂停，点回点播恢复原线路原时间点续播）、连续播放、下载本集与自动更新。

## 工具索引

小工具仓库仍维护全部工具索引与直链：<https://gitee.com/zqan/xiaogongju>