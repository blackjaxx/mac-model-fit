<div align="right">
<details>
<summary><b>Idiomas</b></summary>

- [简体中文](README.md)
- [English](README.en.md)
- [繁體中文](README.zh-TW.md)
- [日本語](README.ja.md)
- [한국어](README.ko.md)
- [Русский](README.ru.md)
- [Français](README.fr.md)
- [Español](README.es.md)
- [Deutsch](README.de.md)
- **Português**
- [Italiano](README.it.md)

</details>
</div>

# Check-up de Modelos para Dispositivos Apple

**Qual é o maior LLM local que este Mac / iPad / iPhone consegue rodar?**

Escolha o dispositivo e, em seguida, o modelo que quer rodar: a página calcula quanta memória disponível ele ocupa, se dá conta de rodar e mais ou menos a que velocidade — e, com um clique, leva você ao ModelScope ou ao Hugging Face para baixar o modelo.

[![Online](https://img.shields.io/badge/Online-blackjaxx.github.io-0071e3?style=flat)](https://blackjaxx.github.io/mac-model-fit/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/blackjaxx/mac-model-fit?style=flat)](https://github.com/blackjaxx/mac-model-fit/stargazers)

![Veredito](screenshot.jpg)

<img src="screenshot-mobile.jpg" width="300" alt="Versão mobile">

![Compartilhamento com um toque: copiar o veredito, QR code, compartilhamento do sistema](screenshot-share.jpg)

## Como começar

- **Online**: abra <https://blackjaxx.github.io/mac-model-fit/>
- **Local**: dê dois cliques em `index.html`. Não precisa de servidor; só a identificação online de modelos precisa de rede

## Funcionalidades

- **Interface multilíngue**: troque entre 11 idiomas no canto superior direito (chinês simplificado e tradicional, inglês, japonês, coreano, russo, francês, espanhol, alemão, português, italiano); os pacotes de idioma são carregados sob demanda.
- **Inferência distribuída em vários Macs**: escolha uma, duas ou até seis máquinas e configure cada uma separadamente; a memória é somada a 90% e a velocidade é estimada pela máquina mais lenta, com desconto conforme a interconexão (Thunderbolt / 10GbE / WiFi).
- **Cobertura de dispositivos**: Mac (toda a linha Apple Silicon M1–M6, com especificações conferidas no site da Apple em 2026-12, incluindo as diferenças de 14 / 16 núcleos e de faixas de memória do M3 Max), iPad (Pro M5 / Air M4 / mini 8 / linha de entrada), iPhone (séries 18 Pro / 17 Pro / Air / 17 / 16)
- **Detalhamento da conta do limite de memória**: no Mac, dois modos, conservador e flexível (sysctl); no iPhone / iPad, estimativa a partir da memória disponível para o app em primeiro plano (8GB≈4GB, 12GB≈6.5GB, 16GB≈10GB)
- **Glossário**: definições e dicas de escolha para número de parâmetros, quantização e janela de contexto
- **Cole o link do modelo e ele é identificado sozinho**: link do ModelScope / HF ou nome do modelo; detecta automaticamente número de parâmetros, janela de contexto e estrutura do cache KV (GQA / MLA / janela deslizante / atenção linear híbrida)
- **50 modelos locais populares** marcados automaticamente para o seu dispositivo (roda bem / roda apertado / não roda), cobrindo conversa geral, código, visão, embeddings, voz e geração de imagens; inclui o filtro "amigável para celular"
- **Guia para começar no celular**: PocketPal AI / Locally AI / LLM Farm / AI Edge Gallery e outros
- **Compartilhamento com um toque**: copiar o veredito e o link, gerar QR code e usar o compartilhamento do sistema. O link carrega a configuração do seu dispositivo, então quem abrir vê o mesmo veredito

## Links de compartilhamento

Depois de escolher o dispositivo, a barra de endereço passa a carregar a configuração, por exemplo:

<https://blackjaxx.github.io/mac-model-fit/#d=mac&c=m4&t=pro&v=16c&r=24&m=strict&b=14&q=q4&k=8>

| Parâmetro | Significado | Valores |
| --- | --- | --- |
| `d` | Tipo de dispositivo | `mac` / `ipad` / `iphone` |
| `p` | Modelo do dispositivo móvel | id do modelo na lista de dispositivos da página |
| `c` | Chip | `m1` – `m6` |
| `t` | Faixa | `base` / `pro` / `max` / `ultra` |
| `v` | Variante do chip | `14c` / `16c` |
| `r` | Memória unificada (GB) | número |
| `m` | Modo de cálculo | `strict` / `lenient` |
| `b` | Número de parâmetros (B) | 0.3 – 700 |
| `q` | Quantização | `fp16` / `q8` / `q6` / `q5` / `q4` / `q3` / `mlx8` / `mlx4` |
| `k` | Contexto (k tokens) | 4 / 8 / 16 / 32 / 64 / 128 |

Se algum parâmetro for inválido, ele volta automaticamente para o valor válido mais próximo.

## Como as estimativas são feitas e suas limitações

- Q4_K_M ≈ 4.8 bits por peso (medição: cerca de 0.6 GB por bilhão de parâmetros nos GGUF mainstream de 2026); Q8 ≈ 8.5 bits
- O cache KV é calculado modelo a modelo, a partir da estrutura do `config.json` de cada um (GQA / compressão MLA / janela deslizante / atenção linear híbrida)
- Velocidade ≈ largura de banda de memória × 0.65 (× 0.5 no mobile) ÷ tamanho dos pesos ativos; na prática, variação de ±30%
- Por padrão, o macOS só deixa a GPU usar cerca de 67–75% da memória unificada; dá para aumentar com `sudo sysctl iogpu.wired_limit_mb=…` (operação avançada: deixe 2–3 GB para o sistema)
- A largura de banda dos chips da série A e a memória disponível para o app em primeiro plano no iOS vêm de dados públicos e da experiência da comunidade, não de números oficiais da Apple
- **O resultado é uma estimativa: vale o que o Ollama / LM Studio / PocketPal mostrarem em tempo de execução (erro típico de ±15%)**

## Privacidade

Página única totalmente estática: sem backend, sem build, sem coleta de dados e sem estatísticas de terceiros. A configuração fica só no `localStorage` do seu próprio navegador. Há apenas dois tipos de requisição de rede: a identificação online de modelos (via hf-mirror.com; se não der, ele resolve pelo nome do modelo) e o carregamento de um pacote de idioma (`lang/*.js`) do mesmo site ao trocar de idioma.

## Feedback

Achou algum erro nas especificações de chips ou nos parâmetros de um modelo, ou quer um novo dispositivo / novo modelo? Abra uma issue:

- [Correção de dados](https://github.com/blackjaxx/mac-model-fit/issues/new?template=data-correction.md)
- [Novo dispositivo / novo modelo / sugestão de recurso](https://github.com/blackjaxx/mac-model-fit/issues/new?template=feature-request.md)

## Componentes de terceiros

Os QR codes são gerados com [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) v2.0.4 (Kazuhiko Arase, MIT), minificado e embutido em `index.html`, sem requisições externas.

## Licença

[MIT](LICENSE)
