# Boox

一款用于英文/中文小说阅读与朗读的 Android 应用，支持在线翻译、离线翻译、网页与电子书导入等功能。

## 最新版本

- 版本：v1.2.44
- Android 9+ 请使用标准版；Android 8 旧设备请使用兼容版（不含离线翻译）。
- 发布时间：2026-12-19 05:56 UTC

## 下载地址

- 标准版（国内推荐）：[github.com](https://github.com/michaelzhangjiang/Boox-release/releases/download/v1.2.44/Boox-v1.2.44-release.apk)
- 标准版（备用）：[gitee.com](https://gitee.com/michaelzhangj/boox-release/releases/download/v1.2.44/Boox-v1.2.44-release.apk)
  - 文件名：`Boox-v1.2.44-release.apk`
- 旧设备兼容版（国内推荐）：[github.com](https://github.com/michaelzhangjiang/Boox-release/releases/download/v1.2.44/Boox-v1.2.44-legacy-release.apk)
- 旧设备兼容版（备用）：[gitee.com](https://gitee.com/michaelzhangj/boox-release/releases/download/v1.2.44/Boox-v1.2.44-legacy-release.apk)
  - 文件名：`Boox-v1.2.44-legacy-release.apk`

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

1. 媒体播放模式与电子书对齐：重复模式改为不复读/单次后停止/复读三次/无限复读四态，与电子书共用相同的图标与切换逻辑；2. 复读次数生效且可持久化，切换媒体不再被重置；3. 物理按键加入防抖与单击重播/双击切句，后台悬浮窗按键按播放域正确路由到媒体或电子书。

---

本仓库仅用于发布 APK，不接受源码提交。
