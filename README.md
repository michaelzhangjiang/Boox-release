# Boox

一款用于英文/中文小说阅读与朗读的 Android 应用，支持在线翻译、离线翻译、网页与电子书导入等功能。

## 最新版本

- 版本：v1.2.4
- APK 下载（国内推荐）：[github.com](https://github.com/michaelzhangjiang/Boox-release/releases/download/v1.2.4/Boox-v1.2.4-release.apk)
- 备用下载：[gitee.com](https://gitee.com/michaelzhangj/boox-release/releases/download/v1.2.4/Boox-v1.2.4-release.apk)
- 发布时间：2026-12-09 12:35 UTC

## 安装说明

1. 下载上面链接的 APK 文件到手机。
2. 点击安装；如系统提示「未知来源」，请允许本应用安装。
3. 应用内已内置两本公有领域英文名著，可直接体验朗读功能。

## 更新日志

1. 修复悬浮窗模式下物理按钮前进/后退时的重音（声音叠加）问题
2. MediaPlayer 增加代号机制，阻止旧播放器残留的异步回调启动发声
3. 物理按键增加重复事件过滤与防抖，避免连续切句
4. 完成回调去重，防止卸载/错误回调重复触发

---

本仓库仅用于发布 APK，不接受源码提交。
