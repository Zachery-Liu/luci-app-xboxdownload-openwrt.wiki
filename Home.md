# Xbox 下载助手 for OpenWrt

<img src="https://raw.githubusercontent.com/Zachery-Liu/luci-app-xboxdownload-openwrt/main/docs/assets/logo.svg" width="88" alt="Xbox 下载助手图标">

在 LuCI 为 Xbox 和其他设备选择下载线路。第一次使用，从 **[安装插件](快速开始#2-安装插件)** 开始，添加 Xbox 并试一次下载。下载正常时，各项下载 IP 可以留空。

## 先看 Xbox 怎么联网

| 家里的接法 | 从哪里开始 |
| --- | --- |
| OpenWrt 就是 Xbox 的默认网关 | [快速开始](快速开始) · [Xbox DNS 设置图解](Xbox-DNS-设置图解) |
| 主路由负责上网，OpenWrt 只做旁路由 | [旁路由部署](旁路由部署)，按可用地址和 443 转发需求选精简或完整模式 |
| 只想指定节点，或只想用 DNS | [下载模式与线路](下载模式与线路)，选择「节点加速（仅 DNS）」 |

## 常用操作

- [设备管理](设备管理)　添加、暂停或恢复设备，修改 IP，为单台 Xbox 设置线路
- [CDN 节点测速](CDN节点测速)　根据日志选对域名，设置测速流量上限，收藏和应用节点
- [IPv6 与 DNS](IPv6与DNS)　核对上游 DNS，选择单台设备的 IPv6 策略
- [端口与后端](端口与后端)　解决监听冲突，选择 uhttpd 或 nginx
- [配置备份与迁移](配置备份与迁移)　换机、跨网段恢复和设备地址匹配
- [安装与更新](安装与更新)　手动验签、升级、卸载或[从 iStore 切换到 GitHub 版](从-iStore-切换到-GitHub-版)

## 遇到问题

| 现象 | 建议先看 |
| --- | --- |
| 无法启动、加速暂停或上游回退 | [状态与故障排查](状态与故障排查) |
| 能联网但看不到 Xbox 的查询 | [DNS 接管诊断](DNS接管诊断) |
| 旁路由下重启后无法登录、无法打开管理页 | [旁路由部署](旁路由部署) |
| 双重 NAT、UPnP 或联机语音问题 | [NAT 连接排查](NAT-连接排查) |
| 其他疑问 | [常见问题](常见问题) · [反馈问题](https://github.com/Zachery-Liu/luci-app-xboxdownload-openwrt/issues/new/choose) |

## 服务页

![服务页的运行统计、已选设备及下载线路](https://raw.githubusercontent.com/wiki/Zachery-Liu/luci-app-xboxdownload-openwrt/images/service.png)

LuCI 截图采用 [Argon 3 深色主题](https://github.com/jerrykuku/luci-theme-argon/tree/v3.2.0)，使用示例数据。请按自己的网络填写 IP，测速结果以实际下载为准。

## 进阶使用

[SSH 与 UCI 配置](SSH-与-UCI-配置) · [编译进固件](编译进固件) · [工作原理](工作原理) · [与原版的区别](与原版的区别) · [参与贡献](参与贡献)
