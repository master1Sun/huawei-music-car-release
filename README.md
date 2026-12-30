# 华为音乐车机版 · 安装包发布

## 最新版本

- [v0.1.44 正式版 APK](https://github.com/master1Sun/huawei-music-car-release/releases/download/v0.1.44/huawei-music-car_v0.1.44.apk)（versionCode 51）

### 本次更新

- 离线音乐、华为音乐、洛雪音乐拆分为三个完全独立的 Gradle 模块，各自拥有独立源码、资源、Manifest、命名空间与进程
- 宿主仅保留模式路由与系统入口转发，不再编译任何模式业务源码
- 离线/在线模块布局资源分别独立命名，修复模式间资源覆盖导致的启动闪退
- 统一文案名称为“洛雪音乐”

> 安装包统一通过 [Releases](../../releases) 下载，本仓库代码区仅保留本说明文件。