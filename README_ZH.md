<div align="center">

**简体中文** · [繁體中文](README_ZH_HANT.md) · [English](README_EN.md) · [日本語](README_JA.md)

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/01-cover-hans-dark.webp"><img src="docs/assets/show/01-cover-hans-light.webp" alt="星阙 Horosa：中西术数，同一片天。26 门主技法，60 多个流派，离线排盘，免费开源" width="100%" /></picture>

# 星阙 Horosa

### 地表最强全能玄学术数 Mac 工作站

占星、八字、紫微、奇门、六壬、太乙、风水、择日等 26 门主技法，60 多个流派，离线排盘与推运，用你自己的模型做 AI 解读。免费，开源。<br />
*Western and Chinese divination arts in one desktop app: 26 techniques, over 60 schools, offline charts and timing, AI analysis with your own model*

[![License](https://img.shields.io/github/license/Horace-Maxwell/Horosa-MacOS?style=for-the-badge&color=9a7536)](LICENSE)
[![Release](https://img.shields.io/github/v/release/Horace-Maxwell/Horosa-MacOS?style=for-the-badge&label=release&color=15130f)](https://github.com/Horace-Maxwell/Horosa-MacOS/releases/latest)
[![Platform](https://img.shields.io/badge/macOS%2012%2B-Apple%20Silicon-15130f?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/Horace-Maxwell/Horosa-MacOS/releases/latest)
[![Installer downloads](https://img.shields.io/badge/installer%20downloads-5.5k-9a7536?style=for-the-badge)](https://github.com/Horace-Maxwell/Horosa-MacOS/releases)

[![Signed & Notarized](https://img.shields.io/badge/Developer%20ID-signed%20%26%20notarized-1f6feb?style=flat-square)](https://github.com/Horace-Maxwell/Horosa-MacOS/releases/latest)
[![Discussions](https://img.shields.io/github/discussions/Horace-Maxwell/Horosa-MacOS?style=flat-square&label=discussions)](https://github.com/Horace-Maxwell/Horosa-MacOS/discussions)
[![MCP](https://img.shields.io/badge/AI-MCP%20%C2%B7%20CLI%20%C2%B7%20REST-8a8270?style=flat-square)](#mcp)
[![Stars](https://img.shields.io/github/stars/Horace-Maxwell/Horosa-MacOS?style=flat-square)](https://github.com/Horace-Maxwell/Horosa-MacOS/stargazers)

**[🌐 官网 horosa.org](https://horosa.org/zh-hans/)** · **[⬇️ 下载安装包](https://github.com/Horace-Maxwell/Horosa-MacOS/releases/download/v3.18.0/Horosa-Installer-macos-arm64-offline.pkg)** · **[🖼 截图](#截图)** · **[📚 全功能清单](#三全功能清单)** · [🤖 交给 AI](#mcp) · [📜 所有版本](https://github.com/Horace-Maxwell/Horosa-MacOS/releases)

其他平台：[Windows](https://github.com/Horace-Maxwell/Horosa-Windows/releases/latest) · [Linux（测试版）](https://github.com/Horace-Maxwell/Horosa-Linux/releases/latest) · [Apple Watch](https://apps.apple.com/app/id6812405168) · [ChatGPT 插件](https://chatgpt.com/plugins/plugin_asdk_app_6aee791ab12481918a546e97d0d69a2b) · [Horosa Skill](https://github.com/Horace-Maxwell/horosa-skill)

</div>

---

## 速览

| | |
| --- | --- |
| **技法** | 26 门主技法，60 多个流派 |
| **推运** | 33 个推运页；主限法有 38 档时间换算 |
| **择日** | 十门，条件可以且、或、非，层层嵌套 |
| **塔罗** | 67 种牌阵，真随机抽牌 |
| **典籍** | 186 部术数古籍，约 660 万字，离线可读，全文检索 |
| **名人库** | 约 5.9 万张名人星盘，离线检索 |
| **精度** | 行星位置与 NASA JPL 的最大差 0.0034″（公元前 3002 年至公元 3000 年），见[精度报告](docs/ACCURACY_REPORT.md) |
| **AI** | 接你自己的模型；Claude、Cursor、Codex 等也能经 MCP 直接调用星阙 |
| **联网** | 排盘、推运、典籍、名人库都不用联网 |
| **界面** | 简体中文、繁體中文、English、日本語；亮暗两套 |
| **系统** | macOS 12+（Apple Silicon），离线 `.pkg` 安装包；另有 Windows 10/11、Linux（测试版）、Apple Watch |
| **在 AI 里用** | ChatGPT / Codex 插件：63 个工具，免费，不用注册，匿名只读；Horosa Skill：119 种技法，MCP / 命令行 |
| **许可** | 免费，AGPL-3.0 开源 |

**目录**：[截图](#截图) · [一、星阙是什么](#一星阙是什么) · [二、技术栈](#二技术栈) · [三、全功能清单](#三全功能清单) · [四、下载与安装](#四下载与安装) · [五、网页版一键启动](#五网页版一键启动从源码) · [无头模式 · 终端 · MCP · REST](#五之二无头模式--终端--mcp--rest不开-appai-拿到仓库即用) · [六、常见问题](#六常见问题) · [七、许可与第三方](#七许可与第三方) · [八、致谢](#八致谢) · [九、文档与入口](#九文档与入口) · [十、作者的其他项目](#十作者的其他项目)

---

## 截图

<!-- showcase -->
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/02-six-hans-dark.webp"><img src="docs/assets/show/02-six-hans-light.webp" alt="同一个时刻起六张盘：占星、七政四余、太乙神数、紫微斗数、奇门遁甲、大六壬" width="100%" /></picture>

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/03-astro-hans-dark.webp"><img src="docs/assets/show/03-astro-hans-light.webp" alt="占星：西方本命盘，回归与恒星黄道，流派一键切换" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/08-sanshi-hans-dark.webp"><img src="docs/assets/show/08-sanshi-hans-light.webp" alt="三式合一：太乙、奇门、六壬，同一输入，同一屏" width="100%" /></picture></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/05-bazi-hans-dark.webp"><img src="docs/assets/show/05-bazi-hans-light.webp" alt="八字：四柱命盘，大运、流年、流月、流日一层层联动" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/07-india-hans-dark.webp"><img src="docs/assets/show/07-india-hans-light.webp" alt="印度占星：北、南、东印三种盘式，D1 到 D60 分盘" width="100%" /></picture></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/04-ziwei-hans-dark.webp"><img src="docs/assets/show/04-ziwei-hans-light.webp" alt="紫微斗数：十二宫命盘与四化，分歧处都有开关" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/13-tarot-hans-dark.webp"><img src="docs/assets/show/13-tarot-hans-light.webp" alt="塔罗：67 种牌阵，真随机洗牌，当面翻开" width="100%" /></picture></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/06-guolao-hans-dark.webp"><img src="docs/assets/show/06-guolao-hans-light.webp" alt="七政四余：二十八宿度，本命与流年同在一张圆盘上" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/16-almanac-hans-dark.webp"><img src="docs/assets/show/16-almanac-hans-light.webp" alt="黄历：农历、节气、朔望、干支，按月翻看" width="100%" /></picture></td>
</tr>
</table>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/18-sphere-hans-dark.webp"><img src="docs/assets/show/18-sphere-hans-light.webp" alt="主限天球：主限法的弧画在天球上，可播放、可拖动" width="100%" /></picture>

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/17-directions-hans-dark.webp"><img src="docs/assets/show/17-directions-hans-light.webp" alt="主限法：38 档时间换算，15 种以上方位法，三种方向类型" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/21-acg-hans-dark.webp"><img src="docs/assets/show/21-acg-hans-light.webp" alt="占星地图：行星在世界各地的升、落、上中天、下中天线" width="100%" /></picture></td>
</tr>
</table>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/20-planetarium-hans-dark.webp"><img src="docs/assets/show/20-planetarium-hans-light.webp" alt="天文馆：按真实星历画出的夜空，中国星官与西方星座都在" width="100%" /></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/19-ball-hans-dark.webp"><img src="docs/assets/show/19-ball-hans-light.webp" alt="3D 星盘：十二宫、黄道、地平都在一个天球上，可以转着看" width="100%" /></picture>

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/09-qimen-hans-dark.webp"><img src="docs/assets/show/09-qimen-hans-light.webp" alt="奇门遁甲：九宫盘，置闰、拆补、茅山、无闰、阴盘，转盘与飞盘" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/11-taiyi-hans-dark.webp"><img src="docs/assets/show/11-taiyi-hans-light.webp" alt="太乙神数：圆盘，年、月、日、时、分五计" width="100%" /></picture></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/10-liuren-hans-dark.webp"><img src="docs/assets/show/10-liuren-hans-light.webp" alt="大六壬：天地盘、四课三传，64 课经" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/12-liuyao-hans-dark.webp"><img src="docs/assets/show/12-liuyao-hans-light.webp" alt="六爻：本卦与之卦，六亲、世应、六神逐爻排列" width="100%" /></picture></td>
</tr>
</table>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/15-zeri-hans-dark.webp"><img src="docs/assets/show/15-zeri-hans-light.webp" alt="择日：说出条件，替你找时辰；十门择日，条件可以且、或、非，层层嵌套" width="100%" /></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/14-fengshui-hans-dark.webp"><img src="docs/assets/show/14-fengshui-hans-light.webp" alt="风水：把坐向落到户型图上，八宅、玄空、三合、纳气各派各出一张盘" width="100%" /></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/22-classics-hans-dark.webp"><img src="docs/assets/show/22-classics-hans-light.webp" alt="典籍：186 部术数古籍，约 660 万字，离线可读，全库检索" width="100%" /></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/23-ai-hans-dark.webp"><img src="docs/assets/show/23-ai-hans-light.webp" alt="AI 分析：接你自己的模型，把算好的盘面数据一起交给它" width="100%" /></picture>

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/25-nav-hans-dark.webp"><img src="docs/assets/show/25-nav-hans-light.webp" alt="按 ⌘K 输入名字就到：技法、命盘、事盘、典籍，一处搜完" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/27-local-hans-dark.webp"><img src="docs/assets/show/27-local-hans-light.webp" alt="装在你自己的电脑上：离线排盘，数据在本机，AGPL-3.0 开源" width="100%" /></picture></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/24-langs-hans-dark.webp"><img src="docs/assets/show/24-langs-hans-light.webp" alt="四种界面语言：简体中文、繁体中文、English、日本語，亮暗两套" width="100%" /></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/show/26-precision-hans-dark.webp"><img src="docs/assets/show/26-precision-hans-light.webp" alt="精度：星历与 NASA JPL 的最大差 0.0034 角秒，公元前 3002 年到公元 3000 年" width="100%" /></picture></td>
</tr>
</table>
<!-- /showcase -->

<details>
<summary><b>更多页面截图</b></summary>
<br/>

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/hans/astrology-dark.webp"><img src="docs/assets/screenshots/hans/astrology-light.webp" alt="占星（西方本命盘）" /></picture><br/><sub><b>占星（西方本命盘）</b>：左栏填时间地点、选流派预设，中栏星盘，右栏是信息、相位、行星、古典、可能性、格局等页；格局一页列出命主星、互容与接纳。</sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/hans/bazi-dark.webp"><img src="docs/assets/screenshots/hans/bazi-light.webp" alt="八字" /></picture><br/><sub><b>八字</b>：简盘、细盘、古法盘三种画法，十神、藏干、神煞、五行力量、格局用神；大运、流年、流月、流日逐层联动。</sub></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/hans/ziwei-dark.webp"><img src="docs/assets/screenshots/hans/ziwei-light.webp" alt="紫微斗数" /></picture><br/><sub><b>紫微斗数</b>：十二宫命盘与四化飞线；右栏有命盘资料、运限、格局、资料参考四页。</sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/hans/vedic-dark.webp"><img src="docs/assets/screenshots/hans/vedic-light.webp" alt="印度占星" /></picture><br/><sub><b>印度占星</b>：南印、北印、东印盘式，D1 到 D60 分盘，Vimshottari 等大运一级一级展开；右栏有分盘、大运、八分、KP 等页。</sub></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/hans/directions-dark.webp"><img src="docs/assets/screenshots/hans/directions-light.webp" alt="星运 · 主限法" /></picture><br/><sub><b>星运 · 主限法</b>：方法、弧法、宫制、时间换算、顺逆排成一排，逐条列出推运的年龄与日期；右侧一列直达其余推运页。</sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/hans/planetarium-dark.webp"><img src="docs/assets/screenshots/hans/planetarium-light.webp" alt="天文馆" /></picture><br/><sub><b>天文馆</b>：站在地上看，或从外面看整个天球；写着黄赤交角与恒星时，点天体读坐标与出没、中天时刻。</sub></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/hans/sanshi-dark.webp"><img src="docs/assets/screenshots/hans/sanshi-light.webp" alt="三式合一" /></picture><br/><sub><b>三式合一</b>：太乙、六壬、遁甲同屏：四课三传嵌在九宫盘中宫，右栏分概览、太乙、六壬、遁甲、紫微四化。</sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/hans/qimen-dark.webp"><img src="docs/assets/screenshots/hans/qimen-light.webp" alt="奇门遁甲" /></picture><br/><sub><b>奇门遁甲</b>：时家转盘置闰；九宫写着星、门、神、干，击刑、入墓、门迫、空亡、驿马标在盘上；右栏分概览、神煞、八宫、化解、用神。</sub></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/hans/liuren-dark.webp"><img src="docs/assets/screenshots/hans/liuren-light.webp" alt="大六壬" /></picture><br/><sub><b>大六壬</b>：天地盘、四课三传与十二天将；右栏有格局、毕法、参考、占断等页。</sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/hans/liuyao-dark.webp"><img src="docs/assets/screenshots/hans/liuyao-light.webp" alt="六爻" /></picture><br/><sub><b>六爻</b>：本卦、之卦与伏神，世应、六亲、六神逐爻排列；右栏有装卦、断诀、占类、卦辞等页。</sub></td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/hans/classics-dark.webp"><img src="docs/assets/screenshots/hans/classics-light.webp" alt="典籍" /></picture><br/><sub><b>典籍</b>：186 部术数古籍的离线书库，按门类浏览，每部写明朝代、作者、完整程度与底本；按书名或正文检索。</sub></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/hans/almanac-dark.webp"><img src="docs/assets/screenshots/hans/almanac-light.webp" alt="黄历" /></picture><br/><sub><b>黄历</b>：月历上标农历、节气与日干支；另有老黄历、通书择日、日子馆三页。</sub></td>
</tr>
</table>

<div align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshots/hans/navigation-dark.webp"><img src="docs/assets/screenshots/hans/navigation-light.webp" alt="导航弹层" width="900" /></picture>
<p><em>导航弹层：命盘与推运、易与三式、工具工作台三组，可以搜索，也列出最近使用的页。</em></p>
</div>

</details>

---

## 一、星阙是什么

星阙 Horosa 是一套桌面端玄学工作站，把中西术数放进同一个原生 macOS 应用里：西方占星（本命、推运、合盘），中国术数（八字、紫微、七政四余、奇门、六壬、太乙、六爻、风水、择日、数算），以及印度占星、希腊化与巴比伦占星、汉堡学派量化盘、塔罗、地占等。盘排好以后，可以接上你自己的大语言模型来解读。

目标是：**不再在十几个单一用途的网页排盘器之间来回切换，也不用手工拼装底层的 Python / Java / 星历运行时**。下载一个签名、公证、离线的安装包，打开就能用。

本仓承担 macOS 这一侧的交付：应用源码、共享运行时、Tauri 桌面外壳，以及把这一切打成单个 `.pkg` 的发布链路。各版本的介绍、下载与支持都在官网 **[horosa.org](https://horosa.org/zh-hans/)**。

- **当前版本**：3.18.0（运行时 `3.18.0-runtime1`）
- **平台**：仅 macOS 12+ / Apple Silicon（`arm64`）
- **界面**：简体中文 / 繁体中文 / English / 日本語
- **许可**：AGPL-3.0-only

### 界面语言

星阙有简体中文、繁体中文、English、日本語四种界面，在页头「设置」里切换，立刻生效，重开沿用。

- **安装时就能选**：安装器「安装类型」一步可选 English、简体中文、繁體中文或日本語，装好后第一次打开就是这种语言（更新安装默认保持原来的设置）。安装器自己的页面按系统语言显示。
- **整套都换**：按钮、说明、盘面标注、右栏各页、帮助手册，连同系统菜单栏、系统对话框、启动窗口、偏好设置和诊断中心。
- **用各语言自己的行话**：英文照本行英文专著与学术译法（如奇门、太乙的八门作 Gate，六壬四课作 Four Prognostications），日文用日本从业者的说法（四柱推命、断易、ホロスコープ）和日本字形，繁体用繁体读者的软件用语；同一个词在同一门术数里只有一个译名，帮助手册附中英术语对照。
- **原文不译**：古籍引文、历史条目与人名照原文显示，名家印章保留汉字。
- **每种语言单独排版**：标签列、页签与盘面文字按各自的长度排过，不折行断词、不溢出，来回切换不留痕。
- **文件也通用**：导出的表格与档案换一种界面语言、换一套系统、被表格软件另存之后，照样导得回来。

---

## 二、技术栈

| 层 | 技术 | 说明 |
| --- | --- | --- |
| 桌面壳 | **Tauri 2（Rust）** | 原生外壳：生命周期 / 窗口 / 运行时引导 / 应用内更新 / 缩放持久化；Developer ID 签名 + Apple 公证；离线运行时随包交付 |
| 前端 | **React 17 + UMI 3 + TypeScript / JS**，Ant Design | D3 绘盘、Three.js 与自写 WebGL2 三维、Plotly 星体地图、Monaco 编辑 AI 导出模板 |
| 后端（业务） | **Java 17 / Spring Boot 2.7**（多模块 Maven） | 承载占星与中国术数核心服务；监听 `:9999`（前端请求体 RSA 加密），重计算转发 Python |
| 后端（计算） | **Python 3.11+**（桌面包内置 3.12） | 封装 Swiss Ephemeris（`pyswisseph`）+ flatlib（改写版）+ 随仓附带的传统术数计算引擎；CherryPy REST `:8899` |

**端口约定**：前端 ↔ Java `:9999`（RSA 加密信封）；Java ↔ Python `:8899`；前端静态端口动态分配（多实例不撞）。

### 架构图

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture-runtime-zh-dark.png">
  <img alt="星阙 Horosa 运行时架构：原生外壳托管界面；界面经本机 Java 业务后端（:9999，RSA 加密）与 Python 计算引擎（:8899）排盘；外部智能体经 MCP / REST 接入；更新从 GitHub Releases 按部件下载" src="docs/assets/architecture-runtime-zh-light.png" width="100%">
</picture>

- **本机运行**：原生外壳（Rust / Tauri 2）启动随安装包附带的 Java 业务后端和 Python 计算引擎，界面跑在外壳的 WebView 里。界面的请求经 RSA 加密发给 `:9999`，重计算再转给 `:8899`；奇门、太乙、金口诀等术数引擎由界面直连 `:8899`。星历、典籍书库等数据随安装包附带，排盘与推运不用联网。
- **AI 分析**：经业务后端转发给你配置的模型接口（Anthropic / OpenAI / Gemini / Ollama 等），密钥加密存在本机。
- **外部智能体**：在 AI 分析里开启「外部智能体连接」后，Claude、Cursor、Codex 等可经外壳的 MCP / REST 接口调用星阙的工具；不开 App 时用仓库里的 `./horosa`（见下文「无头模式」）。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture-pipeline-zh-dark.png">
  <img alt="星阙 Horosa 从源码到更新：前端、业务后端、计算引擎三块源码过发布自检，打成签名公证的安装包和 8 个增量部件，发到 GitHub Releases；App 内更新只下载变了的部件，校验、暂存后原子替换" src="docs/assets/architecture-pipeline-zh-light.png" width="100%">
</picture>

- **从源码到更新**：三块源码先过发布自检（测试 + 预检闸门），再打成签名、公证的 `.pkg` 安装包和 8 个按内容哈希（SHA-256）区分的增量部件，一起发到 GitHub Releases。App 内更新只下载哈希变了的部件，校验、暂存后原子替换；任何一步失败，已装的版本原封不动，自动改走完整更新。

两张图由 [`docs/assets/src/architecture.py`](docs/assets/src/architecture.py) 生成（简繁英日、明暗各一版，生成前自带版面检查），改了重跑即可。

---

## 三、全功能清单

导航把所有模块归为三组：**命**（命盘与推运）、**卜**（易与三式）、**工具**。模块名与应用内页签一一对应。

### 命 · 命盘与推运

读本命、沿时间推开、再带进第二个人，用的是同一张命盘；底栏「同盘看」拿它直接换一门技法看。

#### 占星（西方本命盘）
- 左栏填时间地点、换黄道和宫制，中栏是星盘，右栏分八页：信息、相位、行星（含希腊点 Lots）、古典、可能性、格局、埃及、细节。
- **流派预设**：Brennan（默认）/ Valens / Ptolemy / Dykes / Houlding / Zoller。选一档，黄道、宫制、界系、三分、福点昼夜反转、相位容许度一次换好；之后还能逐项改。
- **黄道**：回归，以及印度主流、真星定标、西占恒星、银道银心、巴比伦与历元等多种恒星黄道，也可以自填历元与岁差。
- **宫制**：整宫、Alcabitius（默认）、Placidus、Koch、Porphyry、Regiomontanus、Campanus、Equal、Meridian、Sunshine、Pullen SD / SR、APC、福点整宫等。
- **界系**：埃及（默认）/ 托勒密（两种传本）/ 迦勒底 / 自己编的界表。**三分**：Dorothean（默认）/ Ptolemaic / Ptolemaic 水象异说。
- **古典**：昼夜区分（sect）、出界（out-of-bounds）、喜乐宫（joy）、宗派（hayz）、野逸、月站、Thema Mundi、衍生宫、显赫度（eminence）、klimata。
- **3D 星盘**与平面盘同一份数据；**占星地图**（ACG）可在平面图或地球仪上看各行星的升、落、中天、天底线，点一个地方就写出那里离哪几条线最近。

#### 星运（33 个推运页）
- **主限法（Primary Directions）**
  - **方位法**：Ptolemy（半弧比例，默认）/ Alcabitius / Meridian / Porphyry / Equal（黄道）/ Equal（时圈）/ Placidus / Regiomontanus / Campanus / Topocentric / Morinus / Horizontal / Koch / Along-Ecliptic / Edmund Jones 等，均按几何定义实现；两种写法结果确有不同的方法，分「（改进）」（严格球面几何，默认）与「（经典）」（传统程序的写法）两项。
  - **方向类型**：In Zodiaco（黄道，默认）/ In Mundo（世俗，各方位法按自身世俗位置定义，含世俗子午 / 地平平行与急动平行）/ Field Plane（场平面）。
  - **取点与方向设置**：相位侧、忽略应星 / 迫星黄纬、传统逆向、月亮视差、真位置、相位点黄纬（五档）、日期年长、恒星迫星；当前组合下不起作用的设置置灰并说明原因。
  - **向运方向**：顺向 Direct / 逆向 Converse / 顺逆合展；**迫星**：映点迫星（antiscia）/ 界限迫星（terms）。
  - **时间换算（time keys，38 档）**：Ptolemy（默认）、Naibod、Cardano、Umar、Wöllner、Plantiko、真太阳弧、Simmonite、Kepler、Brahe、上升弧 / 垂直弧计时等，逐档按定义实现，其中「（经典）」是传统写法。
  - **主限天球**：弧画在天球上，可以播放、拖动，推运法与时间换算就在天球旁边换；**主限法盘**把推到那一刻的盘画出来。
- **推运与返照**：推运（二次推运）、恒星推运、赤纬推运、月相推运、太阳弧、行星弧、太阳返照、月亮返照、多重回归、回归轴、流年法、星历。
- **时主与分期**：法达星限（Firdaria）、小限法（Profections）、周日小限（Jay，赤经中天每年 +30°）、十年大运（Decennials）、黄道星释（Zodiacal Releasing）、行星年龄、129 年系统、Balbillus、三分主星、数字相位、时主轮转、产前朔望、年龄推进点、界推运（Distributions）。
- **其他向运**：波斯向运、演进推运（Néroman，对数时标）、Bezza 推运图（真太阳弧下的世俗推进与接触）、双黄道（Michon，回归 / 恒星黄道叠合与五族）。

#### 八字（四柱）
- 简盘、细盘、古法盘三种画法；十神、藏干、纳音、五行力量，鼠标停在盘上的字上就有白话解释。
- **断命流派**：传统综合（默认）/ 扶抑 / 格局 / 调候 / 病药 / 通关 / 盲派 / 纳音古法。换流派只换着眼点，四柱不变。
- **解读**：命宫数法、五行旺衰、格局（正格 / 变格 / 杂格）、各派用神、月律分野、神煞、虚岁 / 周岁、盲派结构、纳音古法盘。
- **推运**：大运 / 流年 / 流月 / 流日 / 流时 / 小运逐层联动，神煞随所选运限更新。
- **口径选项**：时间算法（真太阳时 / 平太阳时 / 直接时间）、晚子时、命宫起法（含星命式「逢酉安身」）、节气（不调整 / 按纬度调整）、交节比较（按换算后的出生时刻 / 按出生的绝对时刻）、禄刃定格、卦释配卦。

#### 紫微（紫微斗数）
- 十二宫本命盘；天盘、地盘、人盘；格局附断语、出处与破格条件；长生十二神一层可开可关。
- **流派预设**：三合派（默认）/ 飞星派 / 中州派 / 钦天派 / 全书派 / 河洛派 / 紫云派 / 沈氏派 / 透派 / 占验派。**四化用表**：通用·飞星（默认）/ 中州派 / 全书系 / 北派，也可以自己填一张。
- **分歧点开关**：大限跨度、天马基准、星集、天伤天使（固定 / 阴阳互换）、闰月、晚子时（含照《紫微斗数全书》一档）、定年界线、火铃（三合 / 南派）、空劫命名。
- 切到地盘 / 人盘时，命主可固定取天盘命主（默认），或随所看的盘重取。
- **运限**：大限 / 流年（含小限）/ 流月 / 流日 / 流时，四化最多叠三层。

#### 七政（七政四余 / 果老星宗）
- 日月五星加罗睺、计都、紫炁、月孛，落在二十八宿与十二宫；本命和流年画在同一张圆盘上，也可以只看本命（方盘或圆盘）。
- **流派预设**：琴堂五星 / 果老星宗 / 天官 / 弧角天星。**宿度制**：黄道、赤道两路，距星实测、古历宿度、恒星制都有。
- 庙旺陷落、化曜、虚实、格局、相位、罗计真平交点、月孛真平远地点；报时星按真太阳时 / 平太阳时 / 钟表时。
- **行限**：古度限度法、洞微大限、童限、小限、月限；出生神煞与流年神煞。
- 可以直接在盘上挑天星择日的时刻；另有「坚七政」一套排盘，附古籍断语与逐日打分。

#### 印占（印度占星）
- 北印 / 南印 / 东印盘式，顺逆时针可换；宫制与恒星黄道各家可选；全吉盘、三旗盘、多张分盘并列。
- **分盘（Vargas）**：D1 Rashi 到 D60。
- **大运（Dasha）**：Vimshottari（默认，120 年）、Yogini（36 年）、Ashtottari（108 年）、Tribhagi、Tara、Chara、Kalachakra、Naisargika 等，一级一级往下展开。
- Yoga 判定、27 Nakshatra、Shadbala、Ashtakavarga、Vimsopaka、KP（Placidus 宫制与细分）、Tajika 年度盘、Argala、Gochara 行运、Muhurta / Choghadia 择时、问事、校时、Jaimini 与 Nadi。

#### 辅盘
- **量化盘（汉堡学派）**：四派（原始汉堡 / 纯净派 / 美国对称 / 宇宙生物学）；中点盘、90° 拨盘（盘基可换）、图形星历、六宫框；中点树、中点相位、赤经 / 赤纬中点、公式求解与聚焦因子、超海王星虚星（TNP）、叠次限推运、校时、宇宙图。
- **分割与谐波**：十三分盘、十二分盘、调波盘（N 次）、龙盘（Draconic）、变换盘（日升盘、叠置盘、映点盘等）、黄道制（十三星座、十四星座等不等分法）。
- **看地方**：占星地图、重置盘。
- **问事与择时**：占星骰子、卜卦盘（含经典主流、文艺复兴、希腊化、中世纪、现代心理等流派）、择日盘（逐时择优、往后十四天比一遍）、世俗盘。
- **巴比伦**：个人星盘、数理星历、微黄道、天象预兆、吉日历等。

#### 合盘
- 比较盘（双向相位 / 映点 / 中点）、组合盘（中点合成）、影响盘（对方的星落在我的哪一宫）、时空中点盘（Davison）、马克斯盘、关系量化评分、八重合（Ashtakoota，印度合婚配分）。

#### 数算
- 邵子神数 / 铁板神数（扣入法 + 大运）/ 鬼谷分定经（两头钳）/ 北极神数 / 南极神数 / 蠢子数 / 邵子参评数（金锁银匙）/ 河洛理数（先后天卦 + 爻辞）/ 神数正传（起数每一步都写在盘上）。
- 条文库可以翻、可以搜；邵子、铁板、北极、蠢子可用已知的事「考刻」，反过来核对出生的刻。

#### 其他（命）
- **策天飞星**（书法 / 原法两路）、**演禽**（万化仙禽：三宫 / 星禽 / 吞啖）、**一掌经**。
- **东亚**：藏历与藏占、蒙古、算命学、九星气学、洛书流年、五运六气、易卦星盘。
- **诸方**：玛雅历、十三月亮历、人类图、灵名字母。
- **姓名**：熊崎式五格、三才、八十一数理；几个名字排成一张表比，或先定笔画再挑字起名。

### 卜 · 易与三式

凡是靠随机起的课、抽的牌、掷的骰子，都取系统的真随机数；每一课都能存成事盘，以后记断语、回填结果。

#### 三式（合一）
- 太乙、奇门、六壬用同一个时刻、同一处输入，排在一张盘上，外圈再配当时的星盘；与三门各自的页同输入同结果。
- 右栏：概览 / 太乙 / 六壬 / 遁甲 / 紫微四化。三家各自的流派选项在这里也都能改。

#### 遁甲（奇门遁甲）
- **排盘**：时家 / 刻家 / 日家 / 月家 / 年家，以及古籍金函系日家。**起局**：置闰 / 拆补 / 茅山 / 无闰 / 阴盘报数 / 阴盘时间起局。**盘式**：转盘 / 飞盘 / 飞转。
- 击刑、入墓、门迫、空亡、驿马标在盘上；暗干、建星可以叠出来。
- 右栏：概览 / 神煞 / 八宫 / 化解 / 用神（按所问的事取用神）。

#### 六壬（大六壬）
- 天地盘、四课三传、十二天将，64 课经（课体）；起课除正时正将外，另有年命、演数、报数等多种起法。
- 贵人五种体系、换将三种、昼夜三种分法，涉害怎么取也可以选。
- 大格、小局、毕法一百条（写明命中与依据）、占断（按所问的事列出宜见与忌见）、取象，以及七政四余子页。

#### 六爻
- 同一卦可以看「六爻」盘，也可以看「梅花」盘（体用、互变、外应、类象），不用重起。
- **流派预设**：通用（卜筮正宗口径，默认）/ 增删卜易·野鹤 / 易隐 / 邵伟华新派 / 盲派 / 断易天机，也可以自定。
- **起卦**：时间、摇卦、蓍草、数字、铜钱、米卦、掷骰、字画、声音、方位、外应，或照着已有的卦录入。
- 断卦设置：占类 / 月破 / 土长生 / 变爻范围 / 卦身 / 飞伏 / 变卦装法 / 神煞 / 六神 / 年界线；本 / 互 / 之 / 错 / 综卦。

#### 太乙（太乙神数）
- 年计 / 月计 / 日计 / 时计 / 分计与太乙命法；古法公式照《太乙统宗宝鉴》《太乙金镜式经》《太乙淘金歌》《太乙局》四家可选。
- 主算、客算、定算，格局与胜负，分野，诸神之算；盘上落宫高亮、格局连线，点一格看说明。
- 计神方向、文昌重留、间辰加一等取法分歧都有开关；命法有大小限运。

#### 分至（节气盘）
- 一年二十四节气的交节时刻与四柱；春分、夏至、秋分、冬至四刻各起星盘、宿盘、3D 盘，回归或恒星黄道。

#### 风水
- 一套房子的坐向、入宅年、命主只填一次，各派轮着看：
  - **户型图**：纳气盘法、八卦阳宅法，把门、窗、灶、床标在自家户型图上。
  - **宅与命**：八宅大游年、命理派、阳宅判断、改造化煞。
  - **玄空**：玄空飞星（含替卦兼向、城门、七星打劫、流月）、玄空六法、大玄空、玄空大卦、紫白飞星。
  - **水法**：三合水法、水龙平洋、辅星水法、净阴净阳、乾坤国宝、金锁玉关。
  - **罗经、形势与择日**：综合罗经、形势峦头、动土入宅择日。
- 一套房子可以存成事盘，也能交给 AI；盘面可存成图片，整份判断可存成图片、打印或存成 PDF。

#### 塔罗
- **牌组**：韦特、BOTA、托特、金色黎明、马赛、维尔特、埃及式、埃特拉、佛罗伦萨 Minchiate、维斯康蒂、扑克、雷诺曼、基帕、西比拉。
- **67 种牌阵**；洗牌真随机，也可以自己从摊开的牌里挑、把手边实体牌逐张录入，或按出生信息抽。
- **读法**：逆位与尊位、是或否、多久、精华牌、生命牌与流年牌、计数，以及托特与金色黎明的「开钥」；今日牌自成一页。

#### 其他（卜）
- **宿盘**（28 / 27 宿、宿主、纳音）、**统摄法**（四象映八卦）、**皇极经世**、**皇极轨策**、**五兆**、**太玄**（《太玄经》八十一首揲筮）、**荆诀**、**神易数**。
- **飞宫小奇门**、**小成图**（大衍筮法）、**小六壬**（掌诀）、**灵棋经**（十二枚棋子一掷）。
- **灵签**：关帝灵签、江东王、洪恩真君、注生堂四种签谱；摇签、掷筊，也可以按签号查在庙里求到的签。
- **金口诀**：贵人、月将、盘式各有流派；五动三动、格局、四位生克、用神、神煞、应期、地分、空亡、纳音。
- **地占**：十六图形的盾牌盘与十二宫盘，判官、调和者、见证；古典定局、行星共鸣、阿拉伯沙占、印度骰占、Sikidy、Hakata 等流派；随机、时间、报数或手工种子起卦。

### 工具 · 工作台

#### AI 分析
- **接你自己的模型**：OpenAI / DeepSeek / Anthropic / Gemini / OpenRouter / Ollama（本地）/ Moonshot（Kimi）/ 智谱 / 硅基流动 / Groq / xAI / 自定义 OpenAI 兼容接口；密钥加密存在本机。思考档从关闭到最大，按各家接口对应；能看图的模型自动识别。
- **以盘面为准**：选一张存过的命盘或事盘，勾上要用的技法，算好的盘面数据随问题一起交给模型。
- 流式对话、随时停止、历史记录；斜杠命令，@ 引用另一张盘；几个模型同题对比；审阅已有的回答；模板；资料库（分块、向量检索、关键词与向量重排）。
- **AI 照你的话操作当前页**（开着行动能力时）：翻页、换选项、起一课；会换掉当前内容的，按你定的审批档先问。删除、恢复、密钥、授权、导入导出、装更新只有你本人能点。
- 对话可以导出成 Markdown、JSON、Word。

#### AI 导出（一份排好版的报告）
- 把当前这张盘写成报告：Markdown、纯文字、Word、PDF 四种格式，内容相同，用你现在的界面语言书写。
- 复制默认「精选」，存成文件默认「完整」，也可以「自定义」要哪几段。
- 盘面本身另可导出成一个网页文件：离线能开，盘上的字点按就有说明。

#### 天文馆
- 自写 WebGL2 引擎的星空，按真实星历走。**只讲天文**：不掺占星的断语。
- 日月行星（月亮按当时的圆缺画，土星带环）、木星与土星的卫星、哈雷等周期彗星；双击一颗，直接飞到它面前，放大能看清月面与行星表面，附月面与行星地名。
- 中国星官（二十八宿、三垣、北斗、银河）与西方 88 星座、IAU 边界、星名；坐标网格有地平、赤道、黄道、宿度、银道；岁差圈、日行迹、行星轨迹与月亮交点。
- 「今夜」列出当晚能看的行星、星云星系、日月食与流星雨；从地上看，或从外面看整个天球；星等可调；点天体读坐标、量角距，查升落与中天时刻（含大气折射）。

#### 黄历
- **农历**（节气、朔望、干支，推得到公元前）、**老黄历**（建除、黄黑道、值宿、吉神凶煞、宜忌、时辰）、**通书择日**（几家古法并列）、**日子馆**（按当事人的生辰给一年的日子打分排序）。

#### 择日
- 十门各有整页：天星、奇门、黄历、八字、太乙、紫微、六壬、三式、七政、印占。
- 条件可以且、或、非，层层嵌套，方案可以存；结果列成表，指到哪一行，旁边就是那一刻的盘，起止时刻精确到秒。

#### 数据库
- 约 5.9 万张名人星盘（出生资料评级 A / AA），全程离线：按姓名、职业、出生地、年代、评级、分类检索，也可以按星盘、四柱、紫微、七政的条件筛人。
- 卡片与列表两种看法；点开一位，有盘、出生资料、生平、亲属与大事年表；**一键存为命盘**，在占星 / 八字 / 紫微等任意技法页接着看。

#### 玄学史
- 以二十四史、太平广记等公有古籍为底：玄学事件、人物列传、故事、术数词条与天象记录（数千条玄学事件，上万条星象记录）。
- **玄学地图**、朝代时间轴、人物关系图、星象大典与天象微年表，按朝代 / 术数 / 人物 / 史书检索，一次搜遍全库；历史上的天象可以带去起盘，古籍原文附在条目里。

#### 典籍
- 离线古籍书库：186 部术数典籍，约 660 万字，每部写明作者与时代、完整程度、底本与数字文本来源。书架与书目两种看法，读过的书排在「接着读」；也能放进自己的书（EPUB / TXT）。
- 阅读器：卷、篇两级目录，双行小注与歌诀照原书排，可换竖排，页码点一下即对照影印底本；人名、书名、术语自动标出；划线、批注与笔记，全库与书内检索。
- **右侧「AI」一栏**：读到哪里问到哪里，当场换模型；原文引用附段号与出处（简短 / GB/T 7714 / 学术脚注）；读到的断语可以直接送去「验证」。

#### 验证
- 把一句断语（来自典籍或你自己）写成命题：盘面条件 × 生平结果，拿内置名人库或你自己的命盘实测。先试 60 人看判据准不准，再跑全量。
- 结论用白话写明，附风险比与 95% 区间、精确检验的 p 值与门槛、按资料等级 / 性别 / 出生年代分组的森林图，以及从起盘到裁决一步一行、可照着复算的证据链。
- 第一次完整运行前锁定命题（先定判据、再看结果），之后的改动另存新版并留档；可撤销，删除进回收站。命令行 `./horosa verify` 是同一套。

#### 3D 星盘
- 宫位、黄道、地平与星体在同一个天球上，「浑天仪」与「简洁」两种画法；可以转、拨时间、抬头看、量角。

#### 辅助与小工具
- 八卦类象、十二串宫、八字规则三张参考表；八字反查、日期计算、地平坐标、黄赤坐标、纳音五行与计算器等小工具合成一张目录。

### 跨技法能力

- **本地储存**：命盘与事盘存在本机，可加标签与批注；事盘能记断语、回填结果。CSV 与 JSON 导入导出、整包备份与恢复；重开接着上次的样子。
- **星盘设置**：显示哪些星体、哪些相位、容许度多大、盘上标注什么，都在页头「设置」里选。
- **命令面板与快捷键**：⌘K 打开命令面板，每个页面、子页和主要功能都能搜到、回车就去；⌘/ 看快捷键一览。系统菜单与命令面板用同一张命令表。
- **帮助手册**：每一页右上角「帮助」打开这一门的手册，先讲怎么用，再讲依据与算法，每个选项都写到。
- **看得清、点得准**：只显图标的按钮都有名字，盘面与画布有文字说明，天文馆有「天体清单」；页面可以只用键盘操作。

---

## 四、下载与安装

从官网 **[horosa.org](https://horosa.org/zh-hans/)** 进，能看到各平台的版本；Mac 版也可以直接点下面的安装包，像任何 macOS 软件一样安装、打开即可。

**[⬇︎ Horosa-Installer-macos-arm64-offline.pkg](https://github.com/Horace-Maxwell/Horosa-MacOS/releases/download/v3.18.0/Horosa-Installer-macos-arm64-offline.pkg)**

适合场景：

- Apple Silicon、macOS 12 及以上
- 弱网或完全离线的环境
- 第一次安装，或者要把安装包转发给别人
- 希望首次打开就能用，不再额外联网拉运行时

无需自备 Python 或 Java，运行时已随包交付。更新只替换程序与共享运行时，不会动你已经保存的命盘与事盘。

应用内更新为增量更新：未改变的部件直接复用，一次典型升级只下载真正变化的那几个部件。

| 其他平台 | |
| --- | --- |
| Windows 10 / 11 | [最新版](https://github.com/Horace-Maxwell/Horosa-Windows/releases/latest) |
| Linux（测试版） | [最新版](https://github.com/Horace-Maxwell/Horosa-Linux/releases/latest)：x64 与 arm64，AppImage / deb / rpm |
| Apple Watch | [App Store](https://apps.apple.com/app/id6812405168)（中国大陆区暂未上架） |

---

## 五、网页版一键启动（从源码）

不装 .pkg，直接从源码把星阙跑成本地网页版：

- **启动**：双击仓库根目录的 `Horosa_OneClick_Mac.command`。有现成构建产物，几秒即开浏览器；首次运行自动补齐工具链并构建（Mongo / Redis 对本产品是可选依赖，默认跳过；需要时 `HOROSA_SKIP_DB_SETUP=0` 开启）。
- **停止**：双击 `Horosa_Stop_Mac.command`（回收全部端口实例，只停带本产品指纹的进程，不碰其他软件）。
- **用 ZIP 下载的注意**：GitHub「Download ZIP」会丢脚本执行位，先执行一次 `chmod +x horosa *.command tools/mac/*.command scripts/mac/*.sh`；首次双击若被 Gatekeeper 拦截，右键该文件 → 打开。`git clone` 获取则两者皆免。
- **端口被占**：自动换用 18899 / 19999 / 18000 起的空闲口，无需手动处理。
- 全部可调项（端口、跳过构建、下载镜像等）见 [docs/WEB_LOCAL_LAUNCH.md](docs/WEB_LOCAL_LAUNCH.md)；大陆网络已内置 TUNA / npmmirror 镜像回退。

---

<a id="mcp"></a>

## 五之二、无头模式 · 终端 · MCP · REST（不开 App，AI 拿到仓库即用）

星阙的全部 AI 工具（建档、起盘、合盘取数、各流派择日、名人库、玄学史等）不开 App 也能用：

- **一键**（仅 macOS；首次 setup 约十几分钟，装完约 5 GB，需联网）：`./horosa setup`（首次：工具链 + 构建）→ `./horosa start`（启动本机计算服务和无头接口服务）→ `./horosa doctor`（自检）。
- **交给 AI**：用 Claude Code 打开本仓库会自动提示接入（根目录 `.mcp.json` 已登记 `./horosa mcp`）；Claude Desktop / Cursor / Codex 等把仓库里的 `horosa`（参数 `mcp`）配成 MCP 服务器，写法见 [docs/HEADLESS.md](docs/HEADLESS.md#交给-ai)。
- **终端**：`./horosa tools` / `./horosa call <工具> k=v …` / `./horosa records 张` …（与桌面 App 的终端命令同一组子命令；`--json` 机器可读）。
- **REST**：`./horosa start` 后 `http://127.0.0.1:<端口>/api/v1`（OpenAPI 现生成；令牌在端点文件里）。
- **模型与数据**：`./horosa ai add <接口类型>` 配模型接口（密钥隐藏输入、加密存放；或只用环境变量 `HOROSA_AI_PROVIDER` 等不落盘）供 `run_analysis` 用；`./horosa export` / `./horosa import` 与桌面「全量备份」互通。
- **批量验证**：`./horosa batch 命例.csv -t bazi,astrochart -o out.jsonl`（一批命例逐例逐技法起盘，一行一例 JSONL + 汇总；断点续跑、并发可调；`--celebrities` 用内置名人库约 5.9 万例）；`./horosa batch-pack` 打运行包，Linux 服务器上只要 Node + Python（+ JDK）即可跑。见 [docs/HEADLESS.md](docs/HEADLESS.md#批量验证一批命例--一组技法linux-服务器上也能跑)。
- 全部用法、各 AI 客户端配法与排障见 [docs/HEADLESS.md](docs/HEADLESS.md)；自测 `./horosa selftest`（真工具、临时数据目录、零窗口）。

---

## 六、常见问题

**桌面版、官网、ChatGPT 插件和 Horosa Skill 有什么区别？**
- **桌面版**（本仓库）：装在你自己电脑上的完整软件，盘面、典籍、名人库、天文馆都在里面，排盘不用联网。
- **官网 [horosa.org](https://horosa.org/zh-hans/)**：各版本的介绍、下载与支持都从这里进；网站本身不排盘。
- **[ChatGPT / Codex 插件](https://chatgpt.com/plugins/plugin_asdk_app_6aee791ab12481918a546e97d0d69a2b)**：在对话里直接请它排盘。63 个在线的只读计算工具，免费，不用注册；和桌面版是两个独立的程序，读不到你存的命盘。
- **[Horosa Skill](https://github.com/Horace-Maxwell/horosa-skill)**：给 Claude Code、Codex 等智能体用，119 种技法做成在本机运行的 MCP 服务与命令行，断网可用。

**需要联网吗？**<br />
排盘、推运、典籍、名人库都离线可用。只有 AI 分析（本地模型除外）、检查更新，以及你同意后才加载的在线地图选点会联网。

**收费吗？**<br />
不收费，源码以 AGPL-3.0 公开。AI 分析用的是你自己配置的模型服务，费用由那家服务收取；用本地 Ollama 则没有费用。

**算得准吗？**<br />
行星位置对 NASA JPL、农历与节气对香港天文台逐项比对过，结果写在[精度报告](docs/ACCURACY_REPORT.md)里。各家口径不同的地方，应用里都可以切换。

**有英文或日文界面吗？**<br />
有。在页头「设置」里选 English 或 日本語，安装时也能选：各页、盘面标注、帮助手册、系统菜单与软件自己的窗口一起换；古籍引文与历史记载保留中文原文。

**我只是普通用户，需要克隆仓库吗？**<br />
不需要。直接在最新 release 里下载离线 `.pkg` 即可。

**安装完还要自己装 Python 或 Java 吗？**<br />
不需要。离线安装包里已经带着运行所需的全部内容。

**为什么 release 里还有别的文件？**<br />
自动更新器、安装器、公证与运行时发布链路需要它们。对普通用户来说，真正要点的只有离线 `.pkg`。

**更新时会删掉我的数据吗？**<br />
不会。应用更新与运行时切换替换的是程序与共享运行时，不会清空你保存的命盘与事盘。

**支持 Intel 的 Mac 吗？**<br />
暂不支持。当前发布只面向 macOS 12+ 的 Apple Silicon（`arm64`）。

---

## 七、许可与第三方

- **本项目**：[AGPL-3.0-only](LICENSE)。
- **法律与隐私**：服务条款 / 隐私政策 / 安全说明 / 网络说明 / 开源声明，见 [docs/legal](docs/legal/)（中英双语）。
- **第三方**：完整清单与许可证文本见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
  - 随仓附带的传统术数计算引擎：部分上游声明 MIT（许可证文本在对应 `Horosa-Web/vendor/*/LICENSE` 保留）；部分上游未声明许可，单独标注、不擅自假定为任何开源许可。
  - 天球坐标参考数据 d3-celestial（BSD 3-Clause；星座线 / IAU 边界 / 中国三垣派生）。
  - flatlib（改写版）。
  - Swiss Ephemeris（`pyswisseph`）。

---

## 八、致谢

星阙的源流不能忘。最早的星阙 Horosa 由**郑大哥**一手创建，**荀爽-Herakleios** 参与辅助设计，并把相关 App 与 Web 公开出来，后来者才有得研究、学习与延展。本 macOS 版正是在他们搭好的星阙体系、术数工作流与公开分享精神之上，继续做 macOS 交付、运行时打包、功能整合与体验改良。

特别感谢 [kentang2017](https://github.com/kentang2017) 长期公开的传统术数 Python 项目，星阙接入或适配了其中多项计算引擎；已声明 MIT 的上游在 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) 与对应 vendored 目录保留许可证，未找到明确开源声明的项目则单独标注、避免混同。也感谢每一位持续测试、反馈、修复，推动星阙变得更完整的人。

---

## 九、文档与入口

- **官网：[horosa.org](https://horosa.org/zh-hans/)**（各平台下载、ChatGPT 插件、支持与隐私政策）
- 讨论与反馈：[GitHub Discussions](https://github.com/Horace-Maxwell/Horosa-MacOS/discussions)
- 精度报告：[docs/ACCURACY_REPORT.md](docs/ACCURACY_REPORT.md)
- 无头模式与 AI 接入：[docs/HEADLESS.md](docs/HEADLESS.md) · 从源码跑网页版：[docs/WEB_LOCAL_LAUNCH.md](docs/WEB_LOCAL_LAUNCH.md)
- 更新日志：[UPGRADE_LOG.md](UPGRADE_LOG.md)
- 安装器与发布链路：[Horosa_Desktop_Installer/README.md](Horosa_Desktop_Installer/README.md)
- 社区文档：[CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) · [SUPPORT.md](SUPPORT.md) · [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- 法律与隐私：[docs/legal](docs/legal/)（服务条款 · 隐私政策 · 安全 · 网络 · 开源声明）
- 第三方许可：[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
- 应用源码：`Horosa-Web/`，前端 `astrostudyui`，后端 `astrostudysrv` / `astropy`，引擎 `vendor`
- 语言版本：[README.md](README.md)（中文首页）· [README_ZH_HANT.md](README_ZH_HANT.md)（繁體中文）· [README_EN.md](README_EN.md)（English）· [README_JA.md](README_JA.md)（日本語）

---

## 十、作者的其他项目

- **[Horosa Skill](https://github.com/Horace-Maxwell/horosa-skill)**：星阙术数 Skill，让 AI 直接调用星阙的排盘引擎
- **[Horosa ChatGPT 插件服务](https://github.com/Horace-Maxwell/horosa-public-service)**：ChatGPT / Codex 插件背后那套计算服务的源码
- **[星阙 Horosa · Windows 版](https://github.com/Horace-Maxwell/Horosa-Windows)**：同一套功能的 Windows 桌面版
- **[星阙 Horosa · Linux 版（测试版）](https://github.com/Horace-Maxwell/Horosa-Linux)**：同一套功能的 Linux 桌面版，目前是测试版，提供 x64 与 arm64 的 AppImage、deb、rpm
- **[星阙 Horosa · Apple Watch 版](https://apps.apple.com/app/id6812405168)**：黄历、八字、六壬、奇门、六爻，全部在手表上离线计算，不需要 iPhone；App Store 免费下载（中国大陆区暂未上架）
- **[星阙 3D · Meta Quest 版](https://github.com/Horace-Maxwell/Horosa-3D)**：把天文馆、3D 星盘与主限法天球带进 Meta Quest 头显，一打开就站在天球正中；全部在头显本机计算、断网可用；已上架 Meta Horizon Store
- **[星阙 Horosa 手机版 · Mac 适配](https://github.com/Horace-Maxwell/Horosa-PhoneAPP-Mac)**：参考荀爽所发的星阙手机 App 做的 Mac 适配，请不要忘记爽哥和所有开发团队人员的贡献
- **[FactPack](https://github.com/Horace-Maxwell/factpack)**：个人每日新闻简报助手
- **[UI-Studio](https://github.com/Horace-Maxwell/UI-Studio)**：从调研到交付的完整界面设计流程

---

## Star History

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=horace-maxwell/horosa-web-app-comprehensively-improved-macos&type=Date&theme=dark" />
  <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=horace-maxwell/horosa-web-app-comprehensively-improved-macos&type=Date" width="100%" />
</picture>

<sub>[star-history.com](https://star-history.com/#Horace-Maxwell/Horosa-MacOS&Date)</sub>
