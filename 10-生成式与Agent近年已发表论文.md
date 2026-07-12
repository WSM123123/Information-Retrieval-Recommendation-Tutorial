# 🧬 生成式与 Agent：2023–2026 已发表/录用论文脉络

> 本页只收录两类材料：已在正式期刊/会议 proceedings 发表的论文，或作者在 arXiv 明确注明已被主会录用的 2026 论文。未说明录用状态的预印本、教程、海报和 workshop 论文不进入核心阅读表。年份以正式发表/录用年份为准。

## 🧭 本章在路径中的位置

本章只服务于已完成基线后的前沿扩展。先在[第 4 章](./04-对话式系统与智能体.md)根据失败模式选择一个分支；再从本页对应表格按顺序精读两到四篇，不要跨四条主线“扫论文”。每读一篇都回到[第 5 章](./05-论文脉络与阅读方法.md)的笔记模板，并在[项目](./06-入门项目.md)中复现或比较其关键假设。

## 🛤️ 一、先看四条主线

| 主线 | 真正要解决的问题 | 不能跳过的基础 | 读到后应能回答 |
| --- | --- | --- | --- |
| 生成式检索 | 用生成的标识或 token 找到文档，能否同时保证可扩展、可更新、相关性和速度？ | 词法/稠密检索、多阶段排序、seq2seq、约束解码 | 为什么生成文档 ID 不一定优于向量召回？ |
| 生成式推荐 | 用 token 化的物品和行为直接生成候选，怎样保留协同信号并保证候选合法？ | 协同过滤、序列建模、候选约束、top-k 评测 | token 设计如何影响冷启动、长尾和扩展性？ |
| 检索 Agent | 何时再检索、检索什么、如何筛选证据，并把多步轨迹变成可评测过程？ | 完整检索/RAG 链路、工具 API、证据评测 | 多步流程是否真的优于强单轮系统？ |
| 推荐 Agent | 如何在交互、用户建模、策略学习和安全约束中提高长期效用？ | 排序/决策、离线策略评价、用户建模 | Agent 带来的提升是否来自更好的策略而非语言包装？ |

## 🔎 二、生成式检索：从“生成 ID”到“相关性与规模”

### 脉络

1. **2023：索引和解码能否成立。** 研究重点是怎样设计可生成的文档标识、如何避免无效输出，以及生成式索引与传统索引之间的关系。
2. **2024：性能、相关性和可扩展性。** 工作开始把生成检索放到更严格的排序/多相关性和大规模条件下比较，而不是只证明“可以生成 ID”。
3. **2025–2026：更好的标识与训练信号。** 重点转向区分性 ID、面向文档的对比学习、增量/少样本索引和可微语义标识。

### 核心论文（按阅读顺序）

| 年份 | 已发表/录用论文 | venue | 它推进了什么 |
| --- | --- | --- | --- |
| 2023 | [Multiview Identifiers Enhanced Generative Retrieval](https://aclanthology.org/2023.acl-long.366/) | ACL 2023 Long | 用多视图标识缓解单一标识的信息不足，是理解文档 ID 设计的起点。 |
| 2023 | [Learning to Tokenize for Generative Retrieval](https://doi.org/10.52202/075280-2010) | NeurIPS 2023 | 将“如何分配和学习 token”明确为生成索引的核心问题。 |
| 2023 | [Nonparametric Decoding for Generative Retrieval](https://aclanthology.org/2023.findings-acl.801/) | Findings of ACL 2023 | 用外部非参数结构约束解码，直接面对无效/难扩展的生成结果。 |
| 2024 | [Scalable and Effective Generative Information Retrieval](https://doi.org/10.1145/3589334.3645477) | WWW 2024 | 讨论更贴近真实规模的效率与效果折中。 |
| 2024 | [Generative Retrieval as Multi-Vector Dense Retrieval](https://doi.org/10.1145/3626772.3657697) | SIGIR 2024 | 把生成式与多向量稠密表示联系起来，便于和强稠密基线公平比较。 |
| 2024 | [Learning to Rank in Generative Retrieval](https://doi.org/10.1609/aaai.v38i8.28717) | AAAI 2024 | 把生成结果的相关性排序纳入训练目标。 |
| 2025 | [Descriptive and Discriminative Document Identifiers for Generative Retrieval](https://doi.org/10.1609/aaai.v39i11.33253) | AAAI 2025 | 明确比较“可描述”和“可区分”两类标识，回答 ID 应具备什么性质。 |
| 2025 | [DOGR: Leveraging Document-Oriented Contrastive Learning in Generative Retrieval](https://doi.org/10.1609/aaai.v39i23.34654) | AAAI 2025 | 用文档级对比信号强化生成式索引的判别能力。 |
| 2026 | [Generative Retrieval with Few-Shot Indexing](https://doi.org/10.1007/978-3-032-21300-6_52) | ECIR 2026 | 讨论新文档很少时如何建立/更新索引。 |

### 做研究时的强制对照

所有生成式检索工作都至少应同 BM25、双塔检索和强重排器比较，并报告 Recall/nDCG/MRR、无效 ID 率、索引构建和更新成本、查询延迟以及数据规模变化曲线。只报告生成正确率或小数据集结果，不能证明检索能力。

## ✨ 三、生成式推荐：从语义 ID 到可学习 token 与工业规模

### 脉络

1. **2023：把物品视作可生成标识。** 生成式检索思想进入推荐，关键是怎样把协同信号编码进 ID，而非简单生成物品名称。
2. **2024：token 化成为中心。** 可学习的 item token、行为类型和多模态侧信息决定生成器能否区分物品并处理复杂历史。
3. **2025–2026：统一编码、上下文 token 和可部署性。** 研究开始处理语义与协同信息融合、序列动作分词、工业规模和可微 semantic ID。

### 核心论文（按阅读顺序）

| 年份 | 已发表/录用论文 | venue | 它推进了什么 |
| --- | --- | --- | --- |
| 2023 | [Recommender Systems with Generative Retrieval](https://arxiv.org/abs/2305.05065) | NeurIPS 2023 | 将生成检索用于推荐，是理解 semantic ID 与协同信息结合的关键起点。 |
| 2024 | [Towards Unified Multi-Modal Personalization: Large Vision-Language Models for Generative Recommendation and Beyond](https://arxiv.org/abs/2403.10667) | ICLR 2024 | 讨论多模态内容如何进入统一的生成式个性化框架。 |
| 2024 | [Learnable Item Tokenization for Generative Recommendation](https://arxiv.org/abs/2405.07314) | CIKM 2024 | 直接学习物品 token，是从“人工 ID”走向可优化标识的重要一步。 |
| 2024 | [Multi-Behavior Generative Recommendation](https://arxiv.org/abs/2405.16871) | CIKM 2024 | 将不同类型的用户行为纳入统一生成目标。 |
| 2025 | [ActionPiece: Contextually Tokenizing Action Sequences for Generative Recommendation](https://arxiv.org/abs/2502.13581) | ICML 2025 Spotlight | 把分词对象扩展到上下文相关的行为序列，改善长序列和组合行为表征。 |
| 2025 | [UNGER: Generative Recommendation with A Unified Code via Semantic and Collaborative Integration](https://arxiv.org/abs/2502.06269) | ACM TOIS 2025 | 用统一编码融合语义与协同信息，回应二者脱节问题。 |
| 2025 | [Generative Next POI Recommendation with Semantic ID](https://arxiv.org/abs/2506.01375) | KDD 2025 | 在时空序列场景检验 semantic ID 的生成与泛化。 |
| 2026 | [Differentiable Semantic ID for Generative Recommendation](https://arxiv.org/abs/2601.19711) | SIGIR 2026（已录用） | 将 semantic ID 的构建纳入端到端可微优化，是近期值得跟进的延伸。 |

### 做研究时的强制对照

必须同 Popular、BPR、SASRec/同类序列基线在**相同时间切分、候选集和评测协议**下比较。另报合法物品率、长尾/冷启动分组结果、推理延迟和显存/成本。生成一段流畅解释并不等于推荐更好。

## 🤖 四、检索 Agent：从主动检索到可审计的多步证据链

### 脉络

1. **2023：何时触发检索。** 模型不应固定地只检索一次；它需要根据不确定性选择继续查找证据。
2. **2024：Agent 组件进入信息访问流程。** 研究开始讨论规划、查询改写、工具选择、记忆和反馈如何服务于信息访问，而不是泛化地展示工具调用。
3. **2025：多 Agent 分工与工具选择。** 重点转向候选/证据筛选、图结构辅助和工具检索；评价必须检查每一步是否必要。

### 核心论文（按阅读顺序）

| 年份 | 已发表/录用论文 | venue | 它推进了什么 |
| --- | --- | --- | --- |
| 2023 | [Active Retrieval Augmented Generation](https://aclanthology.org/2023.emnlp-main.495/) | EMNLP 2023 | 以生成过程中的不确定性触发下一次检索，是主动检索的清晰基线。 |
| 2024 | [Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection](https://openreview.net/forum?id=hSyW5go0v8) | ICLR 2024 | 将是否检索、如何评估证据与自我反思写入训练/推理过程。 |
| 2024 | [Large Language Model Powered Agents for Information Retrieval](https://doi.org/10.1145/3626772.3661375) | SIGIR 2024 | 从信息访问系统视角梳理 Agent 的规划、工具、记忆与评价接口。 |
| 2025 | [MAIN-RAG: Multi-Agent Filtering Retrieval-Augmented Generation](https://aclanthology.org/2025.acl-long.131/) | ACL 2025 Long | 用多角色过滤减少错误或噪声证据，重点看分工是否优于单链路。 |
| 2025 | [GeAR: Graph-enhanced Agent for Retrieval-augmented Generation](https://aclanthology.org/2025.findings-acl.624/) | Findings of ACL 2025 | 通过图结构组织多跳证据，适合研究复杂关系下的检索决策。 |
| 2025 | [PORTS: Preference-Optimized Retrievers for Tool Selection with Large Language Models](https://aclanthology.org/2025.emnlp-main.507/) | EMNLP 2025 | 将“选哪个工具”本身建模为检索与偏好优化问题。 |

### 评价底线

每个 Agent 要同时报告最终任务表现、证据命中/支持度、无效工具调用率、平均步数、延迟和成本，并与强单轮检索/RAG 系统比较。没有逐步日志和消融，不能判断提升来自 Agent 还是来自更大的模型/更多上下文。

## 🛡️ 五、推荐 Agent：从安全、用户建模到长期策略

### 脉络

1. **2024：先认识攻击面。** 语言模型参与推荐后会产生新的操纵和安全风险，不能只讨论“更智能的交互”。
2. **2025：用户侧控制、用户表征和离线策略。** 研究把 Agent 具体化为保护用户、模拟/理解长期行为、以及在动态回报下学习策略。
3. **2026：记忆与协同。** 近期工作开始研究多 Agent 共享/更新长期偏好记忆，但仍必须用严谨的用户模拟和离线评价验证。

### 核心论文（按阅读顺序）

| 年份 | 已发表/录用论文 | venue | 它推进了什么 |
| --- | --- | --- | --- |
| 2024 | [CheatAgent: Attacking LLM-Empowered Recommender Systems via LLM Agent](https://doi.org/10.1145/3637528.3671837) | KDD 2024 | 从攻击视角说明 Agent 接入后为何需要安全与操纵防护。 |
| 2025 | [iAgent: LLM Agent as a Shield between User and Recommender Systems](https://aclanthology.org/2025.findings-acl.928/) | Findings of ACL 2025 | 将 Agent 放在用户一侧，研究偏好保护与可控交互。 |
| 2025 | [PersonaX: A Recommendation Agent Oriented User Modeling Framework for Long Behavior Sequence](https://aclanthology.org/2025.findings-acl.300/) | Findings of ACL 2025 | 面向长行为序列构建用户表征，是做仿真/长期交互的基础环节。 |
| 2025 | [DARLR: Dual-Agent Offline Reinforcement Learning for Recommender Systems with Dynamic Reward](https://doi.org/10.1145/3726302.3729942) | SIGIR 2025 | 把 Agent 明确落在动态回报下的离线策略学习，而非仅生成文本。 |
| 2025 | [STARec: An Efficient Agent Framework for Recommender Systems via Autonomous Deliberate Reasoning](https://doi.org/10.1145/3746252.3760995) | CIKM 2025 | 探索受限推理流程如何服务候选判断，需重点审视效率与真实收益。 |
| 2026 | [MemRec: Collaborative Memory-Augmented Agentic Recommender System](https://aclanthology.org/2026.acl-long.2061/) | ACL 2026 Main（已录用） | 研究长期记忆协同；应特别检查用户模型偏差和记忆污染。 |

### 评价底线

不要以语言流畅、个别案例或单一离线分数证明 Agent 有效。至少应比较非 Agent 策略，报告短期准确性、长期/分组效用、交互轮数、成本、鲁棒性与安全性；若使用用户模拟器，应说明模拟偏差如何影响结论。

## 📚 六、给新生的精读与复现顺序

1. 先完整跑通一条传统或神经基线，理解数据切分、候选、评价和错误案例。
2. **生成式检索**：Multiview ID → Nonparametric Decoding → Multi-Vector → DOGR。
3. **生成式推荐**：NeurIPS 2023 → Learnable Item Tokenization → ActionPiece → UNGER。
4. **检索 Agent**：FLARE → Self-RAG → MAIN-RAG；每步同单轮系统对比。
5. **推荐 Agent**：iAgent/PersonaX → DARLR → STARec；先明确用户模型和策略评价，再做复杂协同。

这不是“越新越好”的列表。每条线的最后一篇只是当前脉络的一个延伸；研究价值来自针对明确失败模式提出并验证改进，而不是给系统加上生成或 Agent 标签。

完成本章后，下一步不是继续堆论文，而是写出一个具体扩展计划：要解决的失败、选用的直接对照、复现设置、评价指标和终止条件。计划的论证与写作检查回到[科研方法](./09-如何做好科研.md)。
