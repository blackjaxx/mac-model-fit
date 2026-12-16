<div align="right">
<details>
<summary><b>Sprachen</b></summary>

- [简体中文](README.md)
- [English](README.en.md)
- [繁體中文](README.zh-TW.md)
- [日本語](README.ja.md)
- [한국어](README.ko.md)
- [Русский](README.ru.md)
- [Français](README.fr.md)
- [Español](README.es.md)
- **Deutsch**
- [Português](README.pt-BR.md)
- [Italiano](README.it.md)

</details>
</div>

# Modell-Fit für Apple-Geräte

**Wie groß darf ein lokales LLM sein, das auf diesem Mac / iPad / iPhone noch läuft?**

Gerät auswählen, Wunschmodell auswählen – die Seite rechnet aus, wie viel des verfügbaren Speichers das Modell belegt, ob es überhaupt läuft und wie schnell es ungefähr wird. Danach geht es mit einem Klick zu ModelScope oder Hugging Face, wo du das Modell herunterladen kannst.

[![Online](https://img.shields.io/badge/Online-blackjaxx.github.io-0071e3?style=flat)](https://blackjaxx.github.io/mac-model-fit/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/blackjaxx/mac-model-fit?style=flat)](https://github.com/blackjaxx/mac-model-fit/stargazers)

![Prüfergebnis](screenshot.jpg)

<img src="screenshot-mobile.jpg" width="300" alt="Mobilansicht">

![Teilen per Klick: Ergebnis kopieren, QR-Code, System-Teilen](screenshot-share.jpg)

## Schnellstart

- **Online**: <https://blackjaxx.github.io/mac-model-fit/> öffnen
- **Lokal**: `index.html` per Doppelklick öffnen. Kein Server nötig; nur die Online-Erkennung von Modellen braucht eine Internetverbindung

## Funktionen

- **Mehrsprachige Oberfläche**: Wechsel zwischen 11 Sprachen oben rechts (vereinfachtes und traditionelles Chinesisch, Englisch, Japanisch, Koreanisch, Russisch, Französisch, Spanisch, Deutsch, Portugiesisch, Italienisch); Sprachpakete werden bei Bedarf geladen.
- **Verteilte Inferenz auf mehreren Macs**: wähle eine, zwei oder bis zu sechs Maschinen und konfiguriere jede einzeln; der Speicher wird mit 90 % summiert, die Geschwindigkeit anhand der langsamsten Maschine geschätzt und je nach Verbindung (Thunderbolt / 10GbE / WiFi) abgewertet.
- **Geräteabdeckung**: Mac (alle Apple-Silicon-Generationen M1–M6, Spezifikationen gegen die Apple-Website mit Stand 2026-12 geprüft, inklusive M3 Max mit 14 / 16 Kernen und Unterschieden bei den Speicherstufen), iPad (Pro M5 / Air M4 / mini 8 / Einstiegsmodell), iPhone (18 Pro / 17 Pro / Air / 17 / 16 Serie)
- **Speicherobergrenze mit ausgewiesener Formel**: Mac unterstützt zwei Ansätze – konservativ / großzügig (sysctl); bei iPhone / iPad wird mit Erfahrungswerten für den Speicher der im Vordergrund laufenden App geschätzt (8GB≈4GB, 12GB≈6.5GB, 16GB≈10GB)
- **Begriffserklärungen**: Definitionen und Auswahlhinweise zu Parameteranzahl / Quantisierung / Kontextfenster
- **Modelllink einfügen und automatisch erkennen**: ModelScope- / HF-Link oder Modellname genügt; Parameteranzahl, Kontextfenster und KV-Cache-Struktur (GQA / MLA / Gleitfenster / gemischte lineare Aufmerksamkeit) werden automatisch erkannt
- **50 beliebte lokale Modelle**, für dein Gerät automatisch eingestuft (flüssig / knapp / läuft nicht), aus den Bereichen Chat, Code, Bildverarbeitung, Embeddings, Spracherkennung und Bildgenerierung; mit integriertem Filter „Smartphone-freundlich“
- **Einsteigerhilfe für Smartphones**: PocketPal AI / Locally AI / LLM Farm / AI Edge Gallery und weitere
- **Teilen per Klick**: Ergebnis und Link kopieren, QR-Code erzeugen, System-Teilen nutzen. Der Link enthält deine Gerätekonfiguration – wer ihn öffnet, sieht genau dasselbe Ergebnis

## Teilen-Links

Sobald du ein Gerät ausgewählt hast, hängt die Adresszeile die Konfiguration automatisch an, zum Beispiel:

<https://blackjaxx.github.io/mac-model-fit/#d=mac&c=m4&t=pro&v=16c&r=24&m=strict&b=14&q=q4&k=8>

| Parameter | Bedeutung | Werte |
| --- | --- | --- |
| `d` | Gerätetyp | `mac` / `ipad` / `iphone` |
| `p` | Mobilgerät-Modell | Modell-ID aus der Geräteliste auf der Seite |
| `c` | Chip | `m1` – `m6` |
| `t` | Stufe | `base` / `pro` / `max` / `ultra` |
| `v` | Chip-Variante | `14c` / `16c` |
| `r` | Gemeinsamer Speicher (GB) | Zahl |
| `m` | Berechnungsmodus | `strict` / `lenient` |
| `b` | Parameteranzahl (B) | 0.3 – 700 |
| `q` | Quantisierung | `fp16` / `q8` / `q6` / `q5` / `q4` / `q3` / `mlx8` / `mlx4` |
| `k` | Kontextfenster (k Tokens) | 4 / 8 / 16 / 32 / 64 / 128 |

Ungültige Werte fallen automatisch auf den nächstliegenden unterstützten Wert zurück.

## Berechnungsgrundlagen und bekannte Grenzen

- Q4_K_M ≈ 4.8 Bit pro Gewicht (gemessen: ca. 0.6 GB pro Milliarde Parameter bei gängigen GGUF-Modellen von 2026), Q8 ≈ 8.5 Bit
- Der KV-Cache wird je Modell anhand der Struktur in `config.json` berechnet (GQA / MLA-Komprimierung / Gleitfenster / gemischte lineare Aufmerksamkeit)
- Tempo ≈ Speicherbandbreite × 0.65 (mobil × 0.5) ÷ Volumen der aktiven Gewichte; in der Praxis schwankt das um ±30%
- macOS lässt die GPU standardmäßig nur rund 67–75% des gemeinsamen Speichers nutzen; mit `sudo sysctl iogpu.wired_limit_mb=…` lässt sich der Wert anheben (für Fortgeschrittene – lass dem System 2–3 GB)
- Die Bandbreite der A-Serie-Chips und der für eine iOS-App im Vordergrund verfügbare Speicher stammen aus öffentlichen Quellen und Community-Erfahrungswerten, nicht von Apple selbst
- **Das Ergebnis ist eine Schätzung; maßgeblich ist, was Ollama / LM Studio / PocketPal und ähnliche Laufzeitumgebungen zur Laufzeit anzeigen (typische Abweichung ±15%)**

## Datenschutz

Eine rein statische Einzelseite: kein Backend, kein Build-Schritt, keine Datenerhebung, keine Analyse durch Dritte. Die Konfiguration liegt ausschließlich im `localStorage` deines eigenen Browsers. Es gibt nur zwei Arten von Netzwerkanfragen: die Online-Erkennung von Modellen (über hf-mirror.com; ist sie nicht erreichbar, wird anhand des Modellnamens aufgelöst) und das Laden eines Sprachpakets (`lang/*.js`) von derselben Website beim Wechsel der Sprache.

## Feedback

Falsche Chip-Spezifikationen oder Modellparameter gefunden, oder ein neues Gerät / Modell gewünscht? Melde dich gern mit einem Issue:

- [Datenkorrektur](https://github.com/blackjaxx/mac-model-fit/issues/new?template=data-correction.md)
- [Neues Gerät / neues Modell / Funktionsvorschlag](https://github.com/blackjaxx/mac-model-fit/issues/new?template=feature-request.md)

## Komponenten von Drittanbietern

Für die QR-Code-Erzeugung wird [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) v2.0.4 (Kazuhiko Arase, MIT) verwendet, minifiziert und in `index.html` eingebettet – es werden keine externen Anfragen gestellt.

## Lizenz

[MIT](LICENSE)
