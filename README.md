# Boox

一款用于英文/中文小说阅读与朗读的 Android 应用，支持在线翻译、离线翻译、网页与电子书导入等功能。

## 最新版本

- 版本：v1.2.23
- Android 9+ 请使用标准版；Android 8 旧设备请使用兼容版（不含离线翻译）。
- 发布时间：2026-12-13 12:05 UTC

## 下载地址

- 标准版（国内推荐）：[github.com](https://github.com/michaelzhangjiang/Boox-release/releases/download/v1.2.23/Boox-v1.2.23-release.apk)
- 标准版（备用）：[gitee.com](https://gitee.com/michaelzhangj/boox-release/releases/download/v1.2.23/Boox-v1.2.23-release.apk)
  - 文件名：`Boox-v1.2.23-release.apk`
- 旧设备兼容版（国内推荐）：[github.com](https://github.com/michaelzhangjiang/Boox-release/releases/download/v1.2.23/Boox-v1.2.23-legacy-release.apk)
- 旧设备兼容版（备用）：[gitee.com](https://gitee.com/michaelzhangj/boox-release/releases/download/v1.2.23/Boox-v1.2.23-legacy-release.apk)
  - 文件名：`Boox-v1.2.23-legacy-release.apk`

## 安装说明

1. 下载上面链接的 APK 文件到手机。
2. 点击安装；如系统提示「未知来源」，请允许本应用安装。
3. 应用内已内置两本公有领域英文名著，可直接体验朗读功能。

## 更新日志

1. 彻底修复字幕模式朗读一段时间后高亮文本段不同步显示的问题
2. 跟随机制重写为基于列表布局信息实时判断，不再依赖段落滚出屏幕后失效的坐标回调，长期朗读稳定跟随
3. 普通字幕与 PDF/网页字幕均加入周期兜底，字体变化或内容重排后自动拉回高亮位置

---

本仓库仅用于发布 APK，不接受源码提交。
