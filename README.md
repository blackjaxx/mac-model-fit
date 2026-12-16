# 苹果设备模型体检台（Mac / iPad / iPhone）

选你的设备（Mac 芯片 × 内存，或 iPad / iPhone 机型），算算能跑多大的本地大模型：内存预算仪表条、量化对比、预估速度、可调空间，并一键跳转魔搭社区 / Hugging Face 下载模型。

纯静态单页面（`index.html`），无依赖、无构建、无数据收集。模型信息在线识别走 hf-mirror.com（不可达时自动按模型名解析）。

**在线使用**：<https://blackjaxx.github.io/mac-model-fit/>

## 功能

- 设备选择：Mac（M1–M6 全系 Apple Silicon，2026-12 按 Apple 官网核对，含 M3 Max 14 / 16 核版本与内存档位差异）、iPad（Pro M5 / Air M4 / mini 8 / 入门款）、iPhone（18 Pro / 17 Pro / Air / 17 / 16 系列）
- 内存上限算式明细：Mac 支持保守 / 宽松两种口径（sysctl）；iPhone / iPad 按前台 App 可用内存经验值估算（8GB≈4GB、12GB≈6.5GB、16GB≈10GB）
- 参数量 / 量化 / 上下文的详细定义与选择建议
- 粘贴魔搭 / HF 模型链接自动识别参数量、上下文与 KV 缓存结构（GQA / MLA / 滑动窗口 / 线性注意力混合）
- 50 个热门本地模型按你的设备自动打标（流畅 / 吃力 / 跑不动），覆盖通用对话、代码、视觉、嵌入、语音、图像生成；内置「手机友好」筛选（12GB 机型可跑）
- 附手机端上手指南（PocketPal AI / Locally AI / LLM Farm / AI Edge Gallery 等）

## 本地使用

双击 `index.html` 即可，无需服务器。

---

估算口径见页脚说明，实际以 Ollama / LM Studio / PocketPal 等运行时显示为准。
