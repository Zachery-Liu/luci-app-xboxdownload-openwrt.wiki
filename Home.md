# Xbox 下载助手（OpenWrt）

Xbox 下载助手是面向 OpenWrt 25.12 的 LuCI 插件。它为选定的设备调整 Xbox 下载域名的解析或跳转，Xbox 直接从 CDN 下载游戏和更新。首次使用可以先按默认设置试一次下载，有需要再测速选点。

## 安装

从 [GitHub Releases](https://github.com/Zachery-Liu/luci-app-xboxdownload-openwrt/releases) 下载预编译 APK，上传到路由器的 `/tmp/`。在路由器的 SSH 终端执行以下命令，将文件名替换为下载的文件名。

```sh
apk add --allow-untrusted /tmp/luci-app-xboxdownload-openwrt-1.0.0-r1.apk
```

安装包为 `noarch`，适用于使用 APK 包管理器的 OpenWrt 25.12。上面的命令适用于未签名的 APK。开发版可到 [GitHub Actions](https://github.com/Zachery-Liu/luci-app-xboxdownload-openwrt/actions/workflows/build-apk.yml) 的 Artifacts 下载。

## 第一次使用

1. 在 LuCI 打开「服务 → Xbox 下载助手 → 设备」，点「新增设备」，从「局域网设备」选择 Xbox。找不到时，先让 Xbox 联网并点「刷新设备」，也可以手动填写主机的 IPv4 和 MAC 地址。
2. 保持默认的「保留 IPv6，接管 DNS」，确认 MAC 地址对应 Xbox 当前使用的有线或无线连接。点「添加」，再点页脚的「保存并应用」。
3. 回到「服务」页，保持「DNS + HTTP 302」，点「启动服务」。首次使用可以先将下载 IP 留空。
4. 在 Xbox 打开「设置 → 常规 → 网络设置 → 高级设置 → DNS 设置」，选「自动」。返回「高级设置」核对主机收到的 DNS，路由器的地址可在插件「服务 → 总览」查看。

## 测速与选点

1. 打开「测速 → 节点测速」，选择要测试的节点组。GitHub 连不上时可直接选择 jsDelivr。
2. 按地区或运营商筛选，勾选要测试的节点。筛选结果有多页时，可用「全选结果」一次选中，然后点「开始测速」。
3. 点结果行的「选用」，把节点填到对应的下载线路。再点页脚的「保存并应用」，然后回到 Xbox 暂停并继续下载，观察实际速度。

## 常见问题

**需要关掉 IPv6 吗？** 默认可以保留。选择「保留 IPv6，接管 DNS」时，让 Xbox 使用路由器的 DNS，并保持「过滤已选设备的 AAAA 应答」关闭。该过滤开关也会影响普通域名的 IPv6 地址解析。

**怎么确认已经加速？** 先确认「服务」页显示运行中。在默认模式下，开始或恢复一次下载后，可在「日志 → 最近日志」查看该设备是否有 HTTP 302 记录。记录表示请求已跳转，实际速度在 Xbox 下载队列里查看。「仅 DNS 选点」模式可将记录范围设为「HTTP 302 和 DNS 查询」来核对 DNS 请求。

**填了节点却没有生效？** 检查是否点过「保存并应用」，再确认 Xbox 的当前 IPv4 仍在「已选设备」中。若改过网络连接方式，也核对当前连接的 MAC 地址。

[项目源码](https://github.com/Zachery-Liu/luci-app-xboxdownload-openwrt) · [原版 Xbox 下载助手](https://github.com/skydevil88/XboxDownload)
