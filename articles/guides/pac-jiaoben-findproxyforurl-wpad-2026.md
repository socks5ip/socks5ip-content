---
title: "PAC 脚本：FindProxyForURL 与 DIRECT 兜底（2026）"
description: "PAC 文件是一段 JavaScript，浏览器每发请求调用一次 FindProxyForURL(url, host)，按返回串决定走 PROXY、SOCKS5 还是 DIRECT。它只做分流不保管账号，返回串不能带账密；兜底写 DIRECT 会在代理掉线时漏出真实出口。"
date: 2026-12-28
tags: [PAC脚本, FindProxyForURL, WPAD, 分流, 代理配置]
canonical: https://socks5ip.com.cn/zuixinzixun/jishuzixun/pac-daili-jiaoben-findproxyforurl-wpad
---

# PAC 脚本：FindProxyForURL 与 DIRECT 兜底（2026）

要么整台机器共用一个出口，要么每开一个网站就手动切一次代理——PAC 脚本想在两者之间按域名分出一条线，代价是**只覆盖浏览器等读系统代理的程序**，返回串里还写不了账号密码。

| 项目 | 说明 |
|---|---|
| 文件本质 | 一段 JavaScript 分流规则，不是代理服务器 |
| 调用入口 | FindProxyForURL(url, host) |
| 返回串 | DIRECT / PROXY host:port / SOCKS5 host:port，分号顺序回落 |
| 适用范围 | 浏览器等读系统代理的程序，游戏与命令行不走 |
| 最大风险 | 回落 DIRECT 漏真实 IP；WPAD 自动发现可被劫持 |

数据来源：PAC 规范与 RFC 9110 条文整理（核对日期 2026-12-28）

## PAC 是分流规则，不是一台代理

PAC 文件本身不是代理服务器，它只负责在浏览器发请求前决定这条请求走哪个代理或直连。**每次发起 HTTP/HTTPS 请求前调用一次 FindProxyForURL(url, host)，拿到返回串照办**——DIRECT 就直连，PROXY、SOCKS5 就连到对应地址。

| 对比项 | 系统全局代理 | PAC 脚本 | 客户端或扩展规则 |
|---|---|---|---|
| 决定粒度 | 整个系统一个出口 | 按域名、URL、时间 | 按进程、域名、规则集 |
| 覆盖范围 | 读系统代理的浏览器与软件 | 只覆盖加载 PAC 的程序 | 跟随客户端，可整机接管 |
| 账号密码 | HTTP 弹窗，SOCKS5 无输入框 | 返回串不能带账密 | 填在客户端里 |
| 典型场景 | 一台机固定一个出口 | 浏览器几个站走代理，其余直连 | 游戏、模拟器、多开 |

Chrome 和 Edge 在 Windows 上默认跟随系统代理，Firefox 有自己的一套代理设置：在 Firefox 里填了 PAC 地址不会影响 Chrome，反过来也一样。

## 返回串写法：DIRECT、PROXY、SOCKS5 与分号回落

FindProxyForURL 返回的是一串指令，**浏览器按分号从左到右尝试，第一条连不通才换下一条**。常用返回词有五个：DIRECT 直连、PROXY host:port 走 HTTP 代理、SOCKS5 host:port、SOCKS host:port、HTTPS host:port。

| 返回串 | 浏览器动作 | 常见写错 |
|---|---|---|
| DIRECT | 直接走本机网络 | 大小写或拼写错误，解析失败 |
| PROXY 1.2.3.4:8080 | HTTP 代理，HTTPS 发 CONNECT | 加了 http:// 或末尾路径 |
| SOCKS5 127.0.0.1:1080 | 走 SOCKS5 代理 | 写成 socks5://，或带账号密码 |
| PROXY a:8080; DIRECT | 先试代理，失败改直连 | 代理挂了会漏真实 IP |

写成 `return "PROXY 127.0.0.1:7890; SOCKS5 127.0.0.1:1080; DIRECT";` 时，前两条都连不上浏览器才会用 DIRECT——分号那条回落规则值得单独盯住，代理软件一停、端口一占，流量就悄悄走回本机宽带。

## 一份可直接改的 PAC 模板

PAC 脚本跑在受限的 JavaScript 沙箱里，只能用规范列出的内置函数做字符串和地址判断。**window、document、fetch、XMLHttpRequest 都没有**，脚本也发不出任何网络请求。下面这份模板只做三件事：内网与本机地址直连、清单里的业务域名走代理、其余按兜底规则处理。

