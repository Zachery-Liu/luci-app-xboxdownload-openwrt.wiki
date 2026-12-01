# Xbox 下载助手 for OpenWrt

<img src="https://raw.githubusercontent.com/Zachery-Liu/luci-app-xboxdownload-openwrt/main/docs/assets/logo.svg" width="96" alt="项目图标">

**不需要电脑常驻，让 OpenWrt 路由器完成下载线路接管，Xbox 直接连接 CDN 下载。**

在 LuCI 里选好设备、启动服务后，Xbox DNS 通常保持「自动」即可。提供 CDN 测速、日志查看及按设备 IPv6 DNS 管理；不用为一台 Xbox 关闭整个网络的 IPv6。

> 本项目不是 PC 版的完整替代品：不支持电脑本地预下载、上传游戏文件或外置硬盘导入等功能。IPv6 DNS 接管也不等于所有 IPv6 下载连接都支持 HTTP 302 加速。

## 为什么选择路由器版本？

| 对比 | 原版 PC 方案 | 本项目 |
| --- | --- | --- |
| 加速服务运行位置 | 电脑 | OpenWrt 路由器 |
| 下载时电脑必须开机 | 是 | 否 |
| Xbox DNS | 一般指向运行工具的电脑 | 通常设为自动 |
| 游戏文件传输 | 主机可直连 CDN；另有 PC 预下载功能 | 主机直连 CDN，不经过电脑中转 |
| IPv6 | 原版使用说明有关闭 IPv6 的建议 | 支持按设备保留 IPv6 并接管其 DNS |
| 配置方式 | PC 客户端／手工路由器设置 | LuCI 图形化配置 |
| PC 本地下载后上传主机 | 支持 | 不支持 |

详见 **[与原版的区别](与原版的区别)**，了解适用场景、能力边界与功能取舍。

## 开始使用

- **[快速开始](快速开始)**：APK 安装、添加设备、启动服务，以及 Xbox 五步 DNS 图文设置。
- **[设备管理](设备管理)**：选择 Xbox，核对 IP/MAC，配置独立 IPv6 策略。
- **[下载模式与线路](下载模式与线路)**：DNS + HTTP 302、仅 DNS 选点，以及 CDN 线路选择。
- **[CDN 节点测速](CDN节点测速)**：导入 IP、测速、选用及保存应用。
- **[IPv6 与 DNS](IPv6与DNS)**：保留 IPv6 的条件与限制、DNS 上游回退。
- **[状态与故障排查](状态与故障排查)**：服务状态、日志及问题处理。
- **[常见问题](常见问题)**：常见疑问。
- **[工作原理](工作原理)**：DNS、HTTP 302 与 nftables 的协作方式。
- **[参与贡献](参与贡献)**：反馈问题、提交 PR 与测试。

## 下载与源码

- [下载安装包（Releases）](https://github.com/Zachery-Liu/luci-app-xboxdownload-openwrt/releases)
- [源代码](https://github.com/Zachery-Liu/luci-app-xboxdownload-openwrt)
- [问题反馈（Issues）](https://github.com/Zachery-Liu/luci-app-xboxdownload-openwrt/issues)

当前项目面向 **OpenWrt 25.12**，使用 **APK** 安装包。

下图展示 `main` 分支的运行统计界面，使用 Argon 深色主题和示例数据。

![LuCI 服务界面](https://raw.githubusercontent.com/Zachery-Liu/luci-app-xboxdownload-openwrt/main/docs/screenshots/service.png)
