---
title: "开机自启的脚本不走代理：Windows 四本配置账，服务和计划任务只认自己那本（2026）"
description: "同一个 bat，双击跑出口在廊坊，挂进计划任务就回到本地。原因是 Windows 的代理设置分成四本互不同步的账：用户级 WinINET、机器级 WinHTTP、进程环境变量、路由层 TUN 与拨号。服务和「不管用户是否登录」的任务读不到 HKCU。附四套落点排序、两条自查命令、三件验收。"
date: 2026-12-03
tags: [Windows代理, 计划任务, 系统服务, 环境变量, WinHTTP, 排错]
canonical: https://socks5ip.com.cn/zuixinzixun/jishuzixun/dailiip-fuwu-jihua-renwu-buzou-daili/
---

# 开机自启的脚本不走代理：Windows 四本配置账，服务和计划任务只认自己那本（2026）

一条线路都没换，出口却从廊坊回到了本地——问题其实不在网络上。

**Windows 上的代理设置不是一处，而是四本互不同步的账：用户级 WinINET（HKCU）、机器级 WinHTTP、进程启动时的环境变量、路由层的 TUN 与拨号连接。** 浏览器和资源管理器读第一本，服务和「不管用户是否登录」的计划任务读不到它——它们在另一个会话里启动，环境变量也是另起一份。这不是线路问题：线路一条没换，换的只是「谁读到了哪本账」。

| 账本 | 存在哪里 | 谁读它 | 服务/计划任务能读到吗 |
|---|---|---|---|
| 用户级 WinINET | 注册表 HKCU\...\Internet Settings | 浏览器、资源管理器、多数桌面程序 | ❌ 换了会话就丢 |
| 机器级 WinHTTP | `netsh winhttp` 的独立配置 | 用 WinHTTP 接口的程序（部分 .NET、系统组件） | ✅ 但只管这类程序 |
| 环境变量 | HKLM / HKCU 两份 | 启动时读一次，之后不再看 | 只有系统级那份稳妥 |
| TUN / 拨号 | 虚拟网卡与路由表 | 整机所有出站连接 | ✅ 网络层，最彻底 |

## 一、四本账为什么不互相同步

改「Internet 选项」里的代理，只写进 HKCU 那一本，机器级和网络层一个字都不动。所以在自己账户里点一下就能上网，换个账户、或者由服务代跑，立刻退回直连。

四本账的写入方也各不相同：系统设置写 HKCU；`netsh winhttp import proxy source=ie` 才把当前用户的设置复制到机器级；环境变量要手动加；TUN 是客户端装虚拟网卡时顺手改路由表。任何一本没写，对应那一类程序就还是直连。

一条命令能看清两本账的差距：

```
netsh winhttp show proxy
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings" /v ProxyServer
```

前者显示「直接访问(没有代理服务器)」、后者显示一个 IP 和端口，是很常见的组合——说明这台机器只有用户级那一本写了。

## 二、Session 0 与「不管用户是否登录」

Windows 服务跑在 Session 0，那是没有桌面、没有用户配置的会话。它启动时拿不到 HKCU，桌面上的代理框对它等于不存在。

计划任务更容易踩：勾了「不管用户是否登录都要运行」，任务就可能落到 Session 0，同样读不到用户级设置；不勾的话要等用户登录才跑，挂机场景又等不起。这个勾选框决定了脚本活在哪个会话里，比代理填得对不对更靠前。

由此可以解释一类很典型的反馈：手动跑正常、定时跑失败、日志里连一条连接记录都没有。程序根本没连出去——它在启动那一刻就没拿到代理地址。

## 三、四套落点，按改动量从小到大排

四套做法各有代价，按「改一处、影响面小」排下来是这样：

| 落点 | 怎么改 | 谁吃到 | 代价 |
|---|---|---|---|
| 进程内显式指定 | 脚本里读配置、把代理地址传给请求库 | 只有这一个程序 | 最稳，但要改代码或调用方式 |
| 系统环境变量 | 高级系统设置 → 环境变量 → 系统变量加 http_proxy / https_proxy | 重启后启动的所有进程 | 全局生效，可能影响别的程序 |
| WinHTTP 机器级 | `netsh winhttp import proxy source=ie` | 只用 WinHTTP 的程序 | 对 curl、Python 无效，别指望通吃 |
| TUN / 全局接管 | 客户端开全局或 TUN 模式 | 整机、含服务 | 最彻底，也最容易和别的客户端打架 |

