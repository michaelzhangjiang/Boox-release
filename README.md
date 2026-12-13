# Boox

一款用于英文/中文小说阅读与朗读的 Android 应用，支持在线翻译、离线翻译、网页与电子书导入等功能。

## 最新版本

- 版本：v1.2.19
- Android 9+ 请使用标准版；Android 8 旧设备请使用兼容版（不含离线翻译）。
- 发布时间：2026-12-13 07:59 UTC

## 下载地址

- 标准版（国内推荐）：[github.com](https://github.com/michaelzhangjiang/Boox-release/releases/download/v1.2.19/Boox-v1.2.19-release.apk)
- 标准版（备用）：[gitee.com](https://gitee.com/michaelzhangj/boox-release/releases/download/v1.2.19/Boox-v1.2.19-release.apk)
  - 文件名：`Boox-v1.2.19-release.apk`
- 旧设备兼容版（国内推荐）：[github.com](https://github.com/michaelzhangjiang/Boox-release/releases/download/v1.2.19/Boox-v1.2.19-legacy-release.apk)
- 旧设备兼容版（备用）：[gitee.com](https://gitee.com/michaelzhangj/boox-release/releases/download/v1.2.19/Boox-v1.2.19-legacy-release.apk)
  - 文件名：`Boox-v1.2.19-legacy-release.apk`

## 安装说明

1. 下载上面链接的 APK 文件到手机。
2. 点击安装；如系统提示「未知来源」，请允许本应用安装。
3. 应用内已内置两本公有领域英文名著，可直接体验朗读功能。

## 更新日志

1. 修复旧设备（Android 8 如华为 Note8）应用内更新误下载错误安装包导致「解析包错误」的问题
2. 更新检查排除固定 latest 资产，按版本号+设备类型精确匹配安装包
3. Android 8 设备强制下载 legacy 兼容版；下载后校验 APK 合法性，非法文件自动丢弃并切换下载源
4. 包含此前 PDF 原排版字幕展示与后台播放保活设置引导

---

本仓库仅用于发布 APK，不接受源码提交。
