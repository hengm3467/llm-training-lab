# ⚡ 大模型训练实验室 · LLM Training Lab

一个**零依赖、单文件**的交互式学习应用：从原始网络文本到一个有用的 AI 助手，用 9 节课讲清楚大语言模型（LLM）是怎么训练出来的。

An interactive, single-file web app (in Chinese) that teaches how large language models are trained — from raw web text to a helpful assistant — in 9 hands-on lessons.

**🌐 在线体验：https://hengm3467.github.io/llm-training-lab/**

## ✨ 特色

- **可点击拆解的公式** — attention、softmax、交叉熵、权重更新四大公式，每一项都能点开看解释，并配「一步步算给我看」按钮，用真实数字完整演算
- **可动手玩的动画** — 实时分词器、注意力连线、损失曲线、梯度下降游乐场（可以亲手把训练玩爆 💥）、GPU 并行图解、RLHF 标注体验
- **数学预备课** — 第 0 节用 10 分钟补齐看懂全部公式所需的 4 个工具：点积、e 和 log、导数、矩阵乘法
- **每节配测验** — 3 道选择题即时反馈，学习进度自动保存在浏览器里

## 📚 课程目录

| 节 | 主题 | 亮点 |
|---|------|------|
| 0 | 数学预备课 | 点积 = 相似度打分；导数 = 坡度指南针 |
| 1 | 数据 Data | 数据清洗流水线动画 |
| 2 | 分词 Tokenization | 实时 BPE 分词器 |
| 3 | 模型架构 Transformer | 注意力公式逐项拆解 + 数值演算 |
| 4 | 前向传播 Forward Pass | softmax 用真实数字算一遍 |
| 5 | 损失与反向传播 | 单参数玩具模型完整走通链式法则 |
| 6 | 优化器与训练循环 | 梯度下降游乐场：学习率、动量、爆炸 |
| 7 | 规模化与并行 | 数据/张量/流水线并行图解 + 缩放定律 |
| 8 | 微调与 RLHF | 基座 vs 对齐对比 + 你来当标注员 |

## 🚀 使用

无需安装任何东西：

- 在线访问上面的网址，或
- 下载 `index.html`（或 `llm-training-lab.html`，内容相同），双击在浏览器中打开

## 🛠 技术

纯 HTML + CSS + 原生 JavaScript，单文件，无任何外部依赖。

---

*Built with Claude.*
