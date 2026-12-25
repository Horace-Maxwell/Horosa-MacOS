<div align="center">

[简体中文](README.md) · [繁體中文](README_ZH_HANT.md) · [English](README_EN.md) · **日本語**

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/01-cover-ja-dark.webp"><img src="docs/assets/show/01-cover-ja-light.webp" alt="星闕 Horosa：東洋も西洋も、ひとつの空に。26 の技法と 60 以上の流派、オフラインで動く無料のオープンソース" width="100%" /></picture>

# 星闕 Horosa

### 東洋と西洋の占術を、ひとつの Mac アプリに

西洋占星術、四柱推命、紫微斗数、奇門遁甲、大六壬、風水、インド占星術、タロットなど 26 の技法、60 以上の流派。チャート作成も未来予測もオフラインで動き、AI 分析には自分で選んだモデルを使えます。無料、オープンソース。

[![License](https://img.shields.io/github/license/Horace-Maxwell/Horosa-MacOS?style=for-the-badge&color=9a7536)](LICENSE)
[![Release](https://img.shields.io/github/v/release/Horace-Maxwell/Horosa-MacOS?style=for-the-badge&label=release&color=15130f)](https://github.com/Horace-Maxwell/Horosa-MacOS/releases/latest)
[![Platform](https://img.shields.io/badge/macOS%2012%2B-Apple%20Silicon-15130f?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/Horace-Maxwell/Horosa-MacOS/releases/latest)
[![Installer downloads](https://img.shields.io/badge/installer%20downloads-5.5k-9a7536?style=for-the-badge)](https://github.com/Horace-Maxwell/Horosa-MacOS/releases)

[![Signed & Notarized](https://img.shields.io/badge/Developer%20ID-signed%20%26%20notarized-1f6feb?style=flat-square)](https://github.com/Horace-Maxwell/Horosa-MacOS/releases/latest)
[![Discussions](https://img.shields.io/github/discussions/Horace-Maxwell/Horosa-MacOS?style=flat-square&label=discussions)](https://github.com/Horace-Maxwell/Horosa-MacOS/discussions)
[![MCP](https://img.shields.io/badge/AI-MCP%20%C2%B7%20CLI%20%C2%B7%20REST-8a8270?style=flat-square)](#mcp)
[![Stars](https://img.shields.io/github/stars/Horace-Maxwell/Horosa-MacOS?style=flat-square)](https://github.com/Horace-Maxwell/Horosa-MacOS/stargazers)

**[🌐 公式サイト horosa.org](https://horosa.org/ja/)** · **[⬇️ ダウンロード](https://github.com/Horace-Maxwell/Horosa-MacOS/releases/download/v3.18.0/Horosa-Installer-macos-arm64-offline.pkg)** · **[🖼 スクリーンショット](#screenshots)** · **[📚 機能一覧](#features)** · [🤖 AI から使う](#mcp) · [📜 すべてのリリース](https://github.com/Horace-Maxwell/Horosa-MacOS/releases)

ほかの環境：[Windows](https://github.com/Horace-Maxwell/Horosa-Windows/releases/latest) · [Linux（ベータ版）](https://github.com/Horace-Maxwell/Horosa-Linux/releases/latest) · [Apple Watch](https://apps.apple.com/app/id6812405168) · [ChatGPT プラグイン](https://chatgpt.com/plugins/plugin_asdk_app_6aee791ab12481918a546e97d0d69a2b) · [Horosa Skill](https://github.com/Horace-Maxwell/horosa-skill)

</div>

---

<a id="glance"></a>

## ひと目でわかる Horosa

| | |
| --- | --- |
| **技法** | 26 の主要技法、60 以上の流派 |
| **未来予測** | 33 ページ。プライマリー・ディレクションのタイムキーは 38 種 |
| **択日** | 10 の技法。条件は AND・OR・NOT で何段でも組み合わせ可能 |
| **タロット** | 67 種のスプレッド。カードは真の乱数で引きます |
| **古典** | 中国術数の古典 186 種、約 660 万字。オフラインで閲覧・全文検索 |
| **著名人データベース** | 約 59,000 件の出生図をオフラインで検索 |
| **精度** | 惑星位置は NASA JPL との差が最大 0.0034″（紀元前 3002 年〜西暦 3000 年）。[精度報告](docs/ACCURACY_REPORT.md)（中国語） |
| **AI** | 自分のモデルを接続。Claude、Cursor、Codex などからも MCP で Horosa を呼び出せます |
| **ネット接続** | チャート、未来予測、古典、著名人データベースには不要 |
| **表示言語** | 日本語、英語、簡体字中国語、繁体字中国語。ライトとダークの 2 テーマ |
| **対応環境** | macOS 12 以降（Apple Silicon）、オフラインの `.pkg`。ほかに Windows 10 / 11、Linux（ベータ版）、Apple Watch |
| **AI の中で使う** | ChatGPT / Codex プラグイン：63 のツール、無料、登録不要、匿名、読み取り専用。Horosa Skill：119 の技法を MCP / コマンドラインで |
| **ライセンス** | 無料、AGPL-3.0 のオープンソース |

**目次**：[スクリーンショット](#screenshots) · [1. Horosa とは](#ja-1) · [2. 技術スタック](#ja-2) · [3. 機能一覧](#features) · [4. ダウンロードとインストール](#ja-4) · [5. ソースから Web 版を起動する](#ja-5) · [ヘッドレスモード・ターミナル・MCP・REST](#mcp) · [6. よくある質問](#ja-6) · [7. ライセンスとサードパーティ](#ja-7) · [8. 謝辞](#ja-8) · [9. ドキュメントと入口](#ja-9) · [10. 作者のほかのプロジェクト](#ja-10)

---

<a id="screenshots"></a>

## スクリーンショット

<!-- showcase -->
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/02-six-ja-dark.webp"><img src="docs/assets/show/02-six-ja-light.webp" alt="同じ時刻を六つの盤で：西洋占星術、七政四余、太乙神数、紫微斗数、奇門遁甲、大六壬" width="100%" /></picture>

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/03-astro-ja-dark.webp"><img src="docs/assets/show/03-astro-ja-light.webp" alt="西洋占星術：出生図。トロピカルとサイデリアル、流派はワンクリックで切り替え" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/08-sanshi-ja-dark.webp"><img src="docs/assets/show/08-sanshi-ja-light.webp" alt="三式合一：太乙・奇門・六壬を同じ入力、同じ画面で" width="100%" /></picture></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/05-bazi-ja-dark.webp"><img src="docs/assets/show/05-bazi-ja-light.webp" alt="四柱推命：命式と、連動する大運・年運・月運・日運" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/07-india-ja-dark.webp"><img src="docs/assets/show/07-india-ja-light.webp" alt="インド占星術：北・南・東インド式、D1 から D60 の分割図" width="100%" /></picture></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/04-ziwei-ja-dark.webp"><img src="docs/assets/show/04-ziwei-ja-light.webp" alt="紫微斗数：十二宮の命盤と四化。異説ごとに切り替えできます" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/13-tarot-ja-dark.webp"><img src="docs/assets/show/13-tarot-ja-light.webp" alt="タロット：67 種のスプレッド。真の乱数でシャッフルし、その場でめくります" width="100%" /></picture></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/06-guolao-ja-dark.webp"><img src="docs/assets/show/06-guolao-ja-light.webp" alt="七政四余：二十八宿の度数で、本命と流年を一枚の盤に" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/16-almanac-ja-dark.webp"><img src="docs/assets/show/16-almanac-ja-light.webp" alt="暦：旧暦、節気、朔望、干支をひと月ごとに" width="100%" /></picture></td>
</tr>
</table>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/18-sphere-ja-dark.webp"><img src="docs/assets/show/18-sphere-ja-light.webp" alt="プライマリー・ディレクション天球：弧を天球の上で再生。ドラッグで時間も動かせます" width="100%" /></picture>

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/17-directions-ja-dark.webp"><img src="docs/assets/show/17-directions-ja-light.webp" alt="プライマリー・ディレクション：38 種のタイムキー、15 以上のディレクション法、三つの方式" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/21-acg-ja-dark.webp"><img src="docs/assets/show/21-acg-ja-light.webp" alt="アストロマップ：惑星が昇り、沈み、南中・北中する線を世界地図に" width="100%" /></picture></td>
</tr>
</table>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/20-planetarium-ja-dark.webp"><img src="docs/assets/show/20-planetarium-ja-light.webp" alt="プラネタリウム：実際の天体暦どおりの夜空に、中国の星官と西洋の星座" width="100%" /></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/19-ball-ja-dark.webp"><img src="docs/assets/show/19-ball-ja-light.webp" alt="3Dチャート：ハウス、黄道、地平線をひとつの天球に" width="100%" /></picture>

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/09-qimen-ja-dark.webp"><img src="docs/assets/show/09-qimen-ja-light.webp" alt="奇門遁甲：九宮の盤。五つの局法、転盤と飛盤" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/11-taiyi-ja-dark.webp"><img src="docs/assets/show/11-taiyi-ja-light.webp" alt="太乙神数：円盤。年・月・日・時・分の計" width="100%" /></picture></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/10-liuren-ja-dark.webp"><img src="docs/assets/show/10-liuren-ja-light.webp" alt="大六壬：天地盤、四課三伝と 64 課経" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/12-liuyao-ja-dark.webp"><img src="docs/assets/show/12-liuyao-ja-light.webp" alt="断易：本卦と之卦に、六親・世応・六獣を爻ごとに配置" width="100%" /></picture></td>
</tr>
</table>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/15-zeri-ja-dark.webp"><img src="docs/assets/show/15-zeri-ja-light.webp" alt="択日：条件を決めれば、時が見つかる。十の技法で、AND・OR・NOT を入れ子にできます" width="100%" /></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/14-fengshui-ja-dark.webp"><img src="docs/assets/show/14-fengshui-ja-light.webp" alt="風水：間取り図に坐向を重ね、八宅・玄空飛星・三合など流派ごとの盤を表示" width="100%" /></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/22-classics-ja-dark.webp"><img src="docs/assets/show/22-classics-ja-light.webp" alt="古典：186 種、約 660 万字の漢文を、オフラインで全文検索" width="100%" /></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/23-ai-ja-dark.webp"><img src="docs/assets/show/23-ai-ja-light.webp" alt="AI 分析：お好きなモデルを接続し、計算済みの盤のデータを添えて質問" width="100%" /></picture>

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/25-nav-ja-dark.webp"><img src="docs/assets/show/25-nav-ja-light.webp" alt="⌘K を押して名前を打つだけ：技法・チャート・占断・古典をまとめて検索" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/27-local-ja-dark.webp"><img src="docs/assets/show/27-local-ja-light.webp" alt="自分のパソコンで動く：オフラインで作盤、データは手元に。AGPL-3.0 のオープンソース" width="100%" /></picture></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/24-langs-ja-dark.webp"><img src="docs/assets/show/24-langs-ja-light.webp" alt="四つの表示言語：日本語、英語、簡体字中国語、繁体字中国語。ライトとダーク" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/26-precision-ja-dark.webp"><img src="docs/assets/show/26-precision-ja-light.webp" alt="精度：天体暦と NASA JPL の最大差は 0.0034 秒角、紀元前 3002 年から西暦 3000 年" width="100%" /></picture></td>
</tr>
</table>
<!-- /showcase -->

<details>
<summary><b>そのほかの画面</b></summary>
<br/>

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/ja/astrology-dark.webp"><img src="docs/assets/screenshots/ja/astrology-light.webp" alt="西洋占星術（出生図）" /></picture><br/><sub><b>西洋占星術（出生図）</b>：左に日時・場所と流派プリセット、中央にホロスコープ、右に情報・アスペクト・天体・古典などのページ。チャートルーラー、ミューチュアル・レセプション、レセプションも一覧できます。</sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/ja/bazi-dark.webp"><img src="docs/assets/screenshots/ja/bazi-light.webp" alt="四柱推命" /></picture><br/><sub><b>四柱推命</b>：簡易・詳細・古法の三つの表示。通変星、蔵干、神殺、五行の強弱、格局と用神。大運・年運・月運・日運が連動します。</sub></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/ja/ziwei-dark.webp"><img src="docs/assets/screenshots/ja/ziwei-light.webp" alt="紫微斗数" /></picture><br/><sub><b>紫微斗数</b>：十二宮の命盤と四化の線。右に命盤の情報、運限、格局、参考資料。</sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/ja/vedic-dark.webp"><img src="docs/assets/screenshots/ja/vedic-light.webp" alt="インド占星術" /></picture><br/><sub><b>インド占星術</b>：南・北・東インド式のチャート、D1 から D60 の分割図、ヴィムショッタリなどのダシャーを階層ごとに展開。</sub></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/ja/directions-dark.webp"><img src="docs/assets/screenshots/ja/directions-light.webp" alt="運勢 · プライマリー・ディレクション" /></picture><br/><sub><b>運勢 · プライマリー・ディレクション</b>：方式、弧の取り方、ハウス、タイムキー、順行と逆行を一列で設定し、ディレクションを年齢と日付で一覧。右の列からほかの技法へ移れます。</sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/ja/planetarium-dark.webp"><img src="docs/assets/screenshots/ja/planetarium-light.webp" alt="プラネタリウム" /></picture><br/><sub><b>プラネタリウム</b>：地上から見上げることも、天球を外から眺めることもできます。黄道傾斜角と恒星時を表示し、天体をクリックすると座標と出没・南中の時刻がわかります。</sub></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/ja/sanshi-dark.webp"><img src="docs/assets/screenshots/ja/sanshi-light.webp" alt="三式合一" /></picture><br/><sub><b>三式合一</b>：太乙・六壬・遁甲をひとつの画面に。九宮の盤の中央に四課三伝を置き、右に概要・太乙・六壬・遁甲・紫微四化。</sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/ja/qimen-dark.webp"><img src="docs/assets/screenshots/ja/qimen-light.webp" alt="奇門遁甲" /></picture><br/><sub><b>奇門遁甲</b>：時家・転盤・置閏の盤。九宮に九星・八門・八神・干を置き、撃刑、入墓、門迫、空亡、駅馬を盤上に示します。</sub></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/ja/liuren-dark.webp"><img src="docs/assets/screenshots/ja/liuren-light.webp" alt="大六壬" /></picture><br/><sub><b>大六壬</b>：天地盤、四課三伝、十二天将。右に格局・畢法・参考・占断などのページ。</sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/ja/liuyao-dark.webp"><img src="docs/assets/screenshots/ja/liuyao-light.webp" alt="断易（六爻）" /></picture><br/><sub><b>断易（六爻）</b>：本卦・之卦・伏神に、世応・六親・六獣を爻ごとに配置。右に装卦・断訣・占類・卦辞などのページ。</sub></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/ja/classics-dark.webp"><img src="docs/assets/screenshots/ja/classics-light.webp" alt="古典" /></picture><br/><sub><b>古典</b>：術数の古典 186 種を収めたオフラインの書庫。分野ごとに並び、時代・著者・完存の度合い・底本を明記。書名でも本文でも検索できます。</sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/ja/almanac-dark.webp"><img src="docs/assets/screenshots/ja/almanac-light.webp" alt="暦" /></picture><br/><sub><b>暦</b>：月ごとの表に旧暦・節気・日干支を表示。伝統的な暦、通書の日取り、日取り館のページもあります。</sub></td>
</tr>
</table>

<div align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/ja/navigation-dark.webp"><img src="docs/assets/screenshots/ja/navigation-light.webp" alt="ナビゲーション" width="900" /></picture>
<p><em>ナビゲーション：チャートと未来予測、易と三式、ツールの三つに分かれ、検索もでき、最近使ったページも並びます。</em></p>
</div>

</details>

---

<a id="ja-1"></a>

## 1. Horosa とは

Horosa（星闕）は、東洋と西洋の占術をひとつのネイティブ macOS アプリに収めたデスクトップ・ワークステーションです。西洋占星術（出生図、未来予測、相性）、中国の術数（四柱推命、紫微斗数、七政四余、奇門遁甲、大六壬、太乙神数、断易、風水、択日、数算）、さらにインド占星術、ヘレニズム占星術、バビロニア占星術、ハンブルク学派のウラニアン占星術、タロット、ジオマンシーなどを扱います。チャートを作ったら、自分で用意した大規模言語モデルに解読させることもできます。

目指しているのは、**用途ごとに別々の占術サイトを行き来しなくてよいこと、そして Python / Java / 天体暦の実行環境を自分で組み立てなくてよいこと**です。署名・公証済みのオフラインインストーラをひとつダウンロードすれば、そのまま使えます。

このリポジトリは macOS 版を担当しています。アプリのソースコード、共有ランタイム、Tauri のデスクトップシェル、そしてそれらを 1 本の `.pkg` にまとめるリリースの仕組みが入っています。各版の紹介、ダウンロード、サポートは公式サイト **[horosa.org](https://horosa.org/ja/)** にまとめています。

- **現在のバージョン**：3.18.0（ランタイム `3.18.0-runtime1`）
- **対応環境**：macOS 12 以降、Apple Silicon（`arm64`）のみ
- **表示言語**：日本語 / 英語 / 簡体字中国語 / 繁体字中国語
- **ライセンス**：AGPL-3.0-only

### 表示言語

Horosa の画面は日本語・英語・簡体字中国語・繁体字中国語から選べます。ページ上部の **設定** で切り替えるとすぐに反映され、次に開いたときもそのままです。

- **インストール時に選べます**：インストーラの「インストールの種類」で English、简体中文（簡体字中国語）、繁體中文（繁体字中国語）、日本語のいずれかを選ぶと、初回起動からその言語で開きます（アップデートでは、既定で今の設定を引き継ぎます）。インストーラ自体の画面はシステムの言語に従います。
- **画面全体が切り替わります**：ボタン、説明、盤面の表記、右側の各ページ、ヘルプの手引きに加え、システムのメニューバー、システムのダイアログ、起動画面、環境設定、診断センターまで切り替わります。
- **その言語の実務で使う言葉で**：日本語は四柱推命、断易、ホロスコープのように日本の占術家が使う用語と日本の字体で、英語は各分野の英語の専門書と学術書の訳語で、繁体字中国語はその読者になじみのあるソフトウェア用語で表示します。同じ占術の中では、ひとつの概念に訳語はひとつです。
- **原典は訳しません**：古典の引用、歴史の項目、人名は原文のまま表示し、名家の印章は漢字を残します。
- **言語ごとに版面を調整**：ラベル、タブ、盤面の文字はそれぞれの長さに合わせて組んであります。語の途中で折れたり、枠からはみ出したりせず、何度切り替えても崩れません。
- **ファイルもそのまま通じます**：書き出した表やファイルは、表示言語や OS が変わっても、表計算ソフトで保存し直したあとでも読み込めます。

---

<a id="ja-2"></a>

## 2. 技術スタック

| 層 | 技術 | 補足 |
| --- | --- | --- |
| デスクトップシェル | **Tauri 2（Rust）** | ネイティブの外殻：ライフサイクル、ウインドウ、ランタイムの起動、アプリ内アップデート、拡大率の記憶。Developer ID 署名と Apple の公証済み。オフラインのランタイムをパッケージに同梱 |
| フロントエンド | **React 17 + UMI 3 + TypeScript / JS**、Ant Design | チャート描画は D3、3D は Three.js と自作の WebGL2 エンジン、アストロマップは Plotly、AI エクスポートのテンプレート編集は Monaco |
| バックエンド（業務） | **Java 17 / Spring Boot 2.7**（マルチモジュール Maven） | 占星術と中国術数の中核サービス。`:9999` で待ち受け（リクエスト本文は RSA 暗号化）、重い計算は Python に渡します |
| バックエンド（計算） | **Python 3.11 以降**（デスクトップ版は 3.12 を同梱） | Swiss Ephemeris（`pyswisseph`）、flatlib（改変版）、同梱の中国術数計算エンジン。CherryPy REST は `:8899` |

**ポート**：フロントエンド ↔ Java は `:9999`（RSA 暗号化）、Java ↔ Python は `:8899`。フロントエンドの静的ポートは動的に割り当てるため、複数起動しても衝突しません。

### アーキテクチャ

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture-runtime-ja-dark.png">
  <img alt="Horosa の実行時の構成：ネイティブシェルが画面を表示し、画面はローカルの Java バックエンド（:9999、RSA 暗号化）と Python 計算エンジン（:8899）を通じてチャートを計算する。外部エージェントは MCP / REST で接続し、アップデートは GitHub Releases から部品ごとに届く" src="docs/assets/architecture-runtime-ja-light.png" width="100%">
</picture>

- **Mac の中だけで動作**：ネイティブシェル（Rust / Tauri 2）が、同梱の Java バックエンドと Python 計算エンジンを起動し、画面はシェルの WebView で動きます。画面からのリクエストは RSA で暗号化して `:9999` に送り、重い計算は `:8899` に渡します。奇門遁甲、太乙神数、金口訣などのエンジンは `:8899` を直接呼び出します。天体暦や古典の書庫もインストーラに入っているので、チャート作成と未来予測にネット接続は要りません。
- **AI 分析**：設定したモデルの API（Anthropic / OpenAI / Gemini / Ollama など）へバックエンドが中継します。キーは暗号化して Mac の中に保存します。
- **外部エージェント**：AI 分析で「外部エージェント接続」をオンにすると、Claude、Cursor、Codex などがシェルの MCP / REST から Horosa のツールを呼び出せます。アプリを開かずに使うときは、このリポジトリの `./horosa` を使います（後述の「ヘッドレスモード」）。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture-pipeline-ja-dark.png">
  <img alt="ソースからアップデートまで：フロントエンド、業務バックエンド、計算エンジンの 3 つのソースがリリース前の検査を通り、署名・公証済みのインストーラと 8 個の更新部品として GitHub Releases に公開される。アプリ内アップデートは変わった部品だけをダウンロードし、検証して一括で入れ替える" src="docs/assets/architecture-pipeline-ja-light.png" width="100%">
</picture>

- **ソースからアップデートまで**：3 つのソースは、まずリリース前の検査（テストと事前チェック）を通り、署名・公証済みの `.pkg` インストーラと、内容のハッシュ（SHA-256）で区別した 8 個の更新部品になって GitHub Releases に公開されます。アプリ内アップデートはハッシュの変わった部品だけをダウンロードし、検証してから一括で入れ替えます。途中で失敗しても今の版はそのまま残り、自動で完全アップデートに切り替わります。

どちらの図も [`docs/assets/src/architecture.py`](docs/assets/src/architecture.py) で生成しています（簡体字・繁体字・英語・日本語、ライトとダーク。配置の検査つき）。編集して実行し直せば更新できます。

---

<a id="features"></a>

## 3. 機能一覧

ナビゲーションは全モジュールを 3 つにまとめています。**命**（出生図と運勢）、**卜**（易と三式）、**ツール**です。以下の見出しは、アプリ内のタブと同じ名前です。

### 命 · 出生図と運勢

出生図を読む、時間に沿って進める、二人目を重ねる。どれも同じ 1 枚のチャートから始まります。下部の「同じ盤で見る」を使うと、そのチャートをほかの技法で開けます。

#### 西洋占星術（出生図）
- 左で日時と場所、黄道、ハウス方式を決め、中央にホロスコープ、右に 8 つのページ（情報、アスペクト、惑星（ギリシャのロットを含む）、古典、可能性、パターン、エジプト、詳細）が並びます。
- **流派プリセット**：Brennan（既定）/ Valens / Ptolemy / Dykes / Houlding / Zoller。ひとつ選ぶと、黄道、ハウス、ターム、トリプリシティ、フォーチュンの昼夜反転、オーブがまとめて切り替わります。あとから個別に変えることもできます。
- **黄道**：トロピカルのほか、インドの主要なアヤナムシャ、恒星を基準にした方式、西洋サイデリアル、銀河基準、バビロニアや各元期の方式など多数のサイデリアル黄道。元期と歳差量を自分で入力することもできます。
- **ハウス方式**：ホールサイン、アルカビティウス（既定）、プラシーダス、コッホ、ポルフィリー、レギオモンタヌス、カンパヌス、イコール、メリディアン、サンシャイン、Pullen SD / SR、APC、フォーチュン起点のホールサインなど。
- **ターム**：エジプト式（既定）/ プトレマイオス式（2 つの伝本）/ カルデア式 / 自作の表。**トリプリシティ**：ドロセウス式（既定）/ プトレマイオス式 / プトレマイオス式の水のサイン異説。
- **古典の要素**：セクト、アウト・オブ・バウンズ、ジョイ、ヘイズ、フェラル、月宿、テーマ・ムンディ、派生ハウス、エミネンス、クリマタ。
- **3Dチャート**は平面のホロスコープと同じデータです。**アストロマップ**（ACG）では、各惑星の上昇・下降・南中・北中の線を平面地図か地球儀で見られ、場所をクリックすると近くを通る線がわかります。

#### 運勢・未来予測（33 ページ）
- **プライマリー・ディレクション**
  - **方式**：Ptolemy（半弧の比例、既定）/ Alcabitius / Meridian / Porphyry / Equal（黄道）/ Equal（時圏）/ Placidus / Regiomontanus / Campanus / Topocentric / Morinus / Horizontal / Koch / Along-Ecliptic / Edmund Jones など。すべて幾何学的な定義から実装しています。書き方の違いで結果が変わる方式は、「（改良）」（厳密な球面幾何、既定）と「（古典）」（従来のプログラムの書き方）の両方を選べます。
  - **種類**：イン・ゾディアコ（既定）/ イン・ムンド（各方式それぞれのマンデン位置で定義。子午線・地平線のマンデン・パラレルとラプト・パラレルを含む）/ フィールドプレーン。
  - **点と設定**：アスペクトの側、シグニフィケーター / プロミッターの黄緯を無視、伝統的なコンバース、月の視差、真位置、アスペクト点の黄緯（5 種）、日付換算の年の長さ、恒星プロミッター。今の組み合わせで効かない設定は薄く表示し、理由を示します。
  - **向き**：ダイレクト / コンバース / 両方。**プロミッター**：アンティシア / ターム。
  - **タイムキー（38 種）**：Ptolemy（既定）、Naibod、Cardano、Umar、Wöllner、Plantiko、真太陽弧、Simmonite、Kepler、Brahe、上昇弧・垂直弧による計時など。それぞれの定義どおりに実装し、「（古典）」と付いたものは伝統的な書き方です。
  - **プライマリー・ディレクション天球**では、弧を天球の上に描きます。再生やドラッグができ、方式とタイムキーは天球のすぐ横で切り替えられます。**プライマリー・ディレクション図**は、ある時点まで進めたチャート全体を描きます。
- **プログレッションとリターン**：セカンダリー・プログレッション、サイデリアル・プログレッション、赤緯プログレッション、プログレス月相、ソーラーアーク、プラネタリー・アーク、ソーラーリターン、ルナーリターン、惑星リターン、リターン・タイムライン、トランジット、エフェメリス。
- **タイムロードと期間**：フィルダリア、プロフェクション、日周プロフェクション（Jay、赤経上の MC を毎年 +30°）、ディセニアル、ゾディアカル・リリーシング、惑星年齢、129年システム、バルビルス、トリプリシティ・ルーラー、数値アスペクト、タイムロード・ローテーション、出生前の朔望、エイジポイント、ディストリビューション。
- **そのほか**：ペルシャ式ディレクション、ネロマン・プログレッション（対数の時間目盛り）、Bezza のディレクション図（真太陽弧でのマンデンな進行と接触）、Michon の二重黄道（トロピカルとサイデリアルの重ね合わせと 5 つのグループ）。

#### 四柱推命（八字）
- 簡易表示、詳細表示、古法盤の 3 通り。通変星（十神）、蔵干、納音、五行の力量を示し、盤の文字にポインタを合わせると平易な説明が出ます。
- **流派**：伝統総合（既定）/ 扶抑 / 格局 / 調候 / 病薬 / 通関 / 盲派 / 納音古法。流派を変えても着眼点が変わるだけで、四柱は変わりません。
- **読み解き**：命宮の数え方、五行の旺衰、格局（正格 / 変格 / 雑格）、各派の用神、月律分野、神殺、数え年 / 満年齢、盲派の構造、納音古法の盤。
- **運の流れ**：大運・年運・月運・日運・時運・小運が段ごとに連動し、神殺も選んだ運に合わせて変わります。
- **計算の選択肢**：真太陽時 / 平均太陽時 / 時計時刻、晩子時、命宮の立て方（星命の「酉に逢いて身を安んず」を含む）、節気（補正なし / 緯度で補正）、節入りとの比較（換算後の出生時刻 / 出生の絶対時刻）、禄刃の格の定め方、卦の配当。

#### 紫微斗数
- 十二宮の命盤。天盤・地盤・人盤を切り替え、格局には判断・出典・破格の条件を添えます。長生十二神の層は表示を選べます。
- **流派プリセット**：三合派（既定）/ 飛星派 / 中州派 / 欽天派 / 全書派 / 河洛派 / 紫雲派 / 沈氏派 / 透派 / 占験派。**四化の表**：汎用・飛星（既定）/ 中州派 / 全書系 / 北派。自分の表も作れます。
- **流派で分かれる点**：大限の年数、天馬の基準、星の範囲、天傷・天使（固定 / 陰陽で入れ替え）、閏月、晩子時（『紫微斗数全書』の方式を含む）、年の境目、火星・鈴星（三合 / 南派）、地空・地劫の名づけ。
- 地盤・人盤に切り替えたとき、命主は天盤のものを使い続ける（既定）か、表示中の盤で取り直すかを選べます。
- **運限**：大限・流年（小限を含む）・流月・流日・流時。四化は 3 層まで重ねられます。

#### 七政四余（果老星宗）
- 日月五星に羅睺・計都・紫炁・月孛を加え、二十八宿と十二宮に置きます。出生図と流年を 1 枚の円形盤に重ねるほか、出生図だけを方形盤か円形盤で表示できます。
- **流派プリセット**：琴堂五星 / 果老星宗 / 天官 / 弧角天星。**宿度**：黄道と赤道の両方に対応し、距星の実測、歴代の宿度、サイデリアル黄道から選べます。
- 廟旺と陥落、化曜、虚実、格局、アスペクト。羅睺・計都は真交点 / 平均交点、月孛は真遠地点 / 平均遠地点。時刻は真太陽時 / 平均太陽時 / 時計時刻。
- **行限**：古度限度法、洞微大限、童限、小限、月限。出生と流年の神殺。
- 盤の上で天星択日の時刻を選べます。別系統の「堅七政」には、古典の断語と日ごとの採点が付きます。

#### インド占星術（ジョーティシュ）
- 北インド式・南インド式・東インド式の表示、時計回り / 反時計回り。ハウス方式とアヤナムシャの選択、サルヴァトバドラ・チャクラ、トリパターキー・チャクラ、複数の分割図の並列表示。
- **分割図（ヴァルガ）**：D1 ラーシから D60 まで。
- **ダシャー**：ヴィムショッタリ（既定、120 年）、ヨーギニー（36 年）、アシュトッタリ（108 年）、Tribhagi、Tara、チャラ、カーラチャクラ、ナイサルギカなどを、段ごとに開いて見られます。
- ヨーガの判定、27 ナクシャトラ、シャドバラ、アシュタカヴァルガ、ヴィムショーパカ、KP（プラシーダスとサブロード）、タージカの年運図、アルガラ、ゴーチャラ、ムフールタとチョーガディヤ、プラシュナ、出生時刻の修正、ジャイミニ、ナーディ。

#### 補助チャート
- **ウラニアン**：4 つの流派（オリジナル・ハンブルク / 純粋派 / アメリカ・シンメトリー / コスモバイオロジー）。ミッドポイント図、90°ダイヤル（ほかのダイヤルにも変更可）、グラフィック・エフェメリス、6 つのハウス枠、ミッドポイント・ツリー、ミッドポイントのアスペクト、赤経・赤緯のミッドポイント、プラネタリー・ピクチャーの解法とフォーカス因子、超海王星天体（TNP）、セカンダリー・プログレッションの重ね合わせ、出生時刻の修正、コスモグラム。
- **分割とハーモニック**：十三分割図、十二分割図、ハーモニック（任意の数）、ドラコニック、変換チャート（日の出、重ね合わせ、アンティシアなど）、黄道の方式（13星座、14星座などの不等分割）。
- **場所**：アストロマップ、リロケーション。
- **問いと時期**：アストロダイス、ホラリー（古典的主流、ルネサンス、ヘレニズム、中世、現代心理などの流派）、イレクション（1 日の各時刻や先 14 日間を比較）、マンデン図。
- **バビロニア**：個人ホロスコープ、数理天体暦、微黄道、天象予兆、吉日暦など。

#### 相性
- 比較チャート（双方向のアスペクト、アンティシア、ミッドポイント）、コンポジット、ハウス・オーバーレイ（相手の惑星が自分のどのハウスに入るか）、ダヴィソン・チャート、マークス・チャート、関係スコア、アシュタクータ（インドの結婚相性の採点）。

#### 数算
- 邵子神数 / 鉄板神数（大運つき）/ 鬼谷分定経 / 北極神数 / 南極神数 / 蠢子数 / 邵子参評数 / 河洛理数（先天・後天の卦と爻辞）/ 神数正伝（数を起こす手順を盤にすべて示します）。
- 条文集は一覧でも検索でも読めます。邵子、鉄板、北極、蠢子では、すでに起きた出来事から生まれた刻を突き合わせる「考刻」ができます。

#### その他（命）
- **策天飛星**（2 つの方式）、**演禽**（二十八禽と三宮）、**一掌経**。
- **東アジア**：チベット暦とチベット占星術、モンゴル、算命学、九星気学、洛書流年、五運六気、易卦星盤。
- **その他の伝統**：マヤ暦、13の月の暦、ヒューマンデザイン、霊名字母。
- **姓名学**：熊崎式の五格、三才、八十一数理。複数の名前を 1 枚の表で比べることも、画数を先に決めてから字を選ぶこともできます。

### 卜 · 易と三式

偶然に任せて立てる課、引くカード、振る賽は、すべてシステムの真の乱数を使います。どの占いも占断として保存でき、判断と、その後の結果を書き込めます。

#### 三式合一
- 太乙・奇門・六壬を、同じ時刻、同じ入力から 1 枚の盤に並べ、外周にそのときの星の配置を添えます。結果は、それぞれの単独ページと同じです。
- 右側には、概要 / 太乙 / 六壬 / 遁甲 / 紫微四化。三式それぞれの流派の設定もここで変えられます。

#### 奇門遁甲
- **盤の種類**：時家 / 刻家 / 日家 / 月家 / 年家と、古典の金函系の日家。**定局法**：置閏 / 拆補 / 茅山 / 閏なし / 陰盤（数による）/ 陰盤（時刻による）。**盤式**：転盤 / 飛盤 / 飛転。
- 撃刑・入墓・門迫・空亡・駅馬を盤に示し、暗干と十二直を重ねることもできます。
- 右側には、概要 / 神殺 / 八宮 / 化解 / 用神（問いの内容に応じて取ります）。

#### 大六壬
- 天地盤、四課三伝、十二天将、六十四課経（課体）。正時正将のほか、年命、演数、報数などの立課法があります。
- 貴人は 5 系統、月将の替わり目は 3 通り、昼夜の分け方は 3 通り。渉害の取り方も選べます。
- 大格と小局、畢法百条（当てはまるものと理由を明記）、占断（問いごとに見るべき点と避けるべき点）、象意、七政四余のページ。

#### 断易（六爻）
- 同じ卦を、立て直さずに「断易」の盤でも「梅花心易」の盤（体用、互卦・変卦、外応、象意）でも見られます。
- **流派プリセット**：汎用（『卜筮正宗』の方式、既定）/ 『増刪卜易』野鶴 / 『易隠』/ 邵偉華新派 / 盲派 / 『断易天機』。自分で組み合わせることもできます。
- **立卦**：時刻、コイン、筮竹、数、米、賽、文字、音、方位、外応から。手元の卦をそのまま入力することもできます。
- 判断の設定：占う事柄 / 月破 / 土の長生 / 変爻の及ぶ範囲 / 卦身 / 飛伏 / 変卦の納甲 / 神殺 / 六獣 / 年の境目。本卦・互卦・之卦・錯卦・綜卦。

#### 太乙神数
- 年計・月計・日計・時計・分計と、太乙命法。算式は『太乙統宗宝鑑』『太乙金鏡式経』『太乙淘金歌』『太乙局』の 4 書から選べます。
- 主算・客算・定算、格局と勝敗、分野、諸神の算。宮の位置と格局は盤上に線で示し、升目をクリックすると説明が出ます。
- 古典の間で説が分かれる点は、それぞれ設定で切り替えられます。命法には大限と小限があります。

#### イングレス（節気図）
- 1 年の二十四節気の時刻と四柱。春分・夏至・秋分・冬至のそれぞれに、ホロスコープ、宿盤、3D の盤を作ります。トロピカルにもサイデリアルにも対応します。

#### 風水
- 家の坐向、入居した年、住む人の生まれを一度入力すれば、各流派で順に見られます。
  - **間取り図**：納気盤法と八卦陽宅法。自宅の間取り図に、扉、窓、かまど、ベッドの位置を書き込めます。
  - **家と人**：八宅大遊年、命理派、陽宅判断、改造化殺。
  - **玄空**：玄空飛星（替卦と兼向、城門、七星打劫、月の飛星を含む）、玄空六法、大玄空、玄空大卦、紫白飛星。
  - **水法**：三合水法、水龍平洋、輔星水法、浄陰浄陽、乾坤国宝、金鎖玉関。
  - **羅経・地形・日取り**：総合羅経、形勢巒頭、着工と入居の択日。
- 家は占断として保存でき、AI にも渡せます。盤は画像で、判断の全体は画像、印刷、PDF で残せます。

#### タロット
- **デッキ**：ライダー・ウェイト・スミス、BOTA、トート、黄金の夜明け、マルセイユ、ヴィルト、エジプシャン、エテイヤ、フィレンツェのミンキアーテ、ヴィスコンティ、トランプ、ルノルマン、キッパー、シビラ。
- **67 種のスプレッド**。シャッフルは真の乱数です。広げたカードから自分で選ぶ、手元のデッキで引いたカードを入力する、出生データから引く、という方法もあります。
- **読み方**：逆位置とディグニティ、イエス・ノー、時期、クインテッセンス、バースカードとイヤーカード、カウンティング、トートと黄金の夜明けの「オープニング・オブ・ザ・キー」。「今日のカード」は専用のページです。

#### その他（卜）
- **宿占**（二十八宿 / 二十七宿、宿の主、納音）、**統摂法**、**皇極経世**、**皇極軌策**、**五兆**、**太玄**（『太玄経』八十一首の揲筮）、**荊訣**、**神易数**。
- **飛宮小奇門**、**小成図**（筮竹で立てます）、**小六壬**（指で数える掌訣）、**霊棋経**（十二枚の駒を一度に投げます）。
- **霊籤**：関帝霊籤、江東王、洪恩真君、注生堂の 4 種。筒を振り、ポエ（三日月形の木片）を投げて確かめるほか、廟で引いた籤の番号からも調べられます。
- **金口訣**：貴人、月将、盤式の流派を選べます。五動三動、格局、四位の生剋、用神、神殺、応期、地分、空亡、納音。
- **ジオマンシー**：16 の図形によるシールドチャートと 12 ハウスのチャート。ジャッジ、調停者、証人。古典、惑星、アラビアの砂占い、インドの賽占い、シキディ、ハカタなどの流派。乱数、時刻、数、手入力のシードから立てられます。

### ツール · ワークベンチ

#### AI 分析
- **自分のモデルを接続**：OpenAI / DeepSeek / Anthropic / Gemini / OpenRouter / Ollama（ローカル）/ Moonshot（Kimi）/ Zhipu / SiliconFlow / Groq / xAI / OpenAI 互換の任意のエンドポイント。キーは暗号化してパソコンの中に保存します。思考の深さはオフから最大まで、各社の仕様に合わせて指定します。画像を読めるモデルは自動で見分けます。
- **盤面が根拠**：保存したチャートか占断を選び、使う技法にチェックを入れると、計算済みの盤面データが質問と一緒にモデルへ渡ります。
- 回答は逐次表示され、いつでも止められます。履歴、スラッシュコマンド、@ による別チャートの引用、複数モデルの同題比較、回答のレビュー、テンプレート、資料ライブラリ（分割、ベクトル検索、キーワードとベクトルの再順位付け）。
- **AI が今のページを操作**（「エージェント操作」がオンのとき）：頼めば、ページを移り、設定を変え、課を立てます。表示中の内容が置き換わる操作は、決めておいた承認レベルに従って先に確認します。削除、復元、キー、権限、読み込みと書き出し、アップデートの適用は、本人にしかできません。
- 会話は Markdown、JSON、Word に書き出せます。

#### AI エクスポート（整ったレポート）
- 今のチャートをレポートにまとめ、Markdown、テキスト、Word、PDF の 4 形式で書き出します。内容はどれも同じで、使用中の表示言語で書かれます。
- コピーは「要点」、ファイル保存は「完全」が既定です。「カスタム」で節を選ぶこともできます。
- 盤そのものは、Web ページのファイルとしても書き出せます。オフラインで開け、盤の文字をクリックすると説明が出ます。

#### プラネタリウム
- 自作の WebGL2 エンジンで、実際の天体暦のとおりに動く星空です。**扱うのは天文だけ**で、占星術の解釈は混ぜません。
- 太陽・月・惑星（月はそのときの満ち欠け、土星は環つき）、木星と土星の衛星、ハレー彗星などの周期彗星。ダブルクリックすると、その天体のすぐ前まで飛んでいきます。近づけば月面や惑星の表面と地名が見えます。
- 中国の星官（二十八宿、三垣、北斗、天の川）と西洋の 88 星座、IAU の境界、星名。座標グリッドは地平・赤道・黄道・宿度・銀河。歳差の円、アナレンマ、惑星の軌跡、月の交点も描けます。
- 「今夜」には、その夜に見える惑星、星雲と銀河、日食・月食、流星群が並びます。地上から見上げることも、天球全体を外から見ることもできます。表示する等級の調整、天体の座標、角距離の測定、大気差を含めた出・南中・没の時刻にも対応します。

#### 暦
- **旧暦**（節気、月相、干支。紀元前までさかのぼれます）、**伝統的な暦**（十二直、黄道・黒道、日の宿、吉神と凶殺、その日と時刻の宜・忌）、**通書の日取り**（複数の古法を並べて表示）、**日取り館**（当事者の生年月日時に照らして 1 年分の日を採点）。

#### 択日
- 10 の技法それぞれに専用のページがあります。天星、奇門、暦、四柱推命、太乙、紫微、六壬、三式、七政、インド。
- 条件は AND・OR・NOT で何段でも組み合わせられ、保存もできます。結果は表で並び、行を指すとその時刻の盤が横に出ます。開始と終了の時刻は秒まで求めます。

#### データベース
- 約 59,000 件の著名人の出生図（出生データの評価 A / AA）。すべてオフラインです。名前、職業、出生地、年代、評価、分類で検索できるほか、出生図、四柱、紫微、七政の特徴でも絞り込めます。
- カードと一覧の 2 通りの表示。人物のページには、チャート、出生データ、略歴、親族、年表があります。**チャートとして保存**すれば、西洋占星術、四柱推命、紫微斗数など、どの技法でも続きを見られます。

#### 玄学史
- 二十四史や『太平広記』など著作権の切れた古籍をもとに、玄学にまつわる出来事、人物列伝、物語、術数の事典、天象の記録を収めています（出来事は数千件、天象の記録は 1 万件以上）。
- **玄学マップ**、王朝タイムライン、人物の関係図、星象大典、天象ミニ年表。王朝・術数・人物・史書ごとの閲覧と、全体の横断検索。記録に残る天象からチャートを作れます。各項目には古籍の原文が付きます。

#### 古典
- オフラインの書庫です。術数の古典 186 種、約 660 万字。1 種ごとに著者と時代、本文の完全さ、底本、電子テキストの出典を記しています。書棚と目録の 2 通りで見られ、読みかけの本は「続きを読む」に並びます。自分の本（EPUB / TXT）も加えられます。
- 閲覧画面では、巻と篇の 2 段の目次、割注と歌訣は原書どおりの組み方、縦書きへの切り替え、ページ番号からの影印底本の参照ができます。人名・書名・用語は自動で示されます。マーカー、注釈、ノート、書庫全体と 1 冊の中の検索にも対応します。
- **右側の「AI」欄**：読んでいる箇所についてその場で質問でき、モデルもその場で替えられます。引用には段落番号と出典（簡略 / GB/T 7714 / 学術脚注）が付き、気になった断語はそのまま「検証」に送れます。

#### 検証
- 古典や自分の断語を、「盤の条件」と「人生の結果」の組み合わせの命題にして、内蔵の著名人データベースか自分のチャートで確かめます。まず 60 人で判定基準を試し、それから全件を計算します。
- 結論は平易な文章で示し、リスク比と 95% 信頼区間、正確検定の p 値と基準、データの評価・性別・生まれた年代ごとのフォレストプロット、チャートから結論まで 1 行ずつ計算し直せる証拠チェーンを添えます。
- 最初の全件計算の前に命題をロックするので、結果を見てから基準を変えることはできません。その後の変更は新しい版として残ります。変更は取り消せ、削除した命題はゴミ箱に入ります。コマンドラインの `./horosa verify` も同じ仕組みです。

#### 3Dチャート
- ハウス、黄道、地平線、天体を同じ天球に表示します。「渾天儀」と「簡潔」の 2 通りの描き方があり、回す、時間を動かす、地上から見上げる、角度を測る、といった操作ができます。

#### 参考表と小さなツール
- 八卦類象、十二串宮、四柱推命の規則の 3 つの参考表。四柱からの逆引き、日付計算、地平座標、黄道・赤道座標、納音五行、電卓などの小さなツールは 1 つの一覧にまとめています。

### 技法をまたぐ機能

- **ローカル保存**：チャートと占断はパソコンの中に保存し、タグとメモを付けられます。占断には判断と結果を書き込めます。CSV と JSON の読み込み・書き出し、全体のバックアップと復元。次に開くと、前回の続きから始まります。
- **チャートの設定**：表示する天体とアスペクト、オーブ、盤面の表記は、ページ上部の「設定」で選べます。
- **コマンドパレットとショートカット**：⌘K で、すべてのページ、サブページ、主な機能を検索して移動できます。⌘/ でショートカットの一覧。システムのメニューも同じコマンド一覧を使っています。
- **ヘルプの手引き**：各ページ右上の「ヘルプ」で、その技法の手引きが開きます。まず使い方、次に根拠と計算方法を、設定項目ごとに説明しています。
- **読みやすく、押しやすく**：アイコンだけのボタンにも名前があり、盤面には文字による説明が、プラネタリウムには「天体リスト」があります。ページはキーボードだけでも操作できます。

---

<a id="ja-4"></a>

## 4. ダウンロードとインストール

公式サイト **[horosa.org](https://horosa.org/ja/)** に、すべての環境向けの版がそろっています。Mac 版は、下のインストーラを直接ダウンロードし、ほかの macOS パッケージと同じように開いてください。

**[⬇︎ Horosa-Installer-macos-arm64-offline.pkg](https://github.com/Horace-Maxwell/Horosa-MacOS/releases/download/v3.18.0/Horosa-Installer-macos-arm64-offline.pkg)**

次のような場合に向いています。

- Apple Silicon、macOS 12 以降の Mac
- 回線が遅い、または完全にオフラインの環境
- 初めてのインストール、またはインストーラをほかの人に渡したいとき
- ランタイムを追加でダウンロードせず、初回からすぐに使いたいとき

Python や Java を用意する必要はありません。ランタイムはパッケージに入っています。アップデートで入れ替わるのはプログラムと共有ランタイムだけで、保存したチャートと占断には触れません。

アプリ内アップデートは差分方式です。変わっていない部品はそのまま使い、通常は変わった部品だけをダウンロードします。

| ほかの環境 | |
| --- | --- |
| Windows 10 / 11 | [最新版](https://github.com/Horace-Maxwell/Horosa-Windows/releases/latest) |
| Linux（ベータ版） | [最新版](https://github.com/Horace-Maxwell/Horosa-Linux/releases/latest)：x64 と arm64、AppImage / deb / rpm |
| Apple Watch | [App Store](https://apps.apple.com/app/id6812405168)（中国本土では未配信） |

---

<a id="ja-5"></a>

## 5. ソースから Web 版を起動する

`.pkg` を使わず、ソースからローカルの Web 版として動かすこともできます。

- **起動**：リポジトリ直下の `Horosa_OneClick_Mac.command` をダブルクリックします。ビルド済みの成果物があれば、数秒でブラウザが開きます。初回はツールチェーンの準備とビルドを自動で行います（Mongo / Redis は任意で、既定では省略します。必要なら `HOROSA_SKIP_DB_SETUP=0` を設定してください）。
- **停止**：`Horosa_Stop_Mac.command` をダブルクリックします。すべてのポートのインスタンスを終了します。止めるのは Horosa と確認できたプロセスだけで、ほかのソフトウェアには触れません。
- **ZIP でダウンロードした場合**：GitHub の「Download ZIP」では実行権限が失われます。一度だけ `chmod +x horosa *.command tools/mac/*.command scripts/mac/*.sh` を実行してください。初回に Gatekeeper に止められたら、ファイルを右クリックして「開く」を選びます。`git clone` ならどちらも不要です。
- **ポートが使用中の場合**：18899 / 19999 / 18000 以降の空いているポートへ自動で移ります。
- 調整できる項目（ポート、ビルドの省略、ダウンロードのミラーなど）は [docs/WEB_LOCAL_LAUNCH.md](docs/WEB_LOCAL_LAUNCH.md) にまとめています。中国本土向けのミラー（TUNA / npmmirror）への切り替えも組み込み済みです。

---

<a id="mcp"></a>

## 5b. ヘッドレスモード・ターミナル・MCP・REST（アプリ不要、AI エージェントからすぐ使える）

記録の作成、チャートの計算、相性のデータ、流派ごとの択日、著名人データベース、玄学史など、Horosa の AI ツールはアプリを開かなくても使えます。

- **3 つのコマンド**（macOS のみ。初回の setup は 10〜20 分ほど、約 5 GB、ネット接続が必要）：`./horosa setup`（初回：ツールチェーンとビルド）→ `./horosa start`（ローカルの計算サービスとヘッドレス API サーバー）→ `./horosa doctor`（自己診断）。
- **AI に渡す**：このリポジトリを Claude Code で開くと、接続の確認が自動で出ます（直下の `.mcp.json` に `./horosa mcp` を登録済み）。Claude Desktop / Cursor / Codex などでは、リポジトリの `horosa`（引数 `mcp`）を MCP サーバーとして登録します。書き方は [docs/HEADLESS.md](docs/HEADLESS.md#交给-ai) を見てください。
- **ターミナル**：`./horosa tools` / `./horosa call <ツール> k=v …` / `./horosa records <名前>` …（デスクトップ版のターミナルコマンドと同じサブコマンド。`--json` で機械可読の出力）。
- **REST**：`./horosa start` のあと `http://127.0.0.1:<ポート>/api/v1`（OpenAPI はその場で生成。トークンはエンドポイントファイルにあります）。
- **モデルとデータ**：`./horosa ai add <種類>` で `run_analysis` 用のモデルを設定します（キーは画面に出さずに入力し、暗号化して保存。`HOROSA_AI_PROVIDER` などの環境変数だけで渡せば、ディスクに書き込みません）。`./horosa export` / `./horosa import` は、デスクトップ版の全体バックアップと互換です。
- **一括計算**：`./horosa batch cases.csv -t bazi,astrochart -o out.jsonl` は、全件を指定した技法ごとに計算し、1 件 1 行の JSONL と集計を出力します（中断後の再開、並列数の調整に対応。`--celebrities` で内蔵の約 59,000 件を使用）。`./horosa batch-pack` で実行環境をまとめれば、Linux サーバーでは Node + Python（+ JDK）だけで動きます。[docs/HEADLESS.md](docs/HEADLESS.md#批量验证一批命例--一组技法linux-服务器上也能跑) を参照。
- 使い方の全体、各クライアントの設定、困ったときの対処は [docs/HEADLESS.md](docs/HEADLESS.md) にあります。セルフテストは `./horosa selftest`（本物のツールと一時データフォルダを使い、ウインドウは開きません）。

---

<a id="ja-6"></a>

## 6. よくある質問

**デスクトップ版、公式サイト、ChatGPT プラグイン、Horosa Skill は何が違いますか？**
- **デスクトップ版**（このリポジトリ）：自分のパソコンに入れる完全版です。盤、古典、著名人データベース、プラネタリウムがすべて入っていて、チャート作成にネット接続は要りません。
- **公式サイト [horosa.org](https://horosa.org/ja/)**：各版の紹介、ダウンロード、サポートの入口です。サイト自体ではチャートを作れません。
- **[ChatGPT / Codex プラグイン](https://chatgpt.com/plugins/plugin_asdk_app_6aee791ab12481918a546e97d0d69a2b)**：会話の中でチャートを頼めます。オンラインで動く読み取り専用の計算ツールが 63 個、無料、登録不要。デスクトップ版とは別のプログラムで、保存したチャートは読めません。
- **[Horosa Skill](https://github.com/Horace-Maxwell/horosa-skill)**：Claude Code や Codex などのエージェント向けです。119 の技法を、自分のパソコンで動く MCP サーバーとコマンドラインにしたもので、オフラインで使えます。

**ネット接続は必要ですか？**<br />
チャート、未来予測、古典、著名人データベースはオフラインで使えます。通信するのは、AI 分析（ローカルモデルを除く）、アップデートの確認、同意したあとに読み込むオンライン地図だけです。

**料金はかかりますか？**<br />
かかりません。ソースコードは AGPL-3.0 で公開しています。AI 分析の費用は、自分で設定したモデルの提供元から請求されます。ローカルの Ollama なら費用はかかりません。

**計算は正確ですか？**<br />
惑星位置は NASA JPL と、旧暦と節気は香港天文台と照合し、結果を[精度報告](docs/ACCURACY_REPORT.md)（中国語）に載せています。流派によって計算が異なる点は、アプリの中で切り替えられます。

**日本語や英語の画面はありますか？**<br />
どちらもあります。ページ上部の「設定」で 日本語 か English を選びます。インストール時にも選べます。各ページ、盤面の表記、ヘルプの手引き、システムのメニュー、アプリのウインドウがまとめて切り替わります。古典の引用と歴史の記録は中国語の原文のままです。

**使うだけなら、リポジトリをクローンする必要がありますか？**<br />
ありません。最新リリースのオフライン `.pkg` をダウンロードしてください。

**Python や Java を自分で入れる必要がありますか？**<br />
ありません。必要なものはすべてオフラインインストーラに入っています。

**リリースにほかのファイルがあるのはなぜですか？**<br />
自動アップデート、インストーラ、公証、ランタイムの公開に使うものです。普通に使う場合に必要なのは、オフラインの `.pkg` だけです。

**アップデートでデータが消えることはありますか？**<br />
ありません。入れ替わるのはプログラムと共有ランタイムだけで、保存したチャートと占断は残ります。

**Intel の Mac に対応していますか？**<br />
今のところ対応していません。macOS 12 以降の Apple Silicon（`arm64`）だけです。

---

<a id="ja-7"></a>

## 7. ライセンスとサードパーティ

- **このプロジェクト**：[AGPL-3.0-only](LICENSE)。
- **法務とプライバシー**：利用規約、プライバシーポリシー、セキュリティ、ネットワーク、オープンソースに関する文書は [docs/legal](docs/legal/) にあります（中国語と英語）。
- **サードパーティ**：全リストとライセンス本文は [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) にあります。
  - 同梱の中国術数計算エンジン：一部の上流は MIT を宣言しています（ライセンス本文は対応する `Horosa-Web/vendor/*/LICENSE` に保存）。ライセンスの宣言がない上流は別に記載し、オープンソースとはみなしていません。
  - 天球の参照データ d3-celestial（BSD 3-Clause。星座線、IAU の境界、中国の三垣はこれをもとに作成）。
  - flatlib（改変版）。
  - Swiss Ephemeris（`pyswisseph`）。

---

<a id="ja-8"></a>

## 8. 謝辞

Horosa の源流を忘れるわけにはいきません。最初の Horosa は **鄭大哥** が一から作り、**荀爽-Herakleios** が設計に加わりました。二人が関連するアプリと Web 版を公開したおかげで、あとに続く人が研究し、学び、発展させられるようになりました。この macOS 版は、二人が築いた Horosa の体系、占術の進め方、公開して分かち合う精神の上に立ち、macOS での配布、ランタイムのパッケージ化、機能の統合、使い勝手の改良を続けています。

伝統的な術数の Python プロジェクトを長年公開している [kentang2017](https://github.com/kentang2017) に、特に感謝します。Horosa はその計算エンジンのいくつかを統合または改変しています。MIT を宣言している上流のライセンスは [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) と対応する同梱ディレクトリに残し、明確なオープンソース宣言が見つからないプロジェクトは、混同を避けるため別に記載しています。テスト、報告、修正を続け、Horosa をより充実したものにしてくださる皆さんにも感謝します。

---

<a id="ja-9"></a>

## 9. ドキュメントと入口

- **公式サイト：[horosa.org](https://horosa.org/ja/)**（各環境のダウンロード、ChatGPT プラグイン、サポート、プライバシーポリシー）
- 質問とフィードバック：[GitHub Discussions](https://github.com/Horace-Maxwell/Horosa-MacOS/discussions)
- 精度報告：[docs/ACCURACY_REPORT.md](docs/ACCURACY_REPORT.md)
- ヘッドレスモードと AI の接続：[docs/HEADLESS.md](docs/HEADLESS.md) · ソースから Web 版を起動：[docs/WEB_LOCAL_LAUNCH.md](docs/WEB_LOCAL_LAUNCH.md)
- 更新履歴：[UPGRADE_LOG.md](UPGRADE_LOG.md)
- インストーラとリリースの仕組み：[Horosa_Desktop_Installer/README.md](Horosa_Desktop_Installer/README.md)
- コミュニティ：[CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) · [SUPPORT.md](SUPPORT.md) · [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- 法務とプライバシー：[docs/legal](docs/legal/)（利用規約 · プライバシーポリシー · セキュリティ · ネットワーク · オープンソース）
- サードパーティのライセンス：[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
- アプリのソースコード：`Horosa-Web/`。フロントエンドは `astrostudyui`、バックエンドは `astrostudysrv` / `astropy`、同梱エンジンは `vendor`
- ほかの言語：[README.md](README.md)（中国語の入口）· [README_ZH.md](README_ZH.md)（簡体字中国語）· [README_ZH_HANT.md](README_ZH_HANT.md)（繁体字中国語）· [README_EN.md](README_EN.md)（英語）

---

<a id="ja-10"></a>

## 10. 作者のほかのプロジェクト

- **[Horosa Skill](https://github.com/Horace-Maxwell/horosa-skill)**：Horosa の計算エンジンを AI から直接呼び出すためのスキル
- **[Horosa の ChatGPT プラグインサービス](https://github.com/Horace-Maxwell/horosa-public-service)**：ChatGPT / Codex プラグインを支える計算サービスのソースコード
- **[Horosa Windows 版](https://github.com/Horace-Maxwell/Horosa-Windows)**：同じ機能の Windows デスクトップ版
- **[Horosa Linux 版（ベータ版）](https://github.com/Horace-Maxwell/Horosa-Linux)**：同じ機能の Linux デスクトップ版。現在はベータ版で、x64 と arm64 向けに AppImage、deb、rpm を用意
- **[Horosa Apple Watch 版](https://apps.apple.com/app/id6812405168)**：暦、四柱推命、大六壬、奇門遁甲、断易。すべて時計の中でオフライン計算し、iPhone は不要。App Store で無料配信（中国本土では未配信）
- **[Horosa 3D for Meta Quest](https://github.com/Horace-Maxwell/Horosa-3D)**：プラネタリウム、3Dチャート、プライマリー・ディレクション天球を Meta Quest ヘッドセットで。開くと天球の中心に立っています。計算はすべてヘッドセットの中で行い、オフラインで使えます。Meta Horizon Store で配信中
- **[Horosa モバイルアプリの Mac 版](https://github.com/Horace-Maxwell/Horosa-PhoneAPP-Mac)**：荀爽が公開した Horosa のスマートフォンアプリを Mac 向けに移植したもの。荀爽と開発チーム全員の貢献を、どうか忘れないでください
- **[FactPack](https://github.com/Horace-Maxwell/factpack)**：個人向けの毎日のニュース要約アシスタント
- **[UI-Studio](https://github.com/Horace-Maxwell/UI-Studio)**：調査から納品までの画面設計の全工程

---

## Star History

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=horace-maxwell/horosa-web-app-comprehensively-improved-macos&type=Date&theme=dark" />
  <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=horace-maxwell/horosa-web-app-comprehensively-improved-macos&type=Date" width="100%" />
</picture>

<sub>[star-history.com](https://star-history.com/#Horace-Maxwell/Horosa-MacOS&Date)</sub>
