# Boox

一款用于英文/中文小说阅读与朗读的 Android 应用，支持在线翻译、离线翻译、网页与电子书导入等功能。

## 最新版本

- 版本：v1.2.27
- Android 9+ 请使用标准版；Android 8 旧设备请使用兼容版（不含离线翻译）。
- 发布时间：2026-12-15 08:19 UTC

## 下载地址

- 标准版（国内推荐）：[github.com](https://github.com/michaelzhangjiang/Boox-release/releases/download/v1.2.27/Boox-v1.2.27-release.apk)
- 标准版（备用）：[gitee.com](https://gitee.com/michaelzhangj/boox-release/releases/download/v1.2.27/Boox-v1.2.27-release.apk)
  - 文件名：`Boox-v1.2.27-release.apk`
- 旧设备兼容版（国内推荐）：[github.com](https://github.com/michaelzhangjiang/Boox-release/releases/download/v1.2.27/Boox-v1.2.27-legacy-release.apk)
- 旧设备兼容版（备用）：[gitee.com](https://gitee.com/michaelzhangj/boox-release/releases/download/v1.2.27/Boox-v1.2.27-legacy-release.apk)
  - 文件名：`Boox-v1.2.27-legacy-release.apk`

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

1. 优化字幕模式译文：中文紧随当前英文句子，段落过长也不会把译文挤出屏幕。2. 重写英文分段/子句切分：优先语义边界，允许合理长度浮动，避免在主谓或从句中间切断。3. 修复段内换行导致的高亮与译文偏移错位，提升点击定位准确性。4. 优化高亮与译文配色：低饱和米纸色/暖灰，替换刺眼黄色和强调蓝，深浅色更护眼。5. 首页底栏改为与页面同色，去掉大灰色底块；朗读底栏去掉边框。6. 修复顶部与系统状态栏信息重叠。

---

本仓库仅用于发布 APK，不接受源码提交。
