---
title: "PROXY protocol：v1 44 字节、v2 28 字节（2026）"
description: "PROXY protocol 由前一跳在 TCP 建连后、请求前多发一段地址声明：v1 文本 IPv4 实测 44 字节，v2 TCP4 28 字节；接收端不认时 HTTP 回 400、SOCKS5 首字节 0x50 回 05 FF。含 nginx 开启、v2 字段、伪造风险与四种组合对照。"
date: 2026-12-21
tags: [PROXY protocol, TCP, nginx, SOCKS5, 源站IP, 网络排错]
canonical: https://socks5ip.com.cn/zuixinzixun/jishuzixun/proxy-protocol-yuanzhan-zhenshikehuduan/
---

# PROXY protocol：v1 44 字节、v2 28 字节（2026）

44 字节，是一条 IPv4 的 PROXY protocol v1 声明（含 CRLF）的长度；v2 的 TCP4 头只有 28 字节。**它不是 HTTP 头，也不是 SOCKS5 握手，而是前一跳在 TCP 建连之后、应用数据之前多发的一段地址声明；接收端必须在监听配置里显式开启，同一端口不能两种连法混跑**。没开时 HTTP 服务会回 400，最小 SOCKS5 服务读到首字节 0x50 会直接回 05 FF。

| 形态 | 示例或结构 | 实测长度 | 说明 |
|---|---|---|---|
| v1 文本 TCP4 | `PROXY TCP4 127.0.0.1 127.0.0.1 57181 39400` | 44 字节（含 CRLF） | 一行文本，末尾必须是 `\r\n` |
| v2 二进制 TCP4 | 16 字节固定头 + 12 字节地址块 | 28 字节 | 二进制，不适合人工手写 |
| v2 二进制 TCP6 | 16 字节固定头 + 36 字节地址块 | 52 字节 | 地址块换成两个 16 字节地址加端口 |

数据来源：全网低价IP 本机实测（自建抓包端口 39400 与 PROXY 接收端 39403，curl 8.0.1）｜dataset_id：proxy-protocol-2026-12-21｜核对日期 2026-12-21

## 这行头长什么样：44 字节的 v1 与 28 字节的 v2

PROXY protocol 是连接建好后、应用数据之前，由前一跳多发的一小段地址声明。它不是 HTTP 头，不在请求行和响应头里，而是排在 TCP 三次握手之后的第一段数据里：先声明这条连接真正的客户端是谁、从哪个端口来，后面才轮到 HTTP、TLS 或者别的协议。

所以浏览器、普通代理客户端这类终端不会主动发它，只有 CDN、四层负载均衡、TCP 转发这些中间层会发。本站拿 curl 8.0.1 对裸抓包端口各发了一次：不加参数时第一行是 `GET / HTTP/1.1`；加上 `--haproxy-protocol` 后变成 `PROXY TCP4 127.0.0.1 127.0.0.1 57181 39400`，整行 44 字节（含 CRLF），后面紧跟 `GET / HTTP/1.1`。

v1 的整行规范上限是 107 个字符（含 CRLF），接收方只认 CRLF 作行尾，前 107 个字符里没等到就判这行无效。头里的协议字段常见 `TCP4`、`TCP6`、`UNKNOWN`；`UNKNOWN` 表示这次连接没有可用地址信息，后面通常不带有效源目地址。

| v1 拆分 | 内容 | 长度 |
|---|---|---|
| 协议前缀 | `PROXY `（十六进制 50 52 4f 58 59 20） | 6 字节 |
| 协议族 | `TCP4` 或 `TCP6` | 4 或 4 字节加空格 |
| 源地址与目的地址 | 点分 IPv4 或 IPv6 文本 | 按地址长度 |
| 源端口与目的端口 | 十进制端口 | 按位数 |
| 行尾 | `\r\n` | 2 字节 |

## 发到不认这行的端口：HTTP 回 400，SOCKS5 读到 0x50

接收端没开 `proxy_protocol` 时，PROXY 行会被当成请求行解析，普通 HTTP 服务直接回 400。本站拿 Python 自带的 `http.server` 试了一次：请求前面多一行 `PROXY TCP4 127.0.0.1 127.0.0.1 57181 39401`，服务端回的 400 页面上写着 `Bad request version ('39401')`——它把这一行按空格切成三段，把最后一个端口号当成了 HTTP 版本号。

