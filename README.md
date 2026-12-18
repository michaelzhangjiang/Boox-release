# Boox

一款用于英文/中文小说阅读与朗读的 Android 应用，支持在线翻译、离线翻译、网页与电子书导入等功能。

## 最新版本

- 版本：v1.2.36
- Android 9+ 请使用标准版；Android 8 旧设备请使用兼容版（不含离线翻译）。
- 发布时间：2026-12-18 03:17 UTC

## 下载地址

- 标准版（国内推荐）：[github.com](https://github.com/michaelzhangjiang/Boox-release/releases/download/v1.2.36/Boox-v1.2.36-release.apk)
- 标准版（备用）：[gitee.com](https://gitee.com/michaelzhangj/boox-release/releases/download/v1.2.36/Boox-v1.2.36-release.apk)
  - 文件名：`Boox-v1.2.36-release.apk`
- 旧设备兼容版（国内推荐）：[github.com](https://github.com/michaelzhangjiang/Boox-release/releases/download/v1.2.36/Boox-v1.2.36-legacy-release.apk)
- 旧设备兼容版（备用）：[gitee.com](https://gitee.com/michaelzhangj/boox-release/releases/download/v1.2.36/Boox-v1.2.36-legacy-release.apk)
  - 文件名：`Boox-v1.2.36-legacy-release.apk`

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

v1.2.36
- 修复媒体播放时悬浮窗在前台反复弹出：对齐电子书朗读的前后台门控，前台不显示、后台关闭后切句不再弹出。
- 修复电子书子句朗读在英文/中文子句间卡停：统一带会话校验与超时的等待，子句就绪等待从30秒降至1.5秒，失败快速跳过，衔接更流畅。
- 媒体库移除 token 输入框，在线字幕入口在无凭据时给出友好提示，不再暴露技术细节。
- 统一书架与媒体库删除交互：媒体卡片改为长按弹出移除确认（本地文件不会被删除）。
- 导入本地媒体不再复制整文件到本地，直接从原始路径/网络路径读取播放，同目录字幕仍自动识别。

---

本仓库仅用于发布 APK，不接受源码提交。
