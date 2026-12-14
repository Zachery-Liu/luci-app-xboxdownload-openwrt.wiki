# Xbox DNS 设置图解

先在插件里 [添加 Xbox 并启动服务](快速开始#3-添加-xbox-并启动服务)，再在主机上按下面的步骤核对 DNS。

## 1. 按 Xbox 键并打开「设置」

![Xbox 首页中打开设置](https://raw.githubusercontent.com/Zachery-Liu/luci-app-xboxdownload-openwrt/main/docs/screenshots/xbox-01-settings.jpg)

## 2. 在「常规」里打开「网络设置」

![Xbox 常规设置中的网络设置](https://raw.githubusercontent.com/Zachery-Liu/luci-app-xboxdownload-openwrt/main/docs/screenshots/xbox-02-network.jpg)

## 3. 进入「高级设置」

![Xbox 网络页面中的高级设置](https://raw.githubusercontent.com/Zachery-Liu/luci-app-xboxdownload-openwrt/main/docs/screenshots/xbox-03-advanced.jpg)

## 4. 打开「DNS 设置」

![Xbox 高级设置中的 DNS 设置](https://raw.githubusercontent.com/Zachery-Liu/luci-app-xboxdownload-openwrt/main/docs/screenshots/xbox-04-dns-settings.jpg)

## 5. 选择自动或手动

**主路由**　如果 OpenWrt 已通过 DHCP 向 Xbox 分配自己的 DNS 地址，按图选择「自动」。

**旁路由**　如果自动获取的是主路由 DNS，请选「手动」，把 DNS 地址填成运行插件的旁路由 LAN 地址。示例中主路由是 `192.168.1.1`，旁路由是 `192.168.1.2`，Xbox 的网关仍是 `192.168.1.1`。不要把独立 IP 起始地址填到 DNS 里。[旁路由设置与验证](旁路由部署)

![Xbox IPv4 DNS 设置为自动](https://raw.githubusercontent.com/Zachery-Liu/luci-app-xboxdownload-openwrt/main/docs/screenshots/xbox-05-dns-auto.jpg)

## 6. 返回「高级设置」，对照路由器上的 DNS 地址

**请实际对照两边的地址。** 在 Xbox「高级设置」右侧看 **DNS** 一栏，在 LuCI 打开「Xbox 下载助手 → 服务 → 总览」看 **路由器 IPv4 DNS** 和 **路由器 IPv6 DNS**。

- **IPv4 DNS 要一致。** 上面的 Xbox 截图中，`192.168.1.156` 是主机自己的 IP，稍后用它找日志；`192.168.1.1` 是「DNS」一栏的第一行，用它对照下图 LuCI 的「路由器 IPv4 DNS」。请核对你自己设备显示的地址。
- **Xbox 有显示 IPv6 DNS 时，也核对这些地址。** Xbox「DNS」一栏里的每个 IPv6 地址都应能在 LuCI 的「路由器 IPv6 DNS」列表找到。示例中的 `fdaa:9067:4831::1` 两边都能找到。如果 Xbox 的「DNS」一栏只有 IPv4 地址，可以先继续试下载。Xbox 的联网状态仍可能显示有 IPv6。

![服务总览里要与 Xbox DNS 逐项对照的 IPv4 和 IPv6 地址](https://raw.githubusercontent.com/wiki/Zachery-Liu/luci-app-xboxdownload-openwrt/images/service.png)

**主路由模式下地址对不上时，先让 Xbox 重新连接。** 用网线时，确认网线接在 OpenWrt 的 LAN 网口，再拔插一次；用 Wi-Fi 时，在 Xbox 的「管理无线网络」里重新连接这台 OpenWrt 的 Wi-Fi。回到「高级设置」再核对「DNS」一栏。如果重连后 Xbox 的 IP 变了，也请到插件「设备」页更新这台 Xbox 的 IP 并保存应用。

- **IPv4 DNS 仍不一致。** 如果 Xbox 接在光猫或另一台路由器下，先尝试接到 OpenWrt 的 LAN 或 Wi-Fi 再核对。要维持原来的接法，就需要让给 Xbox 分配网络设置的设备下发 OpenWrt 的 DNS 地址。
- **只有 IPv6 DNS 不一致。** Xbox 可能从另一台路由器收到了 IPv6 DNS。可以修正下发的地址，或按 [怎样关闭这台 Xbox 的公网 IPv6](IPv6与DNS#怎样关闭这台-xbox-的公网-ipv6) 改用 IPv4 复测。关闭公网 IPv6 后，Xbox 仍可能显示 IPv6 地址。

旁路由用户可以保持现有网线或 Wi-Fi 接法。若地址正确但不确定查询是否到达插件，在设备行点击 [DNS 接管诊断](DNS接管诊断)。

核对完毕后，回到 [快速开始 → 试一次下载](快速开始#5-试一次下载)。
