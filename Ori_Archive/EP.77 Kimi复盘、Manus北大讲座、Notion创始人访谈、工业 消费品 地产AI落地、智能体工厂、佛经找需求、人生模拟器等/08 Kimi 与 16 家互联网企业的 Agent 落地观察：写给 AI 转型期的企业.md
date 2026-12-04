# Kimi 与 16 家互联网企业的 Agent 落地观察：写给 AI 转型期的企业

> 原链: https://mp.weixin.qq.com/s?__biz=MzcwMjM3ODEzOA==&mid=2247488040&idx=1&sn=f2b80cb28081988535b66f7aa5360ae0&chksm=f51dd19d1f2b5a72a98c4c195267d4ef06cf4e244196c64c52e76a8ab8fa2f5ada65e877681c&mpshare=1&scene=1&srcid=1203JTpSVTdy8Uun1WFt6yYG&sharer_shareinfo=d2422f834b13cc2a3bdd34ea44d9963f&sharer_shareinfo_first=d2422f834b13cc2a3bdd34ea44d9963f  
> 来源: 公众号 · 归档自 EP.77 · 抓取于 2026-12-04  

---

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/uoRbPFME9rY2fv4eAczUnjPB9oic19GalMyATQOKwRDeARXqlglSlUL1KcBM57E1mCe1SzfiadeJnJZ2Xc2Q2KsEZJAvS281F8iaSkalWV7icQw/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=0)

一家企业想要将 Agent 融入日常业务，应该从什么任务开始？如何选择模型、搭建 Harness？如何通过 Eval 衡量 Agent 的交付质量？当 Agent 从个人实践走向规模化应用，企业又该如何沉淀组织经验，并将内部实践转化为服务客户的能力？  


过去 20 年，软件与数据逐渐成为现代企业的基础设施，互联网企业是重要推动者之一。  


如今，随着模型能力的进步，AI Agent 逐渐具备独立规划、决策与执行的能力，越来越多的互联网企业开始探索开篇这些问题。  


在 Kimi 内部，我们也已将 Agent 融入研发、运营、销售、招聘管理、客户服务等日常工作流，并于今年年初，基于实践经验逐步建设 MIRA（Multi-Agent Infra for Routing and Assignment）等多 Agent 协作的基础设施。  


最近，Kimi 团队与金山云、Unity 中国、网易有道、微博等 16 家互联网科技企业进行了交流。我们看到，Agent 已经在不同领域创造了实实在在的业务价值：

