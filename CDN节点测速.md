# CDN 节点测速

在 **「服务 → Xbox 下载助手 → 测速」** 中，可以导入节点、测试下载速度，并将测试结果选用到下载线路。

![测速界面](https://raw.githubusercontent.com/Zachery-Liu/luci-app-xboxdownload-openwrt/main/docs/screenshots/speed-test.png)

## 节点来源、测速目标和默认节点

**节点来源**是候选 IP 从哪里来，例如原版 XboxDownload 收集的 Xbox cn1 节点或 Akamai 节点。**测速目标**是用哪个真实下载域名和样本去测这些 IP。同一个 IP 能否提供服务，要看它是否支持当前目标域名和文件。例如测速 Xbox com 时，应该测试节点对于 `.xboxlive.com` 下载的响应，cn1 的测速结果无法替它回答这个问题。[下载模式与线路](下载模式与线路)

**测默认节点**使用测试域名当时通过 DNS 得到的地址，适合作为对照。测速请求从路由器发出，Xbox 实际下载的文件、缓存命中情况、连接方式和时间都可能不同。比较候选 IP 时，尽量使用相同的目标、样本和设置，最后在 Xbox 的下载队列验证效果。

## 1. 选择节点来源

「在线 IP 来源」目前包括：

- Akamai IP（IPv4）、Akamai 优选 IP（IPv4）、Akamai IP（IPv6）
- Xbox 游戏下载 IP（cn1、cn2）
- Xbox 应用下载 IP（cn）
- PlayStation 游戏下载 IP（cn）

点击 **「重新导入」** 获取节点。默认优先通过 GitHub 获取，失败时尝试 jsDelivr；也可以直接选择 jsDelivr 渠道。在线列表来源于 [原版 XboxDownload 项目的 IP 数据](https://github.com/skydevil88/XboxDownload/tree/master/IP)。

也可展开 **「手动添加 IP」**，输入多个 IPv4 或 IPv6 地址，使用空格、逗号或换行分隔，再点击 **「添加 IP」**。

## 2. 选择测速目标

在 **「测速设置」** 中可以选择：

| 选项 | 说明 |
| --- | --- |
| 测速目标 | Xbox cn1／cn2／com、微软商店、PlayStation、Nintendo Switch、EA |
| 测速文件 | Xbox cn1 提供默认测试文件，以及《光环无限》《极限竞速：地平线 5》《战争机器 5》等样本 |
| 样本大小 | 原版样本、1 MiB、8 MiB、32 MiB |
| 单节点超时 | 3 秒、5 秒、10 秒 |

部分在线 IP 来源会自动对应特定测速目标；PlayStation、Nintendo、EA 等线路可结合相应的测速目标和手动节点测试。Xbox 线路的选法和按钮位置见下方的 [Xbox 测速与选点图解](#xbox-测速与选点图解)。

## 3. 执行测速

1. 点击 **「测默认节点」**，插件会立即测试默认节点。等本次测速结束，记下结果供对照。
2. 从列表中勾选一个或多个候选 IP，再点击 **「开始测速」**。
3. 查看各节点的下载速度、ICMP 延迟、TCP 建连时间和结果状态。ICMP 是 Ping 的往返时间，TCP 建连时间反映与下载服务器建立连接花了多久。挑下载节点时也要看样本能否成功下载、速度是否稳定。
4. 需要中途结束时点击 **「停止测速」**。

结果表支持按速度等数据排序，也可以按地区、运营商和 IP 搜索筛选。

界面中的下载速度使用 **MiB/s**；与宽带通常使用的 Mbps 不同，`1 MiB/s ≈ 8.39 Mbps`。

## 4. 选用节点并保存

找到合适的结果后，点击该行的 **「选用」**，将 IP 填入对应下载线路。页面可能显示 **「待应用」**；这表示还需要点击 LuCI 页脚的 **「保存并应用」**，新配置才会正式应用。

## Xbox 测速与选点图解

**服务运行中说明功能已经启动，实际下载速度还取决于 Xbox 连接的 CDN 节点。** 节点的线路、负载和文件缓存情况都会影响速度。先和默认节点比，再用同一个 Xbox 下载任务验证效果。

如果日志里能认出下载域名，先测对应线路。看到 `assets1.xboxlive.cn` 测 cn1，看到 `dlassets.xboxlive.cn` 测 cn2。确认慢的下载仍直接访问 `.xboxlive.com` 时，再考虑测 Xbox com。

**看不出游戏下载用了哪条线路时，按下表依次测速并配置 cn1、cn2。默认把「Xbox com 下载 IP」留空。** 如果也在优化 Xbox 应用或微软商店下载，再测应用线路。每条要配置的线路都重复下面的导入、测速、选用和保存步骤。找不到可用节点，或候选节点都比默认慢，就把对应的「下载 IP」留空。

| 要配置的线路 | 在线 IP 来源 | 测速目标 |
| --- | --- | --- |
| Xbox cn1 | Xbox 游戏下载 IP (cn1) | 自动选 Xbox cn1 |
| Xbox cn2 | Xbox 游戏下载 IP (cn2) | 自动选 Xbox cn2 |
| Xbox 应用 / 微软商店 | Xbox 应用下载 IP (cn) | 自动选 Xbox 应用 / 微软商店 |

**Xbox com 的选测方法。** 默认留空时，符合规则的 `.xboxlive.com` HTTP 请求仍可以跳到国内入口。确认下载仍直接走 `.xboxlive.com` 且速度不理想时，可导入「Akamai 优选 IP (IPv4)」或「Akamai IP (IPv4)」，手动选「Xbox com」作为测速目标。选用并保存后，匹配的下载会直接连接所选节点。若实测变慢，清空「Xbox com 下载 IP」并保存应用。[下载模式与线路](下载模式与线路)

下面用 **Xbox cn1** 演示按钮的位置。

1. 打开「测速 → 节点测速」。在「在线 IP 来源」选 **Xbox 游戏下载 IP (cn1)**，点击「重新导入」。
2. 点击「测默认节点」，等这次测速完成并记下速度。再勾选几个候选 IP，点击「开始测速」。

   ![在节点测速页选择 cn1 来源、导入节点，并比较默认节点与候选节点](https://raw.githubusercontent.com/wiki/Zachery-Liu/luci-app-xboxdownload-openwrt/images/speed-select-source.png)

3. 在结果里优先挑状态为「可用」、下载速度比默认节点快的候选 IP。拿不准时，用相同的样本再测一次。点击该行「选用」，界面会把 IP 填入对应线路并显示「待应用」。

   ![测速完成后在结果表挑选可用节点，点击选用](https://raw.githubusercontent.com/wiki/Zachery-Liu/luci-app-xboxdownload-openwrt/images/speed-choose-node.png)

4. 点页脚的 **「保存并应用」**。回到「服务 → 总览」，在「默认线路」核对对应的下载 IP。再在 Xbox 上暂停并继续同一个游戏下载，等速度稳定后和之前记下的速度比较。

   ![选用节点后，点击页脚的保存并应用](https://raw.githubusercontent.com/wiki/Zachery-Liu/luci-app-xboxdownload-openwrt/images/speed-save-and-apply.png)

   ![保存后在服务总览的默认线路核对 Xbox cn1 下载 IP](https://raw.githubusercontent.com/wiki/Zachery-Liu/luci-app-xboxdownload-openwrt/images/speed-confirm-node.png)

**实测更慢或下载失败时**，打开「设置 → 默认线路」，清空刚填的那一格，点击「保存并应用」，再暂停并继续下载。该线路会恢复默认行为。「Xbox com 下载 IP」默认留空。

测速图中的 IP 和速度均为示例。

## 常见测速结果

| 显示内容 | 含义 |
| --- | --- |
| 可用 | 测试样本返回了有效数据 |
| 超时／超时前样本 | 节点未在限定时间内完成，或仅收到了部分样本 |
| 连接失败 | 请求未成功连接下载目标 |
| HTTP 4xx/5xx | 下载目标返回了对应 HTTP 状态 |
| 仅延迟（样本不可用） | 某些样本暂时无法获取，界面可能退回延迟测试 |
| 节点未按限量返回 | 样本响应没有按限定大小返回 |
| 需要公网 IP | 输入的地址未通过节点地址校验 |

测速设置会尝试保存在当前浏览器的本地存储中，不是路由器上保存的 UCI 下载线路设置。

延伸阅读：[下载模式与线路](下载模式与线路) · [常见问题](常见问题)