```javascript
function FindProxyForURL(url, host) {
  host = host.toLowerCase();
  // 本机与内网直连，先做字符串判断，不触发 DNS
  if (isPlainHostName(host) || host === "127.0.0.1") return "DIRECT";
  if (shExpMatch(host, "192.168.*") || shExpMatch(host, "10.*")) return "DIRECT";
  // 需要走代理的域名往清单里加
  var P = "PROXY 127.0.0.1:7890";
  var LIST = ["example.com", "example.net"];
  for (var i = 0; i < LIST.length; i++)
    if (dnsDomainIs(host, "." + LIST[i])) return P;
  // 其余直连；账号业务改成 return P
  return "DIRECT";
}
```

常用内置函数还有 isResolvable、dnsResolve、isInNet、myIpAddress 与 weekdayRange、dateRange、timeRange。`host` 是从 URL 里抽出来的主机名、不带端口，要看端口得从 `url` 里自己取；函数返回 true 或 false，直接放进 if 条件即可。清单里的域名别写通配符，dnsDomainIs 做的是后缀比较，通配符交给 shExpMatch。

## 兜底写 DIRECT 的三个代价

兜底写 DIRECT 时，代理一旦掉线，请求会悄悄走回本机宽带，**这是 PAC 方案里最容易忽略的泄漏口**。浏览器不会弹提示，页面照常打开，目标站记下的却是真实 IP，账号关联往往就出在这一步。

| 兜底写法 | 代理挂了会怎样 | 适合谁 |
|---|---|---|
| return "DIRECT" | 请求悄悄直连，真实 IP 露出 | 普通网页浏览、内网办公 |
| return "PROXY …; DIRECT" | 先重试代理，失败再直连 | 可容忍短时漏出的场景 |
| 只返回代理地址 | 直接报错，不会漏出口 | 账号运营、店铺多开 |

做账号运营、店铺多开或跨境店群时，兜底就别写 DIRECT：只返回代理地址，连不上宁可报错，也别让流量在无提示的情况下换出口。想在多条线路间容错，可以写两到三个代理地址用分号串联，最后一项仍不写 DIRECT。

## 会查 DNS 的写法与 WPAD 自动发现

PAC 里凡是按 IP 段判断或显式解析域名的写法，都会在本机触发 DNS 查询而不是走代理。**域名判断优先用 dnsDomainIs、shExpMatch 这类纯字符串比较，它们不碰 DNS**；isInNet 传入域名时会先解析再比较，myIpAddress 返回的是本机网卡地址而不是公网出口，拿它判断所在地区一定判错。

| 判断写法 | 本机 DNS | 建议 |
|---|---|---|
| dnsDomainIs / shExpMatch | 不触发 | 域名分流首选 |
| isInNet(域名, 网段, 掩码) | 触发解析 | 只对 IP 字面量用 |
| dnsResolve(域名) | 触发解析 | 少用，列表长了会拖慢打开速度 |
| myIpAddress() | 不触发 | 只代表本机网卡，不代表公网出口 |

WPAD 是让系统自己去找 PAC 文件地址的机制。Windows 打开「自动检测设置」后，常见顺序是先看 DHCP 下发的 option 252 有没有给地址，再去 DNS 里查 wpad 主机名，最后尝试访问主机名 wpad 下的 `wpad.dat`。

| 发现方式 | 谁提供 | 风险点 |
|---|---|---|
| DHCP option 252 | 当前网络的 DHCP 服务器 | 公共 Wi-Fi 可被改成恶意 PAC 地址 |
| DNS 查 wpad | 本地 DNS 与搜索后缀 | 域名被抢注或劫持后指到攻击者服务器 |
| 手动脚本 URL | 你自己填写的地址 | 只信任自己托管的文件 |

在公共 Wi-Fi 或合租房网络里，建议关掉自动检测，改用手动填写的 PAC 地址，或者不用 PAC。恶意 PAC 不会解开 HTTPS 正文，但能把域名、访问时间和流量大小尽收眼底，也能把你引到挂马的下载页。

## 带认证的 SK5 怎么接 PAC，以及四步验收

PAC 返回串里写不了用户名和密码，**带认证的 SK5 要先在本机转成无认证端口，再交给 PAC 分流**。把「SK5&HTTP 管理」导出的线路地址、端口、账号、密码填进支持 SOCKS5 认证的客户端，让它在 127.0.0.1 本地端口监听，PAC 里写 PROXY 127.0.0.1:7890 即可；本地端口只绑 127.0.0.1，别对局域网开放，客户端开了全局接管就与 PAC 二选一。

