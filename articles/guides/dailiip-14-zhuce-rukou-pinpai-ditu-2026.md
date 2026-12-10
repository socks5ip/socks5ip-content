---
title: "天行系、优众系、奔富系：14 个注册入口的地图（2026）"
description: "天行系 5 家（天行、沧海、天机、光子、百兆王）、优众系 2 家（优众、极驰云）、奔富系 4 家（奔富、光梭、烽迅、蛟龙），另有 JiuIP、鲸云、酷熊 3 条独立线路。本文按线路来源归堆，给出 14 个专属码与注册参数落点、价表与教程入口，附注册前要核的四列，核对 2026-12-10。"
date: 2026-12-10
tags: [代理IP, 品牌族, 注册入口, 专属码, 天行系, 优众系, 奔富系]
canonical: https://socks5ip.com.cn/zuixinzixun/zonghejiaocheng/dailiip-zhizhan-zipingpai-rukou-ditu-2026
---

# 天行系、优众系、奔富系：14 个注册入口的地图（2026）

同一条住宅线路池，卖出来是三个名字完全不同的站——这不是巧合，是分销。

**注册、售后和折扣都落在主站后台，子品牌页面通常只摆套餐**。所以看这张地图只需要一件事：把 14 个入口按线路来源归成三堆加三条独立线，再逐个核对专属码落在网址的哪个参数上。归属猜错，码就填错，最后实付与页面价对不上。

## 归堆结果：3 系 + 3 条独立线

| 体系 | 我方有正式入口的平台 | 入口特征 |
|---|---|---|
| 天行系 | 天行IP、沧海IP、天机IP、光子IP、百兆王 | 主站注册，子品牌同资源口径 |
| 优众系 | 优众IP、极驰云IP | 推广码写在链接里，金币分池 |
| 奔富系 | 奔富IP、光梭IP、烽迅IP、蛟龙IP | 三类线路同一价梯，售后回主站 |
| 独立线路 | JiuIP、鲸云IP、酷熊IP | 不挂靠任何主站，直接选线路 |

这张表只列**我方有正式专属码链**的平台。没有合作链接的品牌不写进来——不是不能用，而是不把别人的码当成我方的价。

## 为什么按线路来源归堆，不按名字猜

子品牌共用线路池，是这类平台最常见的组织方式：主站管账号、结算和售后，子品牌管投放和套餐展示。

由此带出三个判断：

- **注册都在主站落账**：从子品牌页进去，最后仍落回同一个账号体系，所以「换个子品牌再注册一次」不会多拿一份资源；
- **折扣由链接参数决定**：同一档位，带专属码的链接和不带的链接，实付能差出一截；
- **售后不分家**：线路出问题回主站账户中心找客服，去子品牌页面找不到人工入口。

反过来说，名字像一家的不一定同源，名字完全不像的反而可能同源。判据只能看两处：注册域名落到哪个后台、线路池是否共用。

## 天行系：五个入口，码落在三种位置

天行代理服务平台是主站，沧海、天机、光子、百兆王在公开介绍里都归这一系。**专属码的落点有三种：路径里、`invitation` 参数里、`code` 参数里**，复制链接时别手工截断。

| 平台 | 专属码 | 参数落点 | 备注 |
|---|---|---|---|
| 天行IP | tianxingA0 | 路径段 + `p` 参数 | 脚本访问会返回验证跳转，浏览器打开正常 |
| 沧海IP | YAXI | `invitation` + `shareid` | 只能 http + www，https 连不上 |
| 天机IP | adminA0 | `invitation` + `shareid` | 与天行同为静态线为主 |
| 光子IP | adminA1 | `invitation` + `shareid` | 八档，B/G/H 只有月卡 |
| 百兆王 | 35ef60024d076d72 | `code` 参数 | 只支持 http |

选档时别只看月费：长效静态偏商家后台、ERP 这类固定出口；住宅 N 偏家庭线路；软路由档走 L2TP。五家价表入口不同，比价方式一致——先按协议筛，再按带宽和切换次数收敛。

## 优众系：两家都走金币，池子要分开看

优众与极驰云都把优惠写进链接参数，注册页若出现推广码栏，核对自动带入的值即可。

真正容易错的是充值：两家都采用金币扣费，**给哪一类余额充值，哪一类才能下单**，SK5/HTTP 与 L2TP 的池子分开。充错池的表现是「余额明明够，却买不了目标档」。正确顺序是三步：从专属链接进、注册后核对推广码栏、充值前看清当前有几个池。

