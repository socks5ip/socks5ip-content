---
title: "mixed-port 混合端口：首字节 0x05 决定走哪条协议（2026）"
description: "mixed-port 把 HTTP 与 SOCKS5 合在一个监听：首字节 0x05 进 SOCKS5，0x47/0x43 进 HTTP；最小服务端实测 20 并发 20/20 回 200，0x04 与 0x16 被回 400。含拆回两端口的判断表，2026-12-20。"
date: 2026-12-20
tags: [mixed-port, SOCKS5, HTTP代理, 协议分流, 排错]
canonical: https://socks5ip.com.cn/zuixinzixun/jishuzixun/hunheduankou-mixed-port-0x05-fenliu/
---

# mixed-port 混合端口：首字节 0x05 决定走哪条协议（2026）

HTTP 和 SOCKS5 分两个端口，还是共用一个号？一个是 mixed-port，一个是老式的 port 加 socks-port。**合并端口靠的是客户端发出的第一颗字节：0x05 进 SOCKS5 分支，字母开头进 HTTP 分支**。本站用最小同端口服务端实测，同一个号上 HTTP GET、CONNECT 与 SOCKS5 三路都回 200，20 个请求混跑 20/20 通过；但 `socks4://` 发来的 0x04 会进 HTTP 分支并回 400，curl 报 97。

| 输入 | 首字节 | 落到哪个分支 | 实测结果 |
|---|---|---|---|
| SOCKS5 问候 `05 01 00` | 0x05 | SOCKS5 | 回 `05 00`，等 CONNECT 请求 |
| HTTP 完整 URI GET | 0x47（G） | HTTP | 200，正文 MIXED-OK |
| HTTP CONNECT | 0x43（C） | HTTP | 200 Connection established |
| SOCKS4 请求 `04 01 00 50` | 0x04 | HTTP | 400 Bad Request |

数据来源：全网低价IP 本机实测（最小同端口服务端，2026-12-20）｜最后更新：2026-12-20

## 首字节分流：只读一颗字节就够

两种协议都是客户端先开口：SOCKS5 按 RFC 1928 先发版本号问候，HTTP 代理无论完整 URI 的 GET 还是 CONNECT 建隧道，第一句都以大写字母开头。服务端 accept 之后先不应答，只收第一个字节做判断：等于 0x05 交给 SOCKS5 处理函数，其余交给 HTTP 处理函数。

判断只在内存里做一次，不额外发包，也不改写任何一侧的协议内容：SOCKS5 照旧跑两轮握手，HTTP 照旧发请求行与响应头。0x04 与 0x16 不是字母开头，被 HTTP 分支直接回 400，这是实现选择，不是协议规定。

## mixed-port 在配置里替掉两个端口

`mixed-port` 是 Clash 系配置里的一项，填一个号就能同时接 HTTP 与 SOCKS5 两种代理。没开这项时，配置通常写成 `port: 7890` 和 `socks-port: 7891` 两行；改用 `mixed-port: 7890` 后只起一个监听，浏览器插件和脚本填同一个号。

| 项目 | 分开写 | 合并写 |
|---|---|---|
| HTTP 代理 | port: 7890 | 与 SOCKS5 共用 mixed-port: 7890 |
| SOCKS5 代理 | socks-port: 7891 | 同一个 mixed-port: 7890 |
| 本机监听端口数 | 2 个 | 1 个 |
| curl 填法 | `-x http://127.0.0.1:7890` 或 `--socks5 127.0.0.1:7891` | 两种参数都填 127.0.0.1:7890 |

它只是把两种代理协议合在同一个监听上，不会因此多出 SOCKS4、明文 HTTP/2 或直连 TLS 的能力；出口 IP 仍由所选节点决定，与端口是否合并无关。示例配置常见 7890，不同客户端默认值可能不同，数字由配置决定，不是协议规定。

## HTTP 分支：GET 的 0x47 与 CONNECT 的 0x43

HTTP 代理的两类请求都以大写字母开头：GET 是 0x47，CONNECT 是 0x43。跑明文 HTTP 目标时，客户端发带完整地址的请求行；跑 HTTPS 目标时，客户端先发 CONNECT 让代理打通隧道，TLS 握手放在隧道里面。

