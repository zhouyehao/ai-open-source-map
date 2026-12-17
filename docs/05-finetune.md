# ⑤ 微调与训练

> 返回总览：[README](../README.md) ｜ Star 为 2026-12-18 当日读数 ｜ 命令为思路示意，以官方 README 为准

微调 = 拿现成模型，用你自己的数据再"教"它一小段，让它更懂你的任务/说话风格。现在主流是 **LoRA / QLoRA**（只训练一小部分参数，省显存）。顺序建议：LlamaFactory（有界面、最友好）→ unsloth（更快更省显存）→ peft（底层库，自己写训练代码时用）。

---

## 1. hiyouga/LlamaFactory · 76.6k

- **大白话**：最适合入门的微调工具箱：一套网页界面（LlamaBoard）/ 命令行，支持上百种模型（文本 + 多模态）、LoRA / QLoRA / 全量微调、DPO 等，数据集格式统一。
- **推荐上手**：
  1. 有一张 GPU（或租一张 24GB 级显卡）时，按 README 安装（pip 或 Docker）；没有本地卡就用官方提供的 Colab 笔记本；
  2. 终端 `llamafactory-cli webui` 打开网页；
  3. 选一个小模型（0.5B~8B 级别，具体可选列表以仓库当前支持为准）、选/传数据集（Alpaca 等格式）、选 LoRA + QLoRA、点训练；
  4. 训练完在网页里直接测试效果，导出/合并模型，再对比微调前后的回答差异。
- **需要什么**：中，要理解数据集格式和显存概念；显存不够就把模型换小、开 4bit。
- **做完能得到什么**：一个"用自己数据微调的小模型 + 前后评测对比"，非常典型的微调实战项目。

## 2. unslothai/unsloth · 84.4k

- **大白话**：主打"快又省显存"的微调框架：同样的卡，训练大约快 2 倍、显存占用明显下降，笔记本或免费 Colab / Kaggle GPU 也能跑。
- **推荐上手**：
  1. 打开它仓库里对应模型的 Jupyter 笔记本（官方有 Colab / Kaggle 一键入口）；
  2. 核心就两步：用 `FastLanguageModel` 以 4bit 加载模型并挂 LoRA，然后套 `Trainer` 训练；
  3. 把笔记本里的示例数据集换成你自己的数据（同样 Alpaca 等格式）就能开训。
- **需要什么**：中；比常规做法对显存更友好。
- **做完能得到什么**：在一张普通显卡上训出自己任务的模型。

## 3. huggingface/peft · 22.0k

- **大白话**：Hugging Face 官方的"省显存微调"库，LoRA 等方法的底层实现——上面那些工具很多都在用它。
- **推荐上手**：不建议第一个学它。先用 LlamaFactory / unsloth 跑通一次，再回来看 PEFT：在已有的 PyTorch / Transformers 训练代码里加 `LoraConfig` + `get_peft_model`，训练完 `merge_and_unload()` 合并权重。
- **需要什么**：中，要会 Transformers 的 Trainer 基础。
- **做完能得到什么**：能在自己写的训练代码里灵活加 LoRA，理解微调到底改了哪些参数。
