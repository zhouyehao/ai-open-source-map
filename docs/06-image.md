# ⑥ 图像与视频生成

> 返回总览：[README](../README.md) ｜ Star 为 2026-12-18 当日读数 ｜ 命令为思路示意，以官方 README 为准

三个项目的关系：**diffusers 是代码库（给程序员用）**，**stable-diffusion-webui 和 ComfyUI 是带界面的工具（给创作/操作用）**。想快速出图选前者类工具，想做复杂流程/批量生产选 ComfyUI。

---

## 1. Comfy-Org/ComfyUI · 151.7k

- **大白话**：目前最火的"节点连线"式图像/视频生成工作台：每个处理步骤是一个节点，用线连起来就是你的出图流水线；新模型（Flux、SDXL 等）和社区插件支持最快。
- **推荐上手**：
  1. 下载官方桌面版/便携包，解压运行；先用内置模板跑通"文生图"；
  2. 模型文件放到 `models/` 下对应目录（checkpoints、diffusion_models、vae、loras 等），模型从 Hugging Face 或 Civitai 下；
  3. 装 ComfyUI-Manager 插件来装社区节点；
  4. 进阶：把工作流导出成 JSON，通过它的 API 批量出图。
- **需要什么**：独立显卡（8GB 显存起比较舒服）；界面全是节点，初看会晕，从模板起步就不慌。
- **做完能得到什么**：一套自定义出图/视频工作流 + 作品图；工作流 JSON 发到 GitHub 也很直观。

## 2. AUTOMATIC1111/stable-diffusion-webui · 165.4k

- **大白话**：上一代最主流的 Stable Diffusion 网页界面：表单式操作，出图、图生图、局部重绘、放大、插件齐全，比 ComfyUI 简单直观。
- **推荐上手**：
  1. Windows 用仓库里的 `webui-user.bat`（或社区整合包），Linux/macOS 用 `webui.sh`；
  2. 把模型放进 `models/Stable-diffusion`，启动后浏览器打开本机 7860 端口；
  3. 先在 txt2img 页用 SD1.5 / SDXL 模型出图，再玩 img2img、Inpaint 和扩展。
- **需要什么**：中，要显卡。注意：现在新模型基本先在 ComfyUI 适配，这里更新节奏放缓；它的价值是帮你搞懂步数、CFG、种子、采样器这些基本概念。
- **做完能得到什么**：能说清楚出图参数的作用 + 一批自己的作品图。

## 3. huggingface/diffusers · 35.1k

- **大白话**：Hugging Face 的扩散模型 Python 库：文生图、图生图、视频、音频生成都能几行代码搞定，背后可接 SD、Flux 等各类开源模型。
- **推荐上手**：
  1. `pip install diffusers transformers accelerate torch`；
  2. 用 `AutoPipelineForText2Image.from_pretrained("模型id")` 加载（Hugging Face 上挑热门模型），把提示词、负向词、种子、步数当参数调；
  3. 想深入就看它的 pipeline 源码、加载 LoRA、换调度器。
- **需要什么**：会 Python；有 GPU 才快（CPU 也能跑但很慢）。
- **做完能得到什么**：一个批量出图/自动出图脚本，或者一个包装成网页的小生成器。
