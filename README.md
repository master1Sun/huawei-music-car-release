# 酷乐音乐 · 安装包发布

## 最新版本

- [v0.1.53 正式版 APK](https://github.com/master1Sun/huawei-music-car-release/releases/download/v0.1.53/kule-music_v0.1.53.apk)（versionCode 61）

### 本次更新

- 修复网易云音乐手机号验证码登录、密码登录遇到安全风控（-462）时提示“返回 null”的问题
- 登录触发网易风控时自动展示官方滑块安全验证，验证通过后自动重试登录
- 登录流程固定同一设备 Cookie，并与验证页 Cookie 合并，保证验证通过后风控上下文一致
- 修复网易云登录错误信息为空时界面显示“null”的问题

> 安装包统一通过 [Releases](../../releases) 下载，本仓库代码区仅保留本说明文件。
