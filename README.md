# 酷乐音乐 · 安装包发布

## 最新版本

- [v0.1.64 正式版 APK](https://github.com/master1Sun/huawei-music-car-release/releases/download/v0.1.64/kule-music_v0.1.64.apk)（versionCode 72）

### 本次更新

- 修复车机缺少系统文件选择器（DocumentsUI）时点击 U 盘授权只提示失败的问题：授权前先探测可用选择器，支持显式拉起被隐藏的 DocumentsUI，缺失时给出启用设置入口与重试指引
- 支持跨进程挂载命名空间读取车机 U 盘目录，路径不可见时自动尝试 `/proc/<pid>/root`，应用内文件夹浏览器使用可读路径
- 系统文档服务不可用时仍可通过系统媒体库 `content://` 读取 U 盘歌曲；诊断新增「系统文件选择器」状态与跨命名空间路径

> 安装包统一通过 [Releases](../../releases) 下载，本仓库代码区仅保留本说明文件。