# 大语言模型，到底怎么工作？

一个单文件、可交互的大模型原理讲解页：从「预测下一个 token」出发，用 8 个可以动手的小实验，一步步拆开分词、Embedding、注意力、Transformer、温度采样和梯度下降。

**在线体验：<https://sunyuely.github.io/how-llm-works/>**

[![预览](poster.png)](https://sunyuely.github.io/how-llm-works/)

## 8 个交互实验

- **预测下一个 token**：给候选 token 打概率，点选续写「床前明月光」
- **分词 Token**：看一句中文如何被切成 token
- **向量 Embedding**：二维语义地图与余弦相似度
- **注意力机制**：点「它」，看注意力权重落在「小猫」还是「老鼠」
- **Transformer 架构**：逐层查看数据流与每层参数分布
- **温度与 Top-k / Top-p**：拖动滑块，观察候选概率和生成结果的变化
- **训练三阶段**：预训练 → 指令微调 → RLHF / DPO，并附梯度下降小实验
- **局限与延伸**：幻觉、上下文窗口、知识截止，以及 RAG、工具调用、Agent 等常见补丁

## 本地打开

直接双击 `index.html` 即可，无需服务器、无需联网——纯前端实现，所有演示都在浏览器内完成。

> 文中数据为教学示意，Transformer 部分以 LLaMA 2-7B 为例。
