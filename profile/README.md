# 搬瓦工退款和续费：30天退款条件、操作步骤，续费会不会涨价

**搬瓦工退款要同时满足 6 个条件：新订单、下单不超过 30 天、当月流量用了不到 10%、IP 没上过黑名单等；退的是整个账户从开户起付过的钱，账户下所有 VPS 也会一起取消、数据全删。** 续费不会自动扣款，续费日前 7 天出账单、自己去付；我们的测试机年付 $49.99，客户区显示的续费金额也是 $49.99。还没买的，[40G CN2 GIA-E](https://www.bwg-cn88.com/9.html?f=gh-refund)（$89.99/季）按季付，不想续了关掉续费就行。

**目录**：[**在售套餐和价格**](#在售套餐季付月付都有不想续就关掉续费) · [退款的 6 个条件](#搬瓦工退款的-6-个条件少一条都退不了) · [条款出处](#条款出处每条规则在原文哪一段) · [退了会怎样](#退款以后会怎样退整个账户删全部数据) · [搬瓦工怎么退款](#搬瓦工怎么退款对照条件后三步) · [搬瓦工续费](#搬瓦工续费不自动扣款账单出来-7-天内付) · [续费会不会涨价](#续费会不会涨价以-next-renewal-的金额为准) · [取消服务](#不想用了关掉续费到期自动取消) · [常见问题](#常见问题)

## 在售套餐：季付、月付都有，不想续就关掉续费

> [!TIP]
> **拿不准就选线路优先的 40G CN2 GIA-E：CN2 GIA 线路，晚高峰也稳，多个机房能免费换；按季付，一次只付 $89.99。** 价格优先选 40G KVM PROMO（年付 $99.99）；配置优先选 80G KVM PROMO（4 GB 内存，月付 $19.99，不续即停）。

<!-- 推荐套餐三张卡：由 businesses/bwg/github/cards.py 生成，改内容改 cards.json -->
<table>
<thead>
<tr><th width="400" align="center">价格优先</th><th width="400" align="center">⭐ 线路优先 · 推荐</th><th width="400" align="center">配置优先</th></tr>
</thead>
<tbody>
<tr><td align="center">40G KVM PROMO</td><td align="center"><b>40G CN2 GIA-E</b></td><td align="center">80G KVM PROMO</td></tr>
<tr><td align="center">$52.99&nbsp;/&nbsp;半年</td><td align="center"><b>$89.99&nbsp;/&nbsp;季</b></td><td align="center">$19.99&nbsp;/&nbsp;月</td></tr>
<tr><td align="center">2 GB 内存 · 40 GB 硬盘</td><td align="center"><b>2 GB 内存 · 40 GB 硬盘</b></td><td align="center">4 GB 内存 · 80 GB 硬盘</td></tr>
<tr><td align="center">普通线路 · 2 TB/月</td><td align="center"><b>CN2 GIA 线路 · 2000 GB/月</b></td><td align="center">普通线路 · 3 TB/月</td></tr>
<tr><td align="center">年付 $99.99，月均 8.3 美元</td><td align="center"><b>晚高峰也稳，可免费换机房</b></td><td align="center">月付 $19.99，不续即停</td></tr>
<tr><td align="center"><a href="https://www.bwg-cn88.com/24.html?f=gh-refund">查看购买页</a></td><td align="center"><b><a href="https://www.bwg-cn88.com/9.html?f=gh-refund">👉 查看购买页</a></b></td><td align="center"><a href="https://www.bwg-cn88.com/25.html?f=gh-refund">查看购买页</a></td></tr>
</tbody>
</table>

价格和库存以购买页为准。要更大的配置，看[全部在售方案](https://www.bwg-cn88.com/all.html?f=gh-refund)。下单前想好付款周期：退款只限新订单 30 天内，续费产生的订单不能退。

## 搬瓦工退款的 6 个条件：少一条都退不了

**6 个条件要同时满足；最容易卡住的是流量和 IP：当月流量用到套餐的 10% 就不能退，IP 上过任何黑名单或封锁名单也不能退。**

<table>
<thead>
<tr><th width="534" align="left">条件</th><th width="323" align="left">自己怎么查</th><th width="346" align="left">常见的卡住情况</th></tr>
</thead>
<tbody>
<tr><td align="left">1. 新订单，下单不超过 30 天</td><td align="left">客户区 Services 的 Created 一格</td><td align="left">续费产生的订单不算新订单</td></tr>
<tr><td align="left">2. 账户没有欠费，没有违反服务条款</td><td align="left">Billing 里没有 Unpaid 的账单</td><td align="left">续费账单出来了还没付</td></tr>
<tr><td align="left">3. 从没有过拒付或 PayPal 争议</td><td align="left">回想以前每一笔付款</td><td align="left">以前为了要钱发起过争议</td></tr>
<tr><td align="left">4. IP 不在任何黑名单、封锁名单上，也没因此被换过 IP</td><td align="left">用公开的黑名单查询网站查一下</td><td align="left">国内访问不了的 IP，条款没单独说明</td></tr>
<tr><td align="left">5. 当月流量用了不到套餐的 10%</td><td align="left">KiwiVM 主页面的本月流量</td><td align="left">每月 2 TB 的套餐，用到约 200 GB</td></tr>
<tr><td align="left">6. 退款次数不算过多</td><td align="left">近期在同一账户、关联账户退过几次</td><td align="left">反复买了又退</td></tr>
</tbody>
</table>

这 6 条都出自服务条款的 Cancellations and Refunds 一节，逐条的原文位置见下一节；每条的客户区截图和解释，见[搬瓦工退款与续费教程](https://www.bwhguide.com/tutorials/refund-renewal/?f=gh-refund)。

## 条款出处：每条规则在原文哪一段

**这里写的每条规则，都能在搬瓦工的服务条款（Terms of Service）、知识库 4 篇文章和客户区页面上找到原文；逐条的出处整理成了一个仓库，方便自己核对。**

**[bandwagonhost-refund-terms](https://github.com/bandwagonhost-refund/bandwagonhost-refund-terms)**：一张 28 条的对照表（规则、原文位置、我们的说明），同样内容的 `terms.csv`，和 4 张客户区截图（主机名、IP、发票号、日期已打码）。每条写了在原文哪一节、第几项，和一个能在原文里搜到的词。

<table>
<thead>
<tr><th width="459" align="left">原文</th><th width="413" align="left">讲了什么</th><th width="135" align="center">对照表里的条目</th></tr>
</thead>
<tbody>
<tr><td align="left">服务条款 · Cancellations and Refunds</td><td align="left">退款 6 个条件、退了会怎样、原路退回</td><td align="center">1–10、16</td></tr>
<tr><td align="left">服务条款 · Blacklists</td><td align="left">IP 上黑名单不退款，也暂时不能迁移机房</td><td align="center">12–13</td></tr>
<tr><td align="left">服务条款 · Chargebacks and Paypal Disputes</td><td align="left">拒付和争议：暂停所有服务，按小时收费</td><td align="center">14–15</td></tr>
<tr><td align="left">服务条款 · Accounts、Limitation of Liability</td><td align="left">买卖来的账户不退款；SLA 补偿不算退款</td><td align="center">17–18</td></tr>
<tr><td align="left">知识库第 4 篇</td><td align="left">退款地址 refund.php</td><td align="center">11</td></tr>
<tr><td align="left">知识库第 16 篇</td><td align="left">随时取消，不付账单自动取消</td><td align="center">19</td></tr>
<tr><td align="left">知识库第 21 篇</td><td align="left">不自动扣款、提前 7 天出账单、7 天没付暂停</td><td align="center">20–25</td></tr>
<tr><td align="left">知识库第 22 篇</td><td align="left">改付款周期</td><td align="center">26</td></tr>
<tr><td align="left">客户区 Billing 页、升级确认页</td><td align="left">充值不退；循环折扣续费也有效</td><td align="center">27–28</td></tr>
</tbody>
</table>

服务条款页面上写的最后修改是 2025 年。知识库在主站 bandwagonhost.com 顶部的 Knowledgebase 菜单里。

## 退款以后会怎样：退整个账户，删全部数据

**退款按账户算，不按单台 VPS 算：退的是开户以来付过的全部钱，同时账户下所有服务立刻终止，数据、快照、备份立刻删除、不能恢复。**

<table>
<thead>
<tr><th width="252" align="left">会发生什么</th><th width="793" align="left">具体说明</th></tr>
</thead>
<tbody>
<tr><td align="left">退多少</td><td align="left">开户以来付过的钱全额退回；付费换 IP 的钱不退</td></tr>
<tr><td align="left">退到哪</td><td align="left">原路退回，用什么付的就退回到哪里</td></tr>
<tr><td align="left">服务</td><td align="left">账户下所有服务立刻终止，不只是想退的那一台</td></tr>
<tr><td align="left">数据</td><td align="left">数据、快照和备份立刻删除，不能恢复</td></tr>
<tr><td align="left">只想退其中一台</td><td align="left">先在客户区提交工单问清楚，不要直接打开退款地址</td></tr>
</tbody>
</table>

## 搬瓦工怎么退款：对照条件后三步

**退款没有表单要填：对照完 6 个条件、下载好要留的数据，登录客户区后打开退款地址，系统会替你向账单部门提交申请。**

1. **对照条件**：上面 6 条逐条看一遍，尤其是流量和 IP 两条。
2. **下载数据**：要留的文件、数据库下载到自己电脑；快照和备份会一起删除，不能当退路。
3. **打开退款地址**：在已经登录客户区的浏览器里打开 `bandwagonhost.com/refund.php`，系统替你提交申请。

<img src="images/refund-3-steps.svg" alt="搬瓦工怎么退款三步：对照 6 个条件，下载要留的数据，登录客户区后打开 refund.php；结果是开户以来的钱原路退回，账户下所有服务终止、数据删除" width="100%">

*图：退款的三步，和符合条件后的结果。*

知识库没写打开地址后页面上还要不要再确认，也没写多久处理完；还没想好，就不要打开这个地址。

> [!WARNING]
> 不要用 PayPal 争议或信用卡拒付来要钱：按服务条款，你名下所有账户的服务会立刻暂停，处理争议的时间按每小时 40 美元收费（15 分钟一计），付清之前不恢复。

## 搬瓦工续费：不自动扣款，账单出来 7 天内付

**搬瓦工从不自动扣款：续费开着时，续费日前 7 天出账单并发邮件，账户有余额会自动抵；余额不够就自己去付，账单出来超过 7 天没付，服务会被暂停。**

<img src="images/renewal-timeline.svg" alt="搬瓦工续费时间线：续费日前 7 天出账单，7 天内自己付，超过 7 天没付服务暂停；续费被关掉的不出账单，到续费日当天取消" width="100%">

*图：续费账单从出来到暂停的时间线，和续费被关掉的情况。*

<table>
<thead>
<tr><th width="187" align="left">你想做的</th><th width="449" align="left">在哪做</th><th width="373" align="left">要注意</th></tr>
</thead>
<tbody>
<tr><td align="left">看下次续费日和金额</td><td align="left">客户区 Services 的 Next Renewal 一格</td><td align="left">往前推 7 天就是出账单的日子</td></tr>
<tr><td align="left">付续费账单</td><td align="left">客户区 Billing，点账单右侧的 View</td><td align="left">状态变成 Paid 才算续上</td></tr>
<tr><td align="left">怕到时忘了付</td><td align="left">Billing 页上方的 Add funds to account</td><td align="left">充值的钱不退，只能用 PayPal 和信用卡</td></tr>
<tr><td align="left">换付款周期</td><td align="left">Services 齿轮菜单里的 Change billing cycle</td><td align="left">已经出了续费账单的，先付清才能改</td></tr>
</tbody>
</table>

续费账单的付款方式和下单时一样：PayPal、信用卡（Stripe）、银联、支付宝，没有微信支付。搬瓦工不能提前续费，想提前准备只能先充值。每一步的截图见[搬瓦工续费教程](https://www.bwhguide.com/tutorials/renewal/?f=gh-refund)。

## 续费会不会涨价：以 Next Renewal 的金额为准

**服务条款和知识库都没写续费会调价，也没写永远不变；每台的续费金额就写在客户区 Services 的 Next Renewal 一格。我们的测试机年付 $49.99，那一格显示的续费金额也是 $49.99。**

<table>
<thead>
<tr><th width="390" align="left">情况</th><th width="640" align="left">续费按多少</th></tr>
</thead>
<tbody>
<tr><td align="left">照常续费</td><td align="left">Next Renewal 上写的金额；测试机和下单价一样</td></tr>
<tr><td align="left">下单时用了循环折扣的优惠码</td><td align="left">折扣继续用在以后的续费上，客户区升级页写明了</td></tr>
<tr><td align="left">改了付款周期</td><td align="left">从下一张账单起，按新周期的价格</td></tr>
<tr><td align="left">升级了套餐</td><td align="left">按新套餐的续费价，升级前的确认页上写着</td></tr>
</tbody>
</table>

续费账单在续费日前 7 天就出来了，账单上的金额就是这次要付的数，付之前看一眼。

## 不想用了：关掉续费，到期自动取消

**取消服务不用申请：在客户区关掉续费，或者干脆不付续费账单，到期自动取消，不会被催收；取消只是不再续费，钱要回来得另外符合退款条件。**

关续费的位置：客户区 Services → VPS 右侧的齿轮 → Manage renewal → 把 Renewal Invoices 拨到 OFF → Save changes。

- 关掉以后不再出账单、不再提醒，到续费日当天服务取消，数据全部删除、不能恢复。
- 后悔了，到期之前在服务列表点 Restore；没有这个链接就提交工单。弹窗上也写了：这项服务已经有未付账单时，可能没法再打开。
- 弹窗的截图在仓库的 `screenshots/renewal-switch-dialog.png`。

## 常见问题

### 搬瓦工可以退款吗？

**可以，但只限新订单、下单 30 天内，而且 6 个条件要全满足。** 续费产生的订单、流量用到 10% 以上的、IP 上过黑名单的都不能退，完整条件见[退款的 6 个条件](#搬瓦工退款的-6-个条件少一条都退不了)。

### 买了不到 30 天，IP 在国内访问不了，能退款吗？

**按条款很可能不行。** 退款条件第 4 条写的是 IP 不能在任何黑名单或封锁名单上，Blacklists 一节也写明 IP 上黑名单不退款。可以考虑迁移机房或者付费换 IP。

### 能只退其中一台 VPS 吗？

**条款里的退款是按账户算的。** 符合条件时，账户下所有服务都会终止；只想退一台，先提交工单问清楚。

### 搬瓦工会自动续费扣钱吗？

**不会。** 搬瓦工不保存付款信息，所有付款都要自己发起；只有账户里有余额时，续费账单会自动用余额付掉。

### 搬瓦工可以提前续费吗？

**不能。** 知识库写明不提供提前续费；要出远门，就先在 Billing 页给账户充值，以后的续费账单会自动用余额付。

### 续费账单没付会怎样？

**账单出来超过 7 天还没付，服务会被暂停。** 付清以后还是暂停状态的，提交工单。暂停以后多久删数据，知识库没写，不要拖。

### 账户是从别人手里买的，能退款吗？

**不能。** 服务条款不允许转让、买卖账户，这类账户会被终止，而且不退款。

回到[在售套餐和价格](#在售套餐季付月付都有不想续就关掉续费)。
