---
title: "RouterOS 三条装法：NVMe 与 UEFI 各卡一条路（2026）"
description: "RouterOS 三条装法的卡点不在文件：ISO 写盘卡在 legacy BIOS 不认 NVMe，Netinstall 只应答 UEFI 的 PXE 请求，CHR 免费档每接口上行限 1 Mbit/s。含 7.24.8 口径、五种镜像格式对照、按机器位置选路的判定表，以及首次登录给地址的两条命令。"
date: 2026-12-13
tags: [ROS软路由, RouterOS, CHR, Netinstall, 软路由安装, 代理IP]
canonical: https://socks5ip.com.cn/dailigongju/ruanluyou/rosruanluyou/rosruanluyou-install-paths
---

# RouterOS 三条装法：NVMe 与 UEFI 各卡一条路（2026）

凌晨一点，机房那台小主机从 U 盘启动，屏幕先跳出 `WARN: skip NVME disk…`，紧跟着一行 `ERROR: no valid harddrives found`。镜像没坏、盘也没坏——安装器是以 legacy BIOS 模式起来的，它压根不认这块 NVMe。

**装 RouterOS 先认对象：自有 x86 小主机用 ISO 写 U 盘，起不来或没屏幕的机器用 Netinstall 走 PXE，PVE／ESXi／云主机用 CHR 镜像挂载即用；x86 无 key 只有 24 小时试用（关机可停表），CHR 免费档每个接口上行限 1 Mbit/s，这两处是三条路最实质的差别。**

| 项目 | 当前口径 |
|---|---|
| 稳定版 | RouterOS 7.24.8（2026-12-07 发布，含 CVE 修补） |
| 裸机装法 | ISO 写 U 盘 ／ Netinstall 走 PXE |
| 虚机装法 | CHR 镜像：img、vdi、vmdk、vhdx、ova |
| 不花钱的代价 | x86 24 小时试用 ／ CHR 每接口上行 1 Mbit/s |

> 数据来源：MikroTik 官方下载页与 RouterOS 手册（x86 Installation、CHR Installation 两页）｜最后更新 2026-12-13。

## 一、x86 与 CHR 是两份不同的东西

同一套命令行、同一个外壳，装载对象却分成两类：装到硬件上的 x86／ARM 版，和装进虚机的 CHR。安装文件、许可方式、性能上限三样都不一样，把 CHR 的镜像写进 U 盘想装裸机，是最常见的第一步就走错。

下载页把版本分三个通道：longTerm、stable、testing。当前 stable 是 7.24.8，2026-12-07 发布，除 BGP、OSPF 一类路由协议修复，还带一串 CVE 安全修补与 PPP 稳定性改进——新装的机器直接取 stable，不建议从很旧的版本一路升上来。

架构那一栏列着 arm64、arm、mipsbe、mmips、ppc、smips、tile、x86。软路由场景基本只用 x86；ARM 出现在成品路由硬件和树莓派这类板子上，选错架构的包装上去直接起不来。

## 二、U 盘那条路：三步动作，两个硬件门槛

裸机安装本身只有三步：写盘、从 U 盘启动、在安装器里选盘选包。耗时的是两个前置条件，它们都表现成「装不了」，而不是文件损坏。

写盘取 x86 的 CD 镜像（`mikrotik-<版本>.iso`）。Windows 用 Rufus 选 iso 点开始；Linux／macOS 用 dd 写到整块设备（`/dev/sdb`）而不是分区（`/dev/sdb1`）——dd 不做二次确认，设备名写错那块盘的数据就没了。

起机后多盘机器会先问目标盘（Select ‘Output Disk’ using arrow keys），选完用空格勾包，按 M 只装最小集，按 I 开始、按 Y 确认，安装器不保留任何旧数据。