| 写法 | curl 参数 | 发往代理的第一行 | 首字节 | 结果 |
|---|---|---|---|---|
| 完整 URI | `-x http://127.0.0.1:39100` | `GET http://127.0.0.1:39101/ HTTP/1.1` | 0x47 | 200，31 毫秒 |
| CONNECT 隧道 | `--proxytunnel -x http://127.0.0.1:39100` | `CONNECT 127.0.0.1:39101 HTTP/1.1` | 0x43 | 200，32 毫秒 |

数据来源：全网低价IP 实测（curl 8.0.1，Windows 本机回环）｜核对日期 2026-12-20

端到端的 31 与 32 毫秒里含 curl 进程启动，本机回环下进程启动占了大头，别把这组数当线路延迟。

## SOCKS5 分支：两轮握手照 RFC 1928 走

首字节是 0x05 的连接直接进入 SOCKS5 分支，免密握手仍回 `05 00`，CONNECT 请求照常转发。实测 `--socks5` 与 `--socks5-hostname` 两种参数都回 200，差别在域名由谁解析，不在端口。

| 阶段 | 客户端发 | 服务端回 |
|---|---|---|
| 第一轮问候 | `05 01 00`（版本 5，1 种方法，免密） | `05 00`（版本 5，选中免密） |
| 第二轮请求 | `05 01 00 01 7f 00 00 01 …`（CONNECT IPv4） | `05 00 00 01` 加绑定地址端口 |
| 转发 | HTTP 请求字节 | 目标站回 200 MIXED-OK |

带账号密码的 SOCKS5 也能用：分流只看第一颗字节，0x05 之后的账密子协商属于握手后面的步骤，不受影响。若服务端只接受某种方法而客户端没提供，SOCKS5 分支会回 `05 ff` 并关闭连接，这是 RFC 1928 原本的规定，与混合端口无关。

## 四类会被 HTTP 分支回 400 的字节

| 输入 | 首字节 | 结果 | 处理方式 |
|---|---|---|---|
| `socks4://` 或 `socks4a://` | 0x04 | 400，curl 退出码 97 版本不符 | 换 `--socks5`，或改用真正的 SOCKS4 端口 |
| TLS ClientHello 直连 | 0x16 | 400，1 毫秒内关闭 | 先发 CONNECT 建隧道，把 TLS 放进隧道内 |
| HTTP/2 明文前言 `PRI * HTTP/2.0` | 0x50（P） | 400，日志记 method=PRI | 先 CONNECT，再在隧道内协商 h2 |
| 错误 SOCKS 版本 0x86 | 0x86 | 400，0.08 毫秒 | 客户端版本号写错，换正常客户端 |

`socks4://` 报 97 那行原文是 curl 期待 SOCKS4 应答首字节为 0x00 或 0x5A，结果收到 HTTP 响应开头的字母 H（0x48），于是判定版本不对。这条报错容易让人以为线路坏了，同一目标换回 `--socks5` 立刻 200。TLS 与 h2c 直连失败也是同理：协议层没有这条路，不是线路质量问题。

## 20 并发与什么时候拆回两个端口

同一个端口交替跑 10 条 SOCKS5 与 10 条 HTTP，20 条请求全部回 200，整批 49.7 毫秒；服务端日志里两条分支都留下成功记录，被拒的 400 只花 0.07 到 0.16 毫秒。这组数字只能说明分流没有多一轮握手、两条分支可以并发处理，不代表出口线路快慢。

| 场景 | 选择 | 原因 |
|---|---|---|
| 两种协议认证策略不同 | 拆成 port 与 socks-port | 各自设置认证与监听 |
| 要按协议统计流量或限速 | 拆开 | 按端口做策略与计数 |
| 客户端只给 `socks4://` | 换客户端或另开 SOCKS4 端口 | 混合端口不接 0x04 |
| 浏览器插件加脚本共用、手机只记一个号 | 合并 | 一个 mixed-port 就够 |
| 软路由防火墙只愿放行一个端口 | 合并 | 少开一个入站口 |

