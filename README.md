# 汐影 · 公开成品仓库

影视点播聚合 + 电视直播（Windows 安装版 / Android 版）的成品发布仓库，只存放可执行成品、校验值与自动更新清单；源码不在本仓库公开。

## 最新版本 v0.2.6

| 平台 | 下载 | 说明 |
| --- | --- | --- |
| Windows x64 安装版 | [xiying-0.2.6-win64-setup.exe](https://gitee.com/zqan/xiying-release/releases/download/xiying-0.2.6/xiying-0.2.6-win64-setup.exe) | 默认安装到 `D:\Program Files\汐影\`，自动创建桌面/开始菜单快捷方式 |
| Android arm64 | [xiying-android-0.2.6-arm64.apk](https://gitee.com/zqan/xiying-release/releases/download/xiying-android-0.2.6/xiying-android-0.2.6-arm64.apk) | 仅 arm64，版本号与电脑版统一 |

校验值见对应 Release 的 `.sha256` 附件或下载页说明。

## 自动更新清单

- Windows：<https://gitee.com/zqan/xiying-release/raw/master/update-win.json>
- Android：<https://gitee.com/zqan/xiying-release/raw/master/update-android.json>

客户端「关于 → 自动更新」会读取上述清单，下载成品并校验 SHA256 后覆盖安装；安卓端下载 APK 后调起系统安装器。

## 本版更新（0.2.6）

- 修复看剧时切到设置、直播等页面后观影页面消失的问题：离开时自动暂停并记住当前线路、剧集与时间点；点回「点播」恢复原线路并从原时间点继续播放（离开前手动暂停的保持暂停）。
- 点回「直播」可恢复刚才的直播频道；主动点播放页「返回」或具体分类/分组后清除播放记录。
- 含 0.2.5 的「关于」页自动更新、点播连续播放与下载本集功能。

## 工具索引

小工具仓库仍维护全部工具索引与直链：<https://gitee.com/zqan/xiaogongju>