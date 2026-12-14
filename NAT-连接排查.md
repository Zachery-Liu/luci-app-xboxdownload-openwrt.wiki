# NAT 连接排查

NAT 类型描述 Xbox 的连接环境。如果多人联机和派对语音都正常，可以保持现有设置。遇到联机问题或 Xbox 提示「检测到双重 NAT」「UPnP 不成功」时，先找到 **Xbox 实际使用的默认网关**，再按下面的步骤检查。

1. 在 Xbox 打开「设置 → 常规 → 网络设置 → 测试 NAT 类型」，记下结果。再到「高级设置」记下 Xbox 的 IPv4、默认网关，以及「备用端口选择」里的当前端口。
2. 在 LuCI 打开「服务 → Xbox 下载助手 → 设备」，对已保存的 Xbox 点「NAT 连接排查」。核对设备 IPv4，记下路由器的出口 IPv4、出口接口、下一跳和自动端口映射。
3. 对照下表，在 Xbox 实际经过的设备上检查。LuCI 显示的是运行插件的路由器自身的 IPv4 出口和本机防火墙中的自动映射。Xbox 的联网路径以主机侧的测试为准。

| 现象 | 先查哪里 |
| --- | --- |
| 插件装在旁路由，Xbox 的默认网关指向另一台路由器 | [旁路由](#1-旁路由) |
| Xbox 报双重 NAT，家里有两台设备都在做路由和 NAT | [双重 NAT](#2-双重-nat) |
| 最外层路由器的 WAN IPv4 落在 `100.64.0.0/10`，或和互联网看到的 IPv4 不同 | [CGNAT](#3-cgnat) |
| Xbox 报 UPnP 不成功，或映射指向旧 IP、另一台 Xbox | [UPnP](#4-upnp) |

下图中运行插件的路由器从 `br-lan` 经 `192.168.1.1` 出网。它只能提供本机信息。若 Xbox 的网关也是 `192.168.1.1`，请到那台主路由查看映射。「无法读取」和「没有映射」是两种结果。

![旁路由的 NAT 连接排查，包含出口接口、下一跳和自动端口映射](https://raw.githubusercontent.com/wiki/Zachery-Liu/luci-app-xboxdownload-openwrt/images/nat-check.png)

## 1. 旁路由

**怎么检查**

- 在 Xbox 的「高级设置」核对默认网关。如果网关是主路由，iStoreOS 上看到的本机映射只反映旁路由自身的规则。如果网关是 iStoreOS，继续看 iStoreOS 的下一跳，确认它是否又把流量交给主路由。
- 如果 LuCI 显示「出口走 LAN」，把它当作旁路由线索。结合 Xbox 的默认网关来确认实际路径。DNS 可以指向旁路由，默认网关也可以指向主路由。

**怎么解决**

- 如果 Xbox 只需要用旁路由做下载加速，可以先让它走主路由的默认网关，再按[旁路由部署](旁路由部署)把 Xbox 的 DNS 指向旁路由，分别复测游戏下载和 NAT 类型。
- UPnP 状态和端口映射优先到实际接入互联网、负责 NAT 的路由器上检查。若 Xbox 以 iStoreOS 为网关且联机有问题，可临时让 Xbox 直接连主路由做一次对照。如果直连后恢复，再检查旁路由的转发或策略路由。

## 2. 双重 NAT

**怎么检查**

- 找到从 Xbox 到互联网的设备顺序，例如「Xbox → iStoreOS → 光猫 → 互联网」。分别检查 iStoreOS 和光猫处于路由、桥接还是 AP 模式。
- 如果 iStoreOS 的 WAN IPv4 是上一级设备分配的私有地址，例如 `192.168.x.x`、`10.x.x.x` 或 `172.16.x.x` 至 `172.31.x.x`，再确认两台设备是否都在做 NAT。单看一个私有地址只能发现线索。

**怎么解决**

- 如果希望由 iStoreOS 拨号和管理防火墙，可先向运营商确认能否把光猫切为桥接，以及是否需要 PPPoE 账号、VLAN 或其他设置。
- 如果继续由上一级路由器管理拨号和 NAT，可让第二台设备以 AP 或桥接方式接入，或让 Xbox 直接连接承担 NAT 的主路由。
- 每次只改一处，改完确认网络恢复，再在 Xbox 上重新测试。通常保留一台设备负责家庭 IPv4 NAT，会比在两层设备上各配置一遍映射更容易维护。[Xbox 双重 NAT 指南](https://support.xbox.com/help/hardware-network/connect-network/double-nat-detected)

## 3. CGNAT

**怎么检查**

- 查实际拨号或连接运营商的设备上的 **WAN IPv4**。如果属于 `100.64.0.0/10`，即 `100.64.0.0` 到 `100.127.255.255`，这是运营商级 NAT（CGNAT）的常见线索。[IANA IPv4 特殊用途地址表](https://www.iana.org/assignments/iana-ipv4-special-registry)
- 用同一条宽带上的设备查看互联网看到的 **IPv4**，确认两边比较的都是 IPv4，且测试设备当前未走 VPN 或代理。WAN 地址和所见公网地址不同，说明 IPv4 路径还需要核对。也可能是家里还有上一级路由器。如果找不到可比较的 WAN IPv4，向运营商确认是否使用共享 IPv4 或 IPv6 过渡接入方式。

**怎么解决**

- 请运营商确认这条宽带是否使用 CGNAT、能否分配公网 IPv4，以及是否允许所需的入站连接。拿到公网 IPv4 后，再检查主路由的防火墙、UPnP 和 Xbox NAT 类型。
- 家庭路由器上的 UPnP 和手动转发只控制本机这一层。已经看到本地映射时，仍要检查运营商那一层。如果运营商不提供公网 IPv4，可确认具体游戏和联机功能是否支持你当前可用的 IPv6 连接。

## 4. UPnP

**怎么检查**

1. 在 Xbox 实际使用的主路由查看 UPnP 服务是否运行，以及 Xbox 所在的局域网或 VLAN 是否允许申请映射。Xbox 在访客网络时，按该网络的访问策略检查。
2. 在 Xbox 上重新执行「测试 NAT 类型」，随后刷新主路由的映射列表。对照映射的 **目标 IPv4、协议和内网端口** 与主机当前配置，尤其是更换 DHCP 地址或使用备用端口后。
3. 使用标准 OpenWrt / iStoreOS 的 firewall4 配置时，也可在主路由上通过只读命令查看常见的自动映射链。命令找不到该链时，检查 UPnP 服务与固件使用的防火墙集成，自定义配置可能使用不同的链名。[OpenWrt miniupnpd 启动脚本](https://github.com/openwrt/packages/blob/master/net/miniupnpd/files/miniupnpd.init)

   ```sh
   nft -nn list chain inet fw4 upnp_prerouting
   ```

**怎么解决**

- 服务未运行或 Xbox 所在网络未纳入允许范围时，在实际负责 NAT 的主路由上配置 UPnP，限定到可信的内网并保留安全模式。用 Xbox 重新测试，再查看映射是否出现。
- 映射指向旧 IP 时，先给 Xbox 做 DHCP 地址保留，让主机重新联网并申请映射。多台 Xbox 请求同一外网端口时，可在各主机的「备用端口选择」中使用不同端口，再逐台核对。
- 如果采用手动转发，先确认当前游戏或 Xbox 功能需要的协议和端口，再把必要规则指向这台 Xbox 的固定内网 IP。检查同一个外网端口有无静态规则和自动映射冲突。映射已存在时，仍要用 Xbox 的测试结果确认上游 NAT 和入站路径是否可用。[Xbox UPnP 排查指南](https://support.xbox.com/help/hardware-network/connect-network/upnp-not-successful) · [Xbox NAT 帮助](https://support.xbox.com/help/hardware-network/connect-network/xbox-one-nat-error)
