<div align="center">

[简体中文](README.md) · [繁體中文](README_ZH_HANT.md) · **English** · [日本語](README_JA.md)

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/01-cover-en-dark.webp"><img src="docs/assets/show/01-cover-en-light.webp" alt="Horosa: East and West, one sky. 26 techniques, over 60 schools, offline, free and open source" width="100%" /></picture>

# Horosa

### Chinese and Western divination arts in one Mac app

Western astrology, BaZi, Zi Wei Dou Shu, Qi Men Dun Jia, Da Liu Ren, Feng Shui, Vedic astrology, tarot and more: 26 techniques in over 60 schools, with offline charts and timing, and AI analysis through a model you choose. Free and open source.

[![License](https://img.shields.io/github/license/Horace-Maxwell/Horosa-MacOS?style=for-the-badge&color=9a7536)](LICENSE)
[![Release](https://img.shields.io/github/v/release/Horace-Maxwell/Horosa-MacOS?style=for-the-badge&label=release&color=15130f)](https://github.com/Horace-Maxwell/Horosa-MacOS/releases/latest)
[![Platform](https://img.shields.io/badge/macOS%2012%2B-Apple%20Silicon-15130f?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/Horace-Maxwell/Horosa-MacOS/releases/latest)
[![Installer downloads](https://img.shields.io/badge/installer%20downloads-5.5k-9a7536?style=for-the-badge)](https://github.com/Horace-Maxwell/Horosa-MacOS/releases)

[![Signed & Notarized](https://img.shields.io/badge/Developer%20ID-signed%20%26%20notarized-1f6feb?style=flat-square)](https://github.com/Horace-Maxwell/Horosa-MacOS/releases/latest)
[![Discussions](https://img.shields.io/github/discussions/Horace-Maxwell/Horosa-MacOS?style=flat-square&label=discussions)](https://github.com/Horace-Maxwell/Horosa-MacOS/discussions)
[![MCP](https://img.shields.io/badge/AI-MCP%20%C2%B7%20CLI%20%C2%B7%20REST-8a8270?style=flat-square)](#mcp)
[![Stars](https://img.shields.io/github/stars/Horace-Maxwell/Horosa-MacOS?style=flat-square)](https://github.com/Horace-Maxwell/Horosa-MacOS/stargazers)

**[🌐 horosa.org](https://horosa.org)** · **[⬇️ Download](https://github.com/Horace-Maxwell/Horosa-MacOS/releases/download/v3.18.0/Horosa-Installer-macos-arm64-offline.pkg)** · **[🖼 Screenshots](#screenshots)** · **[📚 Full feature list](#features)** · [🤖 Use with AI](#mcp) · [📜 All releases](https://github.com/Horace-Maxwell/Horosa-MacOS/releases)

Also available: [Windows](https://github.com/Horace-Maxwell/Horosa-Windows/releases/latest) · [Linux (beta)](https://github.com/Horace-Maxwell/Horosa-Linux/releases/latest) · [Apple Watch](https://apps.apple.com/app/id6812405168) · [ChatGPT plugin](https://chatgpt.com/plugins/plugin_asdk_app_6aee791ab12481918a546e97d0d69a2b) · [Horosa Skill](https://github.com/Horace-Maxwell/horosa-skill)

</div>

---

## At a glance

| | |
| --- | --- |
| **Techniques** | 26 main techniques in over 60 schools |
| **Timing** | 33 timing pages; 38 time keys for primary directions |
| **Choosing a time** | Ten electional schools, with conditions you can nest with AND, OR and NOT |
| **Tarot** | 67 spreads, drawn with true randomness |
| **Classics** | 186 classical Chinese texts, about 6.6 million characters, readable and searchable offline |
| **Celebrity database** | About 59,000 charts, searchable offline |
| **Accuracy** | Planetary positions within 0.0034″ of NASA JPL from 3002 BC to AD 3000 ([accuracy report](docs/ACCURACY_REPORT.md), in Chinese) |
| **AI** | Bring your own model; Claude, Cursor, Codex and others can also call Horosa over MCP |
| **Internet** | Not needed for charts, timing, the classics or the celebrity database |
| **Interface** | English, Simplified Chinese, Traditional Chinese and Japanese; light and dark |
| **Platforms** | macOS 12+ on Apple Silicon, as an offline `.pkg`; also Windows 10/11, Linux (beta) and Apple Watch |
| **Inside your AI** | ChatGPT / Codex plugin: 63 tools, free, no sign-up, anonymous and read-only. Horosa Skill: 119 techniques over MCP or the command line |
| **License** | Free and open source, AGPL-3.0 |

**Contents**: [Screenshots](#screenshots) · [1. What Horosa Is](#1-what-horosa-is) · [2. Technology Stack](#2-technology-stack) · [3. What's Inside](#3-whats-inside) · [4. Download & Install](#4-download--install) · [5. Run the Web Version from Source](#5-run-the-web-version-from-source) · [Headless mode, terminal, MCP and REST](#mcp) · [6. FAQ](#6-faq) · [7. License & Third-Party Notices](#7-license--third-party-notices) · [8. Acknowledgements](#8-acknowledgements) · [9. Documentation & Entry Points](#9-documentation--entry-points) · [10. Other projects by the author](#10-other-projects-by-the-author)

---

## Screenshots

<!-- showcase -->
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/02-six-en-dark.webp"><img src="docs/assets/show/02-six-en-light.webp" alt="One moment, six charts: Astrology, Qi Zheng Si Yu, Tai Yi Shen Shu, Zi Wei Dou Shu, Qi Men Dun Jia and Da Liu Ren" width="100%" /></picture>

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/03-astro-en-dark.webp"><img src="docs/assets/show/03-astro-en-light.webp" alt="Astrology: a Western natal chart, tropical or sidereal, with one-click school presets" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/08-sanshi-en-dark.webp"><img src="docs/assets/show/08-sanshi-en-light.webp" alt="San Shi United: Tai Yi, Qi Men and Liu Ren from one input on one screen" width="100%" /></picture></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/05-bazi-en-dark.webp"><img src="docs/assets/show/05-bazi-en-light.webp" alt="BaZi: the four pillars, with decades, years, months and days linked layer by layer" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/07-india-en-dark.webp"><img src="docs/assets/show/07-india-en-light.webp" alt="Vedic astrology: North, South and East Indian styles, D1 to D60" width="100%" /></picture></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/04-ziwei-en-dark.webp"><img src="docs/assets/show/04-ziwei-en-light.webp" alt="Zi Wei Dou Shu: the twelve-palace chart and its Four Transformations, with a switch wherever schools differ" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/13-tarot-en-dark.webp"><img src="docs/assets/show/13-tarot-en-light.webp" alt="Tarot: 67 spreads, shuffled with true randomness and turned over in front of you" width="100%" /></picture></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/06-guolao-en-dark.webp"><img src="docs/assets/show/06-guolao-en-light.webp" alt="Qi Zheng Si Yu: natal and annual positions across the 28 lunar mansions on one wheel" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/16-almanac-en-dark.webp"><img src="docs/assets/show/16-almanac-en-light.webp" alt="Almanac: lunar dates, solar terms, moon phases and day pillars, month by month" width="100%" /></picture></td>
</tr>
</table>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/18-sphere-en-dark.webp"><img src="docs/assets/show/18-sphere-en-light.webp" alt="Primary Directions Sphere: play or drag to follow each primary arc across the sphere" width="100%" /></picture>

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/17-directions-en-dark.webp"><img src="docs/assets/show/17-directions-en-light.webp" alt="Primary directions: 38 time keys, over 15 direction methods and three direction types" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/21-acg-en-dark.webp"><img src="docs/assets/show/21-acg-en-light.webp" alt="Astrocartography: where each planet rises, sets and culminates around the world" width="100%" /></picture></td>
</tr>
</table>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/20-planetarium-en-dark.webp"><img src="docs/assets/show/20-planetarium-en-light.webp" alt="Planetarium: the night sky from real ephemerides, with Chinese asterisms and Western constellations" width="100%" /></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/19-ball-en-dark.webp"><img src="docs/assets/show/19-ball-en-light.webp" alt="3D Chart: houses, ecliptic and horizon on one sphere you can turn" width="100%" /></picture>

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/09-qimen-en-dark.webp"><img src="docs/assets/show/09-qimen-en-light.webp" alt="Qi Men Dun Jia: the nine-palace plate, with five plate-setting methods and rotating or flying plates" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/11-taiyi-en-dark.webp"><img src="docs/assets/show/11-taiyi-en-light.webp" alt="Tai Yi Shen Shu: the round plate, with year, month, day, hour and minute counts" width="100%" /></picture></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/10-liuren-en-dark.webp"><img src="docs/assets/show/10-liuren-en-light.webp" alt="Da Liu Ren: the Four Prognostications, the Three Transmissions and the 64 classical course types" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/12-liuyao-en-dark.webp"><img src="docs/assets/show/12-liuyao-en-light.webp" alt="Liu Yao: the original and changed hexagrams, line by line" width="100%" /></picture></td>
</tr>
</table>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/15-zeri-en-dark.webp"><img src="docs/assets/show/15-zeri-en-light.webp" alt="Electional: set the conditions, get the hour. Ten ways to choose a time, with nested AND, OR and NOT" width="100%" /></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/14-fengshui-en-dark.webp"><img src="docs/assets/show/14-fengshui-en-light.webp" alt="Feng Shui: the compass laid over your floor plan, with a separate chart for each school" width="100%" /></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/22-classics-en-dark.webp"><img src="docs/assets/show/22-classics-en-light.webp" alt="Classics: 186 texts, 6.6 million characters of original Chinese, searchable offline" width="100%" /></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/23-ai-en-dark.webp"><img src="docs/assets/show/23-ai-en-light.webp" alt="AI analysis: bring your own model; the computed chart goes with every question" width="100%" /></picture>

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/25-nav-en-dark.webp"><img src="docs/assets/show/25-nav-en-light.webp" alt="Press ⌘K and type a name: techniques, charts, cases and classics in one search" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/27-local-en-dark.webp"><img src="docs/assets/show/27-local-en-light.webp" alt="On your own computer: charts are cast offline and data stays on your machine. Open source, AGPL-3.0" width="100%" /></picture></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/24-langs-en-dark.webp"><img src="docs/assets/show/24-langs-en-light.webp" alt="Four interface languages: English, Simplified Chinese, Traditional Chinese and Japanese, light and dark" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/26-precision-en-dark.webp"><img src="docs/assets/show/26-precision-en-light.webp" alt="Accuracy: the largest ephemeris difference from NASA JPL is 0.0034 arcseconds, 3002 BC to AD 3000" width="100%" /></picture></td>
</tr>
</table>
<!-- /showcase -->

<details>
<summary><b>More screenshots</b></summary>
<br/>

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/en/astrology-dark.webp"><img src="docs/assets/screenshots/en/astrology-light.webp" alt="Astrology (Western natal chart)" /></picture><br/><sub><b>Astrology (Western natal chart)</b>: time, place and school preset on the left, the wheel in the center, and Info, Aspects, Planets, Classical and further pages on the right, including the chart ruler, mutual receptions and receptions.</sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/en/bazi-dark.webp"><img src="docs/assets/screenshots/en/bazi-light.webp" alt="BaZi" /></picture><br/><sub><b>BaZi</b>: simple, detailed and classical layouts with the ten gods, hidden stems, Shen Sha, five-element strength, structure and useful god; luck pillars, years, months and days linked layer by layer.</sub></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/en/ziwei-dark.webp"><img src="docs/assets/screenshots/en/ziwei-light.webp" alt="Zi Wei Dou Shu" /></picture><br/><sub><b>Zi Wei Dou Shu</b>: the twelve-palace chart with lines for the Four Transformations; chart details, periods, patterns and reference on the right.</sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/en/vedic-dark.webp"><img src="docs/assets/screenshots/en/vedic-light.webp" alt="Vedic Astrology" /></picture><br/><sub><b>Vedic Astrology</b>: South, North and East Indian styles, divisional charts from D1 to D60, and Vimshottari and other dashas opened level by level.</sub></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/en/directions-dark.webp"><img src="docs/assets/screenshots/en/directions-light.webp" alt="Forecasting · Primary Directions" /></picture><br/><sub><b>Forecasting · Primary Directions</b>: method, arc, house system, time key and direct or converse motion in one toolbar; every direction listed with its age and date; the other timing pages in the right-hand column.</sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/en/planetarium-dark.webp"><img src="docs/assets/screenshots/en/planetarium-light.webp" alt="Planetarium" /></picture><br/><sub><b>Planetarium</b>: stand on the ground or look at the whole sphere from outside; obliquity and sidereal time on screen; click a body for its coordinates and its rising, transit and setting times.</sub></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/en/sanshi-dark.webp"><img src="docs/assets/screenshots/en/sanshi-light.webp" alt="San Shi United" /></picture><br/><sub><b>San Shi United</b>: Tai Yi, Liu Ren and Qi Men on one screen, with the Four Prognostications and Three Transmissions set in the center of the nine-palace plate.</sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/en/qimen-dark.webp"><img src="docs/assets/screenshots/en/qimen-light.webp" alt="Qi Men Dun Jia" /></picture><br/><sub><b>Qi Men Dun Jia</b>: an hour chart on the rotating plate: stars, gates, spirits and stems in nine palaces, with voids, tombs, clashes and the traveling horse marked on the plate.</sub></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/en/liuren-dark.webp"><img src="docs/assets/screenshots/en/liuren-light.webp" alt="Da Liu Ren" /></picture><br/><sub><b>Da Liu Ren</b>: the Heaven and Earth plates, the Four Prognostications, the Three Transmissions and the twelve heavenly generals; patterns, Bi Fa, reference and judgment on the right.</sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/en/liuyao-dark.webp"><img src="docs/assets/screenshots/en/liuyao-light.webp" alt="Liu Yao" /></picture><br/><sub><b>Liu Yao</b>: the original, changed and hidden hexagrams with Shi-Ying, the six relations and the six spirits line by line; setup, judgment rules, question types and line texts on the right.</sub></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/en/classics-dark.webp"><img src="docs/assets/screenshots/en/classics-light.webp" alt="Classics" /></picture><br/><sub><b>Classics</b>: an offline library of 186 texts, browsed by discipline; each entry gives the period, author, completeness and base edition; search by title or full text.</sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/en/almanac-dark.webp"><img src="docs/assets/screenshots/en/almanac-light.webp" alt="Almanac" /></picture><br/><sub><b>Almanac</b>: a month grid with lunar dates, solar terms and day pillars, plus the Traditional Almanac, Tong Shu Date Selection and Date Studio pages.</sub></td>
</tr>
</table>

<div align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/en/navigation-dark.webp"><img src="docs/assets/screenshots/en/navigation-light.webp" alt="Navigation" width="900" /></picture>
<p><em>Navigation: charts and forecasting, the Yi and San Shi, and the tools, with search and recently used pages.</em></p>
</div>

</details>

---

## 1. What Horosa Is

Horosa is a desktop workstation that puts Chinese and Western divination arts inside one native macOS app: Western astrology (natal charts, timing, relationship charts), the Chinese arts (BaZi, Zi Wei Dou Shu, Qi Zheng Si Yu, Qi Men Dun Jia, Da Liu Ren, Tai Yi Shen Shu, Liu Yao, Feng Shui, date selection and number methods), and Vedic, Hellenistic and Babylonian astrology, Uranian charts, tarot, geomancy and others. Once a chart is cast, you can have a language model of your own interpret it.

The goal: **stop hopping between a dozen single-purpose chart websites, and never assemble the Python / Java / ephemeris runtime by hand.** Download one signed, notarized, offline installer and the app is ready to use.

This repository is the macOS side of the project: the app's source code, the shared runtime, the Tauri desktop shell, and the release pipeline that turns all of it into a single `.pkg`. Every edition is introduced, downloaded and supported from the website, **[horosa.org](https://horosa.org)**.

- **Current version**: 3.18.0 (runtime `3.18.0-runtime1`)
- **Platform**: macOS 12+ on Apple Silicon (`arm64`) only
- **Interface**: English / Simplified Chinese / Traditional Chinese / Japanese
- **License**: AGPL-3.0-only

### Interface languages

Horosa runs in English, Simplified Chinese, Traditional Chinese or Japanese. Pick one under **Settings** in the page header; it applies at once and is remembered.

- **Choose at install time**: the installer's Installation Type step offers English, 简体中文 (Simplified Chinese), 繁體中文 (Traditional Chinese) or 日本語 (Japanese), and the app opens in that language from the first launch (updates keep your current setting by default). The installer's own pages follow your system language.
- **The whole app switches**: buttons, explanations, chart labels, the right-hand pages and the help manuals, as well as the system menu bar, system dialogs, and the launch, Preferences and Diagnostics windows.
- **Each language uses its own terms**: English follows each art's English-language books and scholarship (for example, the eight Gates of Qi Men and Tai Yi, and the Four Prognostications of Da Liu Ren); Japanese uses the words Japanese practitioners use, in Japanese character forms; Traditional Chinese uses the software terms its readers expect. Each concept has one term within an art, and the help manuals include a Chinese–English glossary.
- **Sources stay in the original**: quotations from the classics, historical entries and personal names are shown as written; the seals of named masters keep their characters.
- **Laid out for each language**: label columns, tabs and chart text are sized for the language on screen, so nothing breaks mid-word or overflows, and switching back and forth leaves no trace.
- **Files travel**: exported tables and archives import again after a change of interface language or operating system, or after a spreadsheet app has saved them.

---

## 2. Technology Stack

| Layer | Technology | Notes |
| --- | --- | --- |
| Desktop shell | **Tauri 2 (Rust)** | Native shell: lifecycle, windows, runtime bootstrap, in-app updates, remembered zoom; Developer ID signed and Apple notarized; the offline runtime ships inside the package |
| Frontend | **React 17 + UMI 3 + TypeScript / JS**, Ant Design | D3 for charts, Three.js and a custom WebGL2 engine for 3D, Plotly for astro maps, Monaco for editing AI export templates |
| Backend (business) | **Java 17 / Spring Boot 2.7** (multi-module Maven) | Core services for astrology and the Chinese arts; listens on `:9999` (request bodies are RSA-encrypted) and hands heavy computation to Python |
| Backend (computation) | **Python 3.11+** (the desktop package bundles 3.12) | Swiss Ephemeris (`pyswisseph`), flatlib (modified) and the bundled engines for the traditional Chinese arts; CherryPy REST on `:8899` |

**Ports**: frontend ↔ Java `:9999` (RSA-encrypted envelope); Java ↔ Python `:8899`; the frontend's static port is assigned dynamically, so several instances can run side by side.

### Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture-runtime-en-dark.png">
  <img alt="Horosa runtime architecture: a native shell hosts the interface; the interface computes charts through a local Java backend (:9999, RSA-encrypted) and a Python compute engine (:8899); external agents connect over MCP / REST; updates arrive per component from GitHub Releases" src="docs/assets/architecture-runtime-en-light.png" width="100%">
</picture>

- **On your Mac**: the native shell (Rust / Tauri 2) starts the bundled Java backend and Python compute engine, and the interface runs in the shell's WebView. Interface requests go to `:9999` RSA-encrypted, and heavy computation is passed on to `:8899`; the engines for Qi Men, Tai Yi, Jin Kou Jue and other Chinese arts are called directly on `:8899`. Ephemerides, the classics library and other data ship inside the installer, so charts and timing need no network.
- **AI analysis**: the backend forwards your question to the model API you configure (Anthropic / OpenAI / Gemini / Ollama and others); keys are stored encrypted on your Mac.
- **External agents**: once External Agent Connection is switched on in AI Analysis, Claude, Cursor, Codex and others can call Horosa's tools through the shell's MCP / REST endpoints. To work without the app, use `./horosa` from this repository (see "Headless mode" below).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture-pipeline-en-dark.png">
  <img alt="Horosa from source to update: three source trees pass the release gate, then ship as a signed, notarized installer plus 8 update parts on GitHub Releases; the in-app updater downloads only changed parts, verifies and stages them, then swaps atomically" src="docs/assets/architecture-pipeline-en-light.png" width="100%">
</picture>

- **From source to update**: the three source trees first pass the release gate (tests and preflight checks), then ship as a signed, notarized `.pkg` installer plus 8 update parts identified by content hash (SHA-256), all on GitHub Releases. The in-app updater downloads only the parts whose hash changed, verifies and stages them, then swaps them in atomically. If any step fails, the installed version stays untouched and a full update takes over.

Both diagrams are generated by [`docs/assets/src/architecture.py`](docs/assets/src/architecture.py) (Simplified Chinese, Traditional Chinese, English and Japanese, light and dark, with a built-in layout check); edit and re-run it to update them.

---

<a id="features"></a>

## 3. What's Inside

The navigation groups every module under three headings: **Life** (birth charts and forecasting), **Divination** (the Yi and San Shi) and **Tools**. Module names below match the tabs in the app.

### Life · Charts & Forecasting

Reading a birth chart, moving it through time and bringing in a second person all use the same saved chart. "Same Chart In" in the bottom bar opens that chart in another technique.

#### Astrology (Western natal chart)
- Time, place, zodiac and house system on the left, the wheel in the center, and eight pages on the right: Info, Aspects, Planets (including the Hellenistic Lots), Classical, Possibilities, Patterns, Egyptian and Details.
- **School presets**: Brennan (default) / Valens / Ptolemy / Dykes / Houlding / Zoller. One choice sets the zodiac, house system, bounds, triplicities, day–night reversal of the Lot of Fortune and orbs together; you can still change each of them afterwards.
- **Zodiacs**: tropical, plus sidereal ayanamshas from the main Indian schools, true-star calibrations, Western sidereal, galactic alignments, Babylonian and epoch-based ones, or your own epoch and offset.
- **House systems**: Whole Sign, Alcabitius (default), Placidus, Koch, Porphyry, Regiomontanus, Campanus, Equal, Meridian, Sunshine, Pullen SD / SR, APC, Whole Sign from the Lot of Fortune, and more.
- **Bounds**: Egyptian (default) / Ptolemaic (two transmitted versions) / Chaldean / a table of your own. **Triplicities**: Dorothean (default) / Ptolemaic / a Ptolemaic variant for the water signs.
- **Classical factors**: sect, out-of-bounds planets, planetary joys, hayz, feral planets, lunar mansions, the Thema Mundi, derived houses, eminence and klimata.
- **The 3D Chart** uses the same data as the flat wheel. The **Astro Map (ACG)** shows rising, setting, culminating and anti-culminating lines on a flat map or a globe; click a place to see which lines run closest to it.

#### Forecasting (33 timing pages)
- **Primary directions**
  - **Methods**: Ptolemy (semi-arc proportion, default) / Alcabitius / Meridian / Porphyry / Equal (ecliptic) / Equal (hour circle) / Placidus / Regiomontanus / Campanus / Topocentric / Morinus / Horizontal / Koch / Along-Ecliptic / Edmund Jones and more, each implemented from its geometric definition. Where two readings of a method give different results, both are offered: "(improved)" (strict spherical geometry, default) and "(classic)" (the convention of traditional programs).
  - **Direction types**: in zodiaco (default) / in mundo (each method's own mundane position, with mundane parallels to the meridian and horizon and rapt parallels) / field plane.
  - **Points and settings**: aspect side, ignoring the latitude of significator or promissor, traditional converse, lunar parallax, true position, latitude of aspect points (five modes), year length for dates, fixed stars as promissors. Settings with no effect in the current combination are grayed out, with the reason.
  - **Motion**: direct / converse / both. **Promissors**: antiscia / terms (bounds).
  - **Time keys (38)**: Ptolemy (default), Naibod, Cardano, Umar, Wöllner, Plantiko, true solar arc, Simmonite, Kepler, Brahe, ascensional-arc and vertical-arc timing and more, each implemented from its definition; those marked "(classic)" follow the traditional form.
  - **The Primary Directions Sphere** draws each arc on the celestial sphere. Play it or drag through it, and change the method and time key right beside it. The **Primary Directions Chart** shows the whole chart directed to a given moment.
- **Progressions and returns**: Progressions (secondary), Sidereal Progressions, Declination Progressions, Progressed Lunation Cycle, Solar Arc, Planetary Arc, Solar Return, Lunar Return, Planetary Returns, Return Timeline, Transits and Ephemeris.
- **Time lords and periods**: Firdaria, Profection, Diurnal Profections (Jay, RAMC +30° per year), Decennials, Zodiacal Releasing, Planetary Ages, 129-Year System, Balbillus, Triplicity Rulers, Numerical Aspects, Time Lord Rotation, Prenatal Syzygy, Age Point and Distributions.
- **Other directions**: Persian Directions, Néroman Progression (logarithmic time scale), the Directed Figure after Bezza (mundane motion under the true solar arc, with contacts), and the Dual Zodiac after Michon (tropical and sidereal positions superimposed, in five harmonic families).

#### BaZi (Four Pillars)
- Simple, detailed and classical layouts; ten gods, hidden stems, Na Yin and five-element strength. Hover over any character for a plain-language explanation.
- **Schools of interpretation**: Traditional Synthesis (default) / Support-Suppress / Structure / Climate Adjustment / Disease-Remedy / Mediation / Blind School / Classical Na Yin. Switching school changes the reading, never the pillars.
- **Reading**: the Life Palace, the strength of the five elements, structures (regular, transformed and mixed), each school's useful god, the ruling stem of the month, Shen Sha, nominal and actual age, the Blind School structure and the classical Na Yin chart.
- **Timing**: luck pillars, years, months, days, hours and minor luck, linked layer by layer; the Shen Sha follow the period you select.
- **Calculation options**: true solar, mean solar or clock time; the late Zi hour; the Life Palace method (including the one from Xing Ming astrology that places the Body Palace at You); solar terms as computed or shifted by latitude; whether the corrected birth time or the absolute moment is compared with a solar term; how the Jian Lu and Yang Ren structures are set; and how trigrams are paired with stems.

#### Zi Wei Dou Shu
- The twelve-palace birth chart, with Heaven, Earth and Human plates; patterns with their verdicts, sources and breaking conditions; the twelve growth phases as an optional layer.
- **School presets**: San He (default) / Flying Star / Zhong Zhou / Qin Tian / Quan Shu / He Luo / Zi Yun / Shen / Tou / Zhan Yan. **Four Transformations tables**: common and Flying Star (default) / Zhong Zhou / Quan Shu / Northern, or a table of your own.
- **Where schools differ**: the span of the decade periods, the basis for Tian Ma, the star set, Tian Shang and Tian Shi (fixed or swapped by yin and yang), leap months, the late Zi hour (including the rule in the *Zi Wei Dou Shu Quan Shu*), where the year begins, Huo Xing and Ling Xing (San He or Southern), and how Di Kong and Di Jie are named.
- On the Earth and Human plates, the life ruler can stay with the Heaven plate (default) or be taken again from the plate you are viewing.
- **Periods**: decades, years (with the minor limit), months, days and hours; up to three layers of Four Transformations at once.

#### Qi Zheng Si Yu (the Guo Lao tradition)
- The Sun, Moon and five planets with Luo Hou, Ji Du, Zi Qi and Yue Bei, placed in the 28 lunar mansions and the twelve palaces. Natal and annual positions share one wheel, or show the natal chart alone, round or square.
- **School presets**: Qin Tang Wu Xing / Guo Lao Xing Zong / Tian Guan / Hu Jiao Tian Xing. **Mansion degrees**: ecliptic or equatorial, from measured determinative stars, historical mansion widths, or a sidereal zodiac.
- Dignities, transformations, empty and full palaces, patterns and aspects; true or mean nodes, true or mean apogee for Yue Bei; the hour star by true solar, mean solar or clock time.
- **Periods**: the ancient degree-limit method, Dong Wei major limits, childhood limits, minor and monthly limits; natal and annual Shen Sha.
- Pick a Tian Xing electional time directly on the wheel. A second system, Jian Qi Zheng, comes with verdicts from the classics and a day-by-day score.

#### Vedic Astrology (Jyotish)
- North, South and East Indian chart styles, drawn clockwise or counter-clockwise; a choice of house systems and ayanamshas; the Sarvatobhadra and Tri-pataki charts; several divisional charts side by side.
- **Vargas**: D1 Rashi to D60.
- **Dashas**: Vimshottari (default, 120 years), Yogini (36), Ashtottari (108), Tribhagi, Tara, Chara, Kalachakra, Naisargika and more, opened level by level.
- Yogas, the 27 Nakshatras, Shadbala, Ashtakavarga, Vimsopaka, KP (Placidus houses and sub-lords), Tajika annual charts, Argala, Gochara transits, Muhurta and Choghadia timing, Prashna, rectification, Jaimini and Nadi.

#### Auxiliary Charts
- **Uranian**: four schools (Original Hamburg / Pure / American Symmetric / Cosmobiology); a midpoint chart, a 90° dial with other dials to choose from, a graphic ephemeris and six house frames; midpoint trees, midpoint aspects, midpoints in right ascension and declination, a formula solver with a focus factor, the trans-Neptunian points, a secondary-progression layer, rectification and the cosmogram.
- **Divisions and harmonics**: 13-Part Chart, 12-Part Chart, Harmonic Chart (any number), Draconic, Transform Chart (Sunrise, Superimposed, Antiscia and others) and Zodiac Systems (13 signs, 14 signs and other unequal divisions).
- **Places**: Astro Map and Relocation Chart.
- **Questions and timing**: Astro Dice; Horary (Classic Mainstream, Renaissance, Hellenistic, Medieval, Modern Psychological and other schools); Election Chart (compares the hours of a day or the next fourteen days); Mundane Chart.
- **Babylonian**: personal horoscopes, mathematical ephemerides, the micro-zodiac, celestial omens and hemerologies.

#### Synastry (relationship charts)
- Comparison (aspects both ways, antiscia, midpoints), Composite, House Overlay (which of your houses the other person's planets fall in), Davison Chart, Marks Chart, Relationship Score and Ashtakoota (the Indian compatibility score).

#### Number Methods
- Shao Zi Shen Shu / Tie Ban Shen Shu (with luck periods) / Gui Gu Fen Ding Jing / Bei Ji Shen Shu / Nan Ji Shen Shu / Chun Zi Shu / Shao Zi Can Ping Shu / He Luo Li Shu (Earlier and Later Heaven hexagrams with their line texts) / Shen Shu Zheng Chuan (which shows every step of the count).
- The verse library can be browsed and searched. In Shao Zi, Tie Ban, Bei Ji and Chun Zi, known events can be used to test the exact quarter-hour of birth.

#### Other (Life)
- **Ce Tian Flying Stars** (two methods), **Yan Qin** (the twenty-eight animals and the Three Palaces) and **Yi Zhang Jing**.
- **East Asian**: the Tibetan calendar and Tibetan astrology, Mongolian astrology, Sanmeigaku, Nine Star Ki, Luo Shu Annual Numbers, the Five Circuits and Six Qi, and the Yi Hexagram Chart.
- **Other Traditions**: the Maya calendar, the 13 Moon Calendar, Human Design and Spirit Name Letters.
- **Names**: Kumasaki's Five Grids, the Three Talents and the 81 Numbers. Compare several names in one table, or fix the stroke counts first and then choose the characters.

### Divination · Yi & San Shi

Whatever is cast, drawn or rolled at random uses true random numbers from the system. Every reading can be saved as a case, with your judgment and, later, what actually happened.

#### San Shi United
- Tai Yi, Qi Men and Liu Ren cast from one input for one moment and laid out on one board, with the sky of that moment around the edge. The results match each art's own page.
- On the right: Overview, Tai Yi, Liu Ren, Dun Jia and Zi Wei Four Transformations. Each art's school options can be changed here too.

#### Qi Men Dun Jia
- **Charts by**: hour / quarter-hour (Ke) / day / month / year, plus the Jin Han day chart from the old texts. **Setting the ju**: Zhi Run (intercalation) / Chai Bu / Mao Shan / no intercalation / Yin Pan by number / Yin Pan by time. **Plates**: rotating / flying / flying-rotating.
- Ji Xing, In Tomb, Men Po, voids and the traveling horse are marked on the plate; hidden stems and the twelve day officers can be added.
- On the right: Overview, Shen Sha, Eight Palaces, Remedies and Useful God (chosen by what you are asking).

#### Da Liu Ren
- Heaven and Earth plates, the Four Prognostications, the Three Transmissions, the twelve heavenly generals and the 64 classical course types; besides the standard cast, others start from the querent's birth year, a number that comes to mind or a reported number.
- Five Gui Ren systems, three rules for changing the monthly general, three ways to divide day from night, and a choice of rules for She Hai.
- Major and minor patterns, the hundred rules of the Bi Fa (which ones apply, and why), judgment by question type, correspondences, and a Qi Zheng Si Yu page.

#### Liu Yao
- Read the same hexagram as Liu Yao or as Mei Hua (body and function, nuclear and changed hexagrams, outside signs, correspondences) without casting again.
- **School presets**: Common (after the *Bu Shi Zheng Zong*, default) / *Zeng Shan Bu Yi* (Ye He) / *Yi Yin* / Shao Weihua's New School / Blind School / *Duan Yi Tian Ji*, or your own mix.
- **Casting**: by time, coins, yarrow stalks, numbers, rice, dice, written characters, sounds, directions or outside signs, or by entering a hexagram you already have.
- Settings for question type, monthly break, the growth phases of Earth, the reach of changing lines, the hexagram body, hidden lines, how the changed hexagram is set up, Shen Sha, the six spirits and the start of the year; original, nuclear, changed, opposite and inverted hexagrams.

#### Tai Yi Shen Shu
- Year, month, day, hour and minute counts, and the Tai Yi Natal Method; formulas from four old books, the *Tai Yi Tong Zong Bao Jian*, *Tai Yi Jin Jing Shi Jing*, *Tai Yi Tao Jin Ge* and *Tai Yi Ju*.
- Host, guest and fixed counts, patterns and who prevails, field allocation and the deity counts; positions and patterns are drawn on the plate, and clicking a cell explains it.
- Switches for the points on which the books disagree; major and minor limits in the natal method.

#### Solstice & Equinox (solar-term charts)
- The exact time and four pillars of all 24 solar terms in a year, plus a star chart, a mansion chart and a 3D chart for each equinox and solstice, tropical or sidereal.

#### Feng Shui
- Enter a house's facing, move-in year and occupant once, then look at it through each school in turn:
  - **Floor plan**: the Na Qi Plate Method and Bagua House Method, with doors, windows, stoves and beds marked on your own plan.
  - **House and person**: Eight Mansions, the Ming Li School, House Assessment, and Renovation & Sha Remedies.
  - **Xuan Kong**: Flying Stars (with replacement stars, city gate, seven-star robbery and monthly stars), Six Methods, Da Xuan Kong, Da Gua and Zi Bai Flying Stars.
  - **Water methods**: San He, Water Dragon (Plains), Fu Xing, Pure Yin & Pure Yang, Qian Kun Guo Bao and Jin Suo Yu Guan.
  - **Compass, landform and dates**: Combined Luopan, Forms & Landform, and dates for breaking ground and moving in.
- A house can be saved as a case and handed to the AI. The chart can be saved as an image; the full assessment can be saved as an image, printed or saved as a PDF.

#### Tarot
- **Decks**: Rider–Waite–Smith, BOTA, Thoth, Golden Dawn, Marseille, Wirth, Egyptian, Etteilla, Florentine Minchiate, Visconti, playing cards, Lenormand, Kipper and Sibilla.
- **67 spreads**, shuffled with true randomness. You can also pick from a fanned-out deck, enter the cards you drew from a physical deck, or draw from birth data.
- **Reading**: reversals and dignities, yes or no, how long, the quintessence card, birth and year cards, counting, and the Opening of the Key for Thoth and Golden Dawn; Today's Card has a page of its own.

#### Other (Divination)
- **Mansion Chart** (28 or 27 mansions, mansion rulers, Na Yin), **Tong She Fa**, **Huang Ji Jing Shi**, **Huang Ji Gui Ce**, **Wu Zhao**, **Tai Xuan** (the 81 heads of the *Tai Xuan Jing*, cast with stalks), **Jing Jue** and **Shen Yi Shu**.
- **Fei Gong Xiao Qi Men**, **Xiao Cheng Tu** (cast with yarrow stalks), **Xiao Liu Ren** (counted on the hand) and **Ling Qi Jing** (one throw of twelve tokens).
- **Oracle Lots**: four sets of lots, those of Guandi, Jiangdong Wang, Hong'en Zhenjun and the Zhusheng Hall. Shake the tube and confirm with the blocks, or look up the number of a lot you drew at a temple.
- **Jin Kou Jue**: a choice of rules for the Gui Ren, the monthly general and the plate; the five and three movements, patterns, relations among the four positions, useful god, Shen Sha, timing, voids and Na Yin.
- **Geomancy**: the sixteen figures in a shield chart and a twelve-house chart, with judge, reconciler and witnesses; classical, planetary, Arabic sand, Indian dice, Sikidy and Hakata schools; cast at random, by time, from reported numbers or from a seed.

### Tools · Workbench

#### AI Analysis
- **Bring your own model**: OpenAI / DeepSeek / Anthropic / Gemini / OpenRouter / Ollama (local) / Moonshot (Kimi) / Zhipu / SiliconFlow / Groq / xAI / any OpenAI-compatible endpoint, with keys stored encrypted on your computer. Thinking levels run from off to max and are mapped to each provider; models that can read images are detected automatically.
- **The chart comes first**: choose a saved chart or case, tick the techniques to use, and the computed chart goes to the model with your question.
- Streaming answers you can stop, and a full history; slash commands, and @ to bring in another chart; several models answering the same question side by side; review of an existing answer; templates; a material library with vector search and re-ranking.
- **AI that works the current page** (with Agent Actions on): it can switch pages, change options and cast a chart when you ask. Anything that would replace what you are looking at asks first, at the approval level you set. Deleting, restoring, keys, permissions, import / export and installing updates are left to you.
- Conversations export to Markdown, JSON and Word.

#### AI Export (a finished report)
- Turns the chart on screen into a laid-out report in Markdown, plain text, Word or PDF. All four hold the same content, written in your interface language.
- Copying uses Essential by default and saving a file uses Full; choose Custom to pick the sections yourself.
- The chart itself can also be exported as a web page that opens offline and explains each symbol when you tap it.

#### Planetarium
- A sky drawn by our own WebGL2 engine from real ephemerides. **Astronomy only**: no astrological interpretation is mixed in.
- The Sun, Moon and planets (the Moon in its true phase, Saturn with its rings), the moons of Jupiter and Saturn, and Halley's Comet and other periodic comets. Double-click one to fly right up to it; close in, you can see the surface of the Moon and planets, with place names.
- Chinese asterisms (the 28 mansions, the Three Enclosures, the Big Dipper, the Milky Way) and the 88 Western constellations with IAU boundaries and star names; horizon, equatorial, ecliptic, mansion and galactic grids; the precession circle, the analemma, planet trails and the lunar nodes.
- "Tonight" lists the planets, nebulae and galaxies, eclipses and meteor showers of the coming night. Look up from the ground or see the whole sphere from outside; set the faintest magnitude; click a body for its coordinates, measure angles, and read rising, transit and setting times with atmospheric refraction.

#### Almanac
- The **Lunar Calendar** (solar terms, moon phases, stems and branches, reaching back before the Common Era), the **Traditional Almanac** (day officers, Yellow and Black Paths, lunar mansions, spirits, what each day and hour is good or bad for), **Tong Shu Date Selection** (several old methods side by side) and the **Date Studio** (scores a year of days against the birth data of the people involved).

#### Electional
- Ten schools, each with a full page: Tian Xing (stars), Qi Men, Almanac, BaZi, Tai Yi, Zi Wei, Liu Ren, San Shi, Qi Zheng and Vedic.
- Combine conditions with AND, OR and NOT, nested as deep as you like, and save them as a scheme. Results come back as a table; point at a row and the chart for that moment appears beside it. Start and end times are found to the second.

#### Database
- About 59,000 celebrity charts (birth data rated A or AA), entirely offline. Search by name, occupation, birthplace, period, rating or category, or filter by features of the natal chart, the four pillars, Zi Wei or Qi Zheng.
- View as cards or a list. Each person's page has the chart, birth data, biography, relatives and a timeline of events. **Save anyone as a chart** and carry on in Astrology, BaZi, Zi Wei or any other technique.

#### History of the Arts
- Drawn from public-domain works such as the Twenty-Four Histories and the *Taiping Guangji*: events, biographies, stories, entries on the arts, and records of the sky (thousands of events and over ten thousand observations).
- The **Metaphysics Map**, a dynasty timeline, a graph of who appears with whom, and a compendium and chronology of celestial events. Search the whole collection by dynasty, art, person or source; open a recorded celestial event as a chart; read the original passage with each entry.

#### Classics
- An offline library of 186 classical works on the arts, about 6.6 million characters. Each entry gives the author and period, how complete the text is, its base edition and the source of the digital text. Browse as a bookshelf or a catalog; books you have opened appear under "Continue Reading". You can add books of your own (EPUB / TXT).
- The reader has a two-level outline, keeps interlinear notes and verses as they are laid out in the original, can switch to vertical text, and links page numbers to scans of the base edition. People, books and terms are marked. Highlight, annotate and take notes; search one book or the whole library.
- **The AI panel on the right** answers questions about the passage in front of you, and you can change models on the spot. Quotations carry a paragraph number and source (short form, GB/T 7714 or academic footnote), and a verdict you come across can go straight to Verify.

#### Verify
- Turn a verdict, from the classics or your own, into a claim: a chart condition and a life outcome. Then test it against the built-in celebrity database or your own charts. Try it on 60 people first to check the criteria, then run the full set.
- The result is stated in plain words, with the risk ratio and its 95% interval, an exact test's p-value and threshold, a forest plot by data rating, sex and birth period, and an evidence chain from casting to verdict that you can recompute line by line.
- A claim is locked before its first full run, so the criteria are fixed before you see the result. Later edits are saved as new versions and kept on record; changes can be undone, and deleted claims go to a recycle bin. `./horosa verify` runs the same thing from the command line.

#### 3D Chart
- Houses, ecliptic, horizon and planets on one celestial sphere, drawn as an armillary sphere or in a simple style. Turn it, move time, look up from the ground, measure angles.

#### Reference and small tools
- Three reference tables (Trigram Imagery, Twelve Chuan Gong and BaZi Rules), and a toolbox with reverse BaZi lookup, a date calculator, horizontal and ecliptic / equatorial coordinates, Na Yin elements and a calculator.

### Across all techniques

- **Local storage**: charts and cases are kept on your computer, with tags and notes; a case can record your judgment and the outcome. CSV and JSON import and export, full backup and restore; the app reopens where you left it.
- **Chart settings**: choose which bodies and aspects to show, the orbs, and what is labeled on the wheel, under Settings in the page header.
- **Command palette and shortcuts**: ⌘K finds every page, sub-page and main action; ⌘/ lists the keyboard shortcuts. The system menu uses the same command list.
- **Help manuals**: "Help" at the top right of each page opens the manual for that technique. It starts with how to use the page, then covers sources and algorithms, option by option.
- **Readable and reachable**: icon-only buttons are labeled, charts and canvases have text descriptions, the planetarium has a Body List, and pages can be used from the keyboard alone.

---

## 4. Download & Install

**[horosa.org](https://horosa.org)** lists every edition. For the Mac, you can also download the installer here and open it like any other macOS package.

**[⬇︎ Horosa-Installer-macos-arm64-offline.pkg](https://github.com/Horace-Maxwell/Horosa-MacOS/releases/download/v3.18.0/Horosa-Installer-macos-arm64-offline.pkg)**

It suits:

- Apple Silicon Macs on macOS 12 or later
- slow connections or fully offline machines
- a first install, or passing the installer on to someone else
- anyone who wants the first launch to work without downloading a runtime

You do not need to install Python or Java; the runtime is inside the package. Updates replace the program and the shared runtime and leave your saved charts and cases alone.

In-app updates are incremental: parts that did not change are reused, so a typical upgrade downloads only the parts that did.

| Other platforms | |
| --- | --- |
| Windows 10 / 11 | [Latest release](https://github.com/Horace-Maxwell/Horosa-Windows/releases/latest) |
| Linux (beta) | [Latest release](https://github.com/Horace-Maxwell/Horosa-Linux/releases/latest): x64 and arm64, as AppImage, .deb or .rpm |
| Apple Watch | [App Store](https://apps.apple.com/app/id6812405168) (not yet available in mainland China) |

---

## 5. Run the Web Version from Source

To run Horosa as a local web app from source, without the `.pkg`:

- **Start**: double-click `Horosa_OneClick_Mac.command` in the repository root. If build artifacts are already there, the browser opens within seconds; the first run sets up the toolchain and builds automatically (Mongo / Redis are optional for Horosa and skipped by default; set `HOROSA_SKIP_DB_SETUP=0` if you want them).
- **Stop**: double-click `Horosa_Stop_Mac.command`. It shuts down every instance on every port, and only touches processes that carry Horosa's fingerprint.
- **Downloaded as a ZIP?** GitHub's "Download ZIP" drops the executable bit. Run `chmod +x horosa *.command tools/mac/*.command scripts/mac/*.sh` once, and if Gatekeeper blocks the first launch, right-click the file and choose Open. With `git clone` you need neither.
- **Ports in use?** Horosa moves to free ports starting at 18899 / 19999 / 18000 by itself.
- All settings (ports, skipping the build, download mirrors and so on) are in [docs/WEB_LOCAL_LAUNCH.md](docs/WEB_LOCAL_LAUNCH.md); fallbacks to the TUNA and npmmirror mirrors are built in for mainland China.

---

<a id="mcp"></a>

## 5b. Headless mode · terminal · MCP · REST (no app needed; ready for AI agents)

All of Horosa's AI tools (saving records, casting charts, relationship data, date selection by school, the celebrity database, the history collection and more) work without opening the app:

- **Three commands** (macOS only; the first setup takes ten to twenty minutes and about 5 GB, and needs a network connection): `./horosa setup` (first run: toolchain and build) → `./horosa start` (local compute services and the headless API server) → `./horosa doctor` (self-check).
- **Hand it to an AI**: open this repository in Claude Code and it offers to connect (the root `.mcp.json` already registers `./horosa mcp`). For Claude Desktop, Cursor, Codex and others, register the repository's `horosa` (argument `mcp`) as an MCP server; see [docs/HEADLESS.md](docs/HEADLESS.md#交给-ai).
- **Terminal**: `./horosa tools` / `./horosa call <tool> k=v …` / `./horosa records <name>` … (the same subcommands as the desktop app's terminal command; `--json` for machine-readable output).
- **REST**: after `./horosa start`, `http://127.0.0.1:<port>/api/v1` (the OpenAPI document is generated live; the token is in the endpoint file).
- **Models and data**: `./horosa ai add <provider>` configures a model for `run_analysis` (the key is typed hidden and stored encrypted, or passed through environment variables such as `HOROSA_AI_PROVIDER` and never written to disk); `./horosa export` / `./horosa import` use the same format as the desktop app's full backup.
- **Batch runs**: `./horosa batch cases.csv -t bazi,astrochart -o out.jsonl` casts every case with every technique you list and writes one JSONL line per case plus a summary (resumable, with adjustable parallelism; `--celebrities` uses the built-in database of about 59,000 people). `./horosa batch-pack` builds a bundle that runs on a Linux server with only Node + Python (+ JDK); see [docs/HEADLESS.md](docs/HEADLESS.md#批量验证一批命例--一组技法linux-服务器上也能跑).
- Full usage, client setup and troubleshooting are in [docs/HEADLESS.md](docs/HEADLESS.md). Self-test: `./horosa selftest` (real tools, a temporary data directory, no windows).

---

## 6. FAQ

**What is the difference between the desktop app, the website, the ChatGPT plugin and Horosa Skill?**
- **The desktop app** (this repository) is the complete program on your own computer, with the charts, classics, celebrity database and planetarium built in. It casts charts without a network.
- **[horosa.org](https://horosa.org)** is where every edition is introduced, downloaded and supported. The website itself does not cast charts.
- **[The ChatGPT / Codex plugin](https://chatgpt.com/plugins/plugin_asdk_app_6aee791ab12481918a546e97d0d69a2b)** lets you ask for a chart in a conversation: 63 online, read-only calculation tools, free, with no sign-up. It is a separate program from the desktop app and cannot see your saved charts.
- **[Horosa Skill](https://github.com/Horace-Maxwell/horosa-skill)** is for Claude Code, Codex and other agents: 119 techniques as an MCP server and command line that run on your own machine and work offline.

**Does it need the internet?**<br />
Charts, timing, the classics and the celebrity database all work offline. Only AI analysis (except with local models), update checks and the online map picker, which loads only after you agree, use the network.

**Does it cost anything?**<br />
No. The source is public under AGPL-3.0. AI analysis uses the model service you configure, which bills you directly; a local Ollama model costs nothing.

**How accurate is it?**<br />
Planetary positions were compared with NASA JPL, and lunar dates and solar terms with the Hong Kong Observatory. The results are in the [accuracy report](docs/ACCURACY_REPORT.md) (in Chinese). Where schools calculate differently, you can switch between them in the app.

**Is there an English or Japanese interface?**<br />
Yes, both. Choose English or 日本語 under Settings in the page header, or in the installer. Pages, chart labels, the help manuals, the system menu and the app's own windows switch together. Quotations from the classics and historical records stay in the original Chinese.

**Do I need to clone the repository to use Horosa?**<br />
No. Download the offline `.pkg` from the latest release.

**Do I need to install Python or Java myself?**<br />
No. The offline installer contains everything Horosa needs to run.

**Why are there other files in the release?**<br />
The updater, the installer, notarization and the runtime release process need them. The offline `.pkg` is the only one most people need.

**Will updates remove my data?**<br />
No. Updates replace the program and the shared runtime; your saved charts and cases stay as they are.

**Are Intel Macs supported?**<br />
Not at the moment. Releases are for macOS 12+ on Apple Silicon (`arm64`) only.

---

## 7. License & Third-Party Notices

- **This project**: [AGPL-3.0-only](LICENSE).
- **Legal and privacy**: Terms of Service, Privacy Policy, Security, Network and Open-source notices are in [docs/legal](docs/legal/) (Chinese and English).
- **Third parties**: the complete list, with license texts, is in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
  - Bundled engines for the traditional Chinese arts: some upstream projects declare MIT (license texts are kept in the corresponding `Horosa-Web/vendor/*/LICENSE`); others declare no license, and these are listed separately without assuming any open-source license.
  - Celestial reference data from d3-celestial (BSD 3-Clause; constellation lines, IAU boundaries, and data derived from it for the Chinese Three Enclosures).
  - flatlib (modified).
  - Swiss Ephemeris (`pyswisseph`).

---

## 8. Acknowledgements

Horosa's origins should not be forgotten. It was created by **郑大哥**, with **荀爽-Herakleios** contributing to the design, and they released the related app and web versions so that others could study, learn from and extend them. This macOS edition stands on the system, the working methods and the spirit of open sharing they established, and continues with macOS delivery, runtime packaging, feature integration and refinement.

Special thanks to [kentang2017](https://github.com/kentang2017) for years of openly shared Python projects on the traditional Chinese arts; Horosa integrates or adapts several of their calculation engines. Upstream projects that declare MIT keep their licenses in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) and the corresponding vendored directories; projects without a clear open-source declaration are listed separately to avoid confusion. Thanks as well to everyone who keeps testing, reporting and fixing things to make Horosa more complete.

---

## 9. Documentation & Entry Points

- **Website: [horosa.org](https://horosa.org)** (downloads for every platform, the ChatGPT plugin, support and the privacy policy)
- Questions and feedback: [GitHub Discussions](https://github.com/Horace-Maxwell/Horosa-MacOS/discussions)
- Accuracy report: [docs/ACCURACY_REPORT.md](docs/ACCURACY_REPORT.md)
- Headless mode and AI clients: [docs/HEADLESS.md](docs/HEADLESS.md) · Web version from source: [docs/WEB_LOCAL_LAUNCH.md](docs/WEB_LOCAL_LAUNCH.md)
- Change log: [UPGRADE_LOG.md](UPGRADE_LOG.md)
- Installer and release pipeline: [Horosa_Desktop_Installer/README.md](Horosa_Desktop_Installer/README.md)
- Community documents: [CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) · [SUPPORT.md](SUPPORT.md) · [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- Legal and privacy: [docs/legal](docs/legal/) (Terms of Service · Privacy Policy · Security · Network · Open-source notices)
- Third-party licensing: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
- Source code: `Horosa-Web/`, with the frontend in `astrostudyui`, the backends in `astrostudysrv` and `astropy`, and bundled engines in `vendor`
- Other languages: [README.md](README.md) (Chinese landing page) · [README_ZH.md](README_ZH.md) (Simplified Chinese) · [README_ZH_HANT.md](README_ZH_HANT.md) (Traditional Chinese) · [README_JA.md](README_JA.md) (Japanese)

---

## 10. Other projects by the author

- **[Horosa Skill](https://github.com/Horace-Maxwell/horosa-skill)**: the Horosa engines as an agent skill your AI can call
- **[Horosa's ChatGPT plugin service](https://github.com/Horace-Maxwell/horosa-public-service)**: the source code of the calculation service behind the ChatGPT / Codex plugin
- **[Horosa for Windows](https://github.com/Horace-Maxwell/Horosa-Windows)**: the same workstation for Windows
- **[Horosa for Linux (beta)](https://github.com/Horace-Maxwell/Horosa-Linux)**: the same workstation for Linux, currently in beta, as AppImage, .deb and .rpm for x64 and arm64
- **[Horosa for Apple Watch](https://apps.apple.com/app/id6812405168)**: Almanac, BaZi, Da Liu Ren, Qi Men and Liu Yao, all computed offline on the watch with no iPhone needed; free on the App Store (not yet available in mainland China)
- **[Horosa 3D for Meta Quest](https://github.com/Horace-Maxwell/Horosa-3D)**: the planetarium, the 3D Chart and the Primary Directions Sphere in a Meta Quest headset, opening with you standing at the center of the sky; everything is computed on the headset and works offline; available on the Meta Horizon Store
- **[Horosa mobile app for Mac](https://github.com/Horace-Maxwell/Horosa-PhoneAPP-Mac)**: a Mac port of the Horosa phone app released by 荀爽 (Xun Shuang); please remember what Xun Shuang and the whole original team contributed
- **[FactPack](https://github.com/Horace-Maxwell/factpack)**: a personal daily news briefing assistant
- **[UI-Studio](https://github.com/Horace-Maxwell/UI-Studio)**: a complete interface design process, from research to delivery

---

## Star History

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=horace-maxwell/horosa-web-app-comprehensively-improved-macos&type=Date&theme=dark" />
  <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=horace-maxwell/horosa-web-app-comprehensively-improved-macos&type=Date" width="100%" />
</picture>

<sub>[star-history.com](https://star-history.com/#Horace-Maxwell/Horosa-MacOS&Date)</sub>
