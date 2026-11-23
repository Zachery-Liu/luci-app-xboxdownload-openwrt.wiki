# Xbox 下载助手 for OpenWrt

<img src="https://raw.githubusercontent.com/Zachery-Liu/luci-app-xboxdownload-openwrt/main/docs/assets/logo.svg" width="96" alt="项目图标">

这是 Xbox 下载助手的使用文档。插件运行在 OpenWrt 路由器上，通过 LuCI 页面管理下载线路、设备、CDN 节点和 IPv6 策略。

## 从这里开始

- **[快速开始](Quick-Start)**：下载安装包，添加第一台设备并启动。
- **[设备管理](Device-Management)**：添加、编辑设备，处理 IP 与 MAC 地址。
- **[下载模式与线路](Download-Modes)**：了解 DNS + HTTP 302、仅 DNS 选点和各下载线路。
- **[CDN 节点测速](CDN-Speed-Test)**：导入节点、测速及选用线路。
- **[IPv6 与 DNS](IPv6-and-DNS)**：按设备配置 IPv6，理解 DNS 上游和 AAAA 过滤。
- **[状态、日志与故障排查](Troubleshooting)**：从常见状态和错误提示定位问题。
- **[常见问题](FAQ)**：常见操作与工作原理。
- **[工作原理](How-It-Works)**：面向开发者的 DNS、HTTP 与防火墙实现说明。
- **[参与贡献](Contributing)**：反馈问题、提交代码与测试。

## 下载与源码

- [下载安装包（Releases）](https://github.com/Zachery-Liu/luci-app-xboxdownload-openwrt/releases)
- [源代码](https://github.com/Zachery-Liu/luci-app-xboxdownload-openwrt)
- [问题反馈（Issues）](https://github.com/Zachery-Liu/luci-app-xboxdownload-openwrt/issues)

当前仓库的打包与自动化验证面向 **OpenWrt 25.12**，安装包格式为 **APK**。

![LuCI 服务界面](https://raw.githubusercontent.com/Zachery-Liu/luci-app-xboxdownload-openwrt/main/docs/screenshots/service.png)

> Wiki 以仓库源码和当前界面为基础；界面更新后，页面名称和截图也会同步调整。
