# Xbox 下载助手 for OpenWrt

<img src="https://raw.githubusercontent.com/Zachery-Liu/luci-app-xboxdownload-openwrt/main/docs/assets/logo.svg" width="96" alt="项目图标">

在 OpenWrt 的 LuCI 页面为 Xbox 管理 DNS 和下载线路。第一次使用请从 [快速开始](快速开始) 安装插件、添加 Xbox、核对 DNS 并试下载。

## 开始使用

- [快速开始](快速开始) · 首次安装和试下载
- [安装与更新](安装与更新) · 安装失败、手动验签、升级与卸载
- [Xbox DNS 设置图解](Xbox-DNS-设置图解) · 在 Xbox 上设为自动，对照路由器的 DNS 地址

## 设备与下载线路

- [设备管理](设备管理) · 添加 Xbox，核对 IP 和 MAC
- [IPv6 与 DNS](IPv6与DNS) · 按设备配置 IPv6 策略与上游 DNS
- [下载模式与线路](下载模式与线路) · 选择加速模式和默认线路
- [CDN 节点测速](CDN节点测速) · 比较默认与候选节点，选用后在 Xbox 上验证

## 排查问题

- [状态与故障排查](状态与故障排查) · 服务启动、端口冲突、DNS 和日志
- [常见问题](常见问题)

## 源码与项目

- [编译进固件](编译进固件) · 从源码 feed 将插件内置到固件
- [参与贡献](参与贡献) · 问题反馈、PR 与测试
- [工作原理](工作原理) · DNS、HTTP 302 和防火墙规则
- [与原版的区别](与原版的区别) · 与 XboxDownload PC 版的功能对比

[GitHub 仓库](https://github.com/Zachery-Liu/luci-app-xboxdownload-openwrt) · [下载安装包](https://github.com/Zachery-Liu/luci-app-xboxdownload-openwrt/releases) · [反馈问题](https://github.com/Zachery-Liu/luci-app-xboxdownload-openwrt/issues/new/choose)

![LuCI 服务界面](https://raw.githubusercontent.com/Zachery-Liu/luci-app-xboxdownload-openwrt/main/docs/screenshots/service.png)
