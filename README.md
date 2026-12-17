# AI 开源项目全景地图 · ai-open-source-map

> 9 个方向、29 个代表项目。每个项目都有一份**大白话解读**（不用背景知识也能看懂）和**一个推荐动手方案**（同项目最常见、最省事的用法）。
>
> Star 数为 2026-12-18 通过 GitHub API 读取的当日数值；项目更新很快，动手前请以各项目官方 README 为准。
> 部分仓库改过名（LlamaFactory、ComfyUI、GPT-SoVITS、CosyVoice、OpenHands 等），表格里的链接均为当前地址。

---

## 一、方向速查表

| 方向 | 代表项目（Star） | 这个方向一句话 | 详细解读 |
|---|---|---|---|
| ① 入门与系统学习 | [generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) (125.6k) · [LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) (110.1k) · [hello-agents](https://github.com/datawhalechina/hello-agents) (90.1k) · [nanochat](https://github.com/karpathy/nanochat) (61.4k) | 先搞懂大模型是什么、智能体怎么工作 | [docs/01-learn.md](docs/01-learn.md) |
| ② 应用开发与 Agent | [langchain](https://github.com/langchain-ai/langchain) (150.9k) · [dify](https://github.com/langgenius/dify) (163.2k) · [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) (188.6k) · [OpenHands](https://github.com/OpenHands/OpenHands) (95.8k) · [browser-use](https://github.com/browser-use/browser-use) (123.8k) | 把模型变成能干活的程序 | [docs/02-agents.md](docs/02-agents.md) |
| ③ RAG 与知识库 | [ragflow](https://github.com/infiniflow/ragflow) (95.6k) · [open-webui](https://github.com/open-webui/open-webui) (161.3k) | 让模型读懂你自己的文档 | [docs/03-rag.md](docs/03-rag.md) |
| ④ 本地运行与推理部署 | [ollama](https://github.com/ollama/ollama) (190.5k) · [llama.cpp](https://github.com/ggml-org/llama.cpp) (139.6k) · [vllm](https://github.com/vllm-project/vllm) (99.0k) · [sglang](https://github.com/sgl-project/sglang) (39.9k) | 把模型真正跑起来、给别人用 | [docs/04-inference.md](docs/04-inference.md) |
| ⑤ 微调与训练 | [LlamaFactory](https://github.com/hiyouga/LlamaFactory) (76.6k) · [unsloth](https://github.com/unslothai/unsloth) (84.4k) · [peft](https://github.com/huggingface/peft) (22.0k) | 用自己的数据把模型"教"得更好 | [docs/05-finetune.md](docs/05-finetune.md) |
| ⑥ 图像与视频生成 | [ComfyUI](https://github.com/Comfy-Org/ComfyUI) (151.7k) · [stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui) (165.4k) · [diffusers](https://github.com/huggingface/diffusers) (35.1k) | 文生图 / 图生图的生成工具与库 | [docs/06-image.md](docs/06-image.md) |
| ⑦ 语音 | [whisper](https://github.com/openai/whisper) (115.0k) · [GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS) (64.7k) · [CosyVoice](https://github.com/QwenAudio/CosyVoice) (24.8k) | 语音转文字、文字转语音、克隆音色 | [docs/07-speech.md](docs/07-speech.md) |
| ⑧ 视觉：检测 / 分割 / OCR | [ultralytics (YOLO)](https://github.com/ultralytics/ultralytics) (64.3k) · [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) (94.6k) · [segment-anything](https://github.com/facebookresearch/segment-anything) (55.3k) | 让程序"看懂"图片里的东西 | [docs/08-vision.md](docs/08-vision.md) |
| ⑨ 基座库与工程化 | [transformers](https://github.com/huggingface/transformers) (170.0k) · [mlflow](https://github.com/mlflow/mlflow) (29.3k) | 所有模型的"零件库"和实验管理 | [docs/09-foundation.md](docs/09-foundation.md) |

---

## 二、完全没基础？按这个顺序走

1. **先认路**：读 `docs/01`，挑 [generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) 前 6 节课，知道大模型、提示词、RAG、Agent 分别是什么。
2. **先跑起来**：按 `docs/04` 装 [ollama](https://github.com/ollama/ollama)，在自己电脑上跑一个模型，先建立"我能动手"的感觉。
3. **做第一个能给别人看的东西**：`docs/03` 的 [ragflow](https://github.com/infiniflow/ragflow) 或 [open-webui](https://github.com/open-webui/open-webui)，上传自己的资料，做成语料问答。
4. **想碰模型内部**：`docs/05` 用 [LlamaFactory](https://github.com/hiyouga/LlamaFactory) 微调一个小模型（借/租一张 GPU）。
5. **想做成多模态作品**：`docs/06`、`docs/07`、`docs/08` 里挑一个方向做小工具。

---

## 三、给招聘方看的三个作品方向（建议做 2~3 个）

| 作品 | 用到哪些开源项目 | 能体现什么 |
|---|---|---|
| 垂直领域问答助手 | dify 或 ragflow + ollama/vllm 本地模型 + 自己的文档 | 应用落地、知识库/RAG、能把东西部署起来 |
| 小模型微调 + 服务化 | LlamaFactory 或 unsloth 微调 + vllm/ollama 起服务 + 前后评测对比 | 数据、训练、部署的完整闭环 |
| 多模态小工具 | whisper 字幕 / PaddleOCR 文档识别 / ComfyUI 工作流 | 多模态、产品感、能解决具体问题 |

> 每个作品仓库的 README 建议按这个结构写：**一句话定位 → 架构图 → 效果截图/GIF → 怎么运行 → 我做了什么（和原项目的区别）→ 局限与下一步**。

---

## 四、我的进度表（自己填，保持更新）

| 想做的作品 | 方向 | 主要参考项目 | 状态 | 我的仓库 / 链接 |
|---|---|---|---|---|
| 例：自己的资料问答助手 | RAG | ragflow, ollama | 未开始 | — |
| — | — | — | — | — |
| — | — | — | — | — |

---

## 五、使用说明

- Star 数只作参考，动手前看一眼最近提交时间（`pushed_at`）是否还活跃。
- 每篇 `docs/` 开头的命令只是**思路示意**，不同版本参数可能变化，请对照官方 README 调整。
- 语音克隆等方向请遵守法律与平台规则，不要克隆未授权的人声。
