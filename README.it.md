<div align="right">
<details>
<summary><b>Lingue</b></summary>

- [简体中文](README.md)
- [English](README.en.md)
- [繁體中文](README.zh-TW.md)
- [日本語](README.ja.md)
- [한국어](README.ko.md)
- [Русский](README.ru.md)
- [Français](README.fr.md)
- [Español](README.es.md)
- [Deutsch](README.de.md)
- [Português](README.pt-BR.md)
- **Italiano**

</details>
</div>

# Banco di prova dei modelli per dispositivi Apple

**Quanto è grande il modello LLM locale che questo Mac / iPad / iPhone riesce a far girare?**

Scegli il dispositivo, poi il modello che vuoi far girare: la pagina calcola quanta memoria disponibile occupa, se ce la fa e più o meno a che velocità, e con un clic ti porta su ModelScope o Hugging Face per scaricarlo.

[![Online](https://img.shields.io/badge/Online-blackjaxx.github.io-0071e3?style=flat)](https://blackjaxx.github.io/mac-model-fit/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/blackjaxx/mac-model-fit?style=flat)](https://github.com/blackjaxx/mac-model-fit/stargazers)

![Esito del controllo](screenshot.jpg)

<img src="screenshot-mobile.jpg" width="300" alt="Versione mobile">

![Condivisione con un tocco: copia dell'esito, codice QR, condivisione di sistema](screenshot-share.jpg)

## Avvio rapido

- **Online**: apri <https://blackjaxx.github.io/mac-model-fit/>
- **In locale**: fai doppio clic su `index.html`. Non serve un server; il riconoscimento dei modelli online richiede la rete

## Funzionalità

- **Interfaccia multilingue**: passa tra 11 lingue dall'angolo in alto a destra (cinese semplificato e tradizionale, inglese, giapponese, coreano, russo, francese, spagnolo, tedesco, portoghese, italiano); i pacchetti lingua vengono caricati su richiesta.
- **Inferenza distribuita su più Mac**: scegli una, due o fino a sei macchine e configurale singolarmente; la memoria viene sommata al 90% e la velocità è stimata sulla macchina più lenta, scontata in base all'interconnessione (Thunderbolt / 10GbE / WiFi).
- **Dispositivi supportati**: Mac (tutta la gamma Apple Silicon M1–M6, con specifiche verificate sul sito Apple a 2026-12, incluse le differenze tra M3 Max a 14 / 16 core e tra i tagli di memoria), iPad (Pro M5 / Air M4 / mini 8 / entry-level), iPhone (serie 18 Pro / 17 Pro / Air / 17 / 16)
- **Budget di memoria mostrato come formula**: sui Mac sono disponibili due criteri, prudenziale e permissivo (sysctl); su iPhone / iPad la stima si basa sui valori empirici di memoria disponibile per l'app in primo piano (8GB≈4GB, 12GB≈6.5GB, 16GB≈10GB)
- **Glossario**: definizioni e consigli di scelta per numero di parametri / quantizzazione / finestra di contesto
- **Riconoscimento automatico incollando un link**: incolla un link ModelScope / HF o il nome del modello e vengono rilevati numero di parametri, finestra di contesto e struttura della cache KV (GQA / MLA / finestra scorrevole / attenzione lineare ibrida)
- **50 modelli locali di tendenza** etichettati automaticamente in base al tuo dispositivo (fluido / al limite / non gira), tra chat generalista, codice, visione, embedding, voce e generazione di immagini; filtro integrato "adatto agli smartphone"
- **Guida pratica per smartphone**: PocketPal AI / Locally AI / LLM Farm / AI Edge Gallery e altri
- **Condivisione con un tocco**: copia l'esito e il link, genera un codice QR, usa la condivisione di sistema. Il link porta con sé la configurazione del tuo dispositivo: chi lo apre vede lo stesso esito

## Link di condivisione

Dopo aver scelto il dispositivo, la barra degli indirizzi aggiunge automaticamente la configurazione, ad esempio:

<https://blackjaxx.github.io/mac-model-fit/#d=mac&c=m4&t=pro&v=16c&r=24&m=strict&b=14&q=q4&k=8>

| Parametro | Significato | Valori |
| --- | --- | --- |
| `d` | Tipo di dispositivo | `mac` / `ipad` / `iphone` |
| `p` | Modello mobile | id del modello nell'elenco dei dispositivi della pagina |
| `c` | Chip | `m1` – `m6` |
| `t` | Fascia | `base` / `pro` / `max` / `ultra` |
| `v` | Variante del chip | `14c` / `16c` |
| `r` | Memoria unificata (GB) | numero |
| `m` | Criterio di calcolo | `strict` / `lenient` |
| `b` | Numero di parametri (B) | 0.3 – 700 |
| `q` | Quantizzazione | `fp16` / `q8` / `q6` / `q5` / `q4` / `q3` / `mlx8` / `mlx4` |
| `k` | Contesto (k token) | 4 / 8 / 16 / 32 / 64 / 128 |

Se un parametro non è valido, viene ricondotto automaticamente al valore supportato più vicino.

## Criteri di stima e limiti noti

- Q4_K_M ≈ 4,8 bit/peso (misurato: circa 0,6 GB per miliardo di parametri sui GGUF più diffusi nel 2026), Q8 ≈ 8,5 bit
- La cache KV viene calcolata modello per modello in base alla struttura del suo `config.json` (GQA / compressione MLA / finestra scorrevole / attenzione lineare ibrida)
- Velocità ≈ larghezza di banda della memoria × 0,65 (× 0,5 su mobile) ÷ dimensione dei pesi attivi; oscillazione misurata ±30%
- Per impostazione predefinita macOS consente alla GPU di usare solo circa il 67–75% della memoria unificata; puoi alzare il limite con `sudo sysctl iogpu.wired_limit_mb=…` (operazione avanzata: lascia 2–3 GB al sistema)
- La larghezza di banda dei chip serie A e la memoria disponibile per l'app in primo piano su iOS provengono da dati pubblici e valori empirici della community, non da Apple
- **L'esito è una stima: per i valori reali fa' riferimento a quanto mostrano a runtime Ollama / LM Studio / PocketPal e simili (scarto tipico ±15%)**

## Privacy

Pagina singola puramente statica: nessun backend, nessuna build, nessuna raccolta dati, nessuna analytics di terze parti. La configurazione resta solo nel `localStorage` del tuo browser. Ci sono solo due tipi di richieste di rete: il riconoscimento dei modelli online (tramite hf-mirror.com; se non è raggiungibile si ripiega sull'analisi del nome del modello) e il caricamento di un pacchetto lingua (`lang/*.js`) dallo stesso sito quando cambi lingua.

## Feedback

Se trovi errori nelle specifiche dei chip o nei parametri dei modelli, o se vuoi un nuovo dispositivo / un nuovo modello, apri pure una Issue:

- [Correzione dei dati](https://github.com/blackjaxx/mac-model-fit/issues/new?template=data-correction.md)
- [Nuovo dispositivo / nuovo modello / proposta di funzionalità](https://github.com/blackjaxx/mac-model-fit/issues/new?template=feature-request.md)

## Componenti di terze parti

I codici QR sono generati con [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) v2.0.4 (Kazuhiko Arase, MIT), compresso e incorporato in `index.html`: nessuna richiesta esterna.

## Licenza

[MIT](LICENSE)
