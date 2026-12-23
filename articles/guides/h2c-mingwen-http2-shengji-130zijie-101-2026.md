---
title: "h2c 明文 HTTP/2：130 字节请求换 71 字节 101（2026）"
description: "本站实测：明文 HTTP/2 靠 Upgrade: h2c 从 HTTP/1.1 原地换协议，130 字节请求换来 71 字节 101 与 51 字节 SETTINGS。同一条请求走正向代理，逐跳头一剥就退回 HTTP/1.1；走 CONNECT 隧道则照常谈成。含逐字节拆解与验证命令。"
date: 2026-12-23
tags: [h2c, HTTP2, 明文HTTP2, Upgrade, CONNECT代理, 协议实测]
canonical: https://socks5ip.com.cn/zuixinzixun/jishuzixun/h2c-mingwen-http2-101-shengji-jiangji
---

# h2c 明文 HTTP/2：130 字节请求换 71 字节 101（2026）

h2c 一挂代理就退回 1.1：客户端问题，还是代理剥了 Upgrade 头？本站本机实测：裸连接上升级能成，经过合规正向代理必被削成 HTTP/1.1，走 CONNECT 隧道又能原样通过。

| 路径 | 客户端发出的 | 上游收到的 | 结果 |
|---|---|---|---|
| 裸连接升级 | 130 字节 HTTP/1.1 请求，带 Connection、Upgrade、HTTP2-Settings | 原样 | 101（71 字节）＋ 51 字节 SETTINGS |
| 先验知识直连 | 24 字节前言 | 原样 | 首帧 SETTINGS，51 字节 |
| 合规正向代理 | 同一条升级请求 | 三个逐跳头被删 | 200，退回 HTTP/1.1 |
| CONNECT 隧道 | 同一条升级请求 | 字节不解包 | 101 与后续帧原样通过 |

数据来源：全网低价IP 本机实测（dataset_id：h2c-2026-12-23｜Python 3.13.12 + h2 4.4.1 / Node.js 22.23.4）｜ 最后更新：2026-12-23

## 明文 HTTP/2 的两条入口：升级与先验知识

h2c 是明文 HTTP/2，没有 TLS 就没有 ALPN 可用。RFC 7540 给 h2c 留的入口只有两处，没有第三条。

第一条在 §3.2：客户端先在 HTTP/1.1 请求里加 `Upgrade: h2c` 与 `HTTP2-Settings`，服务端愿意就回 `101 Switching Protocols`，连接原地换成 HTTP/2。第二条在 §3.4：客户端开口就发 24 字节前言 `PRI * HTTP/2.0\r\n\r\nSM\r\n\r\n`，首字节 `0x50`，跳过 1.1 直接开讲。

HTTPS 上的 h2 走的是 ALPN（RFC 7301），靠 TLS 握手里的协议清单协商，和 101 不是同一回事，别把两者混算成 h2c。

## 一次升级握手逐字节：130 → 71 → 51

把手写请求写进原始 socket，总量刚好 130 字节：请求行 `GET /ping HTTP/1.1`、Host，加三个决定成败的头——`Connection: Upgrade, HTTP2-Settings`、`Upgrade: h2c`、`HTTP2-Settings: AAMAAABkAAQAAP__`。

服务端回的 101 是 71 字节，只有三行：`HTTP/1.1 101 Switching Protocols`、`Connection: Upgrade`、`Upgrade: h2c`，空行收尾，没有正文。

紧跟其后的不是 HTTP 文本，而是二进制帧：帧头 `00 00 2a 04 00 00 00 00 00`，类型 `0x04` 即 SETTINGS，长度 `0x2a` 即 42，连头带载荷 51 字节，里面列了 6 项初始参数。再往后才是这条连接上的 HEADERS 与 DATA，响应体写着 `H2C-UP-OK stream=1 path=/ping`。

先验知识直连的读数同样固定：服务端第一帧就是 SETTINGS，51 字节；客户端一开始也回一帧 18 字节的 SETTINGS，没有请求行、没有响应行。

## HTTP2-Settings 那串 Base64URL 里装了什么

按 RFC 7540 §3.2.1，`HTTP2-Settings` 的值是 SETTINGS 帧载荷的 Base64URL 编码，不含 9 字节帧头，也不允许 padding。上面示例解出来是 6 字节参数，对应 SETTINGS 帧里的 `SETTINGS_MAX_CONCURRENT_STREAMS` 初始值。

它只对升级请求有意义：连接换成 h2 之后双方改走二进制 SETTINGS 帧，不再用这个头。所以这个头一旦被代理删掉，服务端根本不知道客户端想升级，也就不会回 101。

