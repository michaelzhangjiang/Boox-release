# Boox

一款用于英文/中文小说阅读与朗读的 Android 应用，支持在线翻译、离线翻译、网页与电子书导入等功能。

## 最新版本

- 版本：v1.2.29
- Android 9+ 请使用标准版；Android 8 旧设备请使用兼容版（不含离线翻译）。
- 发布时间：2026-12-15 13:53 UTC

## 下载地址

- 标准版（国内推荐）：[github.com](https://github.com/michaelzhangjiang/Boox-release/releases/download/v1.2.29/Boox-v1.2.29-release.apk)
- 标准版（备用）：[gitee.com](https://gitee.com/michaelzhangj/boox-release/releases/download/v1.2.29/Boox-v1.2.29-release.apk)
  - 文件名：`Boox-v1.2.29-release.apk`
- 旧设备兼容版（国内推荐）：[github.com](https://github.com/michaelzhangjiang/Boox-release/releases/download/v1.2.29/Boox-v1.2.29-legacy-release.apk)
- 旧设备兼容版（备用）：[gitee.com](https://gitee.com/michaelzhangj/boox-release/releases/download/v1.2.29/Boox-v1.2.29-legacy-release.apk)
  - 文件名：`Boox-v1.2.29-legacy-release.apk`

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

1. 修复部分旧书更新后英文/中文乱码：严格 UTF-8 优先，少量坏字节容错，并对已落盘的 cp1252 mojibake 文本做反向修复。2. 解析缓存升级到 v13，自动清除旧乱码缓存。3. 修复悬浮窗/ONCE_STOP 模式的 TTS 重音与语调：英文短语播报去掉尾部逗号，保留句式标点；System TTS 增加播放器代号防叠加；长按按键不再重复切句。4. 新增乱码、错误 charset 声明、GB18030 兼容与英文短语播报回归测试。

---

本仓库仅用于发布 APK，不接受源码提交。
