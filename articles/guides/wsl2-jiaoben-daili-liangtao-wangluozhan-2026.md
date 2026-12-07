---
title: "WSL 里的脚本不读 Windows 代理：两套网络栈差在哪（2026）"
description: "WSL2 是一台带独立网卡、独立 IP、独立路由表的小虚拟机，Windows 的代理设置写在注册表里，WSL 里没有进程去读它。NAT 模式下宿主地址每次重启可能变，要用脚本动态取默认网关；Windows 11 可开镜像网络模式直接用 127.0.0.1，另附 sudo 与 systemd 吃掉变量两处。"
date: 2026-12-07
tags: [WSL2, 环境变量, 镜像网络模式, 代理配置, Linux 脚本]
canonical: https://socks5ip.com.cn/zuixinzixun/jishuzixun/wsl2-jiaoben-zou-daili-windows-wangtong/
---

# WSL 里的脚本不读 Windows 代理：两套网络栈差在哪（2026）

WSL 终端里 curl 出去的地址，为什么永远落在家里宽带那一个上？宿主机上的客户端开着，它根本看不见。

**WSL2 不是宿主系统里的一个进程，而是一台带独立网卡、独立 IP、独立路由表的小虚拟机。Windows 的代理设置存在注册表里，WSL 里没有任何程序去翻它，所以必须把代理地址显式传进去。NAT 模式下宿主地址每次重启都可能变，要么用脚本动态取默认网关，要么在 Windows 11 上开镜像网络模式直接用 127.0.0.1。**

| 环节 | 默认行为 | 要做什么 |
|---|---|---|
| Windows 系统代理 | WSL 完全不读 | 用不上，只能显式配置 |
| 127.0.0.1 | NAT 模式下指向 WSL 自己 | 改镜像模式，或用宿主地址 |
| 宿主地址 | 每次重启可能变 | 脚本里动态取默认网关 |
| sudo / systemd | 不继承登录 shell 变量 | env_keep 或 unit 里写死 |
| DNS | 走 Windows 的 DNS 隧道 | 需要时单独指定解析 |

## 一、两边各记各的账

在 WSL 里执行一次 `ip addr`，第一块网卡通常是 eth0，地址落在 172.16.0.0/12 这个私有段，网关指向 Windows 上那块叫 vEthernet (WSL) 的虚拟网卡。这个地址不是路由器分配的，是 Windows 内部虚拟交换机给的——WSL 在网络看来就是「另一台机器」，只不过寄宿在你电脑里。

| 位置 | 配置存在哪 | 谁会读它 |
|---|---|---|
| Windows 宿主 | 注册表 HKCU\Internet Settings、WinHTTP | IE/Edge、Office、部分 .NET 程序 |
| WSL2 内部 | 环境变量、各工具自己的配置文件 | curl、wget、git、pip、npm |

两套账互不相通。宿主的开关能影响宿主上的浏览器，影响不到 WSL 里跑的 Python 脚本——它只认 http_proxy、https_proxy 这类环境变量，或者自己配置文件里的参数。

## 二、为什么 127.0.0.1 在 WSL 里不管用

NAT 模式下，WSL 有独立网络命名空间，127.0.0.1 指向的是 WSL 自己，不是你 Windows 上那个客户端监听的端口。把代理地址写成 127.0.0.1:7890，脚本会去连自己，然后连接被拒。

两条出路：

| 方案 | 写法 | 适用 |
|---|---|---|
| 用宿主地址 | `http://<默认网关>:端口` | 任何 Windows 版本 |
| 镜像网络模式 | `http://127.0.0.1:端口` | Windows 11 22H2 及以上 |

镜像模式让 WSL 与宿主共用一套网络，localhost 互通，地址不再随重启变化。它是最省事的一条路，代价是需要较新的 Windows 版本。

## 三、宿主地址每次重启都可能变

NAT 模式下，虚拟交换机会重新分配地址，昨天能通的 IP 今天可能不通。硬编码一个 172.x 地址，早晚会遇到「昨天还好好的」。

取默认网关的办法是在 WSL 里读路由表，用脚本把它算出来再写进环境变量：

```bash
export host_ip=$(ip route show default | awk '{print $3}')
export http_proxy="http://${host_ip}:7890"
export https_proxy="http://${host_ip}:7890"
```

这段放进 shell 启动文件即可，每次开终端自动算一次。不要手工抄地址，也不要写死在 docker-compose 里。

## 四、环境变量会被 sudo 和 systemd 吃掉

