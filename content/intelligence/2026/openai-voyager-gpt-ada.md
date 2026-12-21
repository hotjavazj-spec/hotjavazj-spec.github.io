# OpenAI 推出 Voyager 计划：最强模型 GPT-Ada 只向受邀伙伴开放，首批展示芯片设计与 GPU 内核优化

## 一、事件：前沿模型第一次以“邀请制”对外提供

OpenAI 在美东时间 2026 年 12 月 21 日发布 OpenAI Voyager 计划，把尚未向公众开放的模型提供给一小部分受邀的企业和研究机构。首个进入该计划的模型是 GPT-Ada。OpenAI 官方页面列出的首批伙伴是 AMD、Shopify、Epic Games、Higgsfield 和 Diode Computers。ChatGPT 订阅用户和普通开发者无法使用 GPT-Ada，官方发布页没有提到 GPT-Ada 会向公众开放。

过去几年，前沿实验室的通常做法是训练完成后在数周内向所有人开放。Voyager 改变了这一点：最强的能力先交给少数伙伴，在具体场景里验证，再决定何时、以什么形式进入公开模型。OpenAI 表示，从这些合作中学到的东西会帮助改进面向所有人的模型，也计划把其中许多能力带到广泛可用的模型中，但没有给出时间表。

![图 1｜公开模型与 Voyager 邀请制的访问方式对比](assets/images/articles/voyager-access-model.svg)

图 1｜GPT-6.3 Astra 等公开模型面向所有用户和开发者；Voyager 只向通过审查的受邀伙伴开放 GPT-Ada，按具体用途授予访问。示意图，依据 OpenAI Voyager 官方发布页整理；时间：2026 年 12 月 21 日。

OpenAI 没有在发布页公布 GPT-Ada 的参数规模和上下文长度。按 OpenAI 的 Preparedness Framework，GPT-Ada 在网络安全方面达到 Critical（最高级别），与 GPT-6.3 Astra 相同；在生物与化学、AI 自我改进方面为 High。OpenAI 称模型经过了包括第三方在内的完整安全测试。

## 二、芯片设计：从规格书出发设计 64 位乱序 RISC-V 核心

OpenAI 此前展示过模型帮助改进自研推理芯片 Jalapeño，以及 AMD 的旗舰 GPU 和 CPU 设计。这次的测试更进一步：给 GPT-Ada 一份书面规格，要求它从零设计一个高性能的 64 位 RISC-V CPU 核心，目标是在固定芯片面积限制内超过一个乱序执行的 RISC-V 参考核心。核心必须正确执行 RV64GC 指令集，并遵守数据在系统中共享的规则；微架构由模型自行决定，然后由模型写出实现它的 RTL（寄存器传输级）代码。

验证方式是用 EDA 工具检查设计并估算性能，再用 RISC-V 参考模拟器 Spike 比对行为。OpenAI 给出的结果是：在最高推理强度下，模型 90% 的设计满足全部三项标准，并在所有保留测试负载上超过参考核心。OpenAI 还展示了该核心在模拟中启动 Linux 并通过内存测试。

吞吐估算方法是：在模拟中统计每个设计每个时钟周期完成的指令数，再乘以估算的最高时钟频率。GPT-Ada 通过验证的设计，平均估算吞吐是参考核心的 5.0 倍；GPT-6.3 Astra 为 2.1 倍，GPT-6.2 Astra 为 1.6 倍。

![图 2｜三代 OpenAI 模型设计的 RISC-V 核心估算吞吐对比](assets/images/articles/voyager-cpu-design-throughput.svg)

图 2｜以参考核心为 1 倍，GPT-Ada 通过验证的设计平均估算吞吐为 5.0 倍，GPT-6.3 Astra 为 2.1 倍，GPT-6.2 Astra 为 1.6 倍。来源：OpenAI Voyager 官方发布页；时间：2026 年 12 月 21 日；单位：相对参考核心的倍数。结果为模拟估算，未涉及流片。

需要区分两件事。这些结果来自模拟和 EDA 估算，不是流片后的实测；OpenAI 自己也把吞吐称为“估算”。设计一个能在模拟中启动 Linux 的核心，与完成物理设计、验证、流片和量产之间，还有很长的工程流程。因此这组数据说明的是模型在 RTL 设计和验证环节的能力进步，不能直接等同于芯片产品的性能。

