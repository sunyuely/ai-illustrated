# AI 原理 · 交互式图解

用可以动手的小实验，把大模型背后的原理拆开看。每个专题都是一个单文件、纯前端的交互页面，离线也能看。

**在线体验：<https://sunyuely.github.io/ai-illustrated/>**

[![预览](poster.png)](https://sunyuely.github.io/ai-illustrated/)

## 专题

| 专题 | 简介 | 直达 |
| --- | --- | --- |
| **大语言模型，到底怎么工作？** | 8 个交互实验：预测下一个 token、分词、Embedding、注意力、Transformer、温度采样、三阶段训练、局限与延伸 | [llm/](https://sunyuely.github.io/ai-illustrated/llm/) |
| **大模型会胡说八道，那就让它开卷考试** | 8 个交互实验：切块、向量与关键词混合检索、Prompt 预算、生成与引用溯源、故障排查、RAG / 微调 / 工具调用怎么选 | [rag/](https://sunyuely.github.io/ai-illustrated/rag/) |
| **模型怎么学会自己动手？** | 8 个交互实验：纯聊天 vs Agent、最小循环、工具定义、调用协议、ReAct 与 Function Calling、出错处理、记忆与状态、Agent vs Workflow | [agent/](https://sunyuely.github.io/ai-illustrated/agent/) |
| **一个 Agent 不够用，就多叫几个？** | 8 个交互实验：什么时候真的需要多 Agent、四种拓扑、派活任务书、交接传什么、并行与汇聚、四种翻车、成本账、三问与框架 | [multi-agent/](https://sunyuely.github.io/ai-illustrated/multi-agent/) |

## 本地打开

- 系列首页：双击根目录 `index.html`
- 单个专题：双击 `llm/index.html`、`rag/index.html`、`agent/index.html` 或 `multi-agent/index.html`

无需服务器、无需联网，所有演示都在浏览器内完成。

> 所有演示与数值均为教学示意，Transformer 部分以 LLaMA 2-7B 为例。
