# 汐影 · 公开成品仓库

影视点播聚合 + 电视直播（Windows 安装版 / Android 版）的成品发布仓库，只存放可执行成品、校验值与自动更新清单；源码不在本仓库公开。

## 最新版本 v0.2.5

| 平台 | 下载 | 说明 |
| --- | --- | --- |
| Windows x64 安装版 | [xiying-0.2.5-win64-setup.exe](https://gitee.com/zqan/xiying-release/releases/download/xiying-0.2.5/xiying-0.2.5-win64-setup.exe) | 默认安装到 `D:\Program Files\汐影\`，自动创建桌面/开始菜单快捷方式 |
| Android arm64 | [xiying-android-0.2.5-arm64.apk](https://gitee.com/zqan/xiying-release/releases/download/xiying-android-0.2.5/xiying-android-0.2.5-arm64.apk) | 仅 arm64，版本号与电脑版统一 |

校验值见对应 Release 的 `.sha256` 附件或下载页说明。

## 自动更新清单

- Windows：<https://gitee.com/zqan/xiying-release/raw/master/update-win.json>
- Android：<https://gitee.com/zqan/xiying-release/raw/master/update-android.json>

客户端「关于 → 自动更新」会读取上述清单，下载成品并校验 SHA256 后覆盖安装；安卓端下载 APK 后调起系统安装器。

## 本版更新（0.2.5）

- 左侧最下方新增「关于」页，自动更新入口移入「关于 → 自动更新」。
- 点播播放页新增「连续播放」开关、「下一集」按钮与「下载本集」：播完自动切到当前线路下一集；下载支持直链视频与 HLS（AES-128 / TS / fMP4），桌面保存到 `下载\汐影`，安卓保存到 `Download\汐影`。
- 自动更新清单与成品迁移到本仓库。

## 工具索引

小工具仓库仍维护全部工具索引与直链：<https://gitee.com/zqan/xiaogongju>