# LLM 学习总入口

> 把 `llm-master` 的六阶段中文教程与 `Awesome-AI-LLM-Roadmap` 的 31 个开源项目整理成一张可点击的学习地图。
>
> 教程正文在 [Hjz-101/llm-master](https://github.com/Hjz-101/llm-master)，原始路线来源 [youngyangyang04/llm-master](https://github.com/youngyangyang04/llm-master)；项目清单来源 [pulj26pulj26/Awesome-AI-LLM-Roadmap](https://github.com/pulj26pulj26/Awesome-AI-LLM-Roadmap)。

## 怎么用

1. 打开 **在线学习页**（推荐）：[大模型学习总入口 · LLM Study Hub](https://kcntrv122p08.doubao.link/app/app_17n0fpnwndj) —— 单页网页，支持搜索、分阶段勾选打卡，进度保存在本机浏览器。
2. 想离线用：本次生成的单页文件在本机 `D:\课设\项目\llm-study-hub\portal.html`，双击用浏览器打开即可（数据已内联，不依赖服务器）。
3. 或者直接在本 README 里点击下方任意文章 / 项目链接开始学习。
4. 每阶段读完后完成「阶段项目」和「完成标志」自测，再进入下一阶段。

## 六阶段学习路线（点击直达教程）

### 阶段 0 · 建立全局认知（第 1 周）

**目标**：先拿到整张地图，再写出第一个能稳定调用模型的程序。

| # | 文章（点击学习） | 预计 | 读完要能回答 |
|---|---|---|---|
| 0.1 | [2026最全大模型学习路线：从零入门到上手项目，该按什么顺序学](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/intro/llm_learning_roadmap.md) | 30 min | 从零到项目应该按什么顺序学？ |
| 0.2 | [大模型应用开发到底在做什么：和算法岗区别、日常关注什么、核心模块](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/intro/app_dev_overview.md) | 25 min | 应用开发和算法岗、传统后端差在哪？日常关注什么？ |
| 0.3 | [大模型应用开发岗、算法岗、C++/Java/Go 开发岗到底什么区别](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/intro/application_development.md) | 20 min | 现有的 Java 后端基础能迁移到哪些岗位？ |
| 0.4 | [大模型关键词全解：从 Prompt 到 Agent 到 MCP，一篇搞懂 13 个核…](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/intro/llm_keywords.md) | 40 min | Prompt、上下文、Token、RAG、Agent、MCP、微调分别解决什么问题？ |
| 0.5 | [大模型到底是怎么训练出来的：预训练、模型参数、SFT 微调、RLHF 对齐、推理](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/intro/how_llm_trained.md) | 30 min | 预训练、SFT、RLHF、推理各做什么？ |
| 0.6 | [大模型怎么接入真实应用？从聊天框到业务系统的完整链路](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/model_integration.md) | 30 min | 一次模型请求从业务系统到返回结果经过哪些环节？ |
| 0.7 | [Token、成本与延迟：大模型 API 计费、TTFT、TPOT 与应用优化](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/token_cost_latency.md) | 30 min | 输入/输出 Token 怎么计费？TTFT 和 TPOT 指什么？ |

**完成标志**：能画出一次模型请求的完整链路，能解释技术版图和岗位边界。

### 阶段 1 · 模型调用基本功（第 2–3 周）

**目标**：从「会聊天」变成「会开发」，掌握 Prompt、结构化输出、流式响应、工具调用、上下文、成本和延迟。

| # | 文章（点击学习） | 预计 | 读完要能回答 |
|---|---|---|---|
| 1.1 | [Prompt Engineering 不是「写提示词」：结构化 Prompt 设计、…](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/prompt_engineering.md) | 40 min | System/User/Assistant 各管什么？结构化 Prompt 怎么写？ |
| 1.2 | [Few-shot、CoT 与自我反思：示例学习、思维链提示和自检机制怎么选](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/prompt_fewshot_cot_reflection.md) | 35 min | 示例学习、思维链、自我反思分别适合什么场景？ |
| 1.3 | [大模型结构化输出：为什么自然语言不稳定，JSON Schema 怎么约束](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/structured_output.md) | 35 min | 为什么自然语言输出不稳定？JSON Schema 如何约束？ |
| 1.4 | [大模型同步、异步、流式输出怎么选？三种调用方式详解](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/streaming_output.md) | 30 min | 三种调用方式怎么选？流式（SSE）怎么工作？ |
| 1.5 | [Function Calling 详解：大模型怎么调用工具，为什么是 Agent 的基础](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/function_calling.md) | 45 min | 模型如何调用工具？一次工具调用包含哪些回合？ |
| 1.6 | [上下文窗口有多大？Context Engineering、滑动窗口、摘要压缩与记忆管…](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/context_engineering.md) | 35 min | 上下文窗口怎么管理？滑动窗口、摘要压缩、记忆何时用？ |
| 1.7 | [多模态大模型入门](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/multimodal_intro.md) | 40 min | 图片/语音如何变成 Token？多模态成本怎么控？ |
| 1.7 | [多模态应用场景](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/multimodal_use_cases.md) | 40 min | 图片/语音如何变成 Token？多模态成本怎么控？ |
| 1.7 | [多模态成本与延迟](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/multimodal_cost.md) | 40 min | 图片/语音如何变成 Token？多模态成本怎么控？ |

**阶段项目**：实现一个支持流式输出、JSON Schema 结构化返回、Function Calling、超时重试和 Token 成本统计的最小业务服务。

**完成标志**：能独立写出带流式、结构化、成本统计的接口，并解释每个设计选择。

### 阶段 2 · 构建可评估的 RAG（第 4–5 周）

**目标**：打通「文档处理 → 切片 → Embedding → 召回 → Rerank → 生成 → 引用 → 评估」完整链路。

| # | 文章（点击学习） | 预计 | 读完要能回答 |
|---|---|---|---|
| 2.1 | [为什么有了大模型还需要 RAG？幻觉、私有知识、时效性四大问题](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/why_rag.md) | 25 min | 幻觉、私有知识、时效性、不可追溯分别是什么问题？ |
| 2.2 | [RAG 完整链路拆解：离线阶段和在线阶段到底做了什么](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/chain_of_rag.md) | 35 min | 离线阶段和在线阶段各做什么？ |
| 2.3 | [RAG 切片策略：固定长度、递归字符、语义切分、结构感知四种方式对比](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/how_to_chunking.md) | 35 min | 四种切片方式怎么选？chunk 大小和重叠怎么定？ |
| 2.4 | [Embedding 是什么：语义压缩、模型选型、和 Rerank 的区别](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/embedding.md) | 30 min | Embedding 和 Rerank 各管什么？ |
| 2.5 | [向量数据库解决了什么问题：为什么不能用 MySQL 做向量检索、ANN 索引原理](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/vector_database.md) | 35 min | 为什么不能用 MySQL 做向量检索？ANN 索引原理？ |
| 2.6 | [RAG 系统答不准的常见问题：检索侧五类、生成侧四类问题逐一排查](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/rag_problems.md) | 35 min | 答不准时先查什么、后查什么？ |
| 2.7 | [RAG 优化思路：Query 改写、混合检索、Rerank、父子块检索、Contex…](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/rag_optimization.md) | 40 min | 这些优化手段怎么组合、各自代价是什么？ |
| 2.8 | [长文档与代码 RAG 怎么检索？结构化切分、Parent-Child、AST 与版本…](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/long_document_code_retrieval.md) | 30 min | 长文档和代码库检索的特殊处理有哪些？ |
| 2.9 | [RAG 评估体系：检索召回率、精准率、MRR、NDCG 与 RAGAS 框架详解](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/rag_evaluation.md) | 40 min | 每个指标衡量什么？怎么搭离线评测集？ |
| 2.10 | [Agentic RAG 是什么？从传统 RAG、Advanced RAG 到智能体检…](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/intro/agentic_rag.md) | 30 min | 传统 RAG 到 Agentic RAG 的演进是什么？ |
| — | [面试官怎么问 RAG？RAG 高频面试题、项目链路、选型优化与指标回答框架（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/rag_interview_framework.md) | — | — |
| — | [2026 年 RAG 大厂面试题汇总（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/interview/llm/rag_interview.md) | — | — |
| — | [RAG 落地最难的地方在哪（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/interview/llm/rag_hardest_parts_interview.md) | — | — |
| — | [GraphRAG 与 LightRAG 大厂面试题汇总（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/interview/llm/graphrag_interview.md) | — | — |

**阶段项目**：准备 20–50 篇自己的文档（课程资料 / 项目文档），做一个有混合检索、答案引用、离线评测集（约 50 条问答）和 Bad Case 分类的知识库。

**完成标志**：有混合检索、答案引用、离线评测集和错误分析的知识库；能说清每个环节的取舍。

### 阶段 3 · 从 Workflow 走向 Agent（第 6–7 周）

**目标**：理解什么时候需要 Agent，掌握工具契约、状态、记忆、规划、权限、失败恢复和评估。

| # | 文章（点击学习） | 预计 | 读完要能回答 |
|---|---|---|---|
| 3.1 | [Agent 到底是什么？和普通大模型问答、ChatBot、Workflow 有什么区别](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/agent_intro.md) | 30 min | Agent 的边界在哪？ |
| 3.2 | [Agent vs Workflow：什么时候根本不需要 Agent，别把简单流程做复杂](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/agent_vs_workflow.md) | 30 min | 什么时候用固定流程就够了？ |
| 3.3 | [工具设计决定 Agent 上限：Tool Use、Function Calling、…](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/agent_tool_design.md) | 40 min | 一个好工具应该长什么样？ |
| 3.4 | [ReAct、Reflection、规划执行：Agent 三种常见思路怎么选](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/react_reflection_planning.md) | 40 min | 三种思路的区别和适用场景？ |
| 3.5 | [Plan-and-Execute 怎么落地成 DAG 执行器？拓扑调度、Checkp…](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/plan_execute_dag.md) | 35 min | DAG 执行、Checkpoint 和局部重规划怎么实现？ |
| 3.6 | [MCP 协议详解：Agent 工具调用的新标准，和 Function Calling…](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/mcp_protocol.md) | 40 min | MCP 是什么？和 Function Calling 的关系？ |
| 3.7 | [Agent 的记忆：短期记忆、长期记忆、RAG 到底什么关系](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/agent_memory.md) | 35 min | 三种记忆各存什么、存多久？ |
| 3.8 | [Agent 为什么容易翻车？死循环、误调用、上下文污染、权限越界怎么兜底](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/agent_failure_modes.md) | 35 min | 常见失败模式和兜底手段？ |
| 3.9 | [Agent 怎么评估？任务完成率、步骤效率、错误恢复率和可靠性度量](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/agent_evaluation.md) | 35 min | 评估 Agent 看哪些指标？ |
| 3.10 | [Planner、Worker、Reviewer 怎么分工？Multi-Agent 角…](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/multi_agent_roles.md) | 35 min | 多 Agent 怎么分工与验收？ |
| 3.11 | [多 Agent 上下文、消息和 Token 怎么治理？独立 Thread、Artif…](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/multi_agent_context_governance.md) | 30 min | 多 Agent 的上下文和预算怎么管？ |
| 3.12 | [2026 最全 AI Agent 学习路线](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/agent_learning_roadmap.md) | 20 min | 从零学 Agent 开发的顺序是什么？ |
| — | [2026 年 Agent/大模型大厂面试题汇总（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/interview/llm/agent_interview.md) | — | — |
| — | [Agent 上下文漂移与工具调用幻觉大厂面试题（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/interview/llm/agent_drift_hallucination_interview.md) | — | — |
| — | [Agent 幻觉控制大厂面试题（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/interview/llm/agent_hallucination_control_interview.md) | — | — |
| — | [Harness Engineering 大厂面试题汇总（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/interview/llm/harness_interview.md) | — | — |
| — | [生产级 Agent 全景面试详解（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/interview/llm/production_agent_architecture_harness_org_talent.md) | — | — |

**阶段项目**：一个具有权限边界、Checkpoint、失败恢复、全链路 Trace 和固定评测集的工具型 Agent。

**完成标志**：Agent 可中断、可恢复、可追踪、可评估；能说清工具设计、失败模式和权限边界。

### 阶段 4 · 补齐生产工程能力（第 8 周）

**目标**：把 Demo 变成可上线服务：部署、缓存、量化、限流、超时、重试、监控、压测和容量规划。

| # | 文章（点击学习） | 预计 | 读完要能回答 |
|---|---|---|---|
| 4.1 | [大模型部署方案怎么选？云 API、托管推理、自部署与 vLLM、SGLang 选型](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/deployment_options.md) | 35 min | 四种部署方式怎么选？ |
| 4.2 | [KV Cache 为什么会吃光显存？PagedAttention、Prefix Ca…](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/kv_cache_paged_attention.md) | 40 min | 为什么 KV Cache 吃显存？PagedAttention 怎么省？ |
| 4.3 | [大模型量化怎么选？FP8、INT8、W4A16、AWQ、GPTQ、GGUF 与 KV…](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/model_quantization.md) | 35 min | 各种量化方案怎么选？代价是什么？ |
| 4.4 | [大模型服务怎么压测？TTFT、TPOT、P99、吞吐、Goodput 与容量规划](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/stress_testing.md) | 40 min | 这些指标怎么测、怎么用来算容量？ |
| 4.5 | [大模型应用怎么稳定上线？LLM 网关、限流、监控、灰度发布与回滚](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/production_reliability.md) | 40 min | 上线后的可靠性手段有哪些？ |
| — | [SFT、RLHF、DPO 微调方法全景认知（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/finetuning_sft_rlhf_dpo.md) | — | — |
| — | [LoRA、QLoRA 低秩微调详解（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/lora_qlora.md) | — | — |
| — | [什么时候微调、什么时候 RAG？（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/finetuning_vs_rag.md) | — | — |
| — | [大模型蒸馏到底是什么（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/intro/model_distillation.md) | — | — |
| — | [面试官怎么问微调？应用开发者该怎么答（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/finetuning_interview.md) | — | — |
| — | [大模型微调面试详解：SFT、RLHF、DPO、PPO（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/interview/llm/finetuning_sft_rlhf_interview.md) | — | — |

**阶段项目**：给阶段 2 或阶段 3 的服务做生产化改造，交一份包含 P99、TTFT、TPOT、Goodput 和容量估算的报告（可用 Locust / JMeter 等压测自己的服务）。

**完成标志**：能针对目标流量给出模型与部署方式、显存估算、TTFT/TPOT/P99 指标、压测方法、容量余量和降级策略。

### 阶段 5 · 理解原理，准备面试（第 9–10 周）

**目标**：从应用开发者视角理解 Transformer，把知识、项目与工程取舍整理成有证据的面试表达。

| # | 文章（点击学习） | 预计 | 读完要能回答 |
|---|---|---|---|
| 5.1 | [为什么大模型绕不开 Transformer？RNN、CNN 与自注意力的并行训练和长…](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/transformer/transformer_base_1.md) | 25 min | 自注意力解决了 RNN/CNN 的什么问题？ |
| 5.2 | [Transformer 数据流详解：从 Token、Embedding、Attent…](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/transformer/transformer_data_flow.md) | 35 min | 从 Token 到生成，数据经过哪些层？ |
| 5.3 | [Attention 到底在干嘛？Query、Key、Value 角色解析](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/transformer/qkv.md) | 40 min | Q、K、V 各是什么角色？ |
| 5.4 | [Attention 计算全过程：从 QK 转置到 Softmax 加权求和一步步拆解](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/transformer/qkv_cal.md) | 40 min | 每一步矩阵的形状和含义？ |
| 5.5 | [Multi-Head Attention 详解：为什么一个头不够，多头怎么拆分和拼接](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/transformer/mha.md) | 35 min | 为什么要多头？怎么拆分和拼接？ |
| 5.6 | [位置编码详解：Transformer 为什么必须知道 Token 顺序](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/transformer/pos_encode.md) | 30 min | 正弦位置编码怎么工作？ |
| 5.7 | [一层 Transformer Block 长什么样？自注意力、FFN、残差、Laye…](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/transformer/transformer_structure.md) | 35 min | 一层 Block 由哪些部分组成？ |
| 5.8 | [残差连接、LayerNorm、FFN：Transformer 里缺一不可的配角组件](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/transformer/ffn_ln.md) | 35 min | 这三个组件各解决什么问题？ |
| 5.9 | [Transformer 三种架构详解：Encoder-only、Decoder-on…](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/transformer/transformer_base_encoder_decoder.md) | 30 min | 三种架构分别适合什么任务？ |
| — | [手撕 Attention（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/transformer/attention_code.md) | — | — |
| — | [手撕 Multi-Head Attention（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/transformer/mha_code.md) | — | — |
| — | [手撕 FFN（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/transformer/fnn_code.md) | — | — |
| — | [手撕 LayerNorm 与残差（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/transformer/layernorm_residual_code.md) | — | — |
| — | [手撕 Transformer Block（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/transformer/transformer_block_code.md) | — | — |
| — | [手撕 Tiny Transformer（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/transformer/tiny_transformer_code.md) | — | — |
| — | [BERT：双向编码的代表（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/transformer/bert.md) | — | — |
| — | [GPT：为什么自回归成为主流（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/transformer/gpt_autoregressive.md) | — | — |
| — | [T5：Encoder-Decoder 的代表作（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/transformer/t5.md) | — | — |
| — | [MoE 稀疏专家网络（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/transformer/moe.md) | — | — |
| — | [手撕 MoE-FFN（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/transformer/moe_ffn_code.md) | — | — |
| — | [现代 LLM 四大改进：RoPE、RMSNorm、SwiGLU、GQA（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/transformer/modern_llm_improvements.md) | — | — |
| — | [Transformer 大厂面试题汇总（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/interview/llm/transformer_interview.md) | — | — |
| — | [2026 年 RAG 大厂面试题汇总（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/interview/llm/rag_interview.md) | — | — |
| — | [2026 年 Agent/大模型大厂面试题汇总（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/interview/llm/agent_interview.md) | — | — |
| — | [大模型微调面试详解（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/interview/llm/finetuning_sft_rlhf_interview.md) | — | — |
| — | [2026 年 Vibe Coding 大厂面试题汇总（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/interview/llm/vibe_coding_interview.md) | — | — |
| — | [2026 最全大模型面经汇总（总目录）（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/interview/llm/README.md) | — | — |

**完成标志**：能手写最小 Transformer；能用上面六个环节讲清四个项目里的取舍和指标。

### 选修：AI 编程专题（贯穿全程，随时看）

**目标**：工程化开发工作流，随时穿插学习

| # | 文章（点击学习） | 预计 | 读完要能回答 |
|---|---|---|---|
| — | [AI 编程产品三层架构（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/intro/ai-coding-three-layers.md) | — | — |
| — | [为什么 Agent 时代都在做 CLI（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/claude/agent_cli.md) | — | — |
| — | [Claude Code 完整使用指南（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/claude/claude_code_toolkit_guide.md) | — | — |
| — | [从 CLAUDE.md 到 Hooks、Skills、Subagents（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/claude/claude_code_extensions_evolution.md) | — | — |
| — | [Claude Code 怎么读懂大代码库（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/claude/claude_code_large_codebase.md) | — | — |
| — | [Prompt Cache、Plan Mode 与上下文压缩（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/claude/claude_prompt_cache.md) | — | — |
| — | [Loop Engineering 实战（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/claude/loop_engineering_guide.md) | — | — |
| — | [动态工作流（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/claude/dynamic_workflows.md) | — | — |
| — | [大规模代码迁移案例（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/claude/ai_code_migration.md) | — | — |
| — | [AI 原生软件研发工作流（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/claude/ai_native_sdlc_playbook.md) | — | — |
| — | [Spec-Driven Development（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/interview/llm/spec_driven_development_interview.md) | — | — |
| — | [Vibe Coding 避坑指南（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/interview/llm/vibe_coding_backup_engineering.md) | — | — |
| — | [AI 增强开发三件套（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/interview/llm/ai_enhanced_development_openspec_superpowers_gstack.md) | — | — |
| — | [Prompt、Context、Harness 与 Loop 的分工（选读）](https://github.com/Hjz-101/llm-master/blob/main/docs/llm/app/prompt_context_harness_loop.md) | — | — |

---

## 31 个开源项目实战清单（点击直达项目）

### 第一阶段 · 零基础入门（8 个）

| 模块 | 项目（点击直达） | Star | 难度 | 属性 | 前置要求 | 预计耗时 | 一句话心得 / 避坑 |
|---|---|---|---|---|---|---|---|
| Python 基础 | [jackfrued/Python-100-Days](https://github.com/jackfrued/Python-100-Days) | ⭐ 187.9k | 🟢 入门 | 🌟 必学 | 无前置，免费 | 选读前 15 天约 1–2 周 | 经典中文教程。避坑：不用全看！重点看前 15 天的语法和基础，后面的 Web 开发部分可以先跳过，直接进入 AI 库… |
| Python 基础 | [tangyudi/Ai-Learn](https://github.com/tangyudi/Ai-Learn) | ⭐ 13.5k | 🟢 入门 | 💡 推荐 | 无前置，免费 | 2–3 天 | 适合小白建立大局观。心得：跟着里面的实战案例敲代码，能快速消除对 AI 的陌生感。 |
| 提示词工程 | [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | ⭐ 80.2k | 🟢 入门 | 🌟 必学 | 无前置；英文（有中文译本） | 2–3 天 | 提示词就是新时代的"编程语言"。心得：重点看 Few-shot 和 Chain-of-Thought (CoT) 章… |
| 提示词工程 | [anthropics/prompt-eng-interactive-tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) | ⭐ 39.6k | 🟢 入门 | 💡 推荐 | 需 Anthropic API Key（有免费额度） | 半天 | Anthropic 官方互动教程。心得：别光看文档，直接用 Jupyter Notebook 跑起来，立刻就能看到 … |
| API 实战 | [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | ⭐ 77.2k | 🟢 入门 | 🌟 必学 | 需 API Key（按量付费，可换国产模型平替） | 按需查阅 | 官方 API"字典"。避坑：不要从头读到尾，遇到具体需求（如流式输出、Function Calling）时，直接按目… |
| 入门导学 | [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | ⭐ 123.9k | 🟢 入门 | 🌟 必学 | 无前置；有中文翻译 | 1–2 周 | 微软官方 21 节生成式 AI 入门课，每课配代码与视频。心得：把它当作全程的"地图"，后面任何模块学卡住了，都可以… |
| 入门导学 | [dair-ai/ML-YouTube-Courses](https://github.com/dair-ai/ML-YouTube-Courses) | ⭐ 17.5k | 🟢 入门 | 💡 推荐 | 无前置；英文视频 | 自选进度 | 机器学习 / AI 优质视频课程合集。心得：喜欢视频学习的从这里挑课，配合 Python-100-Days 边学边练… |
| 提示词工程 | [f/prompts.chat](https://github.com/f/prompts.chat) | ⭐ 177.9k | 🟢 入门 | 💡 推荐 | 无前置，免费 | 随手查阅 | 最大提示词合集（原 Awesome ChatGPT Prompts），直接抄着用。避坑：收藏不等于掌握，挑 10 个… |

**🎯 阶段产出物**：一个能跑的 LLM API 调用脚本 + 一份 10 条提示词模板

**✅ 验证标准**：脚本能完成多轮对话并支持流式输出；10 条模板都来自你真实会用的场景，且各自跑通过一次。

### 第二阶段 · RAG 开发（6 个）

| 模块 | 项目（点击直达） | Star | 难度 | 属性 | 前置要求 | 预计耗时 | 一句话心得 / 避坑 |
|---|---|---|---|---|---|---|---|
| LangChain | [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | ⭐ 149.9k | 🟡 进阶 | 🌟 必学 | Python 熟练 + API Key | 约 1 周 | 目前最主流的 LLM 应用框架。避坑：LangChain 更新极快，很多网上的老教程代码会报错，一定要看官方最新文档… |
| LangChain | [chatchat-space/Langchain-Chatchat](https://github.com/chatchat-space/Langchain-Chatchat) | ⭐ 38.7k | 🟡 进阶 | 💡 推荐 | 中文文档；Docker，建议 8G+ 显存或接在线 API | 1–2 天部署 | 适合想快速搭建私有知识库的人。心得：直接按文档一键部署，先跑通体验，再去研究它内部的 RAG 检索是怎么做的。 |
| 项目实战 | [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | ⭐ 94.5k | 🔴 高阶 | 💡 推荐 | Docker；建议有 GPU | 2–3 天 | 企业级 RAG 引擎。心得：它的深度文档解析（如处理复杂 PDF 表格）做得极好，做严肃商业项目可以参考它的架构。 |
| 项目实战 | [HKUDS/LightRAG](https://github.com/HKUDS/LightRAG) | ⭐ 40.8k | 🟡 进阶 | 💡 推荐 | 先懂 RAG 基础 + API Key | 2–3 天 | 知识图谱 + 双层检索。避坑：如果你的数据没有明显的实体关系（比如只是一堆散文），不要用这个，反而增加复杂度。适合处… |
| 知识库构建 | [run-llama/llama_index](https://github.com/run-llama/llama_index) | ⭐ 53.0k | 🟡 进阶 | 🌟 必学 | Python + API Key；有中文社区教程 | 3–5 天 | RAG 构建神器，数据连接器极强。心得：LangChain 偏重流程编排，LlamaIndex 偏重数据索引与检索。… |
| 知识库构建 | [langgenius/dify](https://github.com/langgenius/dify) | ⭐ 161.5k | 🟢 入门 | 🌟 必学 | Docker；中文文档；可接免费额度模型 | 半天出 Demo | 可视化搭建 RAG 与 Agent 工作流的一体化平台。心得：拖拖拽拽就能出 demo，先快速建立成就感，再回头读源… |

**🎯 阶段产出物**：一个本地知识库问答 Demo + 一份切分策略对比记录

**✅ 验证标准**：Demo 能对 3 个预设问题返回带出处（来源文档 / 段落）的答案；至少对比过 2 种切分策略并记录了效果差异——这是"我不仅跑通了，还调过"的信号。

### 第三阶段 · 智能体与架构（9 个）

| 模块 | 项目（点击直达） | Star | 难度 | 属性 | 前置要求 | 预计耗时 | 一句话心得 / 避坑 |
|---|---|---|---|---|---|---|---|
| AI Agent | [microsoft/autogen](https://github.com/microsoft/autogen) | ⭐ 61.9k | 🟡 进阶 | 💡 推荐 | Python + API Key；英文文档 | 3–5 天 | 微软多智能体框架。心得：非常适合研究多 Agent 之间的通信机制，看它的官方示例能学到很多架构设计思路。 |
| AI Agent | [FoundationAgents/MetaGPT](https://github.com/FoundationAgents/MetaGPT) | ⭐ 71.4k | 🟡 进阶 | 💡 推荐 | Python + API Key；中文文档 | 2–3 天 | 角色扮演类 Agent 标杆。心得：看看它是如何通过 Prompt 把一个任务拆解成"产品经理、架构师、程序员"等角… |
| AI Agent | [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) | ⭐ 61.1k | 🟡 进阶 | 🌟 必学 | Python + API Key | 1–2 天 | 比 AutoGen 更易上手。避坑：不要把复杂的业务逻辑硬塞给 CrewAI，它更适合做流程清晰、角色明确的任务编排… |
| Transformer | [datawhalechina/happy-llm](https://github.com/datawhalechina/happy-llm) | ⭐ 35.0k | 🔴 高阶 | 🌟 必学 | PyTorch 基础；中文教程 | 1–2 周 | 中文手搓大模型教程。心得：想彻底弄懂 Attention 机制，一定要跟着敲一遍，跑通一次前向传播，比看 100 篇… |
| Transformer | [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | ⭐ 108.7k | 🔴 高阶 | 💡 推荐 | PyTorch 基础；英文（有中文版配套书） | 2–4 周 | 全球知名的硬核教程。避坑：需要一定的 PyTorch 基础，如果看不懂，先回去补 PyTorch，不要硬啃。 |
| AI Agent | [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | ⭐ 188.1k | 🟡 进阶 | 💡 推荐 | Docker + API Key | 1–2 天体验 | 自主智能体的开山项目。心得：重点看它的任务拆解与工具调用循环，这是后来所有 Agent 框架的思想源头。 |
| AI Agent | [All-Hands-AI/OpenHands](https://github.com/All-Hands-AI/OpenHands) | ⭐ 93.9k | 🔴 高阶 | 💡 推荐 | Docker + API Key | 2–3 天 | AI 驱动的软件开发智能体（原 OpenDevin）。心得：想理解"AI 程序员"如何读写代码、执行命令，精读它的架… |
| Transformer | [huggingface/transformers](https://github.com/huggingface/transformers) | ⭐ 169.3k | 🟡 进阶 | 🌟 必学 | PyTorch 基础 | 约 1 周（按需） | 预训练模型事实标准库。避坑：不要试图通读源码，先熟练掌握 pipeline 和 Trainer 两条主线，用到哪查到哪。 |
| Transformer | [karpathy/nanoGPT](https://github.com/karpathy/nanoGPT) | ⭐ 64.9k | 🔴 高阶 | 💡 推荐 | PyTorch + GPU（可用 Colab 免费额度） | 2–3 天 | Karpathy 手写最小 GPT，千行代码训一个模型。心得：配合 happy-llm 一起敲，跑通一次完整训练，对… |

**🎯 阶段产出物**：一个带重试 / 降级逻辑的单 Agent 工作流 + 一份失败日志

**✅ 验证标准**：故意制造一次工具调用失败，Agent 能按预期重试或降级，且失败日志完整可复盘——它把"我搭了个 Agent"升级为"我处理过 Agent 的失败"。

### 第四阶段 · 模型优化与部署（8 个）

| 模块 | 项目（点击直达） | Star | 难度 | 属性 | 前置要求 | 预计耗时 | 一句话心得 / 避坑 |
|---|---|---|---|---|---|---|---|
| 微调 | [hiyouga/LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory) | ⭐ 76.1k | 🟡 进阶 | 🌟 必学 | 中文文档；GPU（可用 Colab / AutoDL 低价租用） | 1–2 天跑通 LoRA | 微调界的"傻瓜相机"。心得：支持模型极多，UI 界面极其友好。新手第一次跑微调（LoRA），用这个绝对有成就感，不易… |
| 量化 | [microsoft/BitNet](https://github.com/microsoft/BitNet) | ⭐ 42.3k | 🔴 高阶 | 💡 推荐 | 推理框架基础；以了解原理为主 | 1 天读文档 | 微软 1-bit 大模型推理框架。心得：代表了前沿的极限量化技术，面试时聊到这个能极大加分。 |
| 量化 | [kvcache-ai/ktransformers](https://github.com/kvcache-ai/ktransformers) | ⭐ 19.7k | 🔴 高阶 | 💡 推荐 | 需要 GPU 环境 | 先读架构文档再实操 | 异构推理优化。避坑：量化部署非常吃硬件配置，如果没有相应的 GPU 环境，建议先看懂它的架构文档，不要盲目实操。 |
| 多模态 (CLIP) | [mlfoundations/open_clip](https://github.com/mlfoundations/open_clip) | ⭐ 14.3k | 🟡 进阶 | 🌟 必学 | PyTorch + GPU | 3–5 天 | 跨模态基石。心得：理解"图文对齐"的最佳切入点，重点跑一下 Zero-shot 分类和图文检索的 Demo。 |
| 多模态 (CLIP) | [OFA-Sys/Chinese-CLIP](https://github.com/OFA-Sys/Chinese-CLIP) | ⭐ 6.1k | 🟡 进阶 | 💡 推荐 | 中文文档；GPU | 1–2 天 | 中文多模态首选。避坑：做中文电商图文检索或跨模态搜索，直接用这个，别用原版 CLIP，中文语义对齐效果好得多。 |
| 量化 | [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) | ⭐ 135.8k | 🟡 进阶 | 🌟 必学 | 无 GPU 也可（CPU 推理） | 半天跑通 | C/C++ 本地推理引擎，GGUF 量化格式的发源地。心得：量化部署的核心基石，后续几乎所有"本地跑大模型"的工具都… |
| 部署 | [ollama/ollama](https://github.com/ollama/ollama) | ⭐ 187.7k | 🟢 入门 | 🌟 必学 | 无前置；普通笔记本即可 | 10 分钟 | 一行命令本地跑大模型。心得：学习期最省心的模型运行环境，与 LLaMA-Factory 组合即可覆盖大部分"微调 +… |
| 多模态 (CLIP) | [openai/CLIP](https://github.com/openai/CLIP) | ⭐ 34.6k | 🟡 进阶 | 💡 推荐 | PyTorch 基础 | 1–2 天 | 图文跨模态模型的官方实现。心得：先读论文配套代码理解对比学习思想，再用 open_clip 做训练实践，一理论一动手… |

**🎯 阶段产出物**：一次 LoRA 微调或量化实验记录 + 前后对比数据

**✅ 验证标准**：同一组测试题在微调 / 量化前后的回答对比（截图或文字记录均可）。不需要跑出 SOTA，但要有"我动手调过"的证据。

---

## 使用提示

- 第一轮只碰 🟢「直接可做」的项目；🟡 需要 API Key；🔴 需要 GPU 或 PyTorch / Transformer 基础。
- 原理和概念以 `llm-master` 六阶段为主线，开源项目用来动手练。
- 项目清单为个人整理资料，动手前请核对各项目最新官方文档。

## 配套仓库

- 教程与学习计划：[Hjz-101/llm-master](https://github.com/Hjz-101/llm-master)（`study/` 目录有学习计划、进度表、笔记模板）

- 原始路线：[youngyangyang04/llm-master](https://github.com/youngyangyang04/llm-master)

- 开源项目清单：[pulj26pulj26/Awesome-AI-LLM-Roadmap](https://github.com/pulj26pulj26/Awesome-AI-LLM-Roadmap)
