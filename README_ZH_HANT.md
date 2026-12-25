<div align="center">

[简体中文](README.md) · **繁體中文** · [English](README_EN.md) · [日本語](README_JA.md)

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/01-cover-hant-dark.webp"><img src="docs/assets/show/01-cover-hant-light.webp" alt="星闕 Horosa：中西術數，同一片天。26 門主技法，60 多個流派，離線排盤，免費開源" width="100%" /></picture>

# 星闕 Horosa

### 地表最強全能玄學術數 Mac 工作站

占星、八字、紫微、奇門、六壬、太乙、風水、擇日等 26 門主技法，60 多個流派，離線排盤與推運，用你自己的模型做 AI 解讀。免費，開源。<br />
*Western and Chinese divination arts in one desktop app: 26 techniques, over 60 schools, offline charts and timing, AI analysis with your own model*

[![License](https://img.shields.io/github/license/Horace-Maxwell/Horosa-MacOS?style=for-the-badge&color=9a7536)](LICENSE)
[![Release](https://img.shields.io/github/v/release/Horace-Maxwell/Horosa-MacOS?style=for-the-badge&label=release&color=15130f)](https://github.com/Horace-Maxwell/Horosa-MacOS/releases/latest)
[![Platform](https://img.shields.io/badge/macOS%2012%2B-Apple%20Silicon-15130f?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/Horace-Maxwell/Horosa-MacOS/releases/latest)
[![Installer downloads](https://img.shields.io/badge/installer%20downloads-5.5k-9a7536?style=for-the-badge)](https://github.com/Horace-Maxwell/Horosa-MacOS/releases)

[![Signed & Notarized](https://img.shields.io/badge/Developer%20ID-signed%20%26%20notarized-1f6feb?style=flat-square)](https://github.com/Horace-Maxwell/Horosa-MacOS/releases/latest)
[![Discussions](https://img.shields.io/github/discussions/Horace-Maxwell/Horosa-MacOS?style=flat-square&label=discussions)](https://github.com/Horace-Maxwell/Horosa-MacOS/discussions)
[![MCP](https://img.shields.io/badge/AI-MCP%20%C2%B7%20CLI%20%C2%B7%20REST-8a8270?style=flat-square)](#mcp)
[![Stars](https://img.shields.io/github/stars/Horace-Maxwell/Horosa-MacOS?style=flat-square)](https://github.com/Horace-Maxwell/Horosa-MacOS/stargazers)

**[🌐 官網 horosa.org](https://horosa.org/zh-hant/)** · **[⬇️ 下載安裝檔](https://github.com/Horace-Maxwell/Horosa-MacOS/releases/download/v3.18.0/Horosa-Installer-macos-arm64-offline.pkg)** · **[🖼 截圖](#截圖)** · **[📚 全功能清單](#三全功能清單)** · [🤖 交給 AI](#mcp) · [📜 所有版本](https://github.com/Horace-Maxwell/Horosa-MacOS/releases)

其他平台：[Windows](https://github.com/Horace-Maxwell/Horosa-Windows/releases/latest) · [Linux（測試版）](https://github.com/Horace-Maxwell/Horosa-Linux/releases/latest) · [Apple Watch](https://apps.apple.com/app/id6812405168) · [ChatGPT 外掛](https://chatgpt.com/plugins/plugin_asdk_app_6aee791ab12481918a546e97d0d69a2b) · [Horosa Skill](https://github.com/Horace-Maxwell/horosa-skill)

</div>

---

## 速覽

| | |
| --- | --- |
| **技法** | 26 門主技法，60 多個流派 |
| **推運** | 33 個推運頁；主限法有 38 種時間換算 |
| **擇日** | 十門，條件可以且、或、非，層層相套 |
| **塔羅** | 67 種牌陣，真隨機抽牌 |
| **典籍** | 186 部術數古籍，約 660 萬字，離線可讀，全文檢索 |
| **名人庫** | 約 5.9 萬張名人星盤，離線檢索 |
| **精度** | 行星位置與 NASA JPL 的最大差 0.0034″（西元前 3002 年至西元 3000 年），見[精度報告](docs/ACCURACY_REPORT.md) |
| **AI** | 接你自己的模型；Claude、Cursor、Codex 等也能經 MCP 直接呼叫星闕 |
| **連網** | 排盤、推運、典籍、名人庫都不用連網 |
| **介面** | 簡體中文、繁體中文、English、日本語；深淺兩種主題 |
| **系統** | macOS 12+（Apple Silicon），離線 `.pkg` 安裝檔；另有 Windows 10/11、Linux（測試版）、Apple Watch |
| **在 AI 裡用** | ChatGPT / Codex 外掛：63 個工具，免費，不用註冊，匿名唯讀；Horosa Skill：119 種技法，MCP / 命令列 |
| **授權** | 免費，AGPL-3.0 開源 |

**目錄**：[截圖](#截圖) · [一、星闕是什麼](#一星闕是什麼) · [二、技術棧](#二技術棧) · [三、全功能清單](#三全功能清單) · [四、下載與安裝](#四下載與安裝) · [五、網頁版一鍵啟動](#五網頁版一鍵啟動從原始碼) · [無頭模式 · 終端 · MCP · REST](#五之二無頭模式--終端--mcp--rest不開-appai-拿到儲存庫即用) · [六、常見問題](#六常見問題) · [七、授權與第三方](#七授權與第三方) · [八、致謝](#八致謝) · [九、文件與入口](#九文件與入口) · [十、作者的其他專案](#十作者的其他專案)

---

## 截圖

<!-- showcase -->
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/02-six-hant-dark.webp"><img src="docs/assets/show/02-six-hant-light.webp" alt="同一個時刻起六張盤：占星、七政四餘、太乙神數、紫微斗數、奇門遁甲、大六壬" width="100%" /></picture>

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/03-astro-hant-dark.webp"><img src="docs/assets/show/03-astro-hant-light.webp" alt="占星：西方本命盤，回歸與恆星黃道，流派一鍵切換" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/08-sanshi-hant-dark.webp"><img src="docs/assets/show/08-sanshi-hant-light.webp" alt="三式合一：太乙、奇門、六壬，同一輸入，同一個畫面" width="100%" /></picture></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/05-bazi-hant-dark.webp"><img src="docs/assets/show/05-bazi-hant-light.webp" alt="八字：四柱命盤，大運、流年、流月、流日一層層連動" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/07-india-hant-dark.webp"><img src="docs/assets/show/07-india-hant-light.webp" alt="印度占星：北、南、東印三種盤式，D1 到 D60 分盤" width="100%" /></picture></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/04-ziwei-hant-dark.webp"><img src="docs/assets/show/04-ziwei-hant-light.webp" alt="紫微斗數：十二宮命盤與四化，分歧處都有開關" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/13-tarot-hant-dark.webp"><img src="docs/assets/show/13-tarot-hant-light.webp" alt="塔羅：67 種牌陣，真隨機洗牌，當面翻開" width="100%" /></picture></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/06-guolao-hant-dark.webp"><img src="docs/assets/show/06-guolao-hant-light.webp" alt="七政四餘：二十八宿度，本命與流年同在一張圓盤上" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/16-almanac-hant-dark.webp"><img src="docs/assets/show/16-almanac-hant-light.webp" alt="黃曆：農曆、節氣、朔望、干支，按月翻看" width="100%" /></picture></td>
</tr>
</table>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/18-sphere-hant-dark.webp"><img src="docs/assets/show/18-sphere-hant-light.webp" alt="主限天球：主限法的弧畫在天球上，可播放、可拖曳" width="100%" /></picture>

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/17-directions-hant-dark.webp"><img src="docs/assets/show/17-directions-hant-light.webp" alt="主限法：38 種時間換算，15 種以上方位法，三種方向類型" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/21-acg-hant-dark.webp"><img src="docs/assets/show/21-acg-hant-light.webp" alt="占星地圖：行星在世界各地的升、落、上中天、下中天線" width="100%" /></picture></td>
</tr>
</table>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/20-planetarium-hant-dark.webp"><img src="docs/assets/show/20-planetarium-hant-light.webp" alt="天文館：依真實星曆畫出的夜空，中國星官與西方星座都在" width="100%" /></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/19-ball-hant-dark.webp"><img src="docs/assets/show/19-ball-hant-light.webp" alt="3D 星盤：十二宮、黃道、地平都在一個天球上，可以轉著看" width="100%" /></picture>

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/09-qimen-hant-dark.webp"><img src="docs/assets/show/09-qimen-hant-light.webp" alt="奇門遁甲：九宮盤，置閏、拆補、茅山、無閏、陰盤，轉盤與飛盤" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/11-taiyi-hant-dark.webp"><img src="docs/assets/show/11-taiyi-hant-light.webp" alt="太乙神數：圓盤，年、月、日、時、分五計" width="100%" /></picture></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/10-liuren-hant-dark.webp"><img src="docs/assets/show/10-liuren-hant-light.webp" alt="大六壬：天地盤、四課三傳，64 課經" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/12-liuyao-hant-dark.webp"><img src="docs/assets/show/12-liuyao-hant-light.webp" alt="六爻：本卦與之卦，六親、世應、六神逐爻排列" width="100%" /></picture></td>
</tr>
</table>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/15-zeri-hant-dark.webp"><img src="docs/assets/show/15-zeri-hant-light.webp" alt="擇日：說出條件，替你找時辰；十門擇日，條件可以且、或、非，層層相套" width="100%" /></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/14-fengshui-hant-dark.webp"><img src="docs/assets/show/14-fengshui-hant-light.webp" alt="風水：把坐向落到平面圖上，八宅、玄空、三合、納氣各派各出一張盤" width="100%" /></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/22-classics-hant-dark.webp"><img src="docs/assets/show/22-classics-hant-light.webp" alt="典籍：186 部術數古籍，約 660 萬字，離線可讀，全文檢索" width="100%" /></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/23-ai-hant-dark.webp"><img src="docs/assets/show/23-ai-hant-light.webp" alt="AI 分析：接你自己的模型，把算好的盤面資料一起交給它" width="100%" /></picture>

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/25-nav-hant-dark.webp"><img src="docs/assets/show/25-nav-hant-light.webp" alt="按 ⌘K 輸入名字就到：技法、命盤、事盤、典籍，一處搜完" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/27-local-hant-dark.webp"><img src="docs/assets/show/27-local-hant-light.webp" alt="裝在你自己的電腦上：離線排盤，資料在本機，AGPL-3.0 開源" width="100%" /></picture></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/24-langs-hant-dark.webp"><img src="docs/assets/show/24-langs-hant-light.webp" alt="四種介面語言：簡體中文、繁體中文、English、日本語，深淺兩種主題" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/26-precision-hant-dark.webp"><img src="docs/assets/show/26-precision-hant-light.webp" alt="精度：星曆與 NASA JPL 的最大差 0.0034 角秒，西元前 3002 年到西元 3000 年" width="100%" /></picture></td>
</tr>
</table>
<!-- /showcase -->

<details>
<summary><b>更多頁面截圖</b></summary>
<br/>

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/hant/astrology-dark.webp"><img src="docs/assets/screenshots/hant/astrology-light.webp" alt="占星（西方本命盤）" /></picture><br/><sub><b>占星（西方本命盤）</b>：左欄填時間地點、選流派預設，中欄星盤，右欄是資訊、相位、行星、古典、可能性、格局等頁；格局一頁列出命主星、互容與接納。</sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/hant/bazi-dark.webp"><img src="docs/assets/screenshots/hant/bazi-light.webp" alt="八字" /></picture><br/><sub><b>八字</b>：簡盤、細盤、古法盤三種畫法，十神、藏干、神煞、五行力量、格局用神；大運、流年、流月、流日逐層連動。</sub></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/hant/ziwei-dark.webp"><img src="docs/assets/screenshots/hant/ziwei-light.webp" alt="紫微斗數" /></picture><br/><sub><b>紫微斗數</b>：十二宮命盤與四化飛線；右欄有命盤資料、運限、格局、資料參考四頁。</sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/hant/vedic-dark.webp"><img src="docs/assets/screenshots/hant/vedic-light.webp" alt="印度占星" /></picture><br/><sub><b>印度占星</b>：南印、北印、東印盤式，D1 到 D60 分盤，Vimshottari 等大運一級一級展開；右欄有分盤、大運、八分、KP 等頁。</sub></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/hant/directions-dark.webp"><img src="docs/assets/screenshots/hant/directions-light.webp" alt="星運 · 主限法" /></picture><br/><sub><b>星運 · 主限法</b>：方法、弧法、宮制、時間換算、順逆排成一排，逐條列出推運的年齡與日期；右側一列直達其餘推運頁。</sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/hant/planetarium-dark.webp"><img src="docs/assets/screenshots/hant/planetarium-light.webp" alt="天文館" /></picture><br/><sub><b>天文館</b>：站在地上看，或從外面看整個天球；寫著黃赤交角與恆星時，點天體讀座標與出沒、中天時刻。</sub></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/hant/sanshi-dark.webp"><img src="docs/assets/screenshots/hant/sanshi-light.webp" alt="三式合一" /></picture><br/><sub><b>三式合一</b>：太乙、六壬、遁甲在同一個畫面：四課三傳嵌在九宮盤中宮，右欄分概覽、太乙、六壬、遁甲、紫微四化。</sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/hant/qimen-dark.webp"><img src="docs/assets/screenshots/hant/qimen-light.webp" alt="奇門遁甲" /></picture><br/><sub><b>奇門遁甲</b>：時家轉盤置閏；九宮寫著星、門、神、干，擊刑、入墓、門迫、空亡、驛馬標在盤上；右欄分概覽、神煞、八宮、化解、用神。</sub></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/hant/liuren-dark.webp"><img src="docs/assets/screenshots/hant/liuren-light.webp" alt="大六壬" /></picture><br/><sub><b>大六壬</b>：天地盤、四課三傳與十二天將；右欄有格局、畢法、參考、占斷等頁。</sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/hant/liuyao-dark.webp"><img src="docs/assets/screenshots/hant/liuyao-light.webp" alt="六爻" /></picture><br/><sub><b>六爻</b>：本卦、之卦與伏神，世應、六親、六神逐爻排列；右欄有裝卦、斷訣、占類、卦辭等頁。</sub></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/hant/classics-dark.webp"><img src="docs/assets/screenshots/hant/classics-light.webp" alt="典籍" /></picture><br/><sub><b>典籍</b>：186 部術數古籍的離線書庫，按門類瀏覽，每部寫明朝代、作者、完整程度與底本；可用書名或正文檢索。</sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/hant/almanac-dark.webp"><img src="docs/assets/screenshots/hant/almanac-light.webp" alt="黃曆" /></picture><br/><sub><b>黃曆</b>：月曆上標農曆、節氣與日干支；另有老黃曆、通書擇日、日子館三頁。</sub></td>
</tr>
</table>

<div align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/hant/navigation-dark.webp"><img src="docs/assets/screenshots/hant/navigation-light.webp" alt="導覽彈層" width="900" /></picture>
<p><em>導覽彈層：命盤與推運、易與三式、工具工作台三組，可以搜尋，也列出最近使用的頁面。</em></p>
</div>

</details>

---

## 一、星闕是什麼

星闕 Horosa 是一套桌面玄學工作站，把中西術數放進同一個原生 macOS App 裡：西方占星（本命、推運、合盤），中國術數（八字、紫微、七政四餘、奇門、六壬、太乙、六爻、風水、擇日、數算），以及印度占星、希臘化與巴比倫占星、漢堡學派量化盤、塔羅、地占等。盤排好以後，可以接上你自己的大語言模型來解讀。

目標是：**不再在十幾個單一用途的網頁排盤器之間來回切換，也不用手工拼裝底層的 Python / Java / 星曆執行環境**。下載一個經過簽章與公證的離線安裝檔，打開就能用。

本儲存庫承擔 macOS 這一側的交付：App 原始碼、共享執行環境、Tauri 桌面外殼，以及把這一切打成單一 `.pkg` 的發布流程。各版本的介紹、下載與支援都在官網 **[horosa.org](https://horosa.org/zh-hant/)**。

- **目前版本**：3.18.0（執行環境 `3.18.0-runtime1`）
- **平台**：僅 macOS 12+ / Apple Silicon（`arm64`）
- **介面**：簡體中文 / 繁體中文 / English / 日本語
- **授權**：AGPL-3.0-only

### 介面語言

星闕有簡體中文、繁體中文、English、日本語四種介面，在頁頭「設定」裡切換，立刻生效，重開沿用。

- **安裝時就能選**：安裝程式「安裝類型」一步可選 English、简体中文、繁體中文或日本語，裝好後第一次開啟就是這種語言（更新安裝預設保持原來的設定）。安裝程式自己的頁面依系統語言顯示。
- **整套都換**：按鈕、說明、盤面標註、右欄各頁、幫助手冊，連同系統選單列、系統對話框、啟動視窗、偏好設定和診斷中心。
- **用各語言自己的行話**：英文照本行英文專著與學術譯法（如奇門、太乙的八門作 Gate，六壬四課作 Four Prognostications），日文用日本從業者的說法（四柱推命、断易、ホロスコープ）和日本字形，繁體用繁體讀者的軟體用語；同一個詞在同一門術數裡只有一個譯名，幫助手冊附中英術語對照。
- **原文不譯**：古籍引文、歷史條目與人名照原文顯示，名家印章保留漢字。
- **每種語言單獨排版**：標籤列、頁籤與盤面文字按各自的長度排過，不折行斷詞、不溢出，來回切換不留痕。
- **檔案也通用**：匯出的表格與檔案換一種介面語言、換一套系統、被試算表軟體另存之後，照樣匯得回來。

---

## 二、技術棧

| 層 | 技術 | 說明 |
| --- | --- | --- |
| 桌面殼 | **Tauri 2（Rust）** | 原生外殼：生命週期 / 視窗 / 執行環境引導 / App 內更新 / 縮放持久化；Developer ID 簽章 + Apple 公證；離線執行環境隨包交付 |
| 前端 | **React 17 + UMI 3 + TypeScript / JS**，Ant Design | D3 繪盤、Three.js 與自寫的 WebGL2 引擎繪製 3D、Plotly 星體地圖、Monaco 編輯 AI 匯出範本 |
| 後端（業務） | **Java 17 / Spring Boot 2.7**（多模組 Maven） | 承載占星與中國術數核心服務；監聽 `:9999`（前端請求內容以 RSA 加密），較重的計算轉給 Python |
| 後端（計算） | **Python 3.11+**（桌面包內建 3.12） | 封裝 Swiss Ephemeris（`pyswisseph`）+ flatlib（改寫版）+ 隨儲存庫附帶的傳統術數計算引擎；CherryPy REST `:8899` |

**連接埠約定**：前端 ↔ Java `:9999`（RSA 加密封裝）；Java ↔ Python `:8899`；前端的靜態連接埠動態分配（同時開幾個也不衝突）。

### 架構圖

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture-runtime-hant-dark.png">
  <img alt="星闕 Horosa 執行架構：原生外殼託管介面；介面經本機 Java 業務後端（:9999，RSA 加密）與 Python 計算引擎（:8899）排盤；外部 AI 代理經 MCP / REST 接入；更新從 GitHub Releases 按元件下載" src="docs/assets/architecture-runtime-hant-light.png" width="100%">
</picture>

- **本機執行**：原生外殼（Rust / Tauri 2）啟動隨安裝檔附帶的 Java 業務後端和 Python 計算引擎，介面跑在外殼的 WebView 裡。介面的請求經 RSA 加密發給 `:9999`，較重的計算再轉給 `:8899`；奇門、太乙、金口訣等術數引擎由介面直連 `:8899`。星曆、典籍書庫等資料隨安裝檔附帶，排盤與推運不用連網。
- **AI 分析**：經業務後端轉發給你設定的模型 API（Anthropic / OpenAI / Gemini / Ollama 等），金鑰加密存在本機。
- **外部 AI 代理**：在 AI 分析裡開啟「外部智能體連接」後，Claude、Cursor、Codex 等可經外殼的 MCP / REST 介面呼叫星闕的工具；不開 App 時用儲存庫裡的 `./horosa`（見下文「無頭模式」）。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture-pipeline-hant-dark.png">
  <img alt="星闕 Horosa 從原始碼到更新：前端、業務後端、計算引擎三塊原始碼過發布自檢，打成簽章公證的安裝檔和 8 個增量元件，發到 GitHub Releases；App 內更新只下載變了的元件，驗證、暫存後一次換上" src="docs/assets/architecture-pipeline-hant-light.png" width="100%">
</picture>

- **從原始碼到更新**：三塊原始碼先通過發布檢查（測試與預檢），再打包成經過簽章、公證的 `.pkg` 安裝檔和 8 個按內容雜湊（SHA-256）區分的增量更新元件，一起發到 GitHub Releases。App 內更新只下載雜湊變了的元件，驗證、暫存後一次換上；任何一步失敗，已裝的版本原封不動，自動改走完整更新。

兩張圖由 [`docs/assets/src/architecture.py`](docs/assets/src/architecture.py) 產生（簡繁英日、明暗各一版，產生前會先檢查版面），改了重跑即可。

---

## 三、全功能清單

導覽把所有模組歸為三組：**命**（命盤與推運）、**卜**（易與三式）、**工具**。模組名與App 內頁籤一一對應。

### 命 · 命盤與推運

讀本命、沿時間推開、再帶進第二個人，用的是同一張命盤；底欄「同盤看」拿它直接換一門技法看。

#### 占星（西方本命盤）
- 左欄填時間地點、換黃道和宮制，中欄是星盤，右欄分八頁：資訊、相位、行星（含希臘點 Lots）、古典、可能性、格局、埃及、細節。
- **流派預設**：Brennan（預設）/ Valens / Ptolemy / Dykes / Houlding / Zoller。選一種，黃道、宮制、界系、三分、福點晝夜反轉、相位容許度一次換好；之後還能逐項改。
- **黃道**：回歸，以及印度主流、真星定標、西占恆星、銀道銀心、巴比倫與曆元等多種恆星黃道，也可以自填曆元與歲差。
- **宮制**：整宮、Alcabitius（預設）、Placidus、Koch、Porphyry、Regiomontanus、Campanus、Equal、Meridian、Sunshine、Pullen SD / SR、APC、福點整宮等。
- **界系**：埃及（預設）/ 托勒密（兩種傳本）/ 迦勒底 / 自己編的界表。**三分**：Dorothean（預設）/ Ptolemaic / Ptolemaic 水象異說。
- **古典**：晝夜區分（sect）、出界（out-of-bounds）、喜樂宮（joy）、宗派（hayz）、野逸、月站、Thema Mundi、衍生宮、顯赫度（eminence）、klimata。
- **3D 星盤**與平面盤同一份資料；**占星地圖**（ACG）可在平面圖或地球儀上看各行星的升、落、中天、天底線，點一個地方就寫出那裡離哪幾條線最近。

#### 星運（33 個推運頁）
- **主限法（Primary Directions）**
  - **方位法**：Ptolemy（半弧比例，預設）/ Alcabitius / Meridian / Porphyry / Equal（黃道）/ Equal（時圈）/ Placidus / Regiomontanus / Campanus / Topocentric / Morinus / Horizontal / Koch / Along-Ecliptic / Edmund Jones 等，均依幾何定義實作；兩種寫法結果確有不同的方法，分「（改進）」（嚴格球面幾何，預設）與「（經典）」（傳統程式的寫法）兩項。
  - **方向類型**：In Zodiaco（黃道，預設）/ In Mundo（世俗，各方位法按自身世俗位置定義，含世俗子午 / 地平平行與急動平行）/ Field Plane（場平面）。
  - **取點與方向設定**：相位側、忽略應星 / 迫星黃緯、傳統逆向、月亮視差、真位置、相位點黃緯（五種）、日期年長、恆星迫星；目前的組合下不起作用的設定會變灰並說明原因。
  - **向運方向**：順向 Direct / 逆向 Converse / 順逆合展；**迫星**：映點迫星（antiscia）/ 界限迫星（terms）。
  - **時間換算（time keys，38 種）**：Ptolemy（預設）、Naibod、Cardano、Umar、Wöllner、Plantiko、真太陽弧、Simmonite、Kepler、Brahe、上升弧 / 垂直弧計時等，逐一依定義實作，其中「（經典）」是傳統寫法。
  - **主限天球**：弧畫在天球上，可以播放、拖曳，推運法與時間換算就在天球旁邊換；**主限法盤**把推到那一刻的盤畫出來。
- **推運與返照**：推運（二次推運）、恆星推運、赤緯推運、月相推運、太陽弧、行星弧、太陽返照、月亮返照、多重回歸、回歸軸、流年法、星曆。
- **時主與分期**：法達星限（Firdaria）、小限法（Profections）、周日小限（Jay，赤經中天每年 +30°）、十年大運（Decennials）、黃道星釋（Zodiacal Releasing）、行星年齡、129 年系統、Balbillus、三分主星、數字相位、時主輪轉、產前朔望、年齡推進點、界推運（Distributions）。
- **其他向運**：波斯向運、演進推運（Néroman，對數時標）、Bezza 推運圖（真太陽弧下的世俗推進與接觸）、雙黃道（Michon，回歸 / 恆星黃道疊合與五族）。

#### 八字（四柱）
- 簡盤、細盤、古法盤三種畫法；十神、藏干、納音、五行力量，滑鼠停在盤上的字上就有白話解釋。
- **斷命流派**：傳統綜合（預設）/ 扶抑 / 格局 / 調候 / 病藥 / 通關 / 盲派 / 納音古法。換流派只換著眼點，四柱不變。
- **解讀**：命宮數法、五行旺衰、格局（正格 / 變格 / 雜格）、各派用神、月律分野、神煞、虛歲 / 周歲、盲派結構、納音古法盤。
- **推運**：大運 / 流年 / 流月 / 流日 / 流時 / 小運逐層連動，神煞隨所選運限更新。
- **取法選項**：時間算法（真太陽時 / 平太陽時 / 直接時間）、晚子時、命宮起法（含星命式「逢酉安身」）、節氣（不調整 / 按緯度調整）、交節比較（按換算後的出生時刻 / 按出生的絕對時刻）、祿刃定格、卦釋配卦。

#### 紫微（紫微斗數）
- 十二宮本命盤；天盤、地盤、人盤；格局附斷語、出處與破格條件；長生十二神一層可開可關。
- **流派預設**：三合派（預設）/ 飛星派 / 中州派 / 欽天派 / 全書派 / 河洛派 / 紫雲派 / 沈氏派 / 透派 / 占驗派。**四化用表**：通用·飛星（預設）/ 中州派 / 全書系 / 北派，也可以自己填一張。
- **分歧點開關**：大限跨度、天馬基準、星集、天傷天使（固定 / 陰陽互換）、閏月、晚子時（含照《紫微斗數全書》一項）、定年界線、火鈴（三合 / 南派）、空劫命名。
- 切到地盤 / 人盤時，命主可固定取天盤命主（預設），或隨所看的盤重取。
- **運限**：大限 / 流年（含小限）/ 流月 / 流日 / 流時，四化最多疊三層。

#### 七政（七政四餘 / 果老星宗）
- 日月五星加羅睺、計都、紫炁、月孛，落在二十八宿與十二宮；本命和流年畫在同一張圓盤上，也可以只看本命（方盤或圓盤）。
- **流派預設**：琴堂五星 / 果老星宗 / 天官 / 弧角天星。**宿度制**：黃道、赤道兩路，距星實測、古曆宿度、恆星制都有。
- 廟旺陷落、化曜、虛實、格局、相位、羅計真平交點、月孛真平遠地點；報時星按真太陽時 / 平太陽時 / 鐘錶時。
- **行限**：古度限度法、洞微大限、童限、小限、月限；出生神煞與流年神煞。
- 可以直接在盤上挑天星擇日的時刻；另有「堅七政」一套排盤，附古籍斷語與逐日評分。

#### 印占（印度占星）
- 北印 / 南印 / 東印盤式，順逆時針可換；宮制與恆星黃道各家可選；全吉盤、三旗盤、多張分盤並列。
- **分盤（Vargas）**：D1 Rashi 到 D60。
- **大運（Dasha）**：Vimshottari（預設，120 年）、Yogini（36 年）、Ashtottari（108 年）、Tribhagi、Tara、Chara、Kalachakra、Naisargika 等，一級一級往下展開。
- Yoga 判定、27 Nakshatra、Shadbala、Ashtakavarga、Vimsopaka、KP（Placidus 宮制與細分）、Tajika 年度盤、Argala、Gochara 行運、Muhurta / Choghadia 擇時、問事、校時、Jaimini 與 Nadi。

#### 輔盤
- **量化盤（漢堡學派）**：四派（原始漢堡 / 純淨派 / 美國對稱 / 宇宙生物學）；中點盤、90° 撥盤（盤基可換）、圖形星曆、六宮框；中點樹、中點相位、赤經 / 赤緯中點、公式求解與聚焦因子、超海王星虛星（TNP）、疊次限推運、校時、宇宙圖。
- **分割與諧波**：十三分盤、十二分盤、調波盤（N 次）、龍盤（Draconic）、變換盤（日升盤、疊置盤、映點盤等）、黃道制（十三星座、十四星座等不等分法）。
- **看地方**：占星地圖、重置盤。
- **問事與擇時**：占星骰子、卜卦盤（含經典主流、文藝復興、希臘化、中世紀、現代心理等流派）、擇日盤（逐時擇優、往後十四天比一遍）、世俗盤。
- **巴比倫**：個人星盤、數理星曆、微黃道、天象預兆、吉日曆等。

#### 合盤
- 比較盤（雙向相位 / 映點 / 中點）、組合盤（中點合成）、影響盤（對方的星落在我的哪一宮）、時空中點盤（Davison）、馬克斯盤、關係量化評分、八重合（Ashtakoota，印度合婚配分）。

#### 數算
- 邵子神數 / 鐵板神數（扣入法 + 大運）/ 鬼谷分定經（兩頭鉗）/ 北極神數 / 南極神數 / 蠢子數 / 邵子參評數（金鎖銀匙）/ 河洛理數（先後天卦 + 爻辭）/ 神數正傳（起數每一步都寫在盤上）。
- 條文庫可以翻、可以搜；邵子、鐵板、北極、蠢子可用已知的事「考刻」，反過來核對出生的刻。

#### 其他（命）
- **策天飛星**（書法 / 原法兩路）、**演禽**（萬化仙禽：三宮 / 星禽 / 吞啖）、**一掌經**。
- **東亞**：藏曆與藏占、蒙古、算命學、九星氣學、洛書流年、五運六氣、易卦星盤。
- **諸方**：馬雅曆、十三月亮曆、人類圖、靈名字母。
- **姓名**：熊崎式五格、三才、八十一數理；幾個名字排成一張表比，或先定筆畫再挑字起名。

### 卜 · 易與三式

凡是靠隨機起的課、抽的牌、擲的骰子，都取系統的真隨機數；每一課都能存成事盤，以後記斷語、回填結果。

#### 三式（合一）
- 太乙、奇門、六壬用同一個時刻、同一處輸入，排在一張盤上，外圈再配當時的星盤；與三門各自的頁同輸入同結果。
- 右欄：概覽 / 太乙 / 六壬 / 遁甲 / 紫微四化。三家各自的流派選項在這裡也都能改。

#### 遁甲（奇門遁甲）
- **排盤**：時家 / 刻家 / 日家 / 月家 / 年家，以及古籍金函系日家。**起局**：置閏 / 拆補 / 茅山 / 無閏 / 陰盤報數 / 陰盤時間起局。**盤式**：轉盤 / 飛盤 / 飛轉。
- 擊刑、入墓、門迫、空亡、驛馬標在盤上；暗干、建星可以疊出來。
- 右欄：概覽 / 神煞 / 八宮 / 化解 / 用神（按所問的事取用神）。

#### 六壬（大六壬）
- 天地盤、四課三傳、十二天將，64 課經（課體）；起課除正時正將外，另有年命、演數、報數等多種起法。
- 貴人五種體系、換將三種、晝夜三種分法，涉害怎麼取也可以選。
- 大格、小局、畢法一百條（寫明命中與依據）、占斷（按所問的事列出宜見與忌見）、取象，以及七政四餘子頁。

#### 六爻
- 同一卦可以看「六爻」盤，也可以看「梅花」盤（體用、互變、外應、類象），不用重起。
- **流派預設**：通用（卜筮正宗取法，預設）/ 增刪卜易·野鶴 / 易隱 / 邵偉華新派 / 盲派 / 斷易天機，也可以自訂。
- **起卦**：時間、搖卦、蓍草、數字、銅錢、米卦、擲骰、字畫、聲音、方位、外應，或照著已有的卦輸入。
- 斷卦設定：占類 / 月破 / 土長生 / 變爻範圍 / 卦身 / 飛伏 / 變卦裝法 / 神煞 / 六神 / 年界線；本 / 互 / 之 / 錯 / 綜卦。

#### 太乙（太乙神數）
- 年計 / 月計 / 日計 / 時計 / 分計與太乙命法；古法公式照《太乙統宗寶鑑》《太乙金鏡式經》《太乙淘金歌》《太乙局》四家可選。
- 主算、客算、定算，格局與勝負，分野，諸神之算；盤上落宮高亮、格局連線，點一格看說明。
- 計神方向、文昌重留、間辰加一等取法分歧都有開關；命法有大小限運。

#### 分至（節氣盤）
- 一年二十四節氣的交節時刻與四柱；春分、夏至、秋分、冬至四刻各起星盤、宿盤、3D 盤，回歸或恆星黃道。

#### 風水
- 一套房子的坐向、入宅年、命主只填一次，各派輪著看：
  - **平面圖**：納氣盤法、八卦陽宅法，把門、窗、灶、床標在自家平面圖上。
  - **宅與命**：八宅大遊年、命理派、陽宅判斷、改造化煞。
  - **玄空**：玄空飛星（含替卦兼向、城門、七星打劫、流月）、玄空六法、大玄空、玄空大卦、紫白飛星。
  - **水法**：三合水法、水龍平洋、輔星水法、淨陰淨陽、乾坤國寶、金鎖玉關。
  - **羅經、形勢與擇日**：綜合羅經、形勢巒頭、動土入宅擇日。
- 一套房子可以存成事盤，也能交給 AI；盤面可存成圖片，整份判斷可存成圖片、列印或存成 PDF。

#### 塔羅
- **牌組**：韋特、BOTA、托特、金色黎明、馬賽、維爾特、埃及式、埃特拉、佛羅倫薩 Minchiate、維斯康蒂、撲克、雷諾曼、基帕、西比拉。
- **67 種牌陣**；洗牌真隨機，也可以自己從攤開的牌裡挑、把手邊實體牌逐張輸入，或按出生資訊抽。
- **讀法**：逆位與尊位、是或否、多久、精華牌、生命牌與流年牌、計數，以及托特與金色黎明的「開鑰」；今日牌自成一頁。

#### 其他（卜）
- **宿盤**（28 / 27 宿、宿主、納音）、**統攝法**（四象映八卦）、**皇極經世**、**皇極軌策**、**五兆**、**太玄**（《太玄經》八十一首揲筮）、**荊訣**、**神易數**。
- **飛宮小奇門**、**小成圖**（大衍筮法）、**小六壬**（掌訣）、**靈棋經**（十二枚棋子一擲）。
- **靈籤**：關帝靈籤、江東王、洪恩真君、注生堂四種籤譜；搖籤、擲筊，也可以按籤號查在廟裡求到的籤。
- **金口訣**：貴人、月將、盤式各有流派；五動三動、格局、四位生剋、用神、神煞、應期、地分、空亡、納音。
- **地占**：十六圖形的盾牌盤與十二宮盤，判官、調和者、見證；古典定局、行星共鳴、阿拉伯沙占、印度骰占、Sikidy、Hakata 等流派；隨機、時間、報數或手工種子起卦。

### 工具 · 工作台

#### AI 分析
- **接你自己的模型**：OpenAI / DeepSeek / Anthropic / Gemini / OpenRouter / Ollama（本機）/ Moonshot（Kimi）/ 智譜 / 矽基流動 / Groq / xAI / 自訂 OpenAI 相容介面；金鑰加密存在本機。思考程度從關閉到最大，按各家介面對應；能看圖的模型自動辨識。
- **以盤面為準**：選一張存過的命盤或事盤，勾上要用的技法，算好的盤面資料隨問題一起交給模型。
- 串流對話、隨時停止、歷史記錄；斜線指令，@ 引用另一張盤；幾個模型同題比較；審閱已有的回答；範本；參考資料庫（分段、向量檢索、關鍵詞與向量重排）。
- **AI 照你的話操作目前這一頁**（開著行動能力時）：翻頁、換選項、起一課；會換掉目前內容的，按你定的核准層級先問。刪除、還原、金鑰、授權、匯入匯出、安裝更新只有你本人能點。
- 對話可以匯出成 Markdown、JSON、Word。

#### AI 匯出（一份排好版的報告）
- 把目前這張盤寫成報告：Markdown、純文字、Word、PDF 四種格式，內容相同，用你現在的介面語言書寫。
- 複製預設「精選」，存成檔案預設「完整」，也可以「自訂」要哪幾段。
- 盤面本身另可匯出成一個網頁檔案：離線能開，盤上的字點一下就有說明。

#### 天文館
- 自寫 WebGL2 引擎的星空，依真實星曆運行。**只講天文**：不摻占星的斷語。
- 日月行星（月亮按當時的圓缺畫，土星帶環）、木星與土星的衛星、哈雷等週期彗星；雙擊一顆，直接飛到它面前，放大能看清月面與行星表面，附月面與行星地名。
- 中國星官（二十八宿、三垣、北斗、銀河）與西方 88 星座、IAU 邊界、星名；座標網格有地平、赤道、黃道、宿度、銀道；歲差圈、日行跡、行星軌跡與月亮交點。
- 「今夜」列出當晚能看的行星、星雲星系、日月食與流星雨；從地上看，或從外面看整個天球；星等可調；點天體讀座標、量角距，查升落與中天時刻（含大氣折射）。

#### 黃曆
- **農曆**（節氣、朔望、干支，推得到西元前）、**老黃曆**（建除、黃黑道、值宿、吉神凶煞、宜忌、時辰）、**通書擇日**（幾家古法並列）、**日子館**（按當事人的生辰給一年的日子評分排序）。

#### 擇日
- 十門各有整頁：天星、奇門、黃曆、八字、太乙、紫微、六壬、三式、七政、印占。
- 條件可以且、或、非，層層相套，方案可以存；結果列成表，指到哪一行，旁邊就是那一刻的盤，起訖時刻精確到秒。

#### 資料庫
- 約 5.9 萬張名人星盤（出生資料評級 A / AA），全程離線：按姓名、職業、出生地、年代、評級、分類檢索，也可以按星盤、四柱、紫微、七政的條件篩人。
- 卡片與列表兩種看法；點開一位，有盤、出生資料、生平、親屬與大事年表；**一鍵存為命盤**，在占星 / 八字 / 紫微等任意技法頁接著看。

#### 玄學史
- 以二十四史、太平廣記等公有古籍為底：玄學事件、人物列傳、故事、術數詞條與天象記錄（數千條玄學事件，上萬條星象記錄）。
- **玄學地圖**、朝代時間軸、人物關係圖、星象大典與天象微年表，按朝代 / 術數 / 人物 / 史書檢索，一次搜遍全庫；歷史上的天象可以帶去起盤，古籍原文附在條目裡。

#### 典籍
- 離線古籍書庫：186 部術數典籍，約 660 萬字，每部寫明作者與時代、完整程度、底本與數位文字來源。書架與書目兩種看法，讀過的書排在「接著讀」；也能放進自己的書（EPUB / TXT）。
- 閱讀器：卷、篇兩級目錄，雙行小注與歌訣照原書排，可換直排，頁碼點一下即對照影印底本；人名、書名、術語自動標出；畫線、批註與筆記，全庫與書內檢索。
- **右側「AI」一欄**：讀到哪裡問到哪裡，當場換模型；原文引用附段號與出處（簡短 / GB/T 7714 / 學術註腳）；讀到的斷語可以直接送去「驗證」。

#### 驗證
- 把一句斷語（來自典籍或你自己）寫成命題：盤面條件 × 生平結果，拿內建名人庫或你自己的命盤實測。先試 60 人看判據準不準，再跑全量。
- 結論用白話寫明，附風險比與 95% 區間、精確檢驗的 p 值與門檻、按資料等級 / 性別 / 出生年代分組的森林圖，以及從起盤到裁決一步一行、可照著復算的證據鏈。
- 第一次完整執行前鎖定命題（先定判據、再看結果），之後的改動另存新版並留檔；可復原，刪除進資源回收筒。命令列 `./horosa verify` 是同一套。

#### 3D 星盤
- 宮位、黃道、地平與星體在同一個天球上，「渾天儀」與「簡潔」兩種畫法；可以轉、撥時間、抬頭看、量角。

#### 輔助與小工具
- 八卦類象、十二串宮、八字規則三張參考表；八字反查、日期計算、地平座標、黃赤座標、納音五行與計算器等小工具合成一張目錄。

### 跨技法能力

- **本機儲存**：命盤與事盤存在本機，可加標籤與批註；事盤能記斷語、回填結果。CSV 與 JSON 匯入匯出、整包備份與還原；重開接著上次的樣子。
- **星盤設定**：顯示哪些星體、哪些相位、容許度多大、盤上標註什麼，都在頁頭「設定」裡選。
- **命令面板與快速鍵**：⌘K 開啟命令面板，每個頁面、子頁和主要功能都能搜到、按 Enter 就去；⌘/ 看快速鍵一覽。系統選單與命令面板用同一張命令表。
- **幫助手冊**：每一頁右上角「幫助」開啟這一門的手冊，先講怎麼用，再講依據與演算法，每個選項都寫到。
- **看得清、點得準**：只顯圖示的按鈕都有名字，盤面與畫布有文字說明，天文館有「天體清單」；頁面可以只用鍵盤操作。

---

## 四、下載與安裝

從官網 **[horosa.org](https://horosa.org/zh-hant/)** 進去，能看到各平台的版本；Mac 版也可以直接點下面的安裝檔，像任何 macOS 軟體一樣，裝好打開即可。

**[⬇︎ Horosa-Installer-macos-arm64-offline.pkg](https://github.com/Horace-Maxwell/Horosa-MacOS/releases/download/v3.18.0/Horosa-Installer-macos-arm64-offline.pkg)**

適合場景：

- Apple Silicon、macOS 12 及以上
- 弱網或完全離線的環境
- 第一次安裝，或者要把安裝檔轉給別人
- 希望首次打開就能用，不再額外連網下載執行環境

無需自備 Python 或 Java，執行環境已隨包交付。更新只替換程式與共享執行環境，不會動你已經儲存的命盤與事盤。

App 內更新為增量更新：沒有變的元件直接沿用，一次典型升級只下載真正變化的那幾個元件。

| 其他平台 | |
| --- | --- |
| Windows 10 / 11 | [最新版](https://github.com/Horace-Maxwell/Horosa-Windows/releases/latest) |
| Linux（測試版） | [最新版](https://github.com/Horace-Maxwell/Horosa-Linux/releases/latest)：x64 與 arm64，AppImage / deb / rpm |
| Apple Watch | [App Store](https://apps.apple.com/app/id6812405168)（中國大陸區暫未上架） |

---

## 五、網頁版一鍵啟動（從原始碼）

不裝 .pkg，直接從原始碼把星闕跑成本機網頁版：

- **啟動**：雙擊儲存庫根目錄的 `Horosa_OneClick_Mac.command`。有現成建置產物，幾秒即開瀏覽器；首次執行自動補齊工具鏈並建置（Mongo / Redis 對本產品是可選相依套件，預設跳過；需要時 `HOROSA_SKIP_DB_SETUP=0` 開啟）。
- **停止**：雙擊 `Horosa_Stop_Mac.command`（回收全部連接埠上的執行個體，只停帶本產品指紋的處理程序，不碰其他軟體）。
- **用 ZIP 下載的注意**：GitHub「Download ZIP」會讓指令稿失去執行權限，先執行一次 `chmod +x horosa *.command tools/mac/*.command scripts/mac/*.sh`；首次雙擊若被 Gatekeeper 攔截，在該檔案上按右鍵 → 打開。`git clone` 獲取則兩者皆免。
- **連接埠被占用**：自動換用 18899 / 19999 / 18000 起的空閒連接埠，無需手動處理。
- 全部可調項（連接埠、跳過建置、下載鏡像等）見 [docs/WEB_LOCAL_LAUNCH.md](docs/WEB_LOCAL_LAUNCH.md)；大陸網路已內建 TUNA / npmmirror 鏡像備援。

---

<a id="mcp"></a>

## 五之二、無頭模式 · 終端 · MCP · REST（不開 App，AI 拿到儲存庫即用）

星闕的全部 AI 工具（建檔、起盤、合盤取數、各流派擇日、名人庫、玄學史等）不開 App 也能用：

- **一鍵**（僅 macOS；首次 setup 約十幾分鐘，裝完約 5 GB，需連網）：`./horosa setup`（首次：工具鏈 + 建置）→ `./horosa start`（啟動本機計算服務和無頭 API 服務）→ `./horosa doctor`（自我檢查）。
- **交給 AI**：用 Claude Code 開啟本儲存庫會自動提示連接（根目錄 `.mcp.json` 已登記 `./horosa mcp`）；Claude Desktop / Cursor / Codex 等把儲存庫裡的 `horosa`（參數 `mcp`）配成 MCP 伺服器，寫法見 [docs/HEADLESS.md](docs/HEADLESS.md#交给-ai)。
- **終端**：`./horosa tools` / `./horosa call <工具> k=v …` / `./horosa records 張` …（與桌面 App 的終端命令同一組子命令；`--json` 機器可讀）。
- **REST**：`./horosa start` 後 `http://127.0.0.1:<連接埠>/api/v1`（OpenAPI 即時產生；權杖在端點檔案裡）。
- **模型與資料**：`./horosa ai add <模型類型>` 設定模型 API（金鑰隱藏輸入、加密存放；或只用環境變數 `HOROSA_AI_PROVIDER` 等不寫入磁碟）供 `run_analysis` 用；`./horosa export` / `./horosa import` 與桌面「全量備份」互通。
- **批次驗證**：`./horosa batch 命例.csv -t bazi,astrochart -o out.jsonl`（一批命例逐例逐技法起盤，一行一例 JSONL + 彙總；可從中斷處接續、並行數可調；`--celebrities` 用內建名人庫約 5.9 萬例）；`./horosa batch-pack` 打包執行環境，Linux 伺服器上只要 Node + Python（+ JDK）即可跑。見 [docs/HEADLESS.md](docs/HEADLESS.md#批量验证一批命例--一组技法linux-服务器上也能跑)。
- 全部用法、各 AI 用戶端設定與排障見 [docs/HEADLESS.md](docs/HEADLESS.md)；自我測試 `./horosa selftest`（用真正的工具與暫存資料目錄，不開視窗）。

---

## 六、常見問題

**桌面版、官網、ChatGPT 外掛和 Horosa Skill 有什麼區別？**
- **桌面版**（本儲存庫）：裝在你自己電腦上的完整軟體，盤面、典籍、名人庫、天文館都在裡面，排盤不用連網。
- **官網 [horosa.org](https://horosa.org/zh-hant/)**：各版本的介紹、下載與支援都從這裡進；網站本身不排盤。
- **[ChatGPT / Codex 外掛](https://chatgpt.com/plugins/plugin_asdk_app_6aee791ab12481918a546e97d0d69a2b)**：在對話裡直接請它排盤。63 個線上的唯讀計算工具，免費，不用註冊；和桌面版是兩個獨立的程式，讀不到你存的命盤。
- **[Horosa Skill](https://github.com/Horace-Maxwell/horosa-skill)**：給 Claude Code、Codex 等 AI 代理用，119 種技法做成在本機執行的 MCP 服務與命令列，離線可用。

**需要連網嗎？**<br />
排盤、推運、典籍、名人庫都離線可用。只有 AI 分析（本機模型除外）、檢查更新，以及你同意後才載入的線上地圖選點會連網。

**收費嗎？**<br />
不收費，原始碼以 AGPL-3.0 公開。AI 分析用的是你自己設定的模型服務，費用由那家服務收取；用本機的 Ollama 則沒有費用。

**算得準嗎？**<br />
行星位置對 NASA JPL、農曆與節氣對香港天文台逐項比對過，結果寫在[精度報告](docs/ACCURACY_REPORT.md)裡。各家取法不同的地方，App 裡都可以切換。

**有英文或日文介面嗎？**<br />
有。在頁頭「設定」裡選 English 或 日本語，安裝時也能選：各頁、盤面標註、幫助手冊、系統選單與軟體自己的視窗一起換；古籍引文與歷史記載保留中文原文。

**我只是一般使用者，需要複製（clone）儲存庫嗎？**<br />
不需要。直接在最新 release 裡下載離線 `.pkg` 即可。

**安裝完還要自己裝 Python 或 Java 嗎？**<br />
不需要。離線安裝檔裡已經帶著執行所需的全部內容。

**為什麼 release 裡還有別的檔案？**<br />
自動更新程式、安裝程式、公證與執行環境的發布流程需要它們。對一般使用者來說，真正要點的只有離線 `.pkg`。

**更新時會刪掉我的資料嗎？**<br />
不會。App 更新與執行環境切換替換的是程式與共享執行環境，不會清空你儲存的命盤與事盤。

**支援 Intel 的 Mac 嗎？**<br />
暫不支援。目前的發布只面向 macOS 12+ 的 Apple Silicon（`arm64`）。

---

## 七、授權與第三方

- **本專案**：[AGPL-3.0-only](LICENSE)。
- **法律與隱私**：服務條款 / 隱私政策 / 安全說明 / 網路說明 / 開源聲明，見 [docs/legal](docs/legal/)（中英雙語）。
- **第三方**：完整清單與授權條款全文見 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
  - 隨儲存庫附帶的傳統術數計算引擎：部分上游聲明 MIT（授權條款全文在對應 `Horosa-Web/vendor/*/LICENSE` 保留）；部分上游未聲明授權，單獨標註、不擅自假定為任何開源授權。
  - 天球座標參考資料 d3-celestial（BSD 3-Clause；星座線 / IAU 邊界 / 中國三垣派生）。
  - flatlib（改寫版）。
  - Swiss Ephemeris（`pyswisseph`）。

---

## 八、致謝

星闕的源流不能忘。最早的星闕 Horosa 由**鄭大哥**一手創建，**荀爽-Herakleios** 參與輔助設計，並把相關 App 與 Web 公開出來，後來者才有得研究、學習與延展。本 macOS 版正是在他們搭好的星闕體系、術數工作流與公開分享精神之上，繼續做 macOS 交付、執行環境打包、功能整合與體驗改良。

特別感謝 [kentang2017](https://github.com/kentang2017) 長期公開的傳統術數 Python 專案，星闕接入或改寫了其中多項計算引擎；已聲明 MIT 的上游在 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) 與對應 vendored 目錄保留授權條款，未找到明確開源聲明的專案則單獨標註、避免混同。也感謝每一位持續測試、回饋、修復，推動星闕變得更完整的人。

---

## 九、文件與入口

- **官網：[horosa.org](https://horosa.org/zh-hant/)**（各平台下載、ChatGPT 外掛、支援與隱私政策）
- 討論與回饋：[GitHub Discussions](https://github.com/Horace-Maxwell/Horosa-MacOS/discussions)
- 精度報告：[docs/ACCURACY_REPORT.md](docs/ACCURACY_REPORT.md)
- 無頭模式與連接 AI：[docs/HEADLESS.md](docs/HEADLESS.md) · 從原始碼跑網頁版：[docs/WEB_LOCAL_LAUNCH.md](docs/WEB_LOCAL_LAUNCH.md)
- 更新日誌：[UPGRADE_LOG.md](UPGRADE_LOG.md)
- 安裝程式與發布流程：[Horosa_Desktop_Installer/README.md](Horosa_Desktop_Installer/README.md)
- 社群文件：[CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) · [SUPPORT.md](SUPPORT.md) · [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- 法律與隱私：[docs/legal](docs/legal/)（服務條款 · 隱私政策 · 安全 · 網路 · 開源聲明）
- 第三方授權：[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
- App 原始碼：`Horosa-Web/`，前端 `astrostudyui`，後端 `astrostudysrv` / `astropy`，引擎 `vendor`
- 語言版本：[README.md](README.md)（簡體中文首頁）· [README_ZH.md](README_ZH.md)（簡體中文詳版）· [README_EN.md](README_EN.md)（English）· [README_JA.md](README_JA.md)（日本語）

---

## 十、作者的其他專案

- **[Horosa Skill](https://github.com/Horace-Maxwell/horosa-skill)**：星闕術數 Skill，讓 AI 直接呼叫星闕的排盤引擎
- **[Horosa ChatGPT 外掛服務](https://github.com/Horace-Maxwell/horosa-public-service)**：ChatGPT / Codex 外掛背後那套計算服務的原始碼
- **[星闕 Horosa · Windows 版](https://github.com/Horace-Maxwell/Horosa-Windows)**：同一套功能的 Windows 桌面版
- **[星闕 Horosa · Linux 版（測試版）](https://github.com/Horace-Maxwell/Horosa-Linux)**：同一套功能的 Linux 桌面版，目前是測試版，提供 x64 與 arm64 的 AppImage、deb、rpm
- **[星闕 Horosa · Apple Watch 版](https://apps.apple.com/app/id6812405168)**：黃曆、八字、六壬、奇門、六爻，全部在手錶上離線計算，不需要 iPhone；App Store 免費下載（中國大陸區暫未上架）
- **[星闕 3D · Meta Quest 版](https://github.com/Horace-Maxwell/Horosa-3D)**：把天文館、3D 星盤與主限法天球帶進 Meta Quest 頭戴裝置，一打開就站在天球正中；全部在頭戴裝置本機計算、離線可用；已上架 Meta Horizon Store
- **[星闕 Horosa 手機版 · Mac 適配](https://github.com/Horace-Maxwell/Horosa-PhoneAPP-Mac)**：參考荀爽所發的星闕手機 App 做的 Mac 版，請不要忘記爽哥和所有開發團隊人員的貢獻
- **[FactPack](https://github.com/Horace-Maxwell/factpack)**：個人每日新聞簡報助手
- **[UI-Studio](https://github.com/Horace-Maxwell/UI-Studio)**：從調研到交付的完整介面設計流程

---

## Star History

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=horace-maxwell/horosa-web-app-comprehensively-improved-macos&type=Date&theme=dark" />
  <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=horace-maxwell/horosa-web-app-comprehensively-improved-macos&type=Date" width="100%" />
</picture>

<sub>[star-history.com](https://star-history.com/#Horace-Maxwell/Horosa-MacOS&Date)</sub>