换一个只支持 HTTP/1.1 的服务端，反应很平淡：同一条升级请求发过去，对端会忽略 `Upgrade`，正常回 `200 OK` 与 HTTP/1.1 正文。客户端看到没有 101，就知道升级未发生，继续用 1.1 读完这条响应。这正是很多「升级失败」看起来不像报错的原因：返回 200，页面也能打开，只是一直停在 HTTP/1.1，没有任何错误码提示。

## 合规正向代理为何必剥逐跳头

按 RFC 7230 §6.1，`Connection` 是逐跳头，列在 `Connection` 里的字段（这里就是 `Upgrade` 与 `HTTP2-Settings`）同样只对单跳有效。合规正向代理转发前必须把它们删掉。

删掉之后，上游收到的只是一条普通 HTTP/1.1 请求，自然回 200 与 1.1。实测同一份请求经正向代理发出去，响应从 101 变成 200，版本栏写回 `HTTP/1.1`。

## CONNECT 隧道为什么能谈成

CONNECT 隧道不同：代理只按 `CONNECT 目标:443` 建一条字节通道，不解析也不改写隧道内的 HTTP 头。客户端在隧道里再发那条 130 字节升级请求，`Upgrade`、`HTTP2-Settings` 原样到达上游，101 与后续帧也原样返回。

所以「代理后 h2c 不通」的根因通常不在客户端，而在上游建连方式：正向代理模式必然剥逐跳头，隧道模式保留全部字节。

## 怎么确认自己真的在 h2 上

命令行用 curl 的两个参数分开验：`curl --http2-prior-knowledge http://目标地址/ping` 直接发前言；`curl --http2 -v http://目标地址/ping` 走升级，看响应里有没有 `101 Switching Protocols` 和 `Upgrade: h2c`。

程序侧用 h2 库读协商结果（Python 的 `h2` 连接对象、Node.js 的 `http2` 模块），确认协议版本是 HTTP/2 而不是退化后的 HTTP/1.1。抓包时看响应首行是 `HTTP/1.1 101` 还是 `HTTP/1.1 200`，最直接。

## 值不值得为 h2c 折腾

明文 h2c 常见于内网服务、回环调试与本机网关之间的跳。公网 Web 服务几乎都跑在 TLS 上，走 ALPN 协商 h2，不需要 h2c；上游在网关前面终止 TLS，再向后端用 h2c 的场景，也要确认代理没有把逐跳头削掉。

如果目标只是让浏览器加载更快，优先确认是否已启用 HTTPS 与 ALPN；h2c 升级省下的只是明文场景里的协议协商步骤，不是带宽。

## 官方入口与相关页面

| 用途 | 直达页面 |
|---|---|
| 🧰 **客户端与工具** | [代理工具中心（客户端与检测工具合集）](https://socks5ip.com.cn/dailigongjuzhongxin/) |
| 🛠️ **自测工具** | [IP 综合检测中心](https://socks5ip.com.cn/ip-check-center/) ｜ [代理线路可用性检测](https://socks5ip.com.cn/proxy-check/) |
| 📊 **比价** | [代理IP 价格中心（二十余家平台）](https://socks5ip.com.cn/jiagezhongxin) |
| 📝 **聚合注册** | [一站式注册入口（20+ 家平台自助开通）](https://linkdd.cn/socks5ip) |

## 常见问题

**Q：明文 HTTP/2 为什么没有 ALPN？**

A：ALPN 是 TLS 握手里的扩展，靠加密握手协商上层协议；h2c 没有 TLS，只剩 HTTP/1.1 的 Upgrade 升级与 24 字节前言直连两种方式。

**Q：经过代理后 h2c 升级失败，是服务端不支持吗？**

A：更可能是正向代理按逐跳头规则删了 Connection、Upgrade 与 HTTP2-Settings。把客户端改成 CONNECT 隧道方式，或让上游直连，才能保留升级头。

**Q：HTTP2-Settings 的值怎么解出来？**

A：它是 SETTINGS 载荷的 Base64URL 编码，不含 9 字节帧头。解码后按 RFC 7540 的 6 字节一组解析参数 ID 与值即可。

**Q：为什么服务端回 200 而不是 101，页面还是能打开？**

A：服务端忽略了 Upgrade，按普通 HTTP/1.1 返回 200，连接没有切换协议。功能不受影响，只是仍停留在 HTTP/1.1。

**Q：curl 怎么测 h2c 最省事？**

A：直连用 `curl --http2-prior-knowledge http://地址/ping`；测升级用 `curl --http2 -v http://地址/ping`，看有没有 101 与 `Upgrade: h2c`。

**Q：网站用了 HTTPS，还需要开 h2c 吗？**

A：不需要。HTTPS 上的 h2 由 ALPN 协商，h2c 只针对明文 HTTP/1.1 到 HTTP/2 的升级场景。
