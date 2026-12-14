# SSH 与 UCI 配置

安装插件后，可以通过 SSH 添加设备、设置下载线路、启停服务并查看运行状态。配置完成后，请在 Xbox 上试下载确认效果。

## 1. 添加一台 Xbox 并启动

先为 Xbox 做 DHCP 静态绑定，并确认它的 IPv4 地址在运行插件的路由器 LAN 子网内。下面的 `192.168.1.156` 是 Xbox 的示例地址，请换成自己的地址。下例适用于全新安装并由 OpenWrt 充当主路由的情况。让 Xbox 自动获取 DNS，再在主机「设置 → 常规 → 网络设置 → 高级设置」核对实际使用的 DNS。[Xbox DNS 设置图解](Xbox-DNS-设置图解)

已有多台设备时，请先阅读下方的 `client` 说明，避免覆盖当前列表。旁路由用户先看[第六节](#6-旁路由和-http-后端)。接下来在路由器 SSH 执行。配置文件是 `/etc/config/xboxdownload_openwrt`，选项都在 `main` 段。

```sh
uci show xboxdownload_openwrt
backup="/root/xboxdownload_openwrt.$(date +%Y%m%d-%H%M%S).bak"
xbox_ip='192.168.1.156'
cp -p /etc/config/xboxdownload_openwrt "$backup" &&
    printf '配置备份：%s\n' "$backup" &&
    uci set xboxdownload_openwrt.main.client="$xbox_ip" &&
    uci set xboxdownload_openwrt.main.mode='redirect' &&
    uci set xboxdownload_openwrt.main.enabled='1' &&
    uci commit xboxdownload_openwrt &&
    /etc/init.d/xboxdownload_openwrt restart
```

`client` 是逗号分隔的完整设备列表，最多 8 台。已有配置时请保留原有设备，把新地址加到列表里。移除或更换设备地址时，同步调整 `paused_devices`、`ipv6_devices` 和 `device_routes` 中对应的记录。

每次修改后用 `uci changes xboxdownload_openwrt` 检查暂存内容，再执行 `uci commit xboxdownload_openwrt` 和 `/etc/init.d/xboxdownload_openwrt restart`。重启后用下面的状态命令确认服务就绪。

## 2. 查看状态、停止与恢复配置

```sh
ubus call xboxdownload_openwrt status
logread -e xboxdownload_openwrt
```

状态里的 `enabled` 表示配置是否启用，`running` 表示服务是否就绪。默认跳转加速模式会启动 DNS 和 HTTP 两个监听，可查看 `dns_running`、`http_running` 和 `listeners`。如果启动失败，看 `error` 和系统日志。如果 `upstream_state` 为 `fallback`，表示普通域名查询已切回系统 DNS。

要暂停一个设备，把它加入 `paused_devices`。要停用整个插件并保存停用状态：

```sh
uci set xboxdownload_openwrt.main.enabled='0' &&
    uci commit xboxdownload_openwrt &&
    /etc/init.d/xboxdownload_openwrt stop
```

要恢复第一节备份的配置，在同一个 SSH 会话执行下面的命令。若已重新连接，先把 `backup` 设为第一节输出的备份路径。

```sh
test -s "$backup" &&
    uci revert xboxdownload_openwrt &&
    cp -p "$backup" /etc/config/xboxdownload_openwrt &&
    /etc/init.d/xboxdownload_openwrt restart
```

## 3. 服务、DNS 与日志选项

下表字段均省略了 `xboxdownload_openwrt.main.` 前缀。一般只需设置设备地址并启用插件，其他选项可沿用默认值。

| 字段 | 值与作用 |
| --- | --- |
| `enabled` | `0` 停用，`1` 启用。首次安装默认停用。 |
| `client` | 逗号分隔的设备 LAN IPv4 地址，最多 8 台。 |
| `paused_devices` | 从 `client` 中选出要暂停的地址，用逗号分隔。全部暂停时服务停止接管。清空后恢复全部设备。 |
| `mode` | `redirect` 为跳转加速（DNS + HTTP 302），默认值。`dns` 为节点加速（仅 DNS）。 |
| `upstream` | 留空使用系统 DNS。可填可达的单个 IPv4 或公网 IPv6 地址。 |
| `probe_domain` | 自定义 DNS 健康检查域名。应能正常解析出公网 IPv4，留空使用内置探测。 |
| `dns_port`、`http_port` | 默认分别为 `15353`、`18080`，有效范围为 `1024–65535`。跳转加速模式下两项须不同。它们是插件的内部监听端口，Xbox 继续使用通常的 DNS 端口。 |
| `filter_aaaa` | 默认 `0`。设为 `1` 过滤 AAAA 记录，以免请求优先走 IPv6。使用 IPv6 节点时保持 `0`。 |
| `ipv6_devices` | 每台设备的 IPv6 策略，见下一节。 |
| `device_routes` | 每台设备的自定义 DNS 与节点，见第五节。 |
| `log_mode` | `http` 仅记 HTTP 302，默认值。 `all` 同时记 DNS 查询，`off` 关闭转发日志。 |
| `log_path` | 默认 `0`。设为 `1` 时，HTTP 302 日志附带路径，不记录查询参数。 |
| `dns_nat_priority` | 高级选项，默认 `-110`。有证据表明其他 DNS 重定向先命中时才需要调，数值越小越先执行，须大于 `-200`。删除该字段可回到默认值。 |

## 4. 按设备设置 IPv6

`ipv6_devices` 的格式是 `设备IPv4/MAC/策略`，多台设备用逗号分隔。设备必须已在 `client` 中，MAC 应与 Xbox 当前使用的有线或无线网卡一致。以下为示例，只配置了一台设备：

```sh
uci set xboxdownload_openwrt.main.ipv6_devices='192.168.1.156/02:00:00:00:00:56/dns'
```

| 策略 | 行为 |
| --- | --- |
| `system` | 使用系统 IPv6 设置。MAC 可留空，此时仍保留两条斜杠，例如 `192.168.1.156//system`。 |
| `dns` | 保留 IPv6 并接管此设备发往路由器的 IPv6 DNS。必须填 MAC，该设备的自定义线路中应关闭 AAAA 过滤。 |
| `block` | 关闭这台设备的公网 IPv6。必须填 MAC，节点使用 IPv4 或留空。 |

设为 `none` 可清除所有按设备配置的 IPv6 策略。已有多条记录时，修改一台设备也要保留其他设备的条目。[IPv6 与 DNS](IPv6与DNS)

## 5. CDN 节点与按设备自定义线路

节点地址应使用经过验证的公网 IP。前四个字段只接受 IPv4。普通节点字段未设置时使用 DNS 解析。

| 字段 | 下载线路 |
| --- | --- |
| `main_ip`、`main2_ip` | 对应 `assets1.xboxlive.cn`、`assets2.xboxlive.cn` 两组。 |
| `legacy_ip`、`legacy2_ip` | 对应 `dlassets.xboxlive.cn`、`dlassets2.xboxlive.cn`。 |
| `global_ip` | Xbox com 线路。在默认跳转加速模式下通常留空。固定此节点后，匹配的 Xbox 国际下载域名会直接解析到该地址。 |
| `app_ip` | 微软商店和 Xbox 应用下载。 |
| `ps_ip`、`ns_ip` | PlayStation、Nintendo Switch 下载。 |
| `ea_ip`、`battle_ip` | EA、战网国际服下载。 |

把 `main2_ip` 或 `legacy2_ip` 恢复自动解析时，请设为 `none`。省略这两个选项会兼容旧配置，沿用同组的第一个地址。[下载模式与线路](下载模式与线路)

默认每台设备沿用全局设置。只有需要覆盖全局设置时，才填写 `device_routes`。完整格式如下，每台设备一条，用逗号拼成一项：

```text
IPv4/filter_aaaa/upstream/main_ip/legacy_ip/global_ip/app_ip/ps_ip/ns_ip/ea_ip/battle_ip/main2_ip/legacy2_ip
```

空值仍需保留斜杠。对于有自定义线路的设备，上游留空指系统 DNS，节点留空指 DNS 自动解析。下面的例子只给一台 Xbox 指定自定义上游，保留所有节点自动解析。请先把两个示例地址换成自己的：

```sh
uci set xboxdownload_openwrt.main.device_routes='192.168.1.156/0/192.168.1.53//////////'
```

要恢复此设备使用全局设置，从列表中移除它对应的整条记录。更新节点、IPv6 策略或暂停列表后，按第一节保存并重启，再通过 Xbox 实际试下载和日志验证。[状态与故障排查](状态与故障排查)

## 6. 旁路由和 HTTP 后端

以下选项同样位于 `xboxdownload_openwrt.main`，先按第一节备份。修改部署模式不改变 Xbox 的网关或 DNS，请另行核对[旁路由部署](旁路由部署)。

| 选项 | 可选值与作用 |
| --- | --- |
| `deployment` | `gateway` 主路由（默认）、`shared` 旁路由精简模式、`aliases` 旁路由完整模式。只在 `mode=redirect` 时生效 |
| `alias_start` | 完整模式使用的第一个 LAN IPv4，预先在 DHCP 地址池外留出连续 17 个空闲地址 |
| `http_backend` | `auto` 默认优先 uhttpd，再找 nginx。也可指定 `uhttpd` 或 `nginx` |
| `nginx_path` | 留空自动查找，手动指定时请填[符合要求的程序绝对路径](端口与后端#手动指定-nginx) |

以下示例假设已经保存了要加速的设备，旁路由使用本机 IP，HTTP 后端自动选择。执行 `uci changes` 后先核对输出。

```sh
uci set xboxdownload_openwrt.main.mode='redirect'
uci set xboxdownload_openwrt.main.deployment='shared'
uci set xboxdownload_openwrt.main.http_backend='auto'
uci changes xboxdownload_openwrt
```

完整模式请把 `shared` 改为 `aliases`，另设 `uci set xboxdownload_openwrt.main.alias_start='192.168.1.220'`，将示例换成确认预留的起始地址。核对后按第一节提交和重启，再查询 `ubus call xboxdownload_openwrt status`。`http_backends` 表示检测到的组件，`nginx_binary` 是解析后的路径，实际启动的 HTTP 后端看 `listeners` 里的 `backend`。
