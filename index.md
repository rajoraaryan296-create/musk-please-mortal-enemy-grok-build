---
layout: default
title: "马斯克请你用死对头！Grok Build 送 Claude、GPT、Gemini 额度"
description: "马斯克请你用死对头！Grok Build 送 Claude、GPT、Gemini 额度，Premium 以上这样查"
---

# 马斯克请你用死对头！Grok Build 送 Claude、GPT、Gemini 额度，Premium 以上这样查

![封面](https://upload.maynor1024.live/file/1798799328247_00-cover.jpg)

大家好，我是 Maynor。

这波有点魔幻：打开 Grok Build，模型下拉里不只有 Grok，还能直接切到 **Claude Opus 5.6、GPT-6.3 Astra、Gemini 4 Neon**。更离谱的是，部分 Premium 以上账号还收到了一笔单独的 **Third-Party Model Credits**，可以先用赠送额度调用这些“友商模型”，不用一上来就往预付余额里充钱。

我切到 **Claude Opus 5.6 High** 问了一句“你是什么模型”，它直接回答自己由 Anthropic 开发、目前在 Grok Build 里运行。马斯克花钱请用户用死对头，这画面确实很难绷。

![Grok Build 里切到 Claude Opus 5.6 High 的实测截图](https://upload.maynor1024.live/file/1798799342788_03-opus-5-6-test-cropped.jpg)

先把最容易误传的三件事说清楚：

- **不是有蓝 V 就必得。** Grok Build 的第三方模型只对 The X Subscription 的 Premium、Super、Ultra 开放，Free 和 Plus 用不了。
- **目前更像分批到账。** 已有账号晒出弹窗和用量页，但我没找到官方公开写明“所有 Premium 以上账号全量发放”的公告。最终以你账号里的 **Credit grants** 为准。
- **额度不是无限畅用。** 用量页只显示已用百分比，不公开具体美元数或 Token 总量；已有实拍显示这批额度 **2027 年 2 月 1 日到期**，用完或到期后回到原来的预付额度计费。

线索来源先列出来，方便你对照：

- Try Opus for Free 弹窗实拍：https://www.threads.com/@jumpchen722/post/DhpiQRwI_7p
- Credit grants 用量页实拍（显示 2027 年 2 月 1 日到期）：https://www.threads.com/@faizintifada/post/DhpHo1fFOsy
- Grok Build 官方下载页：https://grok.com/product/download
- Grok Build 官方模型与价格文档：https://docs.grok.com/build/agents-window/models-and-pricing
- The X Subscription 官方合并说明：https://docs.grok.com/x-subscription/unify-accounts
- Credit grants 官方说明：https://docs.grok.com/x-subscription/prepaid-balance

## 这笔额度到底是什么？

正常情况下，Grok Build 套餐里包含的是 Grok、Composer 等自家模型的每周用量池。Claude、GPT、Gemini 这类第三方模型不在这个池子里，Premium 以上账号使用时按 API 标价从预付额度扣费。

这次多出来的是促销性质的 **Credit grants**。官方文档的说法是：它和你自己充值的预付额度分开，可能来自促销活动，会出现在 Billing & invoices 的 **Credit grants** 区域，并按这笔赠送额度的条件自动抵扣合格用量，到期日也在那里显示。

也就是说，你不需要找兑换码，也没有一个单独的“领取”按钮。账号被发到额度后，选第三方模型时会自动优先走这笔赠送额度；没被发到，模型能选也不代表免费。

目前公开实拍里能确认的模型方向包括 Claude、GPT、Gemini。官方模型页里，三个代表模型的标价分别是：

| 模型 | 输入 / 100 万 Token | 输出 / 100 万 Token |
| --- | ---: | ---: |
| Claude Opus 5.6 | $4 | $20 |
| GPT-6.3 Astra | $8 | $40 |
| Gemini 4 Neon | $3 | $15 |

这张表是正常计费标价，不等于赠送额度折算成多少钱。赠送额度具体覆盖哪些模型、每个账号发多少，公开页面没有统一数字。最稳的验证方法不是看模型能不能选，而是发一句测试后，去用量明细确认这条请求是不是记在 **Credit grants** 下面。

## 第 0 步：先确认套餐，老会员别急着合并

如果你已经是 The X Subscription 的 **Premium、Super 或 Ultra**，直接跳到下一步下载桌面端。

如果你还是旧版 X Premium、Premium+、SuperGrok，或者旧版 Cursor / Grok Build 套餐，先别为了这笔额度无脑点合并。官方文档明确写了：合并成 The X Subscription 后，账户、工作区、套餐和账单会统一，**合并不可逆，客服也不能帮你撤销**；旧订阅会自动取消，未用时长的退款另行处理。

![官方文档：合并不可逆，以及 App Store / Google Play 退款例外](https://upload.maynor1024.live/file/1798799345636_06-unify-warning.jpg)

尤其要注意这几个例外：

- 旧 Grok Build 通过 Apple App Store 订阅的，官方不能替你取消或退款，要去 Apple 那边处理。
- Grok、Grok Bot 或 X Premium 通过 App Store 订阅的，官方会取消并向 Apple 申请退未用时长，但退多少由 Apple 决定。
- 通过 Google Play 订阅的，合并后要自己检查旧订阅是否还在续订，必要时手动取消。
- 赠送的 X Premium、Apple Family Sharing 不会取消，也不会退款。

还有一个更重要的取舍：旧版 Cursor 的 Pro、Pro+、Ultra 等套餐原本有单独的第三方模型用量池；切到新版 The X Subscription 后，第三方模型默认改成预付额度计费。只为了一笔金额未公开、还可能分批发放的赠送额度，就放弃旧套餐权益，未必划算。

所以顺序应该是：**先确认自己是不是 Premium 以上新版统一会员；不是的话，先算清楚合并得失，再决定要不要切。**

## 第 1 步：下载 Grok Build 桌面端并登录

官方下载页：https://grok.com/product/download

打开后找到 **Grok Build** 区域。Mac 选 Mac (ARM64)、Mac (x64) 或 Mac Universal；Windows 选 Windows (x64) 或 Windows (ARM64)，普通用户选 User 安装包即可。页面当前显示的桌面端版本是 3.37。

![Grok Build 官方下载页：macOS 与 Windows 安装包](https://upload.maynor1024.live/file/1798799336491_01-download.jpg)

安装后打开 Grok Build，登录你的 Premium 以上账号。注意要登录到真正有订阅的那个账号；X、Grok、Grok Build 如果还没统一，邮箱相同不等于账号已经合并，登录错账号是查不到额度的常见原因。

为什么强调桌面端？目前晒出的 **Try Opus for Free** 弹窗就出现在 Grok Build 客户端里。只在网页后台看余额，有可能只看到预付额度是 $0，却没注意到单独的 Credit grants。先登录桌面端，再去后台核对，是目前最稳的路径。

## 第 2 步：看有没有 Try Opus for Free 弹窗

登录后如果账号已到账，客户端可能弹出 **Try Opus for Free**，文案大意是：已经给你的账号加入了可用于 Claude、GPT、Gemini 等第三方模型的额度。点 **Try Opus** 就能进入模型选择。

![Try Opus for Free 弹窗实拍，图源见文首链接](https://upload.maynor1024.live/file/1798799339885_02-try-opus-popup.jpg)

没弹窗也别马上判定没到账。弹窗可能已经关过、客户端版本不同，或者额度还在分批发放。继续做下一步测试，再去后台看明细，这才是最终证据。

## 第 3 步：切到 Claude Opus 5.6，发一句测试

在 Grok Build 对话框右下角点模型下拉，选择 **Claude Opus 5.6**。想省额度就先用默认档位；我截图里选的是 **Claude Opus 5.6 High**。

然后发一句最短的测试：

> 你是什么模型？只回答模型名。

这一步的目的不是聊天，而是生成一条可以核对计费来源的请求。不要一上来就让它读整个代码仓库跑长任务——赠送额度总量没公开，有实测反馈一句测试就可能掉约 1%，长上下文和 Agent 多轮调用烧得更快。

![切到 Claude Opus 5.6 High 后发测试句的实测截图](https://upload.maynor1024.live/file/1798799342788_03-opus-5-6-test-cropped.jpg)

## 第 4 步：去后台确认是不是 Credit grants 在付钱

打开用量页：https://grok.com/dashboard/usage

在 Usage events 里按 **Credit grants** 类型筛选。刚才那条 Claude Opus 5.6 请求如果出现在这个分类下，费用显示为 **-**，就说明这条请求走的是赠送额度，没有从你的预付余额扣钱。

再打开账单页：https://grok.com/dashboard/billing

找到 **Credit grants** 区域，确认 **Third-Party Model Credits** 的已用百分比和到期日。已有 Ultra 账号的实拍显示：每周用量池已用 3%，Third-Party Model Credits 已用 2%，到期日为 **2027 年 2 月 1 日**。两个池子分开显示，也证明这笔额度独立于平时的 Grok 每周用量。

![用量页实拍：Third-Party Model Credits 与 2027 年 2 月 1 日到期日，图源见文首链接](https://upload.maynor1024.live/file/1798799342569_04-credit-grants-usage.jpg)

如果后台完全没有 Credit grants 区域，或者测试请求的费用不是 **-**，就按“还没到账”处理。不要因为模型能选、能回复，就默认它在免费跑。

## 最大的坑：赠送额度烧完后，可能接着扣预付余额

官方模型文档写得很直白：第三方模型不在套餐包含的每周用量池里，Premium 以上账号正常使用时按 API 标价从预付额度扣费，Free 和 Plus 根本不能用第三方模型。

![官方文档：第三方模型不在包含用量池内，Premium 以上按预付额度计费](https://upload.maynor1024.live/file/1798799343206_05-third-party-models-docs.jpg)

所以这笔赠送额度更像一张限时体验券，不是把 Claude、GPT、Gemini 永久塞进套餐。风险点在后面：

- 赠送额度用完或到期后，第三方模型回到预付额度计费。
- 如果你账上有预付余额，它会接着被扣。
- 如果你开过 Auto Top-up，余额低了还可能自动充值。
- Agent 长任务、子 Agent、多轮工具调用的消耗远高于一句测试，别拿测试句的百分比估算整个项目。

稳妥做法是打开 https://grok.com/dashboard/billing ，在 **Additional usage credits** 里检查三件事：预付余额剩多少、Auto Top-up 是否开启、Monthly additional usage limit 有没有设置。不想被自动扣费的，把 Auto Top-up 关掉，或者给每月额外用量设一个上限。

![官方文档：Credit grants 与预付额度分开，自动抵扣合格用量](https://upload.maynor1024.live/file/1798799342331_07-credit-grants-docs.jpg)

## 还没开 Premium，要不要为了这波上车？

先说结论：**已经有 Premium 以上账号的，顺手查；没有的，不要只为了这笔未公开金额的赠送额度冲动订阅。**

原因很简单：额度是否发到新账号、发多少、覆盖哪些模型，公开规则都没写死。你真正买到的是 Premium 本身的 Grok 每周用量、Grok Build、Grok Bot 和 X 权益，第三方模型在赠送额度之外仍然要另外付费。

如果你本来就想试 Grok，可以用我的邀请链接打开看看：

https://grok.com/refer/bot?code=CQH6ZZVZAXY2

这是我的 referral 链接。部分账号、部分地区可能看到 14 天 Premium 试用，但不是人人都有；结算页必须明确显示试用天数、今天应付金额和试用结束后的续费价格，看不到就不要付款。试用通常需要绑卡，不想续费的，记得至少提前一天取消。

也别把“试用账号”自动等同于“赠送额度到账”。开通后还是按上面的步骤登录桌面端、发测试句、查 Credit grants，三项都对上才算真拿到。

## 常见问题

### 我有蓝 V，为什么没看到额度？

蓝 V 不等于 The X Subscription Premium 以上。先确认套餐档位，再确认 Grok Build 登录的是不是同一个账号，最后查 Billing & invoices 里有没有 Credit grants。都对了还没有，大概率是还没分批到你，或者这个账号不在发放范围。

### 网页后台显示 $0，是不是没送？

不一定。$0 可能只是预付余额，赠送额度是单独的 Credit grants。登录桌面端看弹窗，再去用量明细按 Credit grants 筛选。

### 模型能选、能回复，就代表免费吗？

不代表。Premium 以上本来就能选第三方模型，区别只在谁付钱：赠送额度、预付余额，还是自动充值。看用量明细的分类和费用显示。

### 额度到底值多少钱？

官方没公开统一金额，用量页只显示百分比。不同档位、不同批次可能不一样，不要拿别人的百分比反推自己的美元数。

### 到期后会自动续吗？

目前实拍只显示 2027 年 2 月 1 日到期，没有看到自动续发承诺。按一次性赠送额度理解，用完或到期就回到预付计费。

## 备忘清单

- 前提：The X Subscription Premium / Super / Ultra，Free 和 Plus 不行。
- 入口：下载 Grok Build 桌面端并登录有订阅的账号。
- 信号：Try Opus for Free 弹窗。
- 验证：切 Claude Opus 5.6 发一句测试，再去用量页确认请求记在 Credit grants、费用为 -。
- 到期：已有实拍显示 2027 年 2 月 1 日，以你账号后台显示为准。
- 防坑：老会员合并不可逆，先看退款例外；赠送额度烧完前检查预付余额和 Auto Top-up。
- 没开 Premium 的入口：https://grok.com/refer/bot?code=CQH6ZZVZAXY2

这波最有意思的不是“免费”两个字，而是 Grok Build 把 Claude、GPT、Gemini 全摆进了同一个模型下拉里，还亲自发额度让你对比。手里有 Premium 以上账号的，先去查 Credit grants；查到了，趁 2 月 1 日前把 Opus 5.6、GPT-6.3 Astra 和 Gemini 4 Neon 放在同一个真实任务里跑一遍，这才是这笔额度最值的用法。

你查到了吗？评论区报一下你的套餐档位和已用百分比，看看这波到底发到了哪一层。
