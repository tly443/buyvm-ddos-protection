# buyvm 防御怎么买：$3/月一个 IP 能抗多大？3.5Tbps 是共享还是独享？附 Stallion 开通步骤与全套餐价格

BuyVM 的 DDoS 防御是 **$3.00/月每个受保护 IP**，拉斯维加斯、纽约、迈阿密、卢森堡同价，但你必须先有一台 active VPS 才能买。官方标称的清洗能力是 **3500Gbps+、7 亿 pps**，这个量按机房汇总成共享池，由所有买了防御的用户一起使用，单个 IP 不能独占。

下面把买之前该弄清的几件事一次讲完：套餐怎么配、3.5Tbps 到底意味着什么、哪些攻击要开工单才生效、买完在 Stallion 里怎么把受保护 IP 设成主 IP，以及哪些人其实不用花这 $3。

> **多数人的买法**：先开一台 Slice 1024（1GB 内存，$3.50/月），结账时在 “Path.net DDoS Protection” 字段填 1，合计 $6.50/月。跑 Minecraft、Rust 这类游戏服，防御必加，并且要准备开工单启用 RAKNET 或 Minecraft 过滤器。只做个人网站、流量不大，可以先不加，被攻击再补。
>
> 👉 [查看 BuyVM 当前套餐与库存](https://my.frantech.ca/aff.php?aff=7343)

## 套餐与价格：先选机器，再叠加防御

防御不能单独买，它是挂在 VPS 上的加购项。所以顺序是先在下面选一台机器，再到结账页或产品升级页填防御 IP 的数量。官方说明写得很明确：“You must have an active VPS with us to order our DDoS filtering.”

| 套餐 | CPU / 内存 / 硬盘 | 带宽 | 月价 | 购买 |
| --- | --- | --- | --- | --- |
| Slice 512 | 1 核 fair share / 512MB / 10GB | 1Gbps 不限流量 | $2.00 | [选 Slice 512](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 1024 | 1 核 fair share / 1GB / 20GB | 1Gbps 不限流量 | $3.50 | [选 Slice 1024](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 2048 | 1 核 fair share / 2GB / 40GB | 1Gbps 不限流量 | $7.00 | [选 Slice 2048](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 4096 | 1 核独享 / 4GB / 80GB | 1Gbps 不限流量 | $15.00 | [选 Slice 4096](https://my.frantech.ca/aff.php?aff=7343) |
| High-Vol 8GB | 2 核独享 / 8GB / 160GB | 1Gbps 不限流量 | $30.00 | [选 High-Vol 8GB](https://my.frantech.ca/aff.php?aff=7343) |
| High-Vol 12GB | 3 核独享 / 12GB / 240GB | 1Gbps 不限流量 | $45.00 | [选 High-Vol 12GB](https://my.frantech.ca/aff.php?aff=7343) |
| High-Vol 16GB | 4 核独享 / 16GB / 320GB | 1Gbps 不限流量 | $60.00 | [选 High-Vol 16GB](https://my.frantech.ca/aff.php?aff=7343) |

表里的价格是月付美元，**不含防御**，防御要另加 $3.00/月/IP。以上配置与价格整理自 BuyVM 公开产品页和公开报价，库存和价格会变动，热门机房经常缺货，下单页显示有货才算数。所有套餐都是 KVM 全虚拟化，不是 OpenVZ 那种共享内核的方案。

## 3.5Tbps 是机房共享池，不是给你一个 IP 的独享带宽

官方 DDoS 专页写得很直接：这个防护量 “is not dedicated to you but is a pooled resource all protected customers share in each location”。放到实际使用里就是：3.5Tbps 是整个机房所有受保护 IP 合起来分到的清洗能力，你买的是一个接入清洗网络的受保护 IP，不是一个预留了 3.5Tbps 的专属通道。

这不影响绝大多数人使用。BuyVM 在专页上举了一个例子：一个运营热门 Minecraft 社区的客户遭到接近 **200Gbps**、**5760 万 pps** 的攻击，服务器全程在线，没有卡顿，也没有被 nullroute。这个案例说明共享池在真实大流量攻击下的表现，但它只是单个案例，不等于 SLA 承诺。

SLA 是 **99.9% uptime**，官方在 DDoS 专页和 wiki 两处都写明：**不覆盖 application layer floods（应用层洪泛）造成的宕机**。L3/L4 的流量型攻击把机器打挂，可以按 SLA 说事；HTTP 层被打到服务不可用，不在保障范围内。

官网还有一处数字不一致：Storage VPS 页面同一区块写的是 **500+ Gbps / 700+ million pps**，DDoS 专页和 wiki 都写 3500Gbps+ / 3.5Tbit+。以 DDoS 专页为准，500+Gbps 那个数字不用当真。

最后，清洗不是 BuyVM 自建的。官方 wiki 明说 “We use the Path Network for our DDoS Protection on all DDoS Protected IPs”，下单字段也叫 “Path.net DDoS Protection”。所以别把它理解成 BuyVM 自己机房里有一套清洗设备。

## 哪些攻击能挡，哪些要开工单才生效

官方列的防护类别包括：Volumetric 流量攻击、TCP Flood、HTTP GET/POST Flood、UDP Flood、UDP 分片、XORDDOS、反射放大（NTP、DNS、Chargen、SSDP/UPNP、SNMP），以及资源耗尽型攻击（非法端口、私有 IP、Slowloris/RUDY 慢速 HTTP、HOIC/LOIC、SYN/Spoofed SYN/SYN-ACK）。wiki 的清单更长，还包括 SSL 相关攻击、DNS 缓存投毒、Ping of Death、Smurf、Teardrop、常见 DoS 工具和僵尸网络。

真正影响你配置的是 Application Filters。Path.net 目前提供这几个：

- TeamSpeak 3
- OpenVPN (UDP)
- Half-Life 2 / Source Server
- FiveM Server **（BETA）**
- RAKNET（Rust、Minecraft Bedrock、Geyser 等）
- TCP SYNPROXY（任意 TCP 应用）

Minecraft 和 HTTP Layer 7 保护需要开工单才能启用，FiveM 过滤器仍标着 BETA。买完 $3 防御不等于所有应用层攻击自动被挡，这一点前排很多文章没写。

### 防火墙规则：按 IP 生效，先全禁再放行

入口在 Stallion：选中 VPS → “Networking” 标签 → 点目标 IP 旁的齿轮 → 下拉选 “Configure DDOS Protection”。进去后有两个标签页，Firewall Rules 和 Application Filters。

防火墙规则按 IP 单独配置，而且**只对 Path.net 保护的 IP 生效**。可以按源地址、协议、源端口和目的端口设置 allow/deny，也能写备注。官方说明里有一条优先级规则：更具体的规则优先于更宽泛的规则。推荐策略是先 deny all，再只放行你实际需要的流量。对只开 80/443 的网站，或者只开一个游戏端口的服务器，这套配置几分钟能配完。

## 买完怎么把受保护 IP 设成主 IP

下单时防御会自动绑定到订单上，账号激活通常 5 分钟到几小时。如果不是在下单时追加，而是后来补买，同样要等 5 分钟到几小时，看时段。

受保护 IP 开通后，在 Stallion 的 networking 标签里能看到它，类型显示为红色 **DDoS Protected**。把它设成主 IP 的官方步骤是五步：

1. 进 Stallion，选中服务器，点 “Networking”。
2. 启用 DDoS Protected IP，必要时关掉原来的非保护 IP。
3. 在 “Main IP Address” 下拉里选受保护 IP，点 “Save Changes”。这个 IP 会通过 DHCP 下发给 VPS。
4. 重启 VPS，或者重启它的网络服务。
5. 运行 `curl ipinfo.io`，看返回的 IP 是不是受保护 IP。Windows Server 2016 在命令提示符里跑同一条命令也行；2012 可以打开浏览器访问 ipinfo.io 看。

这一步容易被忽略：买了防御不等于流量自动切到受保护 IP，主 IP 没换，攻击还是打在原来的普通 IP 上。

## $3/月到底值不值：算一笔年化账

$3.00/月/IP，一年 $36。一台 Slice 1024 加一个受保护 IP，月付 $6.50，一年 $78。官方页面只标月付，没有看到年付折扣或优惠码。

如果你有一整段 IP 要保护，官方支持自带 IP 段，要求不小于 /24，价格 **$50/月每个 /24**。按单个 IP $3 算，超过 16 个 IP 就是 /24 更便宜（17×3=51）。做站群、多 IP 业务的人可以用这个分界线判断。

BuyVM 自己在 DDoS 专页放了一张对比表：无保护 $0/月，但被攻击时通常 nullroute，可能离线数小时到数周；第三方清洗 $1000+/月，部署可能要几天，要改 DNS，还会增加延迟；自建专用硬件 $10000+/月。这是厂商自己的营销口径，不是独立测评，但数量级可以参考。对一台月付几美元的 VPS 来说，$3 的防御加购在遇到过攻击之后基本不用犹豫。

👉 [用 $3/月给现有 VPS 加一个受保护 IP](https://my.frantech.ca/aff.php?aff=7343)

## 哪些人不需要买这个防御

**只做落地机、不对外暴露端口的。** 比如内网跳板、备份节点、只跑定时任务的机器，攻击面很小，$3/月可以先省下来。

**被 DDoS 但攻击集中在 HTTP 应用层，又不愿意开工单的。** SLA 不覆盖应用层洪泛，HTTP L7 保护要工单启用，买了防御也不保证自动生效。这种情况要么接受开工单配合调整，要么从应用层自己加防护。

**普通小站、没有针对性攻击的。** BuyVM 的普通 IP 被攻击会 nullroute，但如果你从来没遇到过，先买最便宜的套餐把服务跑起来更实际。真被打了一次，再花 $3 补防御，路径是一样的。

👉 [先看最便宜的 Slice 512 是否够用](https://my.frantech.ca/aff.php?aff=7343)

## 按场景选：游戏服、语音、网站、站群

**Minecraft Java / Bedrock、Rust 游戏服**：Slice 2048 起步，防御必加，开工单启用 RAKNET 或 Minecraft 过滤器。这类服务是被 DDoS 的高频目标，$3 不用省。

**TeamSpeak、OpenVPN**：Slice 1024 够用，防御加一个，Application Filters 里直接选 TeamSpeak 3 或 OpenVPN (UDP)。

**普通网站、API、个人博客**：Slice 512 或 1024，先不加防御。被打了再补，补的时候注意把主 IP 切到受保护 IP。

**多 IP 站群**：先数 IP 数量。16 个以内按 $3/月/IP 买；超过 16 个，$50/月的 /24 自带段更划算。

下单前确认三件事：目标机房有没有库存；防御是加购项，不是套餐赠送；Minecraft 和 HTTP L7 过滤器要开工单。这三条都确认过，再点结账。

👉 [去 BuyVM 下单页确认机房库存](https://my.frantech.ca/aff.php?aff=7343)
