# 用 AI 跑通销售工作流之后，我才看懂 CRM 和 Ontology 原来是一件事

> 原链: https://mp.weixin.qq.com/s?__biz=Mzg2NDA3NTExMA==&mid=2247487843&idx=1&sn=1568bf530793d3c120d22f4d0379974b  
> 来源: 公众号 · 归档自 EP.77 · 抓取于 2026-12-04  

---

![图片](https://mmbiz.qpic.cn/mmbiz_png/5CRHMjYMTF1dGBnE9fxOibkpByxY1qAPz6mWjfficMhEH5tVnKjoXg8fyMTpuRWibjs7OJGKt3A8lEWvDD6riaT1X6AibzFp0khrOd9HpiaNZrq8s/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=0)

CRM是我作为一名销售每天都会使用的工具，在我探索销售工作的这三年里，也对 CRM 的理解经历了三个完全不同的阶段。

**第一个阶段，是 2023 年刚转做销售的时候。** 那时我在笔记里写下过一段很直白的感受：👇

![图片](https://mmbiz.qpic.cn/mmbiz_png/5CRHMjYMTF0GdDr9yiarFKHIGIhZVlV5KpOQTxqDO46TA0RIAB9xIzw8L9riaMicUsz3dibXQkv10I2QpibGU35Kia6YwfW98Yq6WHPZ86scWI4No/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=1)

**第二个阶段，是今年年初，公司内部全面推广 HubSpot。** 为了真正用起来，我花了不少时间去学它的字段和流程逻辑，也逼着自己积极录入。

![图片](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate\(-249.000000, -126.000000\)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

但真填顺了之后，2 月又冒出另一种真实体感：每次填 owner、填进度，一方面像是在抢地盘——有种“我 name 了这个客户之后，其他人就不可以随便动”的感觉；另一方面也会困惑，多做这些录入动作，到底能从系统里获得什么反馈😢。

**第三个阶段，就是后来我用 AI 跑通了整套工作流。** 借助现在 Agent 的能力，加上 CLI、MCP 这些越来越高的开放程度，我用 Codex 把自己平时在用的四个工具串了起来——Plaud 录下客户会，HubSpot 存结构化商机，飞书做项目讨论，Gmail 发对外邮件（此前在[《录音软件的 1.0 到 3.0》](https://mp.weixin.qq.com/s?__biz=Mzg2NDA3NTExMA==&mid=2247487382&idx=1&sn=e7cb9eef2df83d3947b6d26a3dc643d9&scene=21#wechat_redirect)里，我写过怎么用它搭个人内容系统）。一份数据在多个系统之间自动流转和输入，第一次变得真正可行。

可正是走到了这一步，一个比“CRM 会不会被淘汰”更值得追问的问题浮了出来：当“人手动填表”的摩擦被 AI 和开放接口抹平，用户的操作层和平台层逐渐分开之后，CRM 平台实际承接的到底是哪些信息？多方共建里大家又在做什么？

## 一、从“我干活”到“多方共建”：平台真正承接的是什么？

在个人操作层跑顺之后，有两段经历让我看清了“个人工作流”和“公共平台”的分水岭。

第一段是今年 5 月，我的电脑突然宕机了 48 小时。当时有重要又紧急的活要走 CRM 和内部的流程审批，我最快的办法是借同事的电脑、登个云账号就办完了；而同一时间我最焦虑的，却是存在本地的 Codex 文档和上下文能不能保住——一旦丢了，换台电脑就得从头再教一遍 AI。

第二段来自我查自己数据时看到的数字：翻完这一年我在 CRM 里留下的商机记录，**无论是赢单还是丢单，关联联系人数的中位数都只有 1 个。** 但真实的大客户推进根本不是这样。我服务过一家银行客户，四月第一次长会时，对方团队已经在开发环境里把产品跑起来了；七月，客户发来邮件指出两份报价口径对不上，要求把软件授权、实施和上线后运维分别由谁负责写清楚；十月，对接人提到有些材料要在行内转发给没参会的同事，技术同事又在会尾追问了一个具体的插件观测问题。

一场真实的采购里，测试、提问、在内部背书的是不同的人。如果明天我休假，换一位同事接手，个人电脑里的笔记帮不了他；平台承接的，首先是脱离单个人之后的“组织接力”。

再往深一层看，平台承接的还不只是销售一个部门的接力，而是**多个部门在同一平台上的数据治理与耦合** 。

坦白说，HubSpot 本身远不止是一张“数据可视化表”，它背后连着线索流转、营销触达、自动化工作流和权限报表体系；只是站在单一销售的日常视角里，我平时最常接触到的，往往只是自己录入和看板的那一小块表层。直到后来听同事聊起，为了整理字段、清洗数据投入了非常多的时间，我才意识到水面之下那部分跨部门的工作量有多大：市场看线索来源和转化归因，销售看 owner 归属和推进节点，售前交付看技术承诺和例外条件，财务和管理层看签约主体、开票回款与业绩核算。四五个部门的口径天然存在冲突，却必须耦合在同一套系统里——去重、清洗、做权限隔离、防止上游改一个定义导致下游报表全崩，才是企业里最难啃的硬骨头。

![为什么 CRM 不是“可视化数据库”？](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate\(-249.000000, -126.000000\)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

为什么 CRM 不是“可视化数据库”？

这也解释了为什么海外社区最近争论“用 AI 自建 CRM 替代传统软件”时，Reddit r/CRM 上有两条一线评论特别戳中要害。

一条来自专门帮企业搭系统的开发者（原帖：reddit.com/r/CRM/comments/1y0p81u）：

> 账单确实贵，这没法反驳。但自己搭也不是免费的，你只是把成本挪到了不会出现在发票上的地方——谁搭的谁就得一辈子兜底：修 Bug、做更新，还有它在获客高峰期突然挂掉的那一天。我就是靠搭这类系统吃饭的，那些用 vibe coding 自建的人，通常一年内就会回到成熟平台，或者花钱请我这样的人帮他们续命。

![Reddit r/CRM 讨论：自建 CRM 的隐性成本](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate\(-249.000000, -126.000000\)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

Reddit r/CRM 讨论截图：自建 CRM 的隐性成本

另一条则是针对“公司把 HubSpot 接上 Claude 后发现库里数据太脏，要不要干脆换系统”的回复（原帖：reddit.com/r/CRM/comments/1y8trp7）：

> 如果你把一堆破烂旧家具搬进新房子，你的处境不会有任何改变。你的数据问题不是平台问题，先把数据治好吧。

![Reddit r/CRM 讨论：换平台治不好脏数据](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate\(-249.000000, -126.000000\)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

Reddit r/CRM 讨论截图：换平台治不好脏数据

前段时间参加崔牛会，听到 **JuiceFS 联合创始人苏锐**  做的一个分享，特别有感触，主题是《一家软件公司今天，还订阅软件么？》（[《在中国企业 AI 大会分享下我们还在买软件么》](https://mp.weixin.qq.com/s?__biz=MzAwMzMyMDAxNQ==&mid=2451288330&idx=1&sn=accfac78a8b7d7df9af9de04098471b8&scene=21#wechat_redirect)），里面讲得特别透：写代码越来越便宜，但企业继续订阅软件，买的早就不是代码或功能，而是 **SLA（可靠性承诺）、持续迭代维护、专业支持，以及一整套被团队认可的做事方式** 。

![图片](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate\(-249.000000, -126.000000\)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

这也是为什么尽管资本市场在给传统 SaaS 重新定价（Salesforce 和 HubSpot 的市销率相比前一年都大幅回落），但最新财报显示，Salesforce 营收仍同比增长 11%（扣并购后约增 6.4%），HubSpot 营收同比增长 17%、客户数同比增长 12%——估值在收缩，客户却没有立刻退订。

**还是有客户在持续使用，还是有客户愿意为专业的第三方软件提供的价值持续付费。**

##  二、联想一下：打造更完善的 CRM 也是在做 Ontology

当 Agent 和 CLI/MCP 让数据可以跨系统流转后，**“销售从哪里开始工作（操作层）”** 和**“公司以哪里为正式记录（平台层）”** 正在发生分离。

Workato 的员工公开复盘过自己用 Claude 调取 Salesforce 和邮件准备会谈，底账依然留在 Salesforce；Salesforce、HubSpot、Attio 也在陆续开放 MCP 接口，让外部 AI 带着原有权限读写数据（当然社区也在追问：前端一旦被抽空，旧 CRM 会不会退化成“极其昂贵的数据库”）；国内不少中小团队用“飞书多维表格 + AI”跳过传统 CRM，但一碰复杂权限隔离和业财核销，边界就会立刻显现。

顺着这条线往下看，CRM 承接多部门在同一平台上协作的本质，其实和今天很多人想做的“组织上下文”与 Ontology（本体）高度同构。

很多人以为，把所有会议录音、聊天记录和文档倒进一个大知识库，就有了组织上下文。但真实落地恰恰相反：**Context 越多，如果缺少状态区分，Agent 反而越不可信。** 客户会上说“可以发报价，但预算还没批”，如果 AI 顺手把状态标成“预算获批”并自动触发后续报价或预测，生成得越快，错误传播得越远。

同样，很多人一听 **Ontology（本体）**  就觉得玄，放回销售采集上下文的场景里，其实特别朴素：把录音和文档倒进知识库，只是在堆文本；真正让多个部门和 AI 能在同一个平台上共建与协作的，是把零散沟通准确落进同一套组织规则——

  * **对象与关系** ：这句原话属于哪家子公司、哪笔商机、哪位角色；
  * **业务语义与状态** ：“可以发报价”不等于“预算获批”，“合同发出”不等于“已回款”；
  * **动作与权限** ：谁有权改状态、批例外、撤回触达。

![堆进“大知识库” vs 落进“业务本体（Ontology）”](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate\(-249.000000, -126.000000\)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

堆进“大知识库” vs 落进“业务本体（Ontology）”

后台同事花大量时间整理的字段和跨部门口径，本质上就是在维护这套业务本体。AI 带来的真正变化，不是取消这套规则，而是把人从“手动翻译成表单”的苦活里解放出来，让非结构化的现场信息更低摩擦地流进这套多方共建的本体里。

在操作层和平台层逐渐分离的时代，一条很清晰的边界正在浮现：

> 个人记忆属于个人，共享事实属于项目，执行权限属于具体任务。

![AI 时代，CRM 的三层边界](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate\(-249.000000, -126.000000\)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

AI 时代，CRM 的三层边界

## 三、回到人：系统接住了流转，还剩下什么只能由人来做？

看清了平台承接什么，也就更容易看清当下两个很现实的边界。

一个是收费。现在很多产品宣传“按结果收费”，但拆开细则看，无论是 Salesforce 的点数费率卡，还是 HubSpot Prospecting Agent（每条线索生成个性化外联消耗 100 点、折约 $1，不管客户是否回复），计费点大多停在“完成调研与草稿产出”，离“按成交收费”还很远。评估这类产品值不值得买，要算的是加上维护和人工审核返工之后的**每个被接受成果的总成本** 。

另一个是人。此前我在[《企业内的 Agent 不是一个单纯的技术产品，而是一个组织命题。》](https://mp.weixin.qq.com/s?__biz=Mzg2NDA3NTExMA==&mid=2247487355&idx=1&sn=782c5a87b07a4b3993c7441f1745ae9f&scene=21#wechat_redirect)里写过，技术能替人做掉大量执行，但替不了组织里的责任链。这一次我顺手翻了几家 AI 原生 CRM 的招聘页，发现了一个很有意思的反差：

公司| 产品页里的 AI 角色| 自家招聘页招的真人  
---|---|---  
Day AI| 把 AE 列为 AI 可以扮演的角色，协助推进客户上下文| 仍在招真人 AE，和创始人谈清“为什么要买、自建行不行”，并对成交与续购背指标  
Monaco| 用软件自动建名单、自动跑外联触达| 仍在招真人 SDR，要求在陌生来电开头几句话里争取客户“再多听半分钟”  
  
AI 能把数据流转的摩擦降下来，能把四月的录音和七月的邮件瞬间连在一起；但它替不了我给伙伴打那通电话、确认对方这次到底接哪几项运维责任，也替不了客户内部那位对接人向同事背书。

判断一套 AI 时代的 CRM 和组织上下文有没有真正跑起来，其实只需要一个很朴素的测试：

一个朴素的一线自测：下周如果一位销售休假，接手的同事打开系统，能不能不用找他口头补课，直接答出三件事？

☐  上一次面对客户的追问，我们为什么这么答？

☐  过去沟通过的承诺里，哪些还有效、哪些已经作废？

☐  今天这一步，到底该给客户里的哪一个人打电话？

如果不能，那前端操作再丝滑，也只是个人工具的胜利；CRM 在多方共建里真正值钱的那部分，还没有开始。

## 写在最后：这篇文章是怎么写出来的（附致谢）

这篇文章不是坐在书桌前凭空推演出来的，而是把过去几年在一线零散记下的东西，用 AI 工具串成了一条线。

先感谢几处触发思考的源头：感谢 **JuiceFS 联合创始人苏锐**  在崔牛会的公开分享《一家软件公司今天，还订阅软件么？》（[《在中国企业 AI 大会分享下我们还在买软件么》](https://mp.weixin.qq.com/s?__biz=MzAwMzMyMDAxNQ==&mid=2451288330&idx=1&sn=accfac78a8b7d7df9af9de04098471b8&scene=21#wechat_redirect)），那次分享很直接地刺中了“AI 时代我们还要不要买软件”的痛点；也感谢 **Reddit r/CRM**  社区里那些在一线摸爬滚打的从业者，他们关于脏数据、历史债务和自建 CRM 的吐槽，比很多行业报告都更接近真相。以及作为一个喜欢研究工具的人，我也在持续思考这些工具在AI时代的真实价值。

也顺手交代一下这篇文章的写作过程与用到的工具，算是一份公开的“AI 协作记录”：

  * **长期素材沉淀（Flomo + Codex）** ：文中关于 2023 年刚转销售时的困惑、今年年初啃下 HubSpot 的过程，以及后来串通 Plaud、HubSpot、飞书和邮件的工作流，都来自我平时随手记在 Flomo 里的原始备忘录，以及此前借助 Codex 在本地沉淀的调研笔记。
  * **资料核验与结构打磨（Antigravity + ego-browser）** ：这篇成稿的资料串联、交叉核验与逻辑梳理，是和 Antigravity 一起协作完成的。过程中用它调取了我本地的旧笔记和 Flomo 记录，并通过 ego-browser 回到 Reddit 原帖逐字核对英文评论、截取核心片段，避免二次转述失真。
  * **视觉配图（Excalidraw 风格）** ：文中的 3 张架构图与这篇头图，都按我偏爱的 Excalidraw 黑白简笔画 + 低饱和点缀色风格生成，希望把“冰山、本体、三层边界”这些偏抽象的概念画得更好懂。



工具帮我省下了翻找旧笔记、核对原帖和画图排版的时间，让我的内容创作效率暴增10倍！如果这篇文章对你在思考 AI 时代的 CRM、组织上下文或 Ontology 有一点启发，欢迎留言聊聊你在一线的真实体感。

我猜你还想读

[《录音软件的 1.0 到 3.0》](https://mp.weixin.qq.com/s?__biz=Mzg2NDA3NTExMA==&mid=2247487382&idx=1&sn=e7cb9eef2df83d3947b6d26a3dc643d9&scene=21#wechat_redirect)  
延伸阅读「个人操作层」：怎么把录音工具和 AI 串成个人工作流

[《企业内的 Agent 不是一个单纯的技术产品，而是一个组织命题。》](https://mp.weixin.qq.com/s?__biz=Mzg2NDA3NTExMA==&mid=2247487355&idx=1&sn=782c5a87b07a4b3993c7441f1745ae9f&scene=21#wechat_redirect)  
延伸阅读「组织责任链」：为什么技术跑通后，项目在公司里依然推不动

[《Field note｜企业 AI 现场里的错位》](https://mp.weixin.qq.com/s?__biz=Mzg2NDA3NTExMA==&mid=2247487266&idx=1&sn=f2e8b4b11d837556c5bc58f24fd23e87&scene=21#wechat_redirect)  
延伸阅读「一线现场」：业务、IT、采购与一线使用者之间的真实温差

[《“蒸馏”了我们北美销售负责人的 Skill》](https://mp.weixin.qq.com/s?__biz=Mzg2NDA3NTExMA==&mid=2247487313&idx=1&sn=f0d00adba2713237a2e91f29c1ff996b&scene=21#wechat_redirect)  
延伸阅读「AI × 销售」：怎么把资深销售的隐性经验沉淀成可复用的 Skill

  


关于作者 · 是LUCKYLEE

我是理解，毕业于法学院，目前在一线做企业 AI 商业化与落地。这个公众号长期记录我在「企业 AI 现场」、To B 商业化和个人 AI 工作流里的真实观察。

如果这篇内容刚好戳中了你在思考的问题，非常欢迎来交流：

  * 分享你在一线用 CRM、AI 工具或推进组织落地的真实体感；
  * 聊聊企业 AI、专业团队 AI Adoption 或 To B GTM 的具体问题；
  * 约一场对谈、访谈或内容共创。



可以直接在评论区留言，或者去公众号后台给我发消息；如果想进一步聊具体场景，也可以加我微信 ，备注一下来源和正在做的事就好：）
