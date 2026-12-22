---
title: "ALPN 协商 alert 120：12 字节清单与两种服务端结局（2026）"
description: "TLS 握手的 ALPN 扩展（类型 0x0010）列出客户端支持的协议名：h2 加 http/1.1 共 12 字节，只报 http/1.1 是 9 字节。没交集时 Node.js 回 alert 120 断开，OpenSSL 握手照过、协商为空后走 HTTP/1.1；代理隧道不参与协商。"
date: 2026-12-22
tags: [ALPN, TLS, alert 120, HTTP/2, 网络排错]
canonical: https://socks5ip.com.cn/zuixinzixun/jishuzixun/alpn-xieshang-alert-120-xieyi-qingdan/
---

# ALPN 协商 alert 120：12 字节清单与两种服务端结局（2026）

curl 只报 http/1.1，是代理把 h2 弄丢了吗？先看本机 `curl -V` 的 Features：这只 Windows 版 curl 8.0.1 用 Schannel 后端，特性里没有 HTTP2，直连和走代理都只列 http/1.1，跟线路无关。真正决定结果的是 TLS 握手里的那份 ALPN 清单。

| 客户端清单 | 扩展数据（十六进制） | 清单长度 |
|---|---|---|
| h2, http/1.1 | `00 0c 02 68 32 08 68 74 74 70 2f 31 2e 31` | 12 字节 |
| http/1.1 | `00 09 08 68 74 74 70 2f 31 2e 31` | 9 字节 |
| h3, http/1.1 | `00 0c 02 68 33 08 68 74 74 70 2f 31 2e 31` | 12 字节 |

数据来源：全网低价IP 本机实测（dataset_id：alpn-2026-12-22｜Python 3.13.12 + OpenSSL 3.5.7 / Node.js 22.23.4 / curl 8.0.1）｜核对日期 2026-12-22

## 0x0010 扩展里那 12 字节怎么排

ALPN 写在 TLS 握手第一包 ClientHello 的扩展区里，扩展类型 0x0010，由 RFC 7301 定义，和 SNI、签名算法并列。本站用 Python 的 ssl 客户端连一个裸端口，不解密就抓到了完整 ClientHello：扩展原样写在明文里，扩展头两字节是类型 `00 10`，后两字节是数据长度。

客户端报 h2 与 http/1.1 时，展开是 `00 0e 00 0c 02 68 32 08 68 74 74 70 2f 31 2e 31`：`00 0e` 是扩展数据长度 14，`00 0c` 是清单 12 字节，`02 68 32` 是长度 2、名字 h2，`08` 加 8 个字节是 http/1.1。只报 http/1.1 时清单缩到 9 字节；报 h3 加 http/1.1 仍是 12 字节，只是把 `68 32` 换成 `68 33`。

因为 ClientHello 发出时还没协商出密钥，ALPN 清单与 SNI 都是明文字节，中间设备读到第一包就能解析；只有 ECH 这类加密扩展才会遮住它。

## 谁拍板：服务端按自己的顺序挑

客户端只负责报清单，最终结果由服务端拍板：服务端从自己支持的协议里挑一个写进响应。本站起了一个 Python ssl 服务端，支持列表按 h2 在前、http/1.1 在后配好，再换着清单让客户端连，记录 `selected_alpn_protocol()` 的返回值。

| 客户端清单 | 服务端支持 | 选中结果 |
|---|---|---|
| h2, http/1.1 | h2, http/1.1 | h2 |
| http/1.1, h2 | h2, http/1.1 | h2（按服务端顺序） |
| h3, http/1.1 | h2, http/1.1 | http/1.1（跳过不认识的 h3） |
| 只报 h3 | h2, http/1.1 | 为空，不断开 |
| 不带 ALPN 扩展 | h2, http/1.1 | 为空 |
| http/1.0 | h2, http/1.1 | 为空 |

客户端把 http/1.1 排在前面，服务端照样选 h2——清单顺序只是客户端偏好，OpenSSL 这类实现按自己配置的优先级挑。不带扩展和只报 http/1.0 都落在「为空」这格，ALPN 不是必选项：不报就当没有，服务端也不报错。真正会出问题的是报了却对不上。

## 没交集的两种结局：alert 120 与协商为空

