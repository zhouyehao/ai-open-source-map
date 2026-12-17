# ⑨ 基座库与工程化

> 返回总览：[README](../README.md) ｜ Star 为 2026-12-18 当日读数 ｜ 命令为思路示意，以官方 README 为准

前面所有方向几乎都建立在这两个之上：**transformers 是模型零件库**，**mlflow 是实验记录与管理**。不一定要先学，但越早熟悉越顺手。

---

## 1. huggingface/transformers · 170.0k

- **大白话**：Hugging Face 的模型"大超市 + 零件库"：文本、图像、语音、多模态模型几乎都在这里，加载、推理、训练都是统一的几行接口，上面绝大多数项目底层都用它。
- **推荐上手**：
  1. `pip install transformers torch`；
  2. 先用 `pipeline("sentiment-analysis")` 这类任务管道跑一个感受一下；
  3. 再学加载具体模型 + tokenizer 做推理；
  4. 要训练/微调就看官方文档的 Trainer、peft 章节（或干脆用 LlamaFactory）。
- **需要什么**：会 Python 即可开始。
- **做完能得到什么**：能随手换模型做分类、生成、翻译、问答；是后面所有微调的地基。

## 2. mlflow/mlflow · 29.3k

- **大白话**：实验记录和管理工具：每次训练的参数、指标、模型文件都记下来，哪次更好一目了然；新版本也能给大模型应用做调用追踪和评测。
- **推荐上手**：
  1. `pip install mlflow`；
  2. 代码里用 `mlflow.log_param / log_metric / log_artifact` 记录，或直接用它的自动记录；终端 `mlflow ui` 打开本地网页对比实验；
  3. 很多训练工具（如 LlamaFactory）支持接 mlflow，开会话就自动上报；
  4. LLM 应用可以用它的 tracing 看每次调用的 prompt、耗时和 token。
- **需要什么**：低。
- **做完能得到什么**：一个带实验对比表的项目，能体现"工程素养"，写简历时不只是"我训了个模型"，而是"我管理了 N 组对比实验"。