| 卡点 | 屏幕上的样子 | 真实原因 |
|---|---|---|
| NVMe 认不到 | `WARN: skip NVME disk…` 后接 `ERROR: no valid harddrives found` | 安装器在 legacy BIOS 下会跳过 NVMe，须改 UEFI 启动并关掉 CSM |
| 换了 U 盘就起不来 | 引导菜单里找不到设备 | dd 只写 UEFI 引导码、没有 legacy 引导，光盘烧的镜像才两种模式都能起 |

## 三、没有屏幕的机器：PXE 只认 UEFI

Netinstall 是网络安装，专门吃「机器没屏幕」和「系统已经装崩」两种场面：在另一台电脑上跑 Netinstall，目标机从网络启动，由它把包推过去。

准备两样：Netinstall 本体（分 Windows 与 Linux 版），以及 x86 架构的 `routeros-<版本>.npk`，需要额外功能再带对应的 extra 包。目标机在固件里打开 IPv4 的 PXE 网络启动。

关键限制只有一句：Netinstall 只应答 UEFI 模式下的网络启动请求，legacy BIOS 发来的 PXE 请求它不理。所以「一直超时」几乎都是这一条，不是网线、不是交换机。装完记得把硬盘调回第一启动项，否则每次开机都要干等一轮 PXE 超时。

它还有一个实用细节：Netinstall 会保留原有安装的 Software ID，买过 key 的机器重装不用重新申请许可——对反复折腾固件、换硬盘的机器省事。

## 四、虚机那条路：镜像是成品，不是安装程序

CHR 没有安装器，下载到的是已经装好的磁盘镜像，挂给虚机开机就是一台路由器。快，但两件事必须先认清：格式要跟虚拟化平台对上，许可有速度上限。

| 你的平台 | 取哪个文件 | 注意 |
|---|---|---|
| KVM／QEMU／Proxmox VE | img（RAW） | zip 包，先解压再挂 |
| VMware（ESXi、Fusion） | vmdk | zip 包 |
| VirtualBox | vdi | zip 包 |
| Hyper-V | vhdx | 只支持第一代虚机 |
| 导入式部署 | ova | 唯一不用解压的格式 |

规格口径：镜像 128 MiB，内存最低 256 MB、建议 512 MB，估算式是 512 + 8 × CPU 核数 ×（网卡数 − 1）MiB。想给系统盘留余量，要在第一次启动之前扩容虚拟磁盘——CHR 首启会用满整块盘，启动之后再扩不一定认。

网卡选择比 CPU 更影响结果：virtio-net、vmxnet3 这类半虚拟设备可用，而且 v7 的 Fast Path 正好只在 vmxnet3 与 virtio-net 上生效；选 E1000 这类全模拟型号，性能明显吃亏。bhyve 与半虚拟化虚机不支持，Hyper-V 只支持第一代。

## 五、两种「先不花钱」不能互相替代

x86 首次登录会直接打印 `ROUTER HAS NO SOFTWARE KEY`，并给出剩余时间（形如 23h47m）与一个 Software ID；提示里明写关机可以停表。所以它的用法是「装好、验证兼容性、尽快把 key 贴进去」，不是长期免费方案。

CHR 免费档在系统里显示 `level: free`，代价是每个接口上行限 1 Mbit/s。这个数字对拨号、测延迟没影响，一跑流量立刻撞墙——拿 CHR 免费档测速，测出来的只有 1 Mbit/s，不是线路的真实速度。

| 你想干的事 | 该选哪个 | 原因 |
|---|---|---|
| 先把配置和脚本跑通 | CHR 免费档 | 1 Mbit/s 够验证连通性 |
| 长期跑满带宽 | x86 + key | 没有 1 Mbit/s 那道上限 |
| 定不下来、要试兼容性 | x86 24 小时 | 关机可停表，够核一遍硬件 |

付费档可以先开 60 天试用，在当前系统里用 `/system/license/renew` 申请，当前档位用 `/system/license/print` 查。