本站拿 Node.js 22 的 tls 服务端做严格一侧，只配 `ALPNProtocols: ['h2']`；`openssl s_client` 带 `-alpn h3` 去连，输出 No ALPN negotiated 后报错 `tlsv1 alert no application protocol … SSL alert number 120`，退出码 1。换 Python 客户端只报 http/1.1 去连同一个服务端，握手抛异常 `[SSL] tlsv1 alert no application protocol`，Node 日志记下 `ERR_SSL_NO_APPLICATION_PROTOCOL`。

| 服务端实现 | 客户端清单 | 实测结局 |
|---|---|---|
| Node.js 只认 h2 | h3 | alert 120，断开，退出码 1 |
| Node.js 只认 h2 | http/1.1 | 客户端抛 no application protocol |
| Node.js 只认 h2 | h2, http/1.1 | 选中 h2，连接正常 |
| Python/OpenSSL 认 h2、http/1.1 | 只报 h3 | 握手完成，协商为空 |

反过来，Python/OpenSSL 服务端对同样的清单没断开，握手完成、返回为空——同一份清单，结局相反。120 是告警表里的 no_application_protocol：你报的协议名服务端一个都不支持。别先查证书和端口，TCP 已通、证书也过了，卡在协议名单。

## curl 的 offers 为什么只有 http/1.1

本机 curl 加 `-v` 访问 ALPN 端口，第一行是 `* ALPN: offers http/1.1`，后一行是服务端回执。对着只认 h2 但实现宽松的服务端，curl 打印 `* ALPN: server did not agree on a protocol. Uses default.`，仍用 HTTP/1.1 拿到 200——所以看不到 h2 不等于对方不支持。

| 看到的输出 | 真实原因 | 怎么确认 |
|---|---|---|
| ALPN: offers http/1.1 | curl 构建没有 HTTP2 特性 | `curl -V` 看 Features |
| server accepted http/1.1 | 服务端选了 http/1.1 | 再看服务端配置 |
| did not agree… Uses default | 服务端没匹配上，宽松放行 | 换 openssl 复测 |
| 连接直接断、报错 | 严格服务端回 alert 120 | 抓 alert 编号 |

要确认服务端选什么，用 `openssl s_client -connect 主机:443 -alpn h2`，成功会打印 `ALPN protocol: h2`；或换带 nghttp2 的 curl，`-v` 里会写 offers h2, http/1.1。

## 代理隧道只搬字节，不参与协商

HTTP 代理的 CONNECT 隧道握手成功后只搬运字节，ALPN 仍是客户端与目标站两端自己谈。本站起了一个最小 CONNECT 代理，只做三件事：读一行 CONNECT、回 200 Connection Established、把两个方向的字节原样转发。客户端在隧道里报 h2、http/1.1，拿回的选中结果是 h2；再只报 http/1.1，结果是 http/1.1。

代理日志里留的是 `CONNECT 127.0.0.1:39500 HTTP/1.1 | Host: 127.0.0.1:39500`，它从头到尾没看过协商结果——TLS 握手是在隧道建成之后、客户端与目标站之间端到端跑完的。SOCKS5 代理同理：握手阶段交换完方法与会连请求，后面也是一条字节管道。

注意「不参与」和「看不到」是两回事：ClientHello 是明文，隧道里的代理若愿意解析字节，也能读到你在报 h2 还是 http/1.1；但它只能看，不会改，也改不了两端的协商结果。

## TLS 被截断：两段各谈各的

| 协商段 | 客户端 / 代理报的清单 | 这一跳选中 |
|---|---|---|
| 客户端 → 截断代理 | h2, http/1.1 | http/1.1 |
| 截断代理 → 源站 | h2, http/1.1 | h2 |
| 源站日志记录 | — | h2 |

代理若终止客户端 TLS 再向源站另开一条 TLS，ALPN 就变成两段各自协商，结果可以不一样。本站搭的截断代理面向客户端只配 http/1.1，向上游报 h2、http/1.1：客户端这一跳选中 http/1.1，代理对上游那一跳选中的却是 h2，上游日志记下的也是 h2，客户端照样收到 200 OK。

现实里会这么做的是企业网关、部分安全软件和调试抓包工具，特征是浏览器地址栏还有小锁、但证书签发者换成了代理自己的 CA。判断方法很简单：同一个地址直连测一次 ALPN，走代理再测一次，结果不同就说明中间有人截断。

## 从 curl -v 两行往回倒查