![图片](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate\(-249.000000, -126.000000\)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

结合自身实践与这些团队的一线经验，我们希望分享一些关于 Agent 落地与规模化应用的观察，为正在探索 AI 转型的企业提供参考。  


* * *

一、跨越鸿沟：从 Early Adopter 到日常工作流

一家企业想要提高自己的 AI Native 程度，应该从什么任务开始？

Coding，是许多互联网企业探索 Agent 的第一站。

这并非偶然。丰富的代码上下文、即时的工具反馈、明确的验收标准，为 Agent 提供了天然的执行与验证闭环。

这些特征同样可以作为企业选择其他试点任务时的参考：

  * Agent 能否获取完成任务所需的业务信息？

  * Agent 能否调用必要的工具，并根据反馈持续修正？

  * 最终的交付结果能否被有效验证？




第一批试点 Agent 的用户，最好就是平时负责完成这些任务的人。他们知道任务难在哪里，也最有能力判断 Agent 的交付质量。

金山云从业务平台部开始试点，选取 12 项历史研发任务建立评测集，根据实际表现优化任务模板、工具权限和质量标准，再将成熟的工作流推广至其他团队。

2026 年第三季度，金山云码已覆盖 7 个团队、上百名研发人员，需求平均交付周期缩短 57%，可并行处理的研发任务量提升 200% 以上。

![图片](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate\(-249.000000, -126.000000\)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

此外，每一次模型升级，都值得重新审视任务边界。昨天的 Frontier Tasks，可能就是明天的日常工作流。  


从代码补全、跨文件修改，到完整研发需求的交付，模型的每一次进步，都可能改变人与 Agent 的分工。

在 Kimi 自身的实践中，那些暂时失败的任务和成功案例同样有价值。记录下任务卡在哪一步，也就为下一次模型升级留下了探索的起点。每次模型更新，值得重新测评一遍这两类任务：

  * Regression Tasks（回归任务）：验证已经进入日常工作流的任务能否保持原有的交付质量。

  * Frontier Tasks（能力边界任务）：重新尝试过去未通过验收的任务，看看原先需要人接手的环节，现在能否由 Agent 独立完成。


![图片](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate\(-249.000000, -126.000000\)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

以 Kimi Code 客服群中的 Agent 为例：一位用户昨天反馈了 API 调用失败的问题，今天又来询问进展。客服人员知道应该继续跟进原有工单，Agent 也应该学会做出这样的判断，而不是每收到一条消息就创建一张新工单。

我们将日常客服工作中的这类问题整理成一套评测任务，考察 Agent 能否将问题分派给正确的团队、避免重复建单、识别安全风险，并及时跟进尚未解决的问题。根据整个任务的执行过程与最终结果，给出满分为 1 的综合评分。

在 Kimi K2.6 阶段，模型还很难把这一整套工作做好；到了新一代模型 Kimi K3，平均得分从 0.52 提升至 0.73，过去难以处理的工单去重等任务，也已经在评测中得到验证。随着模型能力的进步，客服团队尝试在更多工作环节中引入 Agent，并逐步完善现有的协作流程。

我们在与其他企业的交流中，也观察到了类似的变化。

微博在内部研发实践中观察到，Kimi K3 在代码生成、问题修复等常规任务中表现良好；而新版本 Kimi K3.1 Pro 在 Agent 自主执行、任务推理和持续迭代修正方面的能力提升，为更深入的研发场景提供了新的可能性。

**这些能力的进步，也在拓展 Coding 之外的任务空间** 。研发、招聘、客户服务、数据分析，虽然业务知识与交付标准各不相同，但都涉及上下文理解、任务规划、工具调用与结果验证。

在网易有道的办公 Agent LobsterAI 中，Kimi K3.1 Pro 展现出了复杂办公任务处理、多源信息理解和长程任务规划与执行的能力。不少用户反馈日常办公效率提升 20%–30%，高频、多步骤工作流的任务处理产能可扩大至原来的 3–5 倍。

对于企业而言，值得持续关注的不仅是已有任务的效率提升，还有哪些过去难以交给 Agent 的任务，如今已经具备了落地的条件。

* * *

二、模型评估（Eval）： AI 时代的 PRD

以前，互联网产品研发几乎都围绕 PRD（Product Requirements Document）展开：产品经理定义需求与交互，研发实现功能，测试验证结果。

这种开发模式建立在一个重要的前提之上：软件的行为是确定性的。

Agent 则是一个概率性系统。面对同一个任务，模型可能选择不同的执行路径，产生质量不同的结果。

如果说 PRD 定义了产品应该做什么，那么 Eval 则定义了 Agent 做到什么程度才算成功。结合 Kimi 自身的实践与企业开发者的经验，我们总结了构建 Eval 的 4 个方法，希望能为正在建设 Agent 的团队提供一些启发。

Tip 1：基于真实业务构建评测集（Real-world Task Benchmarking）

公开 Benchmark 能够帮助团队初步了解模型能力，而真实业务中的任务、约束与验收标准，才是构建企业 Eval 最有价值的素材。

金山云基于 23 项真实研发任务对多个国内开源模型进行评估。Kimi 在 CodeWiki 知识库生成项目中的准确率达到 83%，长链路任务端到端完成率达到 82%，较 Q1 方案提升 9 个百分点；新需求研发中的平均人工接管次数从 23 次降至 16 次。

除了最终的任务完成率，人工接管次数、失败原因等过程指标也值得关注。它们能够帮助团队识别 Agent 在实际工作中遇到的问题，并为后续的模型选型与工程优化提供依据。

Tip 2：面向任务的模型选型与路由（Task-aware Model Selection & Routing）

并非所有任务都需要使用能力最强的模型。将任务按照复杂度、执行链路长度和质量要求进行分类，再分别评估模型表现，可以帮助团队更合理地配置模型资源。

以研发场景为例，单次代码生成、局部问题修复，与跨模块需求开发、复杂故障定位，对模型的要求并不相同。前者可以更多地关注响应速度与成本，后者则需要重点评估模型的任务规划、长程执行和自主修正能力。

这样的分场景评测，也为模型路由（Model Routing）提供了依据：哪些任务可以由轻量模型完成，哪些任务需要更强的推理与自主执行能力。

随着模型迭代，这种任务与模型之间的映射关系也可以不断更新。

Tip 3：端到端任务验收（End-to-end Task Validation）

Agent 的执行链路越长，单项能力指标就越难反映最终的交付质量。

**评测的重点需要从中间步骤延伸至最终业务结果** 。对于 Coding Agent 来说，代码通过了单个测试，不一定意味着完整的研发需求已经得到满足；对于办公 Agent 来说，准确提取信息，也不意味着最终生成的分析报告能够支持业务决策。

比如在 Personal Agent 的记忆场景，准确回忆历史信息只是第一步，更重要的是能否在新的任务中正确运用这些记忆。

围绕这一需求，Kimi 团队构建了覆盖 4 个维度的专项 Benchmark：

![图片](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate\(-249.000000, -126.000000\)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

  * 记忆提取与组织（Memory Extraction & Organization）：评测模型能否从大量日常对话中识别具有长期价值的信息，过滤临时、无效内容，生成准确、易检索的记忆摘要与索引。

  * 跨会话记忆调用（Cross-session Memory Retrieval & Reasoning）：评测模型在开启新会话后，能否跨会话定位信息来源、回溯原文，准确获取历史细节与项目最新进展。

  * 指令遵循与隐私边界（Memory Instruction Following & Privacy Guardrails）：评测模型能否正确执行用户明确的记忆指令，同时遵循隐私与合规要求。

  * 基于记忆的任务执行（Memory-grounded Task Execution）：准确识别与当前任务相关的历史信息，将用户偏好、历史决策与项目背景融入任务规划和工具调用。




从最终希望 Agent 实现的业务结果出发，反向拆解完成任务所需要的各项能力，并保留覆盖完整工作流的端到端验收，是构建专项 Eval 的一种有效方法。

Tip 4：任务质量与成本权衡（Quality-Cost Trade-off）

当 Agent 走向规模化应用，模型选型既要考虑智能水平，也要考虑任务的经济性。

Token 单价低，并不意味着任务成本低。实际 Token 消耗、重试次数、工具调用、执行耗时与人工介入，都会影响最终的交付成本。

因此，3 个指标尤其值得关注：

  * Resolution Rate（任务解决率）：有多少任务能够真正通过最终验收。

  * Token Efficiency（Token 效率）：在相同任务与质量标准下，完成交付需要消耗多少 Token。

  * **Cost per Successful Task（单次成功任务成本）： 将成功与失败任务的执行成本、重试成本及人工介入等投入纳入考量，衡量平均每次成功交付所需要的实际成本。  
**




在实际评测中，可以先明确任务的最低质量要求，再比较不同模型与 Harness 组合下的交付成本。

对于一些复杂任务，能力更强的模型虽然 Token 单价更高，却可能因为更少的重试和人工接管，带来更低的整体任务成本。

随着模型迭代与业务拓展，Eval 也在持续成长。**  
**

**一套好的 Eval，沉淀的不只是对模型能力的判断，更是一个组织对自身业务的理解。**

* * *

三、工程化实践：Harness 搭建、Context 共享和模型选择

模型决定了 Agent 的能力上限，Harness 则影响模型能力能在实际业务中释放多少。

在研发场景中，Harness 的建设需要考虑如何让 Agent 理解项目上下文、调用专业开发工具，并根据构建与测试结果持续修正。当 Coding Agent 从个人使用走向团队协作，技术决策如何共享、研发任务如何接续、代码质量如何保障，也成为新的工程问题。

围绕这些问题，Kimi、金山云与Unity 中国，分别从不同的角度展开了探索：团队间的上下文共享、研发工作流的编排、专业软件与工具链的集成。

* * *

Kimi：Coding Agent 如何从个人工具走向团队协作  


个人使用 Coding Agent 时，任务上下文、执行环境和交付结果通常都在同一个工作区。当 Agent 进入团队，这些信息也需要在不同成员之间流转。

比如，工程师在 Review 一份由 Agent 生成的代码时，除了代码改动本身，也需要了解 Agent 为什么这样修改、尝试过哪些方案、如何验证结果。如果发现问题，他能否直接让原来的 Agent 继续修改？又该使用谁的机器和凭证？

在 Kimi 内部，我们通过自研的团队协作 Coding 工具，探索人与 Agent 的协作方式，并逐渐形成了一条工程设计原则：共享必要的任务上下文，让人与 Agent 都能理解、验证和接续已有工作；执行权限按需授予，每项操作都有明确的执行身份与责任归属。

围绕这一原则，我们重点考虑了 3 种协作关系：

  * 人与人｜共享与责任（Sharing & Accountability）：团队成员可以在授权范围内查看 Agent 的对话、执行过程和验证结果，围绕具体的技术决策展开讨论。评论、评审、批准与合并是不同的动作，各自保留明确的身份、权限和责任记录。

  * 人与 Agent｜授权与控制（Authorization & Control）：看到 Agent 的工作过程，并不意味着拥有它的控制权。系统需要明确谁可以补充指令、停止执行，Agent 在谁的机器上运行、使用谁的凭证，以及哪些操作需要人工确认。

  * Agent 与 Agent｜交接与连续性（Handoff & Continuity）：通过 Fork 继承对话历史与代码快照，通过 Handoff 传递任务目标、关键决策和未完成事项。让不同 Agent 能够在已有工作的基础上继续探索，同时避免将原有的执行权限一并转移。


![图片](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate\(-249.000000, -126.000000\)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

过去，团队研发主要围绕代码进行协作。在 Agentic Engineering 中，代码产生的过程也成为重要的协作对象。如何共享这些过程信息，同时保持执行权限与责任归属的清晰，是团队级 Harness 建设需要考虑的新问题。

* * *

金山云：Agentic Engineering 的研发落地实践

交付时间从 8 天缩短至 3 天，人工投入从 48 人日降至 15 人日。 在金山云的一个内部核算项目中，Agent 完成了跨 6 个模块的修改、273 项测试补充和 32 个缺陷修复。

一个研发需求从提出到上线，需要经过需求澄清、方案设计、开发、测试和评审。编码只是其中的一环。

金山云码通过 Spec 驱动的开发流程，将 Agent 嵌入完整的研发链路：

![图片](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate\(-249.000000, -126.000000\)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

以金山云计量计费系统的日常研发需求为例，整个工作流可以拆分为四个环节：

  * Planning（任务规划）：Kimi 读取 Spec，澄清需求、拆解任务并制定验证方案，工程师确认关键架构与高风险改动。

  * Context（上下文）：通过 CodeWiki、文档知识库和记忆库，引入项目背景、PRD、开发规范与安全规范。

  * Execution（执行与迭代）：Kimi 调用研发工具完成代码修改、构建与测试，根据反馈持续修正，并支持多个 Agent 并行执行可拆分的任务。

  * Verification（交付与验收）：系统输出代码变更与测试结果，由工程师完成最终验收。经过验证的任务方法可沉淀为 Skill 或 Wiki，供后续项目复用。




这套 Harness 中，金山云码负责提供项目上下文、工具连接、权限控制和过程记录，Kimi 承担代码理解、任务规划与多步骤执行，工程师保留关键决策与最终验收。

这种分工也意味着研发流程中的瓶颈正在发生转移：当 Agent 承担越来越多的编码工作，需求定义、技术判断与交付验收就变得更加重要。工程师的核心能力，也从如何写好代码，进一步延伸至如何判断 Agent 交付的代码是否正确、可靠，是否真正满足业务需求。

AI Coding 的价值，由此从编码效率延伸至整个研发链路的交付效率。

* * *

Unity 中国：模型能力和专业工具的深度结合

20 小时，零人工干预。 

在一次实际游戏开发任务中，Unity 中国推出的游戏开发 Agent TJ Codely 基于 Kimi K3.1 Pro 模型，将一个游戏 Demo 重建为可持续迭代的原生游戏工程，为后续玩法扩展、画面打磨及多端适配打下基础。

![图片](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate\(-249.000000, -126.000000\)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

TJ Codely 通过与团结引擎的原生整合，将 Kimi 的模型能力与专业游戏开发工具链连接起来，形成完整的执行与反馈闭环。

  * 理解与生成：Kimi 理解开发者的创作意图与游戏设计，生成实现代码。

  * 引擎执行：TJ Codely 通过 Editor / Runtime Script 等方式直接操作引擎，完成场景搭建、玩法实现与工程修改。

  * 反馈与迭代：Kimi 根据录屏与测试结果分析问题、制定修改方案，TJ Codely 继续修改工程并验证。




模型与专业工具链的深度结合，让 Agent 能够承担更完整的游戏开发任务，开发者也可以将更多时间和精力投入创意本身。

![图片](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate\(-249.000000, -126.000000\)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

三个案例虽然面向不同的业务场景，但背后有着共通的工程思路：**为模型提供充分的业务上下文、专业的执行工具，以及能够持续反馈和验证结果的工作环境。**

* * *

四、走向客户：从内部 Dogfood 到业务增长

Dogfooding，就是让自己的团队先用上自己做的产品。 

在日常工作中使用 Agent，既能发现产品的问题，也能积累有效的工作方法。这些经过验证的知识、Skills、Eval 和流程模板，都有机会成为未来服务客户的产品能力。

在 Kimi 内部，Agent 的应用也在逐渐拓展至招聘、客户服务、市场与增长等通用业务场景。

与单纯的研发任务不同，这些业务往往需要跨团队、跨时间持续推进。一项客户反馈可能涉及多个团队，一个招聘流程可能持续数周，一次增长会议也会产生需要持续跟进的待办。

我们在实践中发现，当多个 Agent 围绕同一件事情协作时，单个 Agent 的 Prompt、Skills、Tools 和 Memory 已经不足以支撑完整的业务流程。

如何让多个 Agent 各司其职？如何让业务事项跨团队、跨时间、跨系统持续推进？如何确保每一项任务都有明确的负责人，后续进展不被遗漏？

这些问题推动我们构建了面向通用业务场景的多 Agent 协作基础设施 MIRA（Multi-Agent Infra for Routing and Assignment）。

![图片](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate\(-249.000000, -126.000000\)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

MIRA 已经被广泛用于 Kimi 内部的各个场景：

  * **招聘管理** ：负责记录面试反馈和跟踪招聘进度的 2 个 Agent，通过共享候选人档案与同一份 Skill 完成协作，无需直接通信。

  * **Kimi Code****  客服**：在面向客户的 Kimi Code 客服场景中，MIRA 则通过工单机制，协调 4 个不同职责的 Agent：任务委派、用户账户查询、技术诊断、对外回复。

  * **市场与增长** ：MIRA 参与增长例会的组织、跨团队项目的进度管理和行业信息的追踪，协助汇总各业务线进展、准备会议议题、持续跟进会议决议与项目待办，并定期扫描行业新闻与竞品动态，帮助团队降低信息获取与组织协作的成本。




在这些实践中，我们也逐渐形成了 3 个工程原则：

  * 最小可行架构（Minimal Architecture）：让模型充分发挥自身能力，尽量减少不必要的系统复杂度。比如，一个 Agent 能完成的任务，就不必拆给多个 Agent；模型能自主判断的事情，就不必引入额外的审核和审批机制。系统主要负责成本控制、安全等必要的兜底工作。

  * 显式共享状态（Explicit Shared State）：让任务状态沉淀在系统中，而不是某个 Agent 的对话里。比如，通过工单统一记录任务目标、负责人、进度和结果，让不同 Agent 之间能够共享信息、接续工作。

  * 网关级权限控制（Gateway Based Access Control）：将权限边界落实到系统/工具层和网关层，而不是依赖模型自觉遵守。比如，由系统决定 Agent 以谁的身份访问外部服务、可以获取哪些数据、执行哪些操作，并在每次工具调用时校验权限。




在金山云的研发实践中，我们也看到了组织经验复用的价值。

截至 2026 年 11 月 15 日，金山云码月活跃研发人员超过 400 人，人均每月完成 23 个 AI 协作任务，组织 Skill 复用超过 8,000 次。

一位工程师在解决问题过程中积累的经验，可以通过 Skill、Wiki 或任务模板，帮助其他工程师更高效地完成类似任务。

同样，这些经过内部验证的工作方法与工程能力，也有机会被进一步应用于客户场景，成为新的产品能力。

MIRA 就是这样一个例子。它诞生于 Kimi 自身的业务实践，并在不同团队的日常使用中持续演进。

接下来，我们也将推出企业版多Agent系统，让更多企业能够复用这些工程积累，构建自己的多 Agent 协作系统。

从内部工作流中发现问题，将解决方案沉淀为可复用的能力，再将这些能力交付给客户。这是 Agent 时代 Dogfooding 的另一重价值，也是产品创新与业务增长的重要来源。

* * *

五、走向 AI 原生组织

当智能成为可以规模化部署的生产力，企业也有了探索组织协作上限的可能性。  


在研发场景中，当编写代码的成本大幅降低，需求定义、架构判断和交付验收就变得更加重要。工程师的核心能力，也将更多体现在能否提出正确的问题、做出专业判断，以及验证 Agent 的交付是否真正满足业务需求。

这样的变化也在其他业务场景中发生。当执行不再是最主要的瓶颈，团队如何定义目标、积累知识、建立反馈机制，将在更大程度上影响人与 Agent 的协作效率。

与此同时，过去依赖个人经验传递的业务知识与工作方法，也可以逐步沉淀为 Agent 能够理解和执行的知识、Skills 与工作流，并在日常业务中不断得到验证与更新。

从个人使用 AI，到团队共享工作方法，再到人与多个 Agent 共同协作，企业可以逐步探索适合自身业务的组织方式。

在 Kimi，我们也在围绕这些问题，持续探索模型、产品与基础设施的协同演进：

![图片](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate\(-249.000000, -126.000000\)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

在此次与互联网及科技企业的交流中，我们也收集了不同团队在 Agent 落地过程中的实践与观察：  


![百度搭子：可执行、可交付，融入企业工作流](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate\(-249.000000, -126.000000\)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)![金山云陈雨：需求平均交付周期缩短57%](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate\(-249.000000, -126.000000\)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)![Qoder：Kimi K3.1 Pro 较上一代 K3 提升近10%](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate\(-249.000000, -126.000000\)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)![Unity中国 TJ Codely：20小时无人工干预连续游戏开发](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate\(-249.000000, -126.000000\)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)![WorkBuddy：Office场景大幅提升，从材料到交付端到端自动化](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate\(-249.000000, -126.000000\)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)![图片](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate\(-249.000000, -126.000000\)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)![图片](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate\(-249.000000, -126.000000\)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

△百度搭子、金山云、Qoder、Unity中国、WorkBuddy、微博、网易有道

**我们希望持续记录和分享这些发生在一线的实践，也期待与更多企业交流各自在探索过程中遇到的问题、积累的经验与新的发现。**

感谢参与此次交流、分享一线经验的企业与开发者：

![图片](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate\(-249.000000, -126.000000\)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

AI 原生组织的探索才刚刚开始，今天的经验，也可能随着下一代模型的到来而被重新定义。

如果你的团队也在探索 Agent 的工程化落地与规模化应用，欢迎与 Kimi Enterprise Team 交流。  


* * *

↙ 点击「阅读原文」与 Kimi Enterprise Team 交流。