换成最小 SOCKS5 服务端，结果更直白。正常发 `05 01 00`，服务端回 `05 00`，握手进入下一轮；先发一行 PROXY 再发同样的三字节问候，服务端读到第一颗字节是 `0x50`（字母 P），不是它等的 `0x05`，回 `05 FF` 表示没有可接受的方法。也就是说这行字对 SOCKS5 来说就是一连串噪音，连版本号都对不上。

| 服务端类型 | 客户端先发 PROXY | 服务端反应 | 你看到的报错 |
|---|---|---|---|
| HTTP 服务（未开 proxy_protocol） | 是 | 把 PROXY 行当请求行解析 | 400，可能带 `Bad request version ('端口号')` |
| 最小 SOCKS5 服务（未开） | 是 | 首字节 0x50 ≠ 0x05 | `05 FF`，握手被拒 |
| HTTP 服务（开了 proxy_protocol） | 是 | 先吃地址头再读 HTTP | 正常，日志里是真实客户端 |
| SOCKS5 服务（开了 proxy_protocol） | 是 | 先吃地址头再读 `05 01 00` | 正常进入 SOCKS5 协商 |

## 四种组合：只有两边同时开才正常

| 发端发头 | 收端开启 | 结果 |
|---|---|---|
| 发 | 开 | 正常，收端拿到真实客户端地址 |
| 发 | 没开 | 头被当应用数据：HTTP 400、SOCKS5 05 FF 或直接断开 |
| 没发 | 开 | 收端等地址头，把应用数据首字节当长度/签名，连接被拒或解析失败 |
| 没发 | 没开 | 普通 TCP 服务，按原协议工作，但拿不到真实客户端地址 |

这张表解释了两类常见故障：一类是「加了一层转发后所有请求 400」，多半是中间层发了 PROXY 头而上游没开；另一类是「开了 proxy_protocol 后浏览器直连全挂」，因为浏览器不会发这段头，而上游还在等。解法是给带 PROXY 的链路单独开监听端口，不要让终端直连和中间层转发共用同一个端口。

## nginx 怎么开：监听行加参数，再配 realip

nginx 的 stream 四层转发，在 `listen` 后加 `proxy_protocol`，表示这个监听先读取并校验 PROXY 头；HTTP 服务同理，但还需要 realip 模块把地址写进 `$remote_addr`，否则应用层看到的仍是上一跳地址。

```nginx
# 四层 TCP 转发：先读 PROXY 头，再转给后端
stream {
    server {
        listen 39403 proxy_protocol;
        proxy_pass 127.0.0.1:39404;
    }
}
```

```nginx
# HTTP 服务：读取 PROXY 头，并用它改写客户端地址
server {
    listen 80 proxy_protocol;
    real_ip_header proxy_protocol;
    set_real_ip_from 上一跳地址;
}
```

`set_real_ip_from` 要填真正会发 PROXY 头的那台上一跳地址或网段，不要写成 `0.0.0.0/0`。只开 `proxy_protocol` 而不配 realip，日志里的客户端地址不会自动变成真实 IP；配了 realip 但没开 `proxy_protocol`，nginx 会把 PROXY 行当普通请求而返回 400。

## v2 逐字段：16 字节固定头加地址块

v2 是二进制格式，开头 12 字节是固定签名 `0D 0A 0D 0A 00 0D 0A 51 55 49 54 0A`；后面紧跟 1 字节版本与命令（高 4 位版本为 2，低 4 位命令 1 表示 PROXY），再 1 字节地址族与协议（TCP4 通常为 `0x11`，TCP6 通常为 `0x21`），再 2 字节长度，最后是地址块。

| 字段 | 长度 | TCP4 取值 | TCP6 取值 |
|---|---|---|---|
| 签名 | 12 字节 | `0D 0A 0D 0A 00 0D 0A 51 55 49 54 0A` | 同左 |
| 版本与命令 | 1 字节 | `0x21`（v2，PROXY） | 同左 |
| 地址族与协议 | 1 字节 | `0x11`（TCP over IPv4） | `0x21`（TCP over IPv6） |
| 地址块长度 | 2 字节 | 12 | 36 |
| 源地址 | 4／16 字节 | IPv4 源地址 | IPv6 源地址 |
| 目的地址 | 4／16 字节 | IPv4 目的地址 | IPv6 目的地址 |
| 源端口与目的端口 | 各 2 字节 | 网络字节序 | 网络字节序 |