「进程内显式指定」看着土，却是唯一不受会话影响的做法：地址写在脚本自己的配置里，谁启动都一样。多台机器跑同一套任务时，这一条能省掉大半排查。

环境变量那条要注意两份：用户变量只对交互登录的进程有效，系统变量才在服务启动时被读。加完必须重启进程，正在跑的任务读的还是旧的那份。

WinHTTP 这条最容易被高估。它只覆盖用 WinHTTP 接口的程序，浏览器和大多数命令行工具都不走它——`netsh winhttp show proxy` 显示已设置、脚本照样直连，这不是命令失败，是对象不对。

## 四、三件事验收，别只看日志里那句「成功」

第一件，在任务自己的会话里取一次出口。让脚本把 `curl -s https://ipinfo.io/ip` 的结果写进日志，或者直接请求站内的 [IP 综合检测中心](https://socks5ip.com.cn/ip-check-center/) 把返回记下来。日志里有那一行，才算真的出去了。

第二件，比对两次结果。手动跑一次、定时跑一次，两个出口 IP 相同才算对齐；不同就说明两次落在不同的会话或不同的账本上。

第三件，看进程启动时间。环境变量、TUN、拨号都是在进程启动那一刻定下来的，改完配置不重启，跑的还是旧环境。任务计划里「上次运行时间」和进程实际启动时间对不上，就是没重启。

调过之后建议留一份基线：同一个检测页，直连一次、走代理一次，把两个耗时和两个出口 IP 记下来。以后哪一天数据突然回到直连那一列，不用翻日志，先查会话。

## 五、官方入口与相关页面

| 用途 | 直达页面 |
|---|---|
| 🧰 **客户端与配置教程** | [代理工具中心](https://socks5ip.com.cn/dailigongjuzhongxin/) ｜ [电脑工具专题](https://socks5ip.com.cn/pc-proxy/) ｜ [Proxifier 配置说明](https://socks5ip.com.cn/dailigongju/proxifiersdailiruanj/) ｜ [Windows 直连与客户端之别](https://socks5ip.com.cn/dailigongju/diannaodaili/windowszhilian/windowszhilian-vs-client/) |
| 💰 **价格中心** | [全平台价格中心](https://socks5ip.com.cn/jiagezhongxin/) ｜ [购买下载中心](https://socks5ip.com.cn/goumaixiazaizhongxin/) |
| 🚀 **聚合注册入口** | [一站式注册中心](https://linkdd.cn/socks5ip) ｜ [购买下载中心](https://socks5ip.com.cn/goumaixiazaizhongxin/) |
| 🛠️ **自测工具** | [IP 综合检测中心](https://socks5ip.com.cn/ip-check-center/) ｜ [代理线路检测](https://socks5ip.com.cn/proxy-check/) ｜ [带宽速度实测](https://socks5ip.com.cn/speedtest/) |

## 六、常见问题

**Q：双击 bat 能走代理，加到计划任务就变本地 IP，是线路被封了吗？**
A：不是。两次跑在不同的会话里，计划任务那次读不到用户级代理设置，程序压根没连出去。

**Q：`netsh winhttp set proxy` 设了，Python 脚本还是直连？**
A：Python 的 requests 读环境变量和系统代理设置，不走 WinHTTP。要么加环境变量，要么在代码里显式传 proxies。

**Q：服务里怎么给代理加认证？**
A：代理地址里带用户名密码，或在代码里构造带认证头的代理 URL。系统级设置不保存密码，服务账户也没法弹窗输入。

**Q：TUN 模式和系统代理能同时开吗？**
A：不建议。两套接管同时生效，容易出现上游指向自己、连接数暴涨的环路，见站内全局模式那篇。

**Q：怎么确认改完真的生效，而不是缓存的旧结果？**
A：让脚本在启动时打印一次出口 IP 和时间戳，两次运行对不上时间戳就是没重启进程。

## 相关阅读

- [服务器与 Docker 挂代理：程序没走代理时往上查四层](https://socks5ip.com.cn/zuixinzixun/jishuzixun/dailiip-fuwuqi-docker-guadaili-siceng/)
- [电脑直连 L2TP 走系统还是装客户端：先分清要接管谁](https://socks5ip.com.cn/dailigongju/diannaodaili/windowszhilian/windowszhilian-vs-client/)
- [代理IP 后台的金币、积分与两套余额怎么读](https://socks5ip.com.cn/jiagebiao/dailiip-chongzhi-jinbi-jifen-koujing)
