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
- **Español**
- [Deutsch](README.de.md)
- [Português](README.pt-BR.md)
- [Italiano](README.it.md)

</details>
</div>

# Chequeo de modelos para dispositivos Apple

**¿Qué tamaño de modelo de lenguaje local puede ejecutar este Mac / iPad / iPhone?**

Elige tu dispositivo y luego el modelo que quieres ejecutar: la página calcula cuánta memoria disponible ocupa, si cabe o no y más o menos a qué velocidad va, y después, con un clic, te lleva a ModelScope o Hugging Face para descargar el modelo.

[![En línea](https://img.shields.io/badge/En%20l%C3%ADnea-blackjaxx.github.io-0071e3?style=flat)](https://blackjaxx.github.io/mac-model-fit/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/blackjaxx/mac-model-fit?style=flat)](https://github.com/blackjaxx/mac-model-fit/stargazers)

![Resultado del chequeo](screenshot.jpg)

<img src="screenshot-mobile.jpg" width="300" alt="Vista móvil">

![Compartir con un clic: copiar el veredicto, código QR, compartir del sistema](screenshot-share.jpg)

## Inicio rápido

- **En línea**: abre <https://blackjaxx.github.io/mac-model-fit/>
- **En local**: haz doble clic en `index.html`. No hace falta servidor; la detección de modelos en línea sí necesita conexión

## Funciones

- **Interfaz multilingüe**: cambia entre 11 idiomas desde la esquina superior derecha (chino simplificado y tradicional, inglés, japonés, coreano, ruso, francés, español, alemán, portugués, italiano); los paquetes de idioma se cargan bajo demanda.
- **Inferencia distribuida en varios Mac**: elige una, dos o hasta seis máquinas y configura cada una por separado; la memoria se suma al 90 % y la velocidad se estima a partir de la máquina más lenta, con un descuento según la interconexión (Thunderbolt / 10GbE / WiFi).
- **Dispositivos cubiertos**: Mac (toda la gama Apple Silicon M1–M6, con especificaciones contrastadas con la web oficial de Apple en 2026-12, incluidas las variantes del M3 Max de 14 / 16 núcleos y las diferencias entre niveles de memoria), iPad (Pro M5 / Air M4 / mini 8 / gama de entrada), iPhone (series 18 Pro / 17 Pro / Air / 17 / 16)
- **El límite de memoria, con la fórmula a la vista**: en Mac hay dos criterios, conservador y flexible (sysctl); en iPhone / iPad se estima a partir de la memoria disponible para la app en primer plano (8GB≈4GB, 12GB≈6.5GB, 16GB≈10GB)
- **Glosario**: definiciones y consejos de elección sobre número de parámetros, cuantización y ventana de contexto
- **Pega el enlace del modelo y se detecta solo**: con un enlace de ModelScope / HF o el nombre del modelo, detecta automáticamente el número de parámetros, la ventana de contexto y la estructura de la caché KV (GQA / MLA / ventana deslizante / atención lineal híbrida)
- **50 modelos locales populares** etiquetados automáticamente según tu dispositivo (fluido / justo / no puede ejecutarlo), que cubren chat general, código, visión, embeddings, voz y generación de imágenes; incluye un filtro «apto para móvil»
- **Guía para empezar en el móvil**: PocketPal AI / Locally AI / LLM Farm / AI Edge Gallery, entre otras
- **Compartir con un clic**: copia el veredicto y el enlace, genera un código QR o usa el menú de compartir del sistema. El enlace lleva la configuración de tu dispositivo, así que quien lo abra verá el mismo veredicto

## Enlaces para compartir

Al elegir un dispositivo, la barra de direcciones añade la configuración automáticamente, por ejemplo:

<https://blackjaxx.github.io/mac-model-fit/#d=mac&c=m4&t=pro&v=16c&r=24&m=strict&b=14&q=q4&k=8>

| Parámetro | Significado | Valores |
| --- | --- | --- |
| `d` | Tipo de dispositivo | `mac` / `ipad` / `iphone` |
| `p` | Modelo móvil | id del modelo en la lista de la página |
| `c` | Chip | `m1` – `m6` |
| `t` | Nivel | `base` / `pro` / `max` / `ultra` |
| `v` | Variante del chip | `14c` / `16c` |
| `r` | Memoria unificada (GB) | número |
| `m` | Criterio de cálculo | `strict` / `lenient` |
| `b` | Número de parámetros (B) | 0.3 – 700 |
| `q` | Cuantización | `fp16` / `q8` / `q6` / `q5` / `q4` / `q3` / `mlx8` / `mlx4` |
| `k` | Ventana de contexto (k tokens) | 4 / 8 / 16 / 32 / 64 / 128 |

Si un parámetro no es válido, se recurre automáticamente al valor disponible más cercano.

## Cómo se estima y limitaciones conocidas

- Q4_K_M ≈ 4.8 bits por peso (medido: unos 0.6 GB por cada mil millones de parámetros en los GGUF más comunes de 2026); Q8 ≈ 8.5 bits
- La caché KV se calcula según la estructura del `config.json` de cada modelo (GQA / compresión MLA / ventana deslizante / atención lineal híbrida)
- Velocidad ≈ ancho de banda de memoria × 0.65 (× 0.5 en móvil) ÷ tamaño de los pesos activos; la variación real es de ±30%
- Por defecto, macOS solo deja a la GPU usar alrededor del 67–75% de la memoria unificada; se puede subir con `sudo sysctl iogpu.wired_limit_mb=…` (operación avanzada: deja 2–3 GB para el sistema)
- El ancho de banda de los chips de la serie A y la memoria disponible para la app en primer plano en iOS provienen de datos públicos y de la experiencia de la comunidad, no de cifras oficiales de Apple
- **El veredicto es una estimación; manda lo que muestren Ollama / LM Studio / PocketPal en tiempo de ejecución (error habitual de ±15%)**

## Privacidad

Una sola página estática: sin backend, sin compilación, sin recolección de datos y sin analítica de terceros. La configuración se guarda solo en el `localStorage` de tu propio navegador. Solo hay dos tipos de peticiones de red: la detección de modelos en línea (a través de hf-mirror.com; si no responde, se interpreta a partir del nombre del modelo) y la carga de un paquete de idioma (`lang/*.js`) desde el mismo sitio al cambiar de idioma.

## Comentarios

¿Alguna especificación de chip o parámetro de modelo incorrecto, o quieres un dispositivo / modelo nuevo? Abre un Issue:

- [Corrección de datos](https://github.com/blackjaxx/mac-model-fit/issues/new?template=data-correction.md)
- [Dispositivo / modelo nuevo o sugerencia de función](https://github.com/blackjaxx/mac-model-fit/issues/new?template=feature-request.md)

## Componentes de terceros

Los códigos QR se generan con [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) v2.0.4 (Kazuhiko Arase, MIT), minificado e incrustado en `index.html`: no hace peticiones externas.

## Licencia

[MIT](LICENSE)