按这个结构算：TCP4 是 12+1+1+2+4+4+2+2 = 28 字节；TCP6 是 12+1+1+2+16+16+2+2 = 52 字节。与实测的 28、52 一致。

## 伪造一次：这层头没有认证，别直接暴露公网

PROXY protocol 本身不认证、不加密。谁能连到开了 `proxy_protocol` 的监听端口，谁就能自己发一段头，把源地址写成任意 IP。本站实测时用 curl 的 `--haproxy-protocol` 就能让接收端看到指定的地址，这既方便测试，也说明它不是安全边界。

因此开启这条链路要满足三个前提：只有可信的上一跳能访问这个端口（安全组、防火墙或内网监听做白名单）；不要把这个端口直接暴露给公网终端；不要在应用里把 PROXY 头里的地址当成已验证身份，它只适合做日志、限流和审计的输入。没有可信网络边界时，宁可不开。

## 什么时候别用 PROXY protocol

| 场景 | 不建议的原因 | 替代做法 |
|---|---|---|
| 同一个端口既要接浏览器直连又要接中间层 | 两种连法不能混跑，必有一边 400 或断开 | 带 PROXY 的链路单独开端口 |
| 应用或老设备不支持读取 PROXY 头 | 头会被当应用数据，直接报错 | 用支持该头的反向代理代收，再转普通连接 |
| 只在 HTTP 层需要真实 IP | PROXY 是 TCP 层方案，改造面更大 | 在可信代理后用 `Forwarded`／`X-Forwarded-For`（仍需只信任代理写入） |
| 监听端口对公网开放且无白名单 | 任何客户端都能伪造源地址 | 先加访问控制，或改用带认证的隧道 |

## 官方入口与相关页面

| 用途 | 直达页面 |
|---|---|
| 🧰 **工具与客户端教程** | [代理工具中心](https://socks5ip.com.cn/dailigongjuzhongxin/) ｜ [使用教程汇总](https://socks5ip.com.cn/jiaocheng/) |
| 💰 **价格与套餐** | [全平台价格中心](https://socks5ip.com.cn/jiagezhongxin/) |
| 🔍 **自测工具** | [IP 综合检测中心](https://socks5ip.com.cn/ip-check-center/) ｜ [线路可用性检测](https://socks5ip.com.cn/proxy-check/) ｜ [带宽速度实测](https://socks5ip.com.cn/speedtest/) |
| 🧩 **查 IP 扩展** | [Chrome 应用商店](https://chromewebstore.google.com/detail/fmnbafkaieddkecpmfknhnfhckhamkoc) ｜ [Edge 加载项](https://microsoftedge.microsoft.com/addons/detail/pkblfnnoncmkkkieelnklhhcjjmnckkk) |

> 本文为协议与排错说明，示例地址均为本机测试值；生产配置请按实际上游地址与网段调整。

## 常见问题

**Q：源站日志里全是同一个 IP，是 PROXY protocol 没生效吗？**

先看监听行有没有写 `proxy_protocol`，再看应用是否读取真实地址。只开了监听参数但没配 realip，日志可能仍是上一跳地址；两边都开了还一样，再查中间层有没有真的发头。

**Q：为什么加了 PROXY protocol 后，浏览器直接访问就 400？**

因为浏览器不会发 PROXY 头，而上游已经在等这段头，首字节被当成头来解析。带 PROXY 的端口只给中间层用，浏览器直连要走另一个没开的端口。

**Q：HTTP 返回 400，页面写着 Bad request version ('39401') 是什么？**

这是服务端没开 `proxy_protocol`，把 `PROXY ... 39401` 当成 HTTP 请求行解析，把最后一个端口号当成了 HTTP 版本号。给对应监听开启 `proxy_protocol`，或让上游不要往这个端口发头。

**Q：v1 和 v2 可以同时在一个端口上用吗？**

不可以。监听配置要么按 v1/v2 中一种解析，要么都不开；同一端口混着接两种格式，接收端无法可靠区分文本行和二进制签名。需要混用时拆端口或统一升级为 v2。

**Q：PROXY protocol 能防止伪造客户端 IP 吗？**

不能。它只是地址声明，没有认证。必须在网络层限制只有可信上一跳能连进来，否则任何人都能伪造头里的源地址；它适合做日志和审计，不适合单独当鉴权依据。
