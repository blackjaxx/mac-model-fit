<div align="right">
<details>
<summary><b>言語</b></summary>

- [简体中文](README.md)
- [English](README.en.md)
- [繁體中文](README.zh-TW.md)
- **日本語**
- [한국어](README.ko.md)
- [Русский](README.ru.md)
- [Français](README.fr.md)
- [Español](README.es.md)
- [Deutsch](README.de.md)
- [Português](README.pt-BR.md)
- [Italiano](README.it.md)

</details>
</div>

# Apple デバイスモデル診断

**この Mac / iPad / iPhone で、ローカル LLM はどこまで動く？**

デバイスを選び、動かしたいモデルを選ぶと、そのモデルが実行可能メモリをどれだけ消費するか、動くかどうか、おおよそどの程度の速度が出るかを計算し、ワンクリックで ModelScope または Hugging Face からモデルをダウンロードできます。

[![オンライン](https://img.shields.io/badge/%E3%82%AA%E3%83%B3%E3%83%A9%E3%82%A4%E3%83%B3-blackjaxx.github.io-0071e3?style=flat)](https://blackjaxx.github.io/mac-model-fit/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/blackjaxx/mac-model-fit?style=flat)](https://github.com/blackjaxx/mac-model-fit/stargazers)

![診断結果](screenshot.jpg)

<img src="screenshot-mobile.jpg" width="300" alt="モバイル版">

![ワンタップ共有：結論のコピー、QR コード、システム共有](screenshot-share.jpg)

## クイックスタート

- **オンライン**：<https://blackjaxx.github.io/mac-model-fit/> を開く
- **ローカル**：`index.html` をダブルクリック。サーバーは不要、モデルのオンライン識別にはネットワークが必要

## 機能

- **多言語 UI**：ページ右上で 11 言語（簡体字・繁体字・英語・日本語・韓国語・ロシア語・フランス語・スペイン語・ドイツ語・ポルトガル語・イタリア語）を切り替えられます。言語パックはオンデマンドで読み込みます。
- **複数 Mac での分散推論**：1 台 / 2 台 / 複数台（最大 6 台）を選び、各台のチップとメモリを個別に設定。メモリは合計して 90% 換算し、速度は最も遅いマシンを基準に interconnect（Thunderbolt / 10GbE / WiFi）で割り引きます。
- **対応デバイス**：Mac（M1–M6 の全 Apple Silicon。2026-12 時点の Apple 公式サイトの仕様で確認済み、M3 Max の 14 / 16 コアとメモリ容量の違いを含む）、iPad（Pro M5 / Air M4 / mini 8 / エントリーモデル）、iPhone（18 Pro / 17 Pro / Air / 17 / 16 シリーズ）
- **メモリ上限の計算式の内訳**：Mac は保守的 / 緩めの 2 通りの基準（sysctl）に対応、iPhone / iPad はフォアグラウンド App が使えるメモリの経験値から推定（8GB≈4GB、12GB≈6.5GB、16GB≈10GB）
- **用語解説**：パラメータ数 / 量子化 / コンテキスト長の定義と選び方の目安
- **モデルのリンクを貼り付けるだけで自動識別**：ModelScope / HF のリンクまたはモデル名から、パラメータ数、コンテキスト長、KVキャッシュの構造（GQA / MLA / スライディングウィンドウ / 線形アテンションとのハイブリッド）を自動判定
- **人気のローカルモデル 50 種**をあなたのデバイスに合わせて自動判定（余裕 / 厳しい / 動かない）。汎用チャット、コード、ビジョン、埋め込み、音声、画像生成を網羅し、「スマホ向け」フィルタも搭載
- **スマホでの導入ガイド**：PocketPal AI / Locally AI / LLM Farm / AI Edge Gallery など
- **ワンタップ共有**：結論とリンクのコピー、QR コードの生成、システム共有。リンクにデバイス設定が含まれるため、相手が開くと同じ結論が表示されます

## 共有リンク

デバイスを選ぶと、アドレスバーに設定が自動で付与されます。例：

<https://blackjaxx.github.io/mac-model-fit/#d=mac&c=m4&t=pro&v=16c&r=24&m=strict&b=14&q=q4&k=8>

| パラメータ | 意味 | 値 |
| --- | --- | --- |
| `d` | デバイス種別 | `mac` / `ipad` / `iphone` |
| `p` | モバイル機種 | ページ内の機種リストにある機種 id |
| `c` | チップ | `m1` – `m6` |
| `t` | グレード | `base` / `pro` / `max` / `ultra` |
| `v` | チップのバージョン | `14c` / `16c` |
| `r` | 統合メモリ（GB） | 数値 |
| `m` | 計算の基準 | `strict` / `lenient` |
| `b` | パラメータ数（B） | 0.3 – 700 |
| `q` | 量子化 | `fp16` / `q8` / `q6` / `q5` / `q4` / `q3` / `mlx8` / `mlx4` |
| `k` | コンテキスト長（k tokens） | 4 / 8 / 16 / 32 / 64 / 128 |

パラメータが不正な場合は、最も近い有効な値に自動でフォールバックします。

## 推定の基準と既知の限界

- Q4_K_M ≈ 4.8 bit/重み（2026 年の主要な GGUF の実測で約 0.6 GB / 10 億パラメータ）、Q8 ≈ 8.5 bit
- KVキャッシュは各モデルの `config.json` の構造に合わせて個別に計算（GQA / MLA 圧縮 / スライディングウィンドウ / 線形アテンションとのハイブリッド）
- 速度 ≈ メモリ帯域 × 0.65（モバイルは × 0.5）÷ アクティブな重みのサイズ。実測で ±30% 程度のばらつき
- macOS はデフォルトで GPU が統合メモリの約 67–75% しか使えません。`sudo sysctl iogpu.wired_limit_mb=…` で引き上げられます（上級者向けの操作。システム用に 2–3 GB は残してください）
- A シリーズのメモリ帯域と iOS のフォアグラウンド App の利用可能メモリは公開情報とコミュニティの経験値であり、Apple の公式数値ではありません
- **結論は推定です。実際には Ollama / LM Studio / PocketPal などのランタイムの表示を優先してください（誤差は通常 ±15%）**

## プライバシー

静的シングルページのみ：バックエンドなし、ビルドなし、データ収集なし、サードパーティの解析なし。設定は自分のブラウザの `localStorage` にのみ保存されます。ネットワークリクエストは 2 種類のみです：モデルのオンライン識別（hf-mirror.com 経由、到達できない場合はモデル名から自動解析）と、言語切り替え時に同一サイトから読み込む言語パック（`lang/*.js`）。

## フィードバック

チップの仕様やモデルのパラメータに誤りがある場合や、新しい機種 / 新しいモデルを追加したい場合は、Issue を作成してください：

- [データの訂正](https://github.com/blackjaxx/mac-model-fit/issues/new?template=data-correction.md)
- [新しい機種 / 新しいモデル / 機能要望](https://github.com/blackjaxx/mac-model-fit/issues/new?template=feature-request.md)

## サードパーティコンポーネント

QR コードの生成には [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) v2.0.4（Kazuhiko Arase、MIT）を使用し、圧縮して `index.html` にインライン化しています。外部リクエストは発生しません。

## License

[MIT](LICENSE)
