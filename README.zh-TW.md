<div align="right">
<details>
<summary><b>語言</b></summary>

- [简体中文](README.md)
- [English](README.en.md)
- **繁體中文**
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

# 蘋果裝置模型體檢台

**這台 Mac / iPad / iPhone 能跑多大的本機大模型？**

選好裝置，再選想跑的模型，頁面會算出它佔多少可用記憶體、跑不跑得動、大概多快，然後一鍵去 ModelScope 或 Hugging Face 把模型下載回來。

[![線上使用](https://img.shields.io/badge/%E7%B7%9A%E4%B8%8A%E4%BD%BF%E7%94%A8-blackjaxx.github.io-0071e3?style=flat)](https://blackjaxx.github.io/mac-model-fit/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/blackjaxx/mac-model-fit?style=flat)](https://github.com/blackjaxx/mac-model-fit/stargazers)

![體檢結果](screenshot.jpg)

<img src="screenshot-mobile.jpg" width="300" alt="手機版">

![一鍵分享：複製結論、二維碼、系統分享](screenshot-share.jpg)

## 快速開始

- **線上**：開啟 <https://blackjaxx.github.io/mac-model-fit/>
- **本機**：雙擊 `index.html`。不需要伺服器，模型線上辨識需要網路

## 功能

- **多語言介面**：頁面右上角可切換 11 種語言（簡中、繁中、英、日、韓、俄、法、西、德、葡、意），語言包按需載入。
- **多台 Mac 分散式推理**：單台 / 雙台 / 多台（最多 6 台）可選，每台單獨配晶片和記憶體；記憶體相加並按 90% 折算，速度按最慢那台再依互聯方式（雷靂 / 萬兆網 / WiFi）折算。
- **裝置涵蓋範圍**：Mac（M1–M6 全系列 Apple Silicon，依 2026-12 Apple 官網規格核對，含 M3 Max 14 / 16 核與記憶體檔位差異）、iPad（Pro M5 / Air M4 / mini 8 / 入門款）、iPhone（18 Pro / 17 Pro / Air / 17 / 16 系列）
- **記憶體上限算式明細**：Mac 支援保守 / 寬鬆兩種口徑（sysctl）；iPhone / iPad 以前景 App 可用記憶體經驗值估算（8GB≈4GB、12GB≈6.5GB、16GB≈10GB）
- **名詞解釋**：參數量 / 量化 / 上下文的定義與選擇建議
- **貼上模型連結自動辨識**：ModelScope / HF 連結或模型名稱，自動辨識參數量、上下文與 KV 快取結構（GQA / MLA / 滑動視窗 / 線性注意力混合）
- **50 個熱門本機模型**依你的裝置自動標記（流暢 / 吃力 / 跑不動），涵蓋通用對話、程式碼、視覺、嵌入、語音、影像生成；內建「手機友善」篩選
- **手機端上手指南**：PocketPal AI / Locally AI / LLM Farm / AI Edge Gallery 等
- **一鍵分享**：複製結論與連結、產生二維碼、系統分享。連結帶著你的裝置配置，對方打開就是同一份結論

## 分享連結

選好裝置後，網址列會自動帶上配置，例如：

<https://blackjaxx.github.io/mac-model-fit/#d=mac&c=m4&t=pro&v=16c&r=24&m=strict&b=14&q=q4&k=8>

| 參數 | 意義 | 取值 |
| --- | --- | --- |
| `d` | 裝置類型 | `mac` / `ipad` / `iphone` |
| `p` | 行動端機型 | 頁面機型列表裡的機型 id |
| `c` | 晶片 | `m1` – `m6` |
| `t` | 檔位 | `base` / `pro` / `max` / `ultra` |
| `v` | 晶片版本 | `14c` / `16c` |
| `r` | 統一記憶體（GB） | 數字 |
| `m` | 計算口徑 | `strict` / `lenient` |
| `b` | 參數量（B） | 0.3 – 700 |
| `q` | 量化 | `fp16` / `q8` / `q6` / `q5` / `q4` / `q3` / `mlx8` / `mlx4` |
| `k` | 上下文（k tokens） | 4 / 8 / 16 / 32 / 64 / 128 |

參數不合法時會自動回退到最接近的可用值。

## 估算口徑與已知限制

- Q4_K_M ≈ 4.8 bit/權重（實測 2026 年主流 GGUF 約 0.6 GB / 10 億參數），Q8 ≈ 8.5 bit
- KV 快取依各模型 `config.json` 的結構分別計算（GQA / MLA 壓縮 / 滑動視窗 / 線性注意力混合）
- 速度 ≈ 記憶體頻寬 × 0.65（行動端 × 0.5）÷ 激活權重體積，實測波動 ±30%
- macOS 預設只允許 GPU 使用約 67–75% 的統一記憶體，可用 `sudo sysctl iogpu.wired_limit_mb=…` 調高（進階操作，請替系統留 2–3 GB）
- A 系列晶片頻寬、iOS 前景 App 可用記憶體來自公開資料與社群經驗值，不是 Apple 官方數值
- **結論是估算，實際以 Ollama / LM Studio / PocketPal 等執行環境顯示為準（一般誤差 ±15%）**

## 隱私

純靜態單一頁面：無後端、無建置、無資料收集、無第三方統計。配置只存在你自己瀏覽器的 `localStorage` 裡。網路請求只有兩類：模型線上辨識（走 hf-mirror.com，連不上時自動依模型名稱解析），以及切換語言時按需載入同站點的語言包（`lang/*.js`）。

## 意見回饋

晶片規格、模型參數有錯，或是想新增機型 / 新模型，歡迎開 Issue：

- [資料勘誤](https://github.com/blackjaxx/mac-model-fit/issues/new?template=data-correction.md)
- [新機型 / 新模型 / 功能建議](https://github.com/blackjaxx/mac-model-fit/issues/new?template=feature-request.md)

## 第三方元件

二維碼產生使用 [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) v2.0.4（Kazuhiko Arase，MIT），已壓縮內嵌進 `index.html`，不發外部請求。

## License

[MIT](LICENSE)
