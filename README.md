# Boox

一款用于英文/中文小说阅读与朗读的 Android 应用，支持在线翻译、离线翻译、网页与电子书导入等功能。

## 最新版本

- 版本：v1.2.34
- Android 9+ 请使用标准版；Android 8 旧设备请使用兼容版（不含离线翻译）。
- 发布时间：2026-12-17 12:04 UTC

## 下载地址

- 标准版（国内推荐）：[github.com](https://github.com/michaelzhangjiang/Boox-release/releases/download/v1.2.34/Boox-v1.2.34-release.apk)
- 标准版（备用）：[gitee.com](https://gitee.com/michaelzhangj/boox-release/releases/download/v1.2.34/Boox-v1.2.34-release.apk)
  - 文件名：`Boox-v1.2.34-release.apk`
- 旧设备兼容版（国内推荐）：[github.com](https://github.com/michaelzhangjiang/Boox-release/releases/download/v1.2.34/Boox-v1.2.34-legacy-release.apk)
- 旧设备兼容版（备用）：[gitee.com](https://gitee.com/michaelzhangj/boox-release/releases/download/v1.2.34/Boox-v1.2.34-legacy-release.apk)
  - 文件名：`Boox-v1.2.34-legacy-release.apk`

## 离线翻译模型副本（可选）

标准版的离线英译中模型首次使用需联网下载约 52MB。若自动下载失败，可从以下
双源镜像手动下载模型包，再在 App「设置 → 翻译引擎 → 导入离线模型包」中导入：

- GitHub：[下载 Boox-offline-model-en-zh-Hans-v2.2.zip](https://github.com/michaelzhangjiang/Boox-release/releases/download/offline-model/Boox-offline-model-en-zh-Hans-v2.2.zip)
- Gitee：[下载 Boox-offline-model-en-zh-Hans-v2.2.zip](https://gitee.com/michaelzhangj/boox-release/releases/download/offline-model/Boox-offline-model-en-zh-Hans-v2.2.zip)

模型文件已校验 SHA-256，与 Mozilla 官方翻译模型一致。兼容版（Android 8）不支持离线翻译。

## 安装说明

1. 下载上面链接的 APK 文件到手机。
2. 点击安装；如系统提示「未知来源」，请允许本应用安装。
3. 应用内已内置两本公有领域英文名著，可直接体验朗读功能。

## 更新日志

1. 新增媒体库：支持本地音视频单文件导入与 HTTPS 网络媒体 URL；2. 字幕支持同目录 srt/vtt/ass/lrc 外挂字幕、媒体内嵌轨道与 OpenSubtitles 安全下载；3. 修复 Downloads/SAF 导入时同目录字幕无法自动识别的问题；4. 媒体原声播放，按字幕时间轴高亮，支持原文/译文/双语、单句循环、上一条/下一条、倍速；5. 英文字幕自动译文与缓存，LRC 内嵌中英双语直接显示；6. 播放控件对齐电子书朗读页，移除 A-B，支持物理按键切句；7. 新增横屏沉浸式播放布局，横竖屏自动切换，字幕叠加在底部；8. 媒体库删除仅移除记录，不删除本地文件；9. 修复媒体前台服务、悬浮窗互斥与顶部页签样式。

---

本仓库仅用于发布 APK，不接受源码提交。