| 现象 | 判据 | 下一步动作 |
|---|---|---|
| offers 只有 http/1.1 | 客户端无 HTTP2 特性 | 换带 nghttp2 的 curl 复测 |
| did not agree / 连接断 | 清单与服务端无交集 | 查服务端 ALPN 配置，对齐协议名 |
| 直连 h2、走代理 http/1.1 | 中间终止了 TLS | 看证书签发者，换可信 CA 或让代理透传 |
| 报 h3 却连 TCP 端口 | h3 只用于 QUIC | 改 h2 或 http/1.1 |

先分清是客户端没报、服务端没选，还是中间截断：`offers` 那一行说清客户端报了什么；回执是 accepted、did not agree 还是直接断，分别指向服务端没配、宽松放行、严格拒绝。协议层与出口分开看，别把握手问题当成线路问题。

## 换出口 IP 改不了协商结果

ALPN 协商发生在客户端与服务端的 TLS 握手之间，换出口 IP 不会改变协议清单。代理只决定流量从哪个地址出去、走哪条线路，握手里的协议名列是客户端自己写的，服务端按自己的配置挑。能改变结果的只有三件事：客户端报了什么、服务端认什么、中间有没有人截断 TLS。

如果只是想换条线路做对照测试，可以注册后先领免费测试卡实测。站内天行IP 渠道价 6 元/月起（长效静态与住宅 N 节点 6 元，住宅 J 节点与 L2TP 10 元），自带 10 次免费测试卡，注册填邀请码 TianXingA1 走渠道价；档位与实时价格以平台后台显示为准（核对日期 2026-12-22）。

## 官方入口与相关页面

| 用途 | 直达页面 |
|---|---|
| 🧰 工具与客户端教程 | [代理工具中心（客户端与检测工具合集）](https://socks5ip.com.cn/dailigongjuzhongxin/) ｜ [使用教程汇总](https://socks5ip.com.cn/jiaocheng/) |
| 💰 价格与套餐 | [全平台价格中心（二十余家平台比价，6 元/月起）](https://socks5ip.com.cn/jiagezhongxin/) |
| 🔍 自测工具 | [IP 综合检测中心](https://socks5ip.com.cn/ip-check-center/) ｜ [线路可用性检测](https://socks5ip.com.cn/proxy-check/) |
| 📝 一站式注册 | [聚合注册入口（二十余家平台自助开通）](https://linkdd.cn/socks5ip) |

## 常见问题

**Q：ALPN 协商失败为什么有时报 alert 120，有时又能照常打开？**

A：看服务端实现。严格服务端在客户端清单里找不到自己支持的协议时，直接回 no_application_protocol 告警（编号 120）并断开，Node.js 就是这样，日志写 ERR_SSL_NO_APPLICATION_PROTOCOL；宽松服务端让握手完成、协商为空，客户端随后默认用 HTTP/1.1 继续，curl 会打印 did not agree 那句提示。

**Q：curl -v 只看到 offers http/1.1，是代理把 h2 吃了吗？**

A：先看 `curl -V` 的 Features 有没有 HTTP2。本机这只 Windows 版 curl 8.0.1 用 Schannel 后端，特性里没有 HTTP2，直连和走代理都只报 http/1.1，跟代理无关。换带 nghttp2 的 curl 复测，offers 里才会出现 h2。

**Q：用 SOCKS5 或 HTTP 代理，需要给代理额外配 ALPN 吗？**

A：不需要。CONNECT 隧道和 SOCKS5 在握手完成后都只是字节管道，ALPN 由客户端与目标站端到端协商，代理既不参与也不改写。实测经 CONNECT 隧道报 h2、http/1.1，选中的仍是 h2，与直连一致。

**Q：为什么走公司网关后浏览器拿到的都是 HTTP/1.1？**

A：多半是中间有人终止了 TLS、向源站另开一条连接。实测这种截断代理可以做到客户端这一跳谈成 http/1.1、上游那一跳谈成 h2。识别点是浏览器证书签发者变成代理自己的 CA；直连与走代理各测一次 ALPN，结果不同即可确认。

**Q：ALPN 里写 h3 为什么连不上 TLS 端口？**

A：h3 是 HTTP/3 在 QUIC 上用的协议名，走 UDP，不在 TCP 的 TLS 握手里使用。客户端在 TCP 的 ClientHello 里只报 h3，等于报了一个服务端不会选的名字；只认 h2 的严格服务端会直接回 alert 120，宽松服务端协商为空后退回 HTTP/1.1。

**Q：ALPN 协商不上，换一条出口 IP 能解决吗？**

A：基本不能。ALPN 只看客户端报的清单和服务端认的协议，与出口 IP 无关；该改的是客户端协议能力、服务端配置或中间的 TLS 截断。