`sudo` 默认清空环境变量，`systemd` 启动的服务更是完全看不到登录 shell 里 export 的东西。这两种情况下 `curl` 明明在终端里能走代理，一进服务就退回直连。

| 场景 | 表现 | 处理 |
|---|---|---|
| sudo 执行 | 加了 sudo 就不走代理 | `sudo -E`，或在 sudoers 里配 env_keep |
| systemd 服务 | 服务里的请求全部直连 | unit 文件里写 Environment= |
| 定时任务 | cron 里变量为空 | 脚本头部显式 export |

判断方法很简单：同一句命令，加 sudo 前后各跑一次，出口不同就是被清空变量了。

## 五、全局接管挡不住「另一台机器」

有人想用一个全局接管模式把整机流量收走，省掉逐个配置。这条路在 WSL 上走不通：全局接管作用在宿主网络栈，WSL 走的是虚拟交换机，两者不在同一层。

结果是宿主上所有程序都走了线路，WSL 里依然直连。要做整机接管，得在 WSL 内部装客户端，或者干脆把脚本挪到宿主上跑。

## 六、两处暗坑：证书与 DNS

**证书。** 走代理抓 HTTPS 时，若中间环节做了 TLS 拦截，WSL 里的 ca-certificates 不会自动信任那张证书，报错是 `certificate verify failed`。要么导入证书，要么让这条链路不做拦截。

**DNS。** WSL 默认走 Windows 的 DNS 隧道，解析发生在宿主侧。某些按地区分流的场景下，解析结果与出口地区不匹配，表现是「地址解析到了本地节点」。需要时在 `/etc/resolv.conf` 里单独指定解析服务器。

## 七、自测口径：三步验完再跑业务

| 步骤 | 命令 / 动作 | 通过标准 |
|---|---|---|
| 1 变量生效 | `env | grep -i proxy` | 两个变量都在，地址是宿主网关 |
| 2 出口正确 | `curl -s https://socks5ip.com.cn/ip-check/` 前先查一次出口 | 出口是线路地址，不是本机宽带 |
| 3 服务也生效 | 用 sudo 或 systemd 再跑一次 | 出口不变 |

第 3 步最容易被跳过，也最容易在上线后炸。终端里通了、服务里没通，是这类配置最常见的失败面。

## 八、官方入口与相关页面

| 用途 | 直达页面 |
|---|---|
| 📘 **客户端与教程** | [代理工具中心（各客户端下载与配置）](https://socks5ip.com.cn/dailigongjuzhongxin/) ｜ [客户端使用教程汇总](https://socks5ip.com.cn/jiaochengzhongxin/) |
| 💰 **比价与选型** | [全平台价格中心](https://socks5ip.com.cn/jiagezhongxin/) ｜ [各平台免费测试汇总](https://socks5ip.com.cn/mianfeiceshi/) |
| 🛠️ **自测工具** | [IP 综合检测中心](https://socks5ip.com.cn/ip-check-center/) ｜ [代理线路检测](https://socks5ip.com.cn/proxy-check/) |
| 🚀 **注册与试用** | [一站式聚合注册（20+ 平台）](https://linkdd.cn/socks5ip) ｜ [IP 纯净度与可用性检测](https://socks5ip.com.cn/ip-check/) |

## 九、常见问题

**问：Windows 上客户端开着，为什么 WSL 里还是本地 IP？**
因为 WSL2 是独立虚拟机，系统代理写在宿主注册表里，WSL 里没有进程读它。要么显式传 http_proxy，要么开镜像网络模式。

**问：镜像网络模式和 NAT 模式怎么选？**
Windows 11 22H2 及以上用镜像模式最省事，127.0.0.1 直接互通。老版本或需要隔离时用 NAT，代价是地址会变、要动态取网关。

**问：为什么加了 sudo 就不走代理了？**
sudo 默认会清空环境变量。用 `sudo -E` 保留，或在 sudoers 里把这两个变量加进 env_keep。

**问：容器里也要单独配吗？**
要。容器有自己的网络命名空间，127.0.0.1 指向容器自身。用宿主网关地址，或在 compose 里显式写进环境变量。

**问：出口查出来对了，业务还是连不上，查什么？**
查证书与端口。证书报错多半是 TLS 拦截，端口不通多半是客户端只监听了 127.0.0.1 而不是全部地址——后者在 WSL 里表现为「宿主能用、WSL 连不上」。

**问：脚本里能不能写死一个固定地址？**
不建议。NAT 模式下虚拟交换机重启后会重新分配，写死的地址迟早失效，用读默认网关的方式更稳。