## 奔富系：四个入口同价梯，售后都回主站

奔富是主站，光梭、烽迅、蛟龙另有正式入口。线路可粗分三类：机房、家庭住宅、散段住宅，真正要比的是**同一协议、同一带宽下的月费**，跨协议看数字会得出反的结论。

参数落点也各不相同：奔富用 `aff`，光梭用 `invitation`，烽迅和蛟龙用 `p` 或 `code`。买完之后的售后统一回主站账户中心，不需要再去子品牌页面找。

## 独立线路：三条线直接选线路本身

JiuIP、鲸云、酷熊不挂靠前面几个主站，选它们就是选线路本身。

- **JiuIP**：阿里云、天翼云、移动云偏静态，家庭住宅偏动态，码在 `p` 参数；
- **鲸云IP**：官网与控制台是两个域名，产品说明看官网、注册购买去控制台，码在 `i` 参数；
- **酷熊IP**：走住宅线路，邀请码在 `promoteCode` 参数，注册页那一栏可能是只读的，值来自网址。

三家都建议先用小档跑一次真实业务，别只看带宽数字。

## 官方入口与相关页面

表里 14 行，价格表与教程都是站内页，注册一律走带专属码的链接；**自测统一用 [IP 综合检测中心](https://socks5ip.com.cn/ip-check-center/)，线路握手用 [代理线路可用性检测](https://socks5ip.com.cn/proxy-check/)**。

| 平台 | 价格表 | 使用教程 | 官方注册（专属码） |
|---|---|---|---|
| 天行IP | [价格表](https://socks5ip.com.cn/guoneiip/tianxingipjiagebiao/) | [教程](https://socks5ip.com.cn/guoneiip/tianxingipjiaocheng/) | [tianxingA0](http://www.tianxingip.com/proxy/index/index/code/tianxingA0/p/2242.html) |
| 沧海IP | [价格表](https://socks5ip.com.cn/guoneiip/canghaiipjiagebiaoji/) | [教程](https://socks5ip.com.cn/guoneiip/canghaiipsocks5l2tpt/) | [YAXI](http://www.canghaiip.com/#/register?invitation=YAXI&shareid=913) |
| 天机IP | [价格表](https://socks5ip.com.cn/guoneiip/tianjiipjiagebiao/) | [教程](https://socks5ip.com.cn/guoneiip/tianjiipsocks5tiquji/) | [adminA0](http://www.tianjiip.com/#/register?invitation=adminA0&shareid=62) |
| 光子IP | [价格表](https://socks5ip.com.cn/jiagebiao/guangziipsocks5daili/) | [教程](https://socks5ip.com.cn/guoneiip/guangziipsocks5l2tpd/) | [adminA1](http://www.gzsk5.com/#/register?invitation=adminA1&shareid=231) |
| 百兆王 | [价格表](https://socks5ip.com.cn/guoneiip/baizhaowang/baizhaowang-jiagebiao-zhuce-2026/) | [教程](https://socks5ip.com.cn/guoneiip/baizhaowangdiannao/) | [35ef6002…](http://www.baizhaowang.com/?code=35ef60024d076d72) |
| 优众IP | [价格表](https://socks5ip.com.cn/guoneiip/youzhongsk5l2tp/) | [教程](https://socks5ip.com.cn/guoneiip/youzhongsocks5dailii/) | [8F6A590B…](https://sk5ip.cn/views/login.html#?promotionCode=8F6A590B1DFB4F4C99D8E775B8AC51DC) |
| 极驰云IP | [价格表](https://socks5ip.com.cn/guoneiip/jichiyunip/jichiyunip-jiagebiao-2026/) | [教程](https://socks5ip.com.cn/guoneiip/jichiyunip/jichiyunip-zhuce-peizhi-jiaocheng/) | [D06B9941…](https://www.jichiy.com/views/login.html#?promotionCode=D06B99413C764A8B8DB7EBFC901A5C85) |
| 奔富IP | [价格表](https://socks5ip.com.cn/jiagebiao/benfujiasuqijiagebiaoduxiangyouxisocks5xianludizhi26yuanyue/) | [教程](https://socks5ip.com.cn/guoneiip/benfuip/benfujiasuqijiaochengsocks5l2tpxieyitiqushiyongzhinanzhichir/) | [adminA1](https://user.benfuip.com/main/register?aff=adminA1) |
| 光梭IP | [价格表](https://socks5ip.com.cn/guoneiip/guangsuoipjiagebiao/) | [教程](https://socks5ip.com.cn/guoneiip/guangsuoipgoumaijiaocheng/) | [adminA8](https://guangsuoip.com/user/login?p=guangsuoip&code=adminA8) |
| 烽迅IP | [价格表](https://socks5ip.com.cn/guoneiip/fengxunipjiagebiao/) | [教程](https://socks5ip.com.cn/guoneiip/fengxunipjiaocheng/) | [adminA1](https://www.fengxunip.com/user/login?p=adminA1) |
| 蛟龙IP | [价格表](https://socks5ip.com.cn/guoneiip/jiaolongipjiagebiao/) | [教程](https://socks5ip.com.cn/guoneiip/jiaolongipgoumaijiaocheng/) | [adminA1](https://jiaolongip.com/user/login?p=adminA1&code=adminA1) |
| JiuIP | [价格表](https://socks5ip.com.cn/guoneiip/jiuipjiagebiao/) | [教程](https://socks5ip.com.cn/guoneiip/jiuipshiyongjiaocheng/) | [adminA0](https://jiuip.com/#/r?p=adminA0) |
| 鲸云IP | [价格表](https://socks5ip.com.cn/jiagebiao/jingyunjiagebiao/) | [教程](https://socks5ip.com.cn/jiaochengzhongxin/jingyunjiaocheng/) | [degj](https://console.51tcp.com/auth/register?i=degj) |
| 酷熊IP | [价格表](https://socks5ip.com.cn/guoneiip/kuxiongip/kuxiongip-jiage/) | [教程](https://socks5ip.com.cn/guoneiip/kuxiongip/kuxiongip-jiaocheng/) | [l9avX8dG](https://user.kuxiongip.com/register?promoteCode=l9avX8dG) |

共用页：[全平台价格中心](https://socks5ip.com.cn/jiagezhongxin/)｜[代理工具中心](https://socks5ip.com.cn/dailigongjuzhongxin/)｜[聚合注册入口](https://linkdd.cn/socks5ip)｜[带宽速度实测](https://socks5ip.com.cn/speedtest/)

## 注册前核四列，别核四遍价格

照着「体系—平台—专属码—参数落点」四列核一遍，能避开大多数填错码与进错站的情况。

| 核对项 | 怎么核 | 不对的信号 |
|---|---|---|
| 体系 | 该平台归在哪一系 | 名字像但注册域名落在别家后台 |
| 专属码 | 与我方口径逐字一致 | 注册页码栏是空的，或与链接不一致 |
| 参数落点 | 码在路径还是 `invitation`/`code`/`aff` | 链接被截断，码丢了后半段 |
| 实际价 | 下单页金额与站内价是否一致 | 实付高于页面价 ⇒ 找客服免费改价 |

口径说明：**站内价＝我方优惠价，只通过专属码链生效**；实付与页面不符，联系客服改价即可；**已注册过的账号不要重复开号**，先带着注册手机号问改价。价格如有调整，以平台后台实时显示为准。

## 常见问题

**Q：从子品牌页面注册，和从主站注册有区别吗？**
账号体系和售后都落在主站，区别只在链接带的码。所以认准带专属码的链接，比认页面长相重要。

**Q：同一个平台能注册两次拿两份优惠吗？**
不建议。已注册的账号重复开号通常拿不到叠加优惠，反而多出一个要维护的账号；带着原账号找客服改价更省事。

**Q：沧海、光子、百兆王为什么只能用 http 链接？**
实测这几家的 443 端口连不上或 TLS 握手被拒，https 会变成死链。http ＋ www 的写法是唯一能打开的形态，不是笔误。

**Q：优众和极驰云的金币可以混用吗？**
不行。SK5/HTTP 与 L2TP 分属不同金币池，给哪一类充值，哪一类才能下单；充错池的表现是余额够却买不了目标档。

**Q：酷熊的邀请码填在哪里？**
在网址的 `promoteCode` 参数里，注册页那一栏通常只读，值由链接带入；手工填到别的输入框不会生效。

> 数据来源：全网低价IP 专属码链核对（14 家）｜核对日期 2026-12-10｜价格与折扣以平台后台实时显示为准。