OpenAI 还报告了 SemiAnalysis 开发的芯片设计基准 GDPx 的成绩：GPT-Ada 在 persistent 模式下得分 37.1，Claude Fable 5.2 在最高推理强度下为 15.6。两者推理设置不同，比较时需要注意口径。

## 三、GPU 内核优化：用软件提高现有硬件的推理效率

GPU 内核是直接在 GPU 上执行的底层计算程序。同样的硬件，内核写得更好、调度更合理，就能在相同延迟下服务更多请求，相当于降低单位推理成本。

OpenAI 表示，一组使用 GPT-Ada 的智能体把 GPT-6.3 Astra 在 Codex 中的吞吐提高了 30% 以上，延迟基本不变。为了测试模型能否改进一个已经很强的基线，OpenAI 把同样的流程用于 Moonshot AI 的 Kimi K3.1-Pro，平台分别是 NVIDIA GB300 NVL72（每机架 72 颗 GPU）和 AMD Instinct MI355X（每服务器 8 颗 GPU），并用 AgentX 1.0 基准与公开的最高效实现比较。工程师只给 Codex 一个简单提示：在保持模型质量的前提下加速现有代码，之后由模型协调一组智能体并行实验，重写 GPU 内核并调整它们在多颗 GPU 之间的调度。

OpenAI 称，经 SemiAnalysis 验证的基准显示，GPT-Ada 写出的软件在相同流量下可以把 1 亿美元的硬件账单降到最低约 2800 万美元，具体取决于目标生成速度。OpenAI 还称，模型为 AMD MI355X 写的代码按每美元计算超过了公开最佳的 GB300 NVL72 实现；在 Nvidia 平台上，为 GB300 NVL72 写的代码在每用户每秒超过 300 个 token 的速度下，按每美元计算超过了公开最佳的 Vera Rubin NVL72 实现。OpenAI 表示正在训练下一代模型，为 AMD MI455X 和 Nvidia Vera Rubin 平台编写内核。

![图 3｜GPT-Ada 内核优化对推理硬件成本的影响（OpenAI 估算）](assets/images/articles/voyager-inference-cost.svg)

图 3｜OpenAI 称，GPT-Ada 优化后的推理软件在相同流量下，可把 1 亿美元的硬件账单降到最低约 2800 万美元，降幅取决于目标生成速度。来源：OpenAI Voyager 官方发布页，OpenAI 注明基准经 SemiAnalysis 验证；时间：2026 年 12 月 21 日；单位：百万美元。

这里的“最低约 2800 万美元”是特定基准和速度条件下的上限情景，不是所有推理服务都能达到的平均节省。跨平台的“每美元”比较也依赖所用的价格和速度假设，OpenAI 页面没有完整列出这些假设。

## 四、伙伴反馈与软件工程结果

官方页面引用了五家首批伙伴的评价。AMD 应用 AI 企业院士 Alex Starr 表示，GPT-Ada 在复杂芯片设计任务上展现了此前模型无法做到的能力；Diode Computers 首席执行官 Davide Asnaghi 称，模型在高速、混合信号和功耗约束严格的电路板上能联合优化布局与布线；Shopify、Epic Games 和 Higgsfield 的评价集中在工程效率、游戏开发和 3D 内容制作。这些都是合作方的公开评价，不是独立测试。

软件工程方面，OpenAI 介绍，一名工程师在两天内借助约 70 个并行的 GPT-Ada 智能体，从零构建了一个 JavaScript 引擎，累计约 3000 个智能体小时，最终通过了所选测试的绝大部分。OpenAI 称，这个引擎目前在内部使用，正在准备投入生产。

## 五、访问方式与商业安排

Voyager 有两种合作方式：伙伴直接在 Codex、OpenAI API 或伙伴平台上使用模型；或者由 OpenAI 研究人员代表伙伴，在仍处于开发阶段的模型上运行实验。访问按具体用途授予，部分能力可能只属于某一项合作。

OpenAI 没有公布 Voyager 的价格。Bloomberg 采访中，OpenAI 总裁 Greg Brockman 表示会对访问收费，可能采用收入分成或按里程碑付款的方式。Axios 援引知情人士称，部分洽谈涉及九位数美元的合同。这些商业条款来自采访和媒体报道，OpenAI 官方发布页没有确认具体金额。

## 六、产业链：AI 开始进入芯片设计与推理软件两端

这条情报涉及的产业链环节，一端是芯片设计工具和设计服务，另一端是 GPU 硬件和推理软件。