## 六、装完是空配置：不给地址，谁都连不上

装好的 RouterOS 没有任何接口带 IP。不做这一步，WinBox、WebFig、SSH 全部连不上，看起来像「装坏了」，其实只是没地址。

裸机与 Netinstall 的机器一样：键盘屏登录 admin、密码为空，首次登录会问是否显示许可，随后要求改密码；改完执行

```
/ip/address/add address=192.168.88.1/24 interface=ether1
/ip/address/print
```

再换工具接管。WinBox 支持按 MAC 连接（连 IP 都不用配好），WebFig 与 SSH 走地址。CHR 稍有不同：ether1 上会自动跑一个 DHCP 客户端，可能直接从上级路由的地址段连进去。

接管之后第一件事建议是备份——导出配置文本存到本机。软路由这种设备配置错了很难现场救，手上有一份能贴回去的配置，比任何排错技巧都省时间。

## 七、三分钟自测：装完该看哪三行

自测口径不看「能进命令行」，看三处输出：`/system/resource/print` 确认内存与盘被正确识别、`/system/license/print` 确认许可档位与剩余时间、`/ip/address/print` 确认地址挂在预期的网口上。三行都对，再往下配拨号。

线路能不能用、延迟多少，是另一件事——装系统只说明系统 OK，和装法无关。

## 官方入口与相关页面

| 用途 | 页面 |
|---|---|
| 📖 **ROS 软路由教程** | [ROS 软路由配置、插件与常见问题](https://socks5ip.com.cn/ruanluyou-proxy/) |
| 🧰 **客户端下载** | [代理工具中心（Win／安卓／iOS／软路由）](https://socks5ip.com.cn/dailigongjuzhongxin) |
| 📊 **全平台比价** | [价格中心（20+ 家价格表，全部免费测试）](https://socks5ip.com.cn/jiagezhongxin) |
| 🛠️ **自测工具** | [IP 综合检测中心](https://socks5ip.com.cn/ip-check-center/) ｜ [线路可用性检测](https://socks5ip.com.cn/proxy-check/) |
| 📝 **聚合注册** | [一站式注册入口（20+ 家平台自助开通）](https://linkdd.cn/socks5ip) |

## 常见问题

**Q：下载页该取哪个文件？**
自有 x86 机器取 ISO（`mikrotik-<版本>.iso`）；虚拟机取 CHR 那一栏对应平台的镜像；机器起不来或没屏幕，取 Netinstall 加 x86 的 npk 包。先确认目标是 x86 还是 ARM，架构错了装上去起不来。

**Q：7.24.8 能直接上生产吗？**
它在 stable 通道，2026-12-07 发布，修了安全漏洞和 PPP 稳定性问题。要更保守就走 longTerm；刚上线的机器别从很旧版本跨大版本升，先在同型号机器上验一遍。

**Q：装 RouterOS 本身要花钱吗？**
系统包免费下载。x86 没 key 只跑 24 小时，关机可停表；CHR 免费档不限期，但每个接口上行限 1 Mbit/s。长期跑带宽，钱最终花在 key 或 CHR 付费档上。

**Q：CHR 在 Hyper-V 上起不来怎么办？**
先确认虚机是第一代（第二代不支持），再把网卡换成合成网卡、别用全模拟型号。PVE 上确认磁盘总线与 virtio 网卡，Fast Path 只在 vmxnet3 与 virtio-net 上生效。

**Q：装完重启进不去系统？**
多数是启动顺序还停在网络启动，等 PXE 超时看起来像卡死。进固件把硬盘调到第一位，并确认装的时候用 UEFI、之后也用 UEFI 启动——模式换过一次就起不来。

**Q：一台软路由能带几台下游设备？**
取决于带宽与网卡数量，不是许可档位。许可限制的是功能与用户规模一类项，不是转发性能；先撞墙的一般是上游线路总带宽和单条线的并发。
