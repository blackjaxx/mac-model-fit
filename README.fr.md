<div align="right">
<details>
<summary><b>Langues</b></summary>

- [简体中文](README.md)
- [English](README.en.md)
- [繁體中文](README.zh-TW.md)
- [日本語](README.ja.md)
- [한국어](README.ko.md)
- [Русский](README.ru.md)
- **Français**
- [Español](README.es.md)
- [Deutsch](README.de.md)
- [Português](README.pt-BR.md)
- [Italiano](README.it.md)

</details>
</div>

# Diagnostic de compatibilité des modèles pour appareils Apple

**Quelle taille de modèle de langage local ce Mac / iPad / iPhone peut-il faire tourner ?**

Choisissez votre appareil, puis le modèle que vous souhaitez lancer : la page calcule la mémoire disponible qu'il occupe, s'il passe ou non et à quelle vitesse approximative, puis vous envoie directement sur ModelScope ou Hugging Face pour le télécharger.

[![En ligne](https://img.shields.io/badge/En%20ligne-blackjaxx.github.io-0071e3?style=flat)](https://blackjaxx.github.io/mac-model-fit/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/blackjaxx/mac-model-fit?style=flat)](https://github.com/blackjaxx/mac-model-fit/stargazers)

![Résultat du diagnostic](screenshot.jpg)

<img src="screenshot-mobile.jpg" width="300" alt="Version mobile">

![Partage en un geste : copier la conclusion, QR code, partage système](screenshot-share.jpg)

## Démarrage rapide

- **En ligne** : ouvrez <https://blackjaxx.github.io/mac-model-fit/>
- **En local** : double-cliquez sur `index.html`. Aucun serveur nécessaire ; seule la détection de modèles en ligne requiert une connexion

## Fonctionnalités

- **Interface multilingue** : basculez entre 11 langues depuis le coin supérieur droit (chinois simplifié et traditionnel, anglais, japonais, coréen, russe, français, espagnol, allemand, portugais, italien) ; les packs de langue se chargent à la demande.
- **Inférence distribuée sur plusieurs Mac** : choisissez une, deux ou jusqu'à six machines et configurez chacune séparément ; la mémoire est cumulée à 90 % et la vitesse est estimée d'après la machine la plus lente, pondérée par l'interconnexion (Thunderbolt / 10GbE / WiFi).
- **Appareils couverts** : Mac (toute la gamme Apple Silicon M1–M6, spécifications vérifiées d'après le site officiel d'Apple en 2026-12, y compris les M3 Max 14 / 16 cœurs et les différences de paliers de mémoire), iPad (Pro M5 / Air M4 / mini 8 / entrée de gamme), iPhone (séries 18 Pro / 17 Pro / Air / 17 / 16)
- **Détail de la formule du plafond mémoire** : les Mac gèrent deux modes, prudent et souple (sysctl) ; iPhone et iPad sont estimés d'après la mémoire disponible pour l'app au premier plan (8GB≈4GB, 12GB≈6.5GB, 16GB≈10GB)
- **Glossaire** : définitions et conseils de choix pour le nombre de paramètres, la quantification et la fenêtre de contexte
- **Détection automatique à partir d'un lien collé** : lien ModelScope / HF ou nom de modèle, avec reconnaissance automatique du nombre de paramètres, de la fenêtre de contexte et de la structure du cache KV (GQA / MLA / fenêtre glissante / attention linéaire hybride)
- **50 modèles locaux populaires** étiquetés automatiquement selon votre appareil (fluide / difficile / impossible), couvrant le dialogue généraliste, le code, la vision, les embeddings, la voix et la génération d'images ; filtre « adapté aux smartphones » intégré
- **Guide de prise en main sur smartphone** : PocketPal AI / Locally AI / LLM Farm / AI Edge Gallery, etc.
- **Partage en un geste** : copier la conclusion et le lien, générer un QR code, partager via le système. Le lien transporte votre configuration : la personne qui l'ouvre obtient la même conclusion

## Liens de partage

Une fois l'appareil choisi, la barre d'adresse porte automatiquement la configuration, par exemple :

<https://blackjaxx.github.io/mac-model-fit/#d=mac&c=m4&t=pro&v=16c&r=24&m=strict&b=14&q=q4&k=8>

| Paramètre | Signification | Valeurs |
| --- | --- | --- |
| `d` | Type d'appareil | `mac` / `ipad` / `iphone` |
| `p` | Modèle mobile | id du modèle dans la liste de la page |
| `c` | Puce | `m1` – `m6` |
| `t` | Gamme | `base` / `pro` / `max` / `ultra` |
| `v` | Variante de puce | `14c` / `16c` |
| `r` | Mémoire unifiée (GB) | nombre |
| `m` | Mode de calcul | `strict` / `lenient` |
| `b` | Nombre de paramètres (B) | 0.3 – 700 |
| `q` | Quantification | `fp16` / `q8` / `q6` / `q5` / `q4` / `q3` / `mlx8` / `mlx4` |
| `k` | Fenêtre de contexte (k tokens) | 4 / 8 / 16 / 32 / 64 / 128 |

Si un paramètre est invalide, la valeur disponible la plus proche est utilisée automatiquement.

## Méthode d'estimation et limites connues

- Q4_K_M ≈ 4,8 bits par poids (mesuré : environ 0,6 GB par milliard de paramètres pour les GGUF courants de 2026), Q8 ≈ 8,5 bits
- Le cache KV est calculé modèle par modèle d'après la structure de son `config.json` (GQA / compression MLA / fenêtre glissante / attention linéaire hybride)
- Vitesse ≈ bande passante mémoire × 0,65 (× 0,5 sur mobile) ÷ taille des poids activés ; variation mesurée ±30 %
- Par défaut, macOS ne laisse le GPU utiliser qu'environ 67 à 75 % de la mémoire unifiée ; `sudo sysctl iogpu.wired_limit_mb=…` permet de relever cette limite (manipulation avancée : laissez 2 à 3 GB au système)
- La bande passante des puces de la série A et la mémoire disponible pour une app iOS au premier plan proviennent de sources publiques et de retours de la communauté, pas de chiffres officiels d'Apple
- **Les conclusions sont des estimations : fiez-vous à ce qu'affichent Ollama / LM Studio / PocketPal à l'exécution (écart typique ±15 %)**

## Confidentialité

Une page statique unique : pas de backend, pas de build, pas de collecte de données, pas de statistiques tierces. Votre configuration reste dans le `localStorage` de votre propre navigateur. Il n'y a que deux types de requêtes réseau : la détection de modèles en ligne (via hf-mirror.com ; si le service est injoignable, l'analyse se fait d'après le nom du modèle) et le chargement d'un pack de langue (`lang/*.js`) depuis le même site lorsque vous changez de langue.

## Retours

Une erreur dans les spécifications d'une puce ou les paramètres d'un modèle, un nouvel appareil ou un nouveau modèle à ajouter ? Ouvrez une issue :

- [Correction de données](https://github.com/blackjaxx/mac-model-fit/issues/new?template=data-correction.md)
- [Nouvel appareil / nouveau modèle / suggestion de fonctionnalité](https://github.com/blackjaxx/mac-model-fit/issues/new?template=feature-request.md)

## Composants tiers

La génération de QR codes utilise [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) v2.0.4 (Kazuhiko Arase, MIT), minifié et intégré directement dans `index.html` : aucune requête externe.

## Licence

[MIT](LICENSE)