| 环节 | 代表企业 | 与事件的关系 | 关系性质 |
| --- | --- | --- | --- |
| 前沿模型 | OpenAI（未上市） | 推出 Voyager 和 GPT-Ada | 事件主体 |
| 芯片设计伙伴 | AMD（AMD，美国） | 首批 Voyager 伙伴，评价模型在芯片设计任务上的表现 | 已知合作伙伴 |
| GPU 平台 | Nvidia（NVDA，美国）、AMD | 内核优化测试使用 GB300 NVL72 和 MI355X | 测试平台，非供应关系 |
| 电路板设计 | Diode Computers | 首批伙伴，提供 PCB 设计基准 PCB Gym | 已知合作伙伴 |
| 基准与验证 | SemiAnalysis | 开发 GDPx，OpenAI 称其验证了内核优化基准 | 第三方基准方 |

上游看 EDA 工具。GPT-Ada 的芯片设计流程本身依赖 EDA 工具做检查和性能估算，模型生成的是 RTL 代码，后续的综合、布局布线、验证和流片仍需要 EDA 软件和晶圆代工。模型提高设计环节的效率，并不会绕开这些环节。EDA 厂商与 Voyager 的关系，OpenAI 没有披露。

中游看芯片设计公司。如果 AI 能承担更多 RTL 设计和内核优化工作，设计团队可以把更多时间放在架构选择和验证上，设计迭代次数也可能增加。AMD 作为首批伙伴，说明芯片公司已经在评估这类工具，但这只说明合作关系，不能推出 AMD 已经在产品中使用 GPT-Ada。

下游看推理服务和云厂商。内核优化直接作用于推理成本：同样的 GPU 集群服务更多请求，单位成本下降。如果这类优化能在生产环境复现，受益的是大量采购 GPU 并运营推理服务的公司；对 GPU 采购量的净影响目前无法判断。

价值传导的方向目前还停留在能力展示阶段。最先可能获得实际收益的，是拿到访问权限并把它用于生产的伙伴；而访问本身可能需要高额合同，Axios 报道的九位数洽谈如果属实，会让获取前沿能力的成本集中在资金充足的大公司。这部分仍是推测，需要后续披露验证。

## 七、研究价值与投资观察

研究价值：Voyager 同时涉及两个长期问题。第一，AI 是否开始实质参与芯片设计和底层软件优化，从而影响芯片开发周期和推理效率；第二，前沿模型的发布方式是否从“公开发布”转向“分层开放”，让最强能力先进入少数企业。前者关系到 AI 与半导体研发的结合，后者关系到谁能先用上最强模型。两者都值得持续跟踪。

投资观察：目前没有上市公司因为 Voyager 披露收入或订单变化。AMD 是已知伙伴，但合作的商业规模没有公开。OpenAI 未上市。投资层面更值得观察的是推理成本：如果内核优化带来的效率提升在生产环境中成立，推理服务的成本结构会变化，但这一影响目前只有厂商自测数据支持。本文不作股票推荐。

## 八、风险与后续验证

- 结果来源：芯片设计和内核优化的数据主要来自 OpenAI 自测，部分基准由 SemiAnalysis 开发或验证，尚无独立复现。
- 验证阶段：CPU 设计结果来自模拟和 EDA 估算，没有流片；内核优化的成本节省是基准条件下的估算。
- 访问范围：伙伴名单和准入标准可能变化，价格和合同条款未公开。
- 安全：GPT-Ada 在网络安全方面被评为 Critical，访问受限部分出于安全考虑；受限访问能否降低风险，外界尚无法独立评估。

后续可以验证的内容包括：伙伴是否披露在生产中使用 GPT-Ada 的结果；是否出现流片或产品级的 AI 设计芯片；OpenAI 是否公布 Voyager 的定价；以及 GPT-Ada 的能力何时进入公开模型。

## 来源

- [OpenAI：Introducing OpenAI Voyager](https://openai.com/index/voyager/)
- [OpenAI Developer Community：Introducing OpenAI Voyager and GPT-Ada](https://community.openai.com/t/introducing-openai-voyager-and-gpt-ada/1444596)
- [The Decoder：OpenAI and Anthropic reportedly float nine-figure deals for exclusive access to unreleased AI models](https://the-decoder.com/openai-and-anthropic-reportedly-float-nine-figure-deals-for-exclusive-access-to-unreleased-ai-models/)
- [DataCamp：OpenAI Voyager and GPT-Ada: Who Is Getting Access](https://www.datacamp.com/blog/openai-voyager-and-gpt-ada)
