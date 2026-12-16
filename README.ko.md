<div align="right">
<details>
<summary><b>언어</b></summary>

- [简体中文](README.md)
- [English](README.en.md)
- [繁體中文](README.zh-TW.md)
- [日本語](README.ja.md)
- **한국어**
- [Русский](README.ru.md)
- [Français](README.fr.md)
- [Español](README.es.md)
- [Deutsch](README.de.md)
- [Português](README.pt-BR.md)
- [Italiano](README.it.md)

</details>
</div>

# 애플 기기 모델 적합도 검사대

**이 Mac / iPad / iPhone로 어느 정도 규모의 로컬 LLM을 돌릴 수 있을까?**

기기를 고르고 돌리고 싶은 모델을 고르면, 페이지가 사용 가능한 메모리를 얼마나 차지하는지, 실제로 돌아가는지, 대략 얼마나 빠른지를 계산해 준 뒤, 원탭으로 ModelScope나 Hugging Face에서 모델을 내려받을 수 있게 해 줍니다.

[![온라인](https://img.shields.io/badge/%EC%98%A8%EB%9D%BC%EC%9D%B8-blackjaxx.github.io-0071e3?style=flat)](https://blackjaxx.github.io/mac-model-fit/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/blackjaxx/mac-model-fit?style=flat)](https://github.com/blackjaxx/mac-model-fit/stargazers)

![진단 결과](screenshot.jpg)

<img src="screenshot-mobile.jpg" width="300" alt="모바일 화면">

![원탭 공유: 결론 복사, QR 코드, 시스템 공유](screenshot-share.jpg)

## 빠른 시작

- **온라인**: <https://blackjaxx.github.io/mac-model-fit/> 열기
- **로컬**: `index.html` 더블 클릭. 서버는 필요 없고, 모델 온라인 인식에는 네트워크가 필요합니다

## 기능

- **다국어 UI**: 페이지 오른쪽 위에서 11개 언어(간체·번체 중국어, 영어, 일본어, 한국어, 러시아어, 프랑스어, 스페인어, 독일어, 포르투갈어, 이탈리아어)를 전환할 수 있으며, 언어 팩은 필요할 때만 불러옵니다.
- **여러 Mac 분산 추론**: 1대 / 2대 / 여러 대(최대 6대)를 선택하고 각 기기의 칩과 메모리를 따로 설정합니다. 메모리는 합산 후 90%로 환산하고, 속도는 가장 느린 기기 기준에 연결 방식(Thunderbolt / 10GbE / WiFi) 할인을 적용합니다.
- **지원 기기**: Mac(M1–M6 전 모델 Apple Silicon, 2026-12 Apple 공식 사이트 스펙으로 대조, M3 Max 14 / 16코어 및 메모리 용량 차이 포함), iPad(Pro M5 / Air M4 / mini 8 / 보급형), iPhone(18 Pro / 17 Pro / Air / 17 / 16 시리즈)
- **메모리 상한 산식 상세**: Mac은 엄격 / 완화 두 가지 기준(sysctl)을 지원하고, iPhone / iPad는 포그라운드 앱 사용 가능 메모리 경험값으로 추정(8GB≈4GB, 12GB≈6.5GB, 16GB≈10GB)
- **용어 설명**: 파라미터 수 / 양자화 / 컨텍스트 길이의 정의와 선택 가이드
- **모델 링크 붙여넣기 자동 인식**: ModelScope / HF 링크나 모델명을 넣으면 파라미터 수, 컨텍스트 길이, KV 캐시 구조(GQA / MLA / 슬라이딩 윈도우 / 선형 어텐션 혼합)를 자동으로 인식
- **인기 로컬 모델 50개**를 내 기기에 맞춰 자동 라벨링(쾌적 / 빠듯함 / 실행 불가), 범용 대화, 코드, 비전, 임베딩, 음성, 이미지 생성을 아우르며 "스마트폰 친화적" 필터 내장
- **스마트폰용 시작 가이드**: PocketPal AI / Locally AI / LLM Farm / AI Edge Gallery 등
- **원탭 공유**: 결론과 링크 복사, QR 코드 생성, 시스템 공유. 링크에 기기 설정이 담겨 있어 상대가 열면 같은 결론이 나옵니다

## 공유 링크

기기를 고르면 주소 표시줄에 설정이 자동으로 붙습니다. 예를 들어:

<https://blackjaxx.github.io/mac-model-fit/#d=mac&c=m4&t=pro&v=16c&r=24&m=strict&b=14&q=q4&k=8>

| 파라미터 | 의미 | 값 |
| --- | --- | --- |
| `d` | 기기 유형 | `mac` / `ipad` / `iphone` |
| `p` | 모바일 기종 | 페이지 기종 목록의 기종 id |
| `c` | 칩 | `m1` – `m6` |
| `t` | 티어 | `base` / `pro` / `max` / `ultra` |
| `v` | 칩 버전 | `14c` / `16c` |
| `r` | 통합 메모리(GB) | 숫자 |
| `m` | 계산 기준 | `strict` / `lenient` |
| `b` | 파라미터 수(B) | 0.3 – 700 |
| `q` | 양자화 | `fp16` / `q8` / `q6` / `q5` / `q4` / `q3` / `mlx8` / `mlx4` |
| `k` | 컨텍스트 길이(k tokens) | 4 / 8 / 16 / 32 / 64 / 128 |

값이 올바르지 않으면 가장 가까운 사용 가능한 값으로 자동 대체됩니다.

## 추정 기준과 알려진 한계

- Q4_K_M ≈ 가중치당 4.8 bit(2026년 주류 GGUF 실측 기준 10억 파라미터당 약 0.6 GB), Q8 ≈ 8.5 bit
- KV 캐시는 모델별 `config.json` 구조에 따라 각각 계산(GQA / MLA 압축 / 슬라이딩 윈도우 / 선형 어텐션 혼합)
- 속도 ≈ 메모리 대역폭 × 0.65(모바일 × 0.5) ÷ 활성 가중치 크기, 실측 편차 ±30%
- macOS는 기본적으로 GPU가 통합 메모리의 약 67–75%만 쓰도록 제한합니다. `sudo sysctl iogpu.wired_limit_mb=…`로 올릴 수 있습니다(고급 작업이며, 시스템에 2–3 GB를 남겨 두세요)
- A 시리즈 칩 대역폭과 iOS 포그라운드 앱 사용 가능 메모리는 공개 자료와 커뮤니티 경험값이며, Apple 공식 수치가 아닙니다
- **결론은 추정치이며, 실제로는 Ollama / LM Studio / PocketPal 등 런타임 표시를 기준으로 하세요(일반적으로 오차 ±15%)**

## 프라이버시

순수 정적 단일 페이지입니다: 백엔드 없음, 빌드 없음, 데이터 수집 없음, 서드파티 분석 없음. 설정은 내 브라우저의 `localStorage`에만 저장됩니다. 네트워크 요청은 두 가지뿐입니다: 모델 온라인 인식(hf-mirror.com 경유, 접속할 수 없으면 모델명 기준으로 자동 파싱)과, 언어를 전환할 때 같은 사이트에서 불러오는 언어 팩(`lang/*.js`)입니다.

## 피드백

칩 스펙이나 모델 파라미터에 오류가 있거나, 새 기종 / 새 모델을 원한다면 이슈를 열어 주세요:

- [데이터 오류 수정](https://github.com/blackjaxx/mac-model-fit/issues/new?template=data-correction.md)
- [새 기종 / 새 모델 / 기능 제안](https://github.com/blackjaxx/mac-model-fit/issues/new?template=feature-request.md)

## 서드파티 구성 요소

QR 코드 생성에는 [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) v2.0.4(Kazuhiko Arase, MIT)를 사용하며, 압축해 `index.html`에 인라인으로 넣었기 때문에 외부 요청을 보내지 않습니다.

## License

[MIT](LICENSE)
