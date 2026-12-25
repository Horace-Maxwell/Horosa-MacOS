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

**[🌐 官网 horosa.org](https://horosa.org/zh-hans/)** · **[⬇️ 下载安装包](https://github.com/Horace-Maxwell/Horosa-MacOS/releases/download/v3.18.0/Horosa-Installer-macos-arm64-offline.pkg)** · **[🖼 截图](#截图)** · **[📚 全功能清单](README_ZH.md#三全功能清单)** · [🤖 交给 AI](#mcp) · [📜 所有版本](https://github.com/Horace-Maxwell/Horosa-MacOS/releases)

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

**目录**：[截图](#截图) · [星阙是什么](#星阙是什么) · [里面有什么](#里面有什么) · [下载与安装](#下载与安装) · [网页版一键启动](#网页版一键启动从源码) · [无头模式 · 终端 · MCP · REST](#mcp) · [常见问题](#常见问题) · [许可与第三方](#许可与第三方) · [致谢](#致谢) · [文档与入口](#文档与入口) · [作者的其他项目](#作者的其他项目)

这一页是首页；每一门技法的流派、选项与技术细节在[详版说明](README_ZH.md)里。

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

[更多页面截图 →](README_ZH.md#截图)

---

## 星阙是什么

星阙 Horosa 是一套桌面玄学工作站，把中西术数放进同一个原生 macOS 应用里。目标是：**不再在十几个单一用途的网页排盘器之间来回切换，也不用手工拼装底层的 Python / Java / 星历运行时**。下载一个签名、公证、离线的安装包，打开就能用。各版本的介绍、下载与支持都在官网 **[horosa.org](https://horosa.org/zh-hans/)**。

- **当前版本**：3.18.0（运行时 `3.18.0-runtime1`）
- **平台**：仅 macOS 12+ / Apple Silicon（`arm64`）
- **界面**：简体中文 / 繁體中文 / English / 日本語，安装时就能选，之后在页头「设置」里随时切换（[详情](README_ZH.md#界面语言)）
- **构成**：Tauri 2 桌面壳 + React 前端 + Java 与 Python 两个本机后端，星历用 Swiss Ephemeris（[技术栈与架构图](README_ZH.md#二技术栈)）
- **许可**：AGPL-3.0-only

---

## 里面有什么

| 分组 | 模块 |
| --- | --- |
| **[命 · 命盘与推运](README_ZH.md#命--命盘与推运)** | 占星、星运（33 个推运页）、八字、紫微斗数、七政四余、印占、辅盘（量化盘、分割盘、占星地图、卜卦盘、择日盘、世俗盘、巴比伦等）、合盘、数算（邵子、铁板、河洛理数等），以及策天飞星、演禽、一掌经、藏历、算命学、九星气学、五运六气、玛雅历、人类图、姓名等 |
| **[卜 · 易与三式](README_ZH.md#卜--易与三式)** | 三式合一、奇门遁甲、大六壬、六爻与梅花、太乙神数、节气盘、风水、塔罗，以及宿盘、皇极经世、太玄、小六壬、灵棋经、灵签、金口诀、地占等 |
| **[工具 · 工作台](README_ZH.md#工具--工作台)** | AI 分析、天文馆、黄历、择日（十门）、名人数据库、玄学史与玄学地图、典籍、验证、3D 星盘、参考表与小工具 |
| **[跨技法能力](README_ZH.md#跨技法能力)** | 本地储存与备份、⌘K 命令面板、每页自带的帮助手册；当前的盘可以导出成 Markdown、纯文本、Word 或 PDF 报告，用你现在的界面语言书写 |

---

## 下载与安装

从官网 **[horosa.org](https://horosa.org/zh-hans/)** 进，能看到各平台的版本；Mac 版也可以直接点下面的安装包，像任何 macOS 软件一样安装、打开即可。

**[⬇︎ Horosa-Installer-macos-arm64-offline.pkg](https://github.com/Horace-Maxwell/Horosa-MacOS/releases/download/v3.18.0/Horosa-Installer-macos-arm64-offline.pkg)**

需要 Apple Silicon 与 macOS 12 及以上。Python、Java 与星历都在安装包里，断网也能装、能用；以后更新只下载变了的部件，不会动你已经保存的命盘与事盘。

| 其他平台 | |
| --- | --- |
| Windows 10 / 11 | [最新版](https://github.com/Horace-Maxwell/Horosa-Windows/releases/latest) |
| Linux（测试版） | [最新版](https://github.com/Horace-Maxwell/Horosa-Linux/releases/latest)：x64 与 arm64，AppImage / deb / rpm |
| Apple Watch | [App Store](https://apps.apple.com/app/id6812405168)（中国大陆区暂未上架） |

---

## 网页版一键启动（从源码）

不装 .pkg，直接从源码把星阙跑成本地网页版：

- **启动**：双击仓库根目录的 `Horosa_OneClick_Mac.command`。有现成构建产物，几秒即开浏览器；首次运行自动补齐工具链并构建（Mongo / Redis 对本产品是可选依赖，默认跳过；需要时 `HOROSA_SKIP_DB_SETUP=0` 开启）。
- **停止**：双击 `Horosa_Stop_Mac.command`（回收全部端口实例，只停带本产品指纹的进程，不碰其他软件）。
- **用 ZIP 下载的注意**：GitHub「Download ZIP」会丢脚本执行位，先执行一次 `chmod +x horosa *.command tools/mac/*.command scripts/mac/*.sh`；首次双击若被 Gatekeeper 拦截，右键该文件 → 打开。`git clone` 获取则两者皆免。
- **端口被占**：自动换用 18899 / 19999 / 18000 起的空闲口，无需手动处理。
- 全部可调项（端口、跳过构建、下载镜像等）见 [docs/WEB_LOCAL_LAUNCH.md](docs/WEB_LOCAL_LAUNCH.md)；大陆网络已内置 TUNA / npmmirror 镜像回退。

---

<a id="mcp"></a>

## 无头模式 · 终端 · MCP · REST

星阙的全部 AI 工具（建档、起盘、合盘取数、各流派择日、名人库、玄学史等）不开 App 也能用。首次 setup 约十几分钟，装完约 5 GB，需联网，仅 macOS：

```bash
./horosa setup    # 首次：工具链 + 构建
./horosa start    # 启动本机计算服务和无头接口服务
./horosa doctor   # 自检
```

- **交给 AI**：用 Claude Code 打开本仓库会自动提示接入；Claude Desktop / Cursor / Codex 等把仓库里的 `horosa`（参数 `mcp`）配成 MCP 服务器，写法见 [docs/HEADLESS.md](docs/HEADLESS.md#交给-ai)。
- **桌面 App 也能接**：在 AI 分析里开启「外部智能体连接」，这些工具就能直接调用正在运行的星阙。
- 终端命令、REST、批量计算与在 Linux 服务器上运行，见[详版说明](README_ZH.md#mcp)与 [docs/HEADLESS.md](docs/HEADLESS.md)。

---

## 常见问题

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

**安装完还要自己装 Python 或 Java 吗？**<br />
不需要。离线安装包里已经带着运行所需的全部内容。

**更新时会删掉我的数据吗？**<br />
不会。应用更新与运行时切换替换的是程序与共享运行时，不会清空你保存的命盘与事盘。

**支持 Intel 的 Mac 吗？**<br />
暂不支持。当前发布只面向 macOS 12+ 的 Apple Silicon（`arm64`）。

更多问题见[详版说明](README_ZH.md#六常见问题)。

---

## 许可与第三方

- **本项目**：[AGPL-3.0-only](LICENSE)。
- **法律与隐私**：服务条款 / 隐私政策 / 安全说明 / 网络说明 / 开源声明，见 [docs/legal](docs/legal/)（中英双语）。
- **第三方**：完整清单与许可证文本见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
  - 随仓附带的传统术数计算引擎：部分上游声明 MIT（许可证文本在对应 `Horosa-Web/vendor/*/LICENSE` 保留）；部分上游未声明许可，单独标注、不擅自假定为任何开源许可。
  - 天球坐标参考数据 d3-celestial（BSD 3-Clause；星座线 / IAU 边界 / 中国三垣派生）。
  - flatlib（改写版）。
  - Swiss Ephemeris（`pyswisseph`）。

---

## 致谢

星阙的源流不能忘。最早的星阙 Horosa 由**郑大哥**一手创建，**荀爽-Herakleios** 参与辅助设计，并把相关 App 与 Web 公开出来，后来者才有得研究、学习与延展。本 macOS 版正是在他们搭好的星阙体系、术数工作流与公开分享精神之上，继续做 macOS 交付、运行时打包、功能整合与体验改良。

特别感谢 [kentang2017](https://github.com/kentang2017) 长期公开的传统术数 Python 项目，星阙接入或适配了其中多项计算引擎；已声明 MIT 的上游在 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) 与对应 vendored 目录保留许可证，未找到明确开源声明的项目则单独标注、避免混同。也感谢每一位持续测试、反馈、修复，推动星阙变得更完整的人。

---

## 文档与入口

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
- 详版说明：[README_ZH.md](README_ZH.md)（简体中文）· [README_ZH_HANT.md](README_ZH_HANT.md)（繁體中文）· [README_EN.md](README_EN.md)（English）· [README_JA.md](README_JA.md)（日本語）

---

## 作者的其他项目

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
