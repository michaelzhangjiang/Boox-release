# Boox

一款用于英文/中文小说阅读与朗读的 Android 应用，支持在线翻译、离线翻译、网页与电子书导入等功能。

## 最新版本

- 版本：v1.2.20
- Android 9+ 请使用标准版；Android 8 旧设备请使用兼容版（不含离线翻译）。
- 发布时间：2026-12-13 08:37 UTC

## 下载地址

- 标准版（国内推荐）：[github.com](https://github.com/michaelzhangjiang/Boox-release/releases/download/v1.2.20/Boox-v1.2.20-release.apk)
- 标准版（备用）：[gitee.com](https://gitee.com/michaelzhangj/boox-release/releases/download/v1.2.20/Boox-v1.2.20-release.apk)
  - 文件名：`Boox-v1.2.20-release.apk`
- 旧设备兼容版（国内推荐）：[github.com](https://github.com/michaelzhangjiang/Boox-release/releases/download/v1.2.20/Boox-v1.2.20-legacy-release.apk)
- 旧设备兼容版（备用）：[gitee.com](https://gitee.com/michaelzhangj/boox-release/releases/download/v1.2.20/Boox-v1.2.20-legacy-release.apk)
  - 文件名：`Boox-v1.2.20-legacy-release.apk`

## 安装说明

1. 下载上面链接的 APK 文件到手机。
2. 点击安装；如系统提示「未知来源」，请允许本应用安装。
3. 应用内已内置两本公有领域英文名著，可直接体验朗读功能。

## 更新日志

1. 修复导入 AZW3/Kindle KF8 书籍显示乱码的问题：改用容错 UTF-8 解码，避免记录边界少量坏字节导致整本误判编码
2. 修正 MOBI 文本编码字段的读取偏移，正确识别 UTF-8 与 windows-1252 编码

---

本仓库仅用于发布 APK，不接受源码提交。
