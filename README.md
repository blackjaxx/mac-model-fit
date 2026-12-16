<div align="right">
<details>
<summary><b>语言</b></summary>

- [English](README.en.md)
- **简体中文**
- [繁體中文](README.zh-TW.md)
- [日本語](README.ja.md)
- [한국어](README.ko.md)
- [Русский](README.ru.md)
- [Français](README.fr.md)
- [Español](README.es.md)
- [Deutsch](README.de.md)
- [Português](README.pt-BR.md)
- [Italiano](README.it.md)

</details>
</div>

# 苹果设备模型体检台

**这台 Mac / iPad / iPhone 能跑多大的本地大模型？**

选好设备，再选想跑的模型，页面会算出它占多少可用内存、跑不跑得动、大概多快，然后一键去魔搭社区或 Hugging Face 把模型下载回来。

[![在线使用](https://img.shields.io/badge/在线使用-blackjaxx.github.io-0071e3?style=flat)](https://blackjaxx.github.io/mac-model-fit/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/blackjaxx/mac-model-fit?style=flat)](https://github.com/blackjaxx/mac-model-fit/stargazers)

![体检结果](screenshot.jpg)

<img src="screenshot-mobile.jpg" width="300" alt="手机端">

![一键分享：复制结论、二维码、系统分享](screenshot-share.jpg)

## 快速开始

- **在线**：打开 <https://blackjaxx.github.io/mac-model-fit/>
- **本地**：双击 `index.html`。不需要服务器，模型在线识别需要联网

## 功能

- **多语言界面**：页面右上角可切换 11 种语言（简中、繁中、英、日、韩、俄、法、西、德、葡、意），语言包按需加载。
- **多台 Mac 分布式推理**：单台 / 双台 / 多台（最多 6 台）可选，每台单独配芯片和内存；内存相加并按 90% 折算，速度按最慢那台再按互联方式（雷雳 / 万兆网 / WiFi）折算。
- **设备覆盖**：Mac（M1–M6 全系 Apple Silicon，按 2026-12 Apple 官网规格核对，含 M3 Max 14 / 16 核与内存档位差异）、iPad（Pro M5 / Air M4 / mini 8 / 入门款）、iPhone（18 Pro / 17 Pro / Air / 17 / 16 系列）
- **内存上限算式明细**：Mac 支持保守 / 宽松两种口径（sysctl）；iPhone / iPad 按前台 App 可用内存经验值估算（8GB≈4GB、12GB≈6.5GB、16GB≈10GB）
- **名词解释**：参数量 / 量化 / 上下文的定义与选择建议
- **粘贴模型链接自动识别**：魔搭 / HF 链接或模型名，自动识别参数量、上下文与 KV 缓存结构（GQA / MLA / 滑动窗口 / 线性注意力混合）
- **50 个热门本地模型**按你的设备自动打标（流畅 / 吃力 / 跑不动），覆盖通用对话、代码、视觉、嵌入、语音、图像生成；内置「手机友好」筛选
- **手机端上手指南**：PocketPal AI / Locally AI / LLM Farm / AI Edge Gallery 等
- **一键分享**：复制结论和链接、生成二维码、系统分享。链接带着你的设备配置，对方打开就是同一份结论

## 分享链接

选好设备后，地址栏会自动带上配置，例如：

<https://blackjaxx.github.io/mac-model-fit/#d=mac&c=m4&t=pro&v=16c&r=24&m=strict&b=14&q=q4&k=8>

| 参数 | 含义 | 取值 |
| --- | --- | --- |
| `d` | 设备类型 | `mac` / `ipad` / `iphone` |
| `p` | 移动端机型 | 页面机型列表里的机型 id |
| `c` | 芯片 | `m1` – `m6` |
| `t` | 档位 | `base` / `pro` / `max` / `ultra` |
| `v` | 芯片版本 | `14c` / `16c` |
| `r` | 统一内存（GB） | 数字 |
| `m` | 计算口径 | `strict` / `lenient` |
| `b` | 参数量（B） | 0.3 – 700 |
| `q` | 量化 | `fp16` / `q8` / `q6` / `q5` / `q4` / `q3` / `mlx8` / `mlx4` |
| `k` | 上下文（k tokens） | 4 / 8 / 16 / 32 / 64 / 128 |

参数不合法时会自动回退到最接近的可用值。

## 估算口径与已知局限

- Q4_K_M ≈ 4.8 bit/权重（实测 2026 年主流 GGUF 约 0.6 GB / 10 亿参数），Q8 ≈ 8.5 bit
- KV 缓存按各模型 `config.json` 的结构分别计算（GQA / MLA 压缩 / 滑动窗口 / 线性注意力混合）
- 速度 ≈ 内存带宽 × 0.65（移动端 × 0.5）÷ 激活权重体积，实测波动 ±30%
- macOS 默认只允许 GPU 使用约 67–75% 的统一内存，可用 `sudo sysctl iogpu.wired_limit_mb=…` 上调（高级操作，请给系统留 2–3 GB）
- A 系列芯片带宽、iOS 前台 App 可用内存来自公开资料与社区经验值，不是 Apple 官方数值
- **结论是估算，实际以 Ollama / LM Studio / PocketPal 等运行时显示为准（一般误差 ±15%）**

## 隐私

纯静态单页面：无后端、无构建、无数据收集、无第三方统计。配置只存在你自己浏览器的 `localStorage` 里。网络请求只有两类：模型在线识别（走 hf-mirror.com，不可达时自动按模型名解析），以及切换语言时按需加载同站点的语言包（`lang/*.js`）。

## 反馈

芯片规格、模型参数有错，或者想要新机型 / 新模型，欢迎开 Issue：

- [数据纠错](https://github.com/blackjaxx/mac-model-fit/issues/new?template=data-correction.md)
- [新机型 / 新模型 / 功能建议](https://github.com/blackjaxx/mac-model-fit/issues/new?template=feature-request.md)

## 第三方组件

二维码生成使用 [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) v2.0.4（Kazuhiko Arase，MIT），已压缩内联进 `index.html`，不发外部请求。

## License

[MIT](LICENSE)