| 奔富IP 套餐 | 协议 | 带宽 | 30 天价 |
|---|---|---|---|
| 特价独享 | SK5/HTTP | 1M | 2.6 元 |
| 独享套餐 | SK5/HTTP | 3M | 6.0 元 |
| 独享套餐 | SK5/HTTP | 5M | 9.0 元 |
| 特价独享（峰值档） | SK5/HTTP | 峰值 20M | 8.8 元 |
| 优质住宅独享 | SK5/HTTP | 峰值 20M | 12.8 元 |
| 特价独享 | PPTP/L2TP/SSTP | 1M | 4.6 元 |
| 优质独享 | PPTP/L2TP/SSTP | 10M | 16.6 元 |

数据来源：全网低价IP 站内奔富IP 价格表页（核对日期 2026-12-28）｜只开几个网页或单账号运营，1M 到 3M 档就够；L2TP 不走 PAC，它做成系统隧道，适合软路由。

确认 PAC 生效要看四样，四样都对上才算真的按规则分流：**生效地址、返回串、出口 IP、断线回落**。

| 验收步骤 | 怎么做 | 通过标准 |
|---|---|---|
| 生效地址 | chrome://net-internals/#proxy 或 Firefox 网络设置 | 显示的是你托管的 PAC URL |
| 返回串 | 用 Node 补齐内置函数后调用 FindProxyForURL | 内网地址、清单域名、清单外域名三类返回与预期一致 |
| 出口 IP | 打开本站 IP 综合检测中心查出口与 DNS | 出口是代理 IP，DNS 未泄漏 |
| 断线回落 | 停掉本地客户端再访问清单域名 | 请求失败而不是直连成功 |

改完 PAC 文件浏览器没变化，多半是缓存了已加载的脚本和解析结果：重启浏览器，或在 chrome://net-internals/#proxy 重新加载设置；放在服务器上的文件记得别被 CDN 长时间缓存，必要时加版本参数。Windows 的代理设置页要求 http/https 地址，长期用建议放到受控的 HTTPS 地址上。

## 官方入口与相关页面

| 用途 | 页面 |
|---|---|
| 奔富IP 价格表（独享 SK5 2.6 元/月起） | [奔富IP 价格表](https://socks5ip.com.cn/jiagebiao/benfujiasuqijiagebiaoduxiangyouxisocks5xianludizhi26yuanyue/) |
| 官方注册（邀请码 adminA1） | [奔富IP 官方注册入口](http://user.benfuip.com/main/register?aff=adminA1) |
| 使用教程（Socks5 / L2TP 提取与配置） | [奔富IP 使用教程](https://socks5ip.com.cn/guoneiip/benfuip/benfujiasuqijiaochengsocks5l2tpxieyitiqushiyongzhinanzhichir/) |
| 自测工具 | [IP 综合检测中心](https://socks5ip.com.cn/ip-check-center/) ｜ [代理线路检测](https://socks5ip.com.cn/proxy-check/) ｜ [速度实测](https://socks5ip.com.cn/speedtest/) |
| 客户端与比价 | [代理工具中心](https://socks5ip.com.cn/dailigongjuzhongxin/) ｜ [全平台价格中心](https://socks5ip.com.cn/jiagezhongxin/) ｜ [一站式注册入口](https://linkdd.cn/socks5ip) |

> 站内价＝我方优惠价，仅专属码链生效；如后台显示原价，联系客服改价即可。

## 常见问题

**Q：PAC 返回串里能不能直接写账号密码？**
不能。PAC 只认 DIRECT、PROXY、SOCKS、SOCKS5、HTTPS 加 host:port，没有账密字段。带认证的 SK5 要先在本机客户端转成无认证本地端口，再让 PAC 指向它。

**Q：PAC 文件放在本机用 file:// 路径行吗？**
Windows 的代理设置页通常要求 http/https 地址。临时测试可以用浏览器启动参数指定本地文件，长期用建议放到一个受控的 HTTPS 地址上，换网络也能访问。

**Q：改完 PAC 文件，浏览器怎么没变化？**
浏览器会缓存已加载的 PAC 和解析结果。改完重启浏览器，或在 chrome://net-internals/#proxy 重新加载设置；放在服务器上的文件别被 CDN 长时间缓存，必要时加版本参数。

**Q：PAC 能不能按进程分流，让模拟器走代理、浏览器直连？**
不能。FindProxyForURL 只拿到 URL 和主机名，看不到是哪个进程。要按进程规则分流，得用支持进程识别的客户端，或者用 L2TP 这类整机隧道。

**Q：明明配了 PAC，对方网站还是看到我的真实 IP，为什么？**
常见三种原因：域名没写进清单走了 DIRECT、返回串里有 DIRECT 兜底而客户端已停、那个程序根本不读 PAC。按四步验收逐个定位即可。