配置时别三项同时写：`mixed-port` 已经同时监听 HTTP 与 SOCKS5，再写 `port` 和 `socks-port` 会多开两个独立监听，改端口时也容易搞混哪个客户端填的是哪个号。

## 排错对号：协议前缀、首字节、退出码

| 客户端填法 | 首字节 | 落点 | 结果 | 判读 |
|---|---|---|---|---|
| `--socks5` 打混合端口 | 0x05 | SOCKS5 | 0，200 | 正常 |
| `-x http://` 打混合端口 | 0x47 / 0x43 | HTTP | 0，200 | 正常 |
| `socks4://` 打混合端口 | 0x04 | HTTP | 97 版本不符 | 换 socks5 |
| `--socks5` 打纯 HTTP 端口 | 0x05 | HTTP 解析失败 | 97 初始版本非法 | 改协议或换混合端口 |
| `-x http://` 打纯 SOCKS5 端口 | 0x47 | SOCKS5 握手失败 | 1，收到 HTTP/0.9 | 改协议或换混合端口 |
| h2c 前言直连混合端口 | 0x50 | HTTP | 400 方法 PRI | 先 CONNECT 再协商 h2 |

排查时按「协议前缀 → 首字节 → 退出码」记下来，比反复换 IP 快得多。确认本地填法没问题后，再核对出口线路与节点质量。

## 官方入口与相关页面

| 用途 | 直达页面 |
|---|---|
| 🧰 **代理工具与客户端教程** | [代理工具中心](https://socks5ip.com.cn/dailigongjuzhongxin/) ｜ [NekoBox 使用教程](https://socks5ip.com.cn/dailigongju/nekoboxshiyongjiaocheng/) ｜ [SSTap 使用教程](https://socks5ip.com.cn/dailigongju/sstapjiaocheng/) |
| 💰 **全平台比价** | [价格中心（20+ 家平台价格表，全部支持免费测试）](https://socks5ip.com.cn/jiagezhongxin/) |
| 🔍 **自测工具** | [IP 综合检测中心](https://socks5ip.com.cn/ip-check-center/) ｜ [线路可用性检测](https://socks5ip.com.cn/proxy-check/) ｜ [带宽速度实测](https://socks5ip.com.cn/speedtest/) |
| 🚀 **聚合注册与自助购买** | [一站式注册入口（20+ 平台）](https://linkdd.cn/socks5ip) |

## 常见问题

**Q：mixed-port 和同时写 port、socks-port 能一起用吗？**
不要一起写。mixed-port 一项就同时监听两种协议，再写 port 与 socks-port 会多开两个监听，改端口时也容易把客户端填法搞混。

**Q：curl 用 socks4:// 连混合端口为什么报 97？**
SOCKS4 首字节是 0x04，会被送进 HTTP 分支并回 400；curl 期待应答首字节为 0x00 或 0x5A，收到字母 H 就报版本不符。改用 `--socks5` 即可。

**Q：浏览器插件只支持 HTTP 代理，填 mixed-port 行不行？**
行。HTTP 插件发完整 URI 的 GET 或 CONNECT，首字节是 0x47 或 0x43，都会进 HTTP 分支，实测两种写法都回 200。

**Q：为什么 HTTPS 或 HTTP/2 直连混合端口会失败？**
TLS ClientHello 首字节是 0x16，h2c 前言首字节是 0x50，都不是 0x05，会落进 HTTP 分支并被回 400。HTTPS 要先 CONNECT 建隧道，HTTP/2 要先 CONNECT 再在隧道内协商。

**Q：带账号密码的 SOCKS5 在 mixed-port 上还能用吗？**
能。分流只看连接最开始的第一个字节，0x05 之后的握手仍按 RFC 1928 走，账号密码子协商属于后面的步骤，不受分流影响。

**Q：合并端口会不会改变出口 IP？**
不会。端口合并不改变节点选择，也不改变上游出口；同一个节点经 SOCKS5 分支或单独 SOCKS5 端口出去，目标站看到的都是同一个出口地址。
