# 🚀 Rising Repos Tracker

> Automatically tracks daily GitHub stats (stars, forks, issues, velocity) for rising open source repos.

**GitHub shows a repo's star count, not how fast it is growing — this keeps a daily history so you can see which repos are actually taking off.** Runs entirely on GitHub Actions + Pages: no server, no database.

**Quick start:** 1. Fork this repo · 2. Delete my `data/` and `reports/`, put the repos you care about in [`repos.json`](./repos.json) · 3. Enable GitHub Pages and run **Collect Repo Stats** once. Details in [Fork & use it for yourself](#fork--use-it-for-yourself).

⭐ If the dashboard is useful to you, a star helps others find it.

[![Maintained by Telosignal](https://img.shields.io/badge/Maintained%20by-Telosignal-green)](https://www.telosignal.com/)
![Last updated](https://img.shields.io/github/last-commit/patrick-creates/rising-repos-tracker?label=last+updated&color=238636)
![Repos tracked](https://img.shields.io/badge/dynamic/json?url=https://raw.githubusercontent.com/patrick-creates/rising-repos-tracker/main/repos.json&query=%24.length&label=repos+tracked&color=1f6feb)
![Collect](https://img.shields.io/github/actions/workflow/status/patrick-creates/rising-repos-tracker/collect.yml?label=collect&logo=github-actions&logoColor=white)
![Discover](https://img.shields.io/github/actions/workflow/status/patrick-creates/rising-repos-tracker/discover.yml?label=discover&logo=github-actions&logoColor=white)
![Screenshot](https://img.shields.io/github/actions/workflow/status/patrick-creates/rising-repos-tracker/screenshot.yml?label=screenshot&logo=github-actions&logoColor=white)
![License](https://img.shields.io/github/license/patrick-creates/rising-repos-tracker)

**[→ View Live Dashboard](https://patrick-creates.github.io/rising-repos-tracker/)** · **[→ Weekly reports](./reports/README.md)**

Built and maintained by [Telosignal](https://www.telosignal.com/).

![Dashboard preview](./preview.png)

<!-- AUTOGEN-STATS-START -->
## 📊 Current snapshot

> Auto-updated daily — last refreshed 2026-12-01

| Metric | Value |
|---|---|
| Repos tracked | **247** (50 stalled 💤) |
| Total stars | **12,627,934** |
| Total forks | **1,821,577** |
| Fastest growing | **rea** ⚠️ (+2302.6/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [morluto/rea](https://github.com/morluto/rea) ⚠️ | 486,057 | +2302.6 |
| 2 | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 31,702 | +1965.0 |
| 3 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 28,520 | +1903.0 |
| 4 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 86,213 | +1596.1 |
| 5 | [stablyai/orca](https://github.com/stablyai/orca) | 149,383 | +1244.3 |

### 🆕 Recently added

- [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) — added 2026-11-30 — Rewrite your app in Rust, piece by piece, checked against the original at every step. Works with TypeScript, JavaScript, Python, Go, Ruby, Java, C, PHP, C#, Kotlin and PowerShell.
- [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) — added 2026-11-30 — Actively maintained ARTEX: AI autonomous penetration testing system. Self-hosted, model-agnostic, evidence-backed findings. Community continuation of Autumn-27/ARTEX, AGPL-3.0.
- [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) — added 2026-11-30 — Open-source plugin for designing and reviewing software with agents
<!-- AUTOGEN-STATS-END -->

<!-- AUTOGEN-DIAGRAM-START -->
## 🔄 How it works

```mermaid
graph LR
    repos[("repos.json")]:::data
    history[("data/[owner]/[repo]/<br/>history.json")]:::data
    readme[("README.md")]:::data
    reports[("reports/<br/>YYYY-Www.md")]:::data
    preview[("preview.png")]:::data
    site[("dashboard.json")]:::data
    dashboard["index.html<br/>(GitHub Pages)"]:::output
    collect_yml["Collect Repo Stats<br/><i>Daily 05:17 UTC</i>"]:::workflow
    discover_yml["Discover Trending Repos<br/><i>Monday 04:43 UTC</i>"]:::workflow
    screenshot_yml["Screenshot Dashboard<br/><i>after collect repo stats</i>"]:::workflow
    repos --> collect_yml
    collect_yml --> history
    collect_yml --> readme
    collect_yml --> site
    collect_yml -->|Mondays| reports
    repos --> discover_yml
    discover_yml -.->|appends| repos
    dashboard --> screenshot_yml
    screenshot_yml --> preview
    site --> dashboard
    preview --> readme
    classDef workflow fill:#1f6feb,stroke:#58a6ff,color:#fff
    classDef data fill:#21262d,stroke:#7d8590,color:#e6edf3
    classDef output fill:#238636,stroke:#3fb950,color:#fff
```
<!-- AUTOGEN-DIAGRAM-END -->

<!-- AUTOGEN-WORKFLOWS-START -->
## ⚙️ Workflows

| File | Schedule | Name |
|---|---|---|
| `collect.yml` | Daily 05:17 UTC | Collect Repo Stats |
| `discover.yml` | Monday 04:43 UTC | Discover Trending Repos |
| `screenshot.yml` | After Collect Repo Stats | Screenshot Dashboard |

> All workflows commit results directly back to the repo. Schedules are best-effort — GitHub Actions cron can drift by a few minutes.
<!-- AUTOGEN-WORKFLOWS-END -->

<!-- AUTOGEN-REPOS-START -->
## 📋 All tracked repos

| Repo | Stars | Forks | Stars/day (30d) |
|---|---:|---:|---:|
| [morluto/rea](https://github.com/morluto/rea) ⚠️ | 486,057 | 117,742 | +2302.6 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 395,527 | 83,053 | +63.9 |
| [obra/superpowers](https://github.com/obra/superpowers) | 330,554 | 29,600 | +674.0 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 314,537 | 46,143 | +671.8 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 267,523 | 60,890 | +272.8 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 202,933 | 11,612 | +704.7 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 199,316 | 15,155 | +199.8 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,248 | 45,809 | +13.1 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 179,037 | 22,790 | +118.7 |
| [langgenius/dify](https://github.com/langgenius/dify) | 162,242 | 25,624 | +69.8 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 159,992 | 23,212 | +85.0 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 158,511 | 10,355 | +258.0 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 156,943 | 16,548 | +444.6 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 155,876 | 14,995 | +520.4 |
| [github/spec-kit](https://github.com/github/spec-kit) | 153,337 | 13,770 | +289.1 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 150,253 | 25,220 | +48.2 |
| [stablyai/orca](https://github.com/stablyai/orca) | 149,383 | 9,585 | +1244.3 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 124,683 | 67,343 | +65.9 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 124,232 | 7,281 | +254.4 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 124,145 | 8,402 | +558.7 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 121,414 | 13,553 | +803.3 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 121,185 | 10,557 | +424.3 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 120,305 | 7,238 | +698.7 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 118,715 | 19,771 | +300.8 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 116,462 | 10,490 | +302.0 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 110,597 | 12,467 | +177.9 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 105,796 | 13,821 | +129.0 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 102,146 | 6,990 | +329.7 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 97,977 | 25,572 | +64.9 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 94,699 | 12,717 | +76.4 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 94,103 | 8,816 | +576.8 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 92,186 | 2,620 | +1232.5 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 91,668 | 14,360 | +275.8 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 91,393 | 14,210 | +49.6 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,997 | 58,390 | +2.2 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 88,446 | 5,706 | +109.0 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 88,384 | 11,044 | +93.4 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,338 | 16,383 | +89.4 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 86,213 | 15,053 | +1596.1 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 85,951 | 15,693 | +226.9 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 84,908 | 11,593 | +358.1 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 82,749 | 9,750 | +76.0 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 81,366 | 14,631 | +173.6 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 81,271 | 6,395 | +92.2 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 81,193 | 12,943 | +51.1 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 80,798 | 10,004 | +77.2 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 80,604 | 7,543 | +56.7 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 80,497 | 8,806 | +25.7 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 78,914 | 7,146 | +424.3 |
| [usestrix/strix](https://github.com/usestrix/strix) | 78,605 | 9,070 | +181.6 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 77,600 | 13,106 | +23.3 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 76,194 | 5,230 | +87.5 |
| [blader/humanizer](https://github.com/blader/humanizer) | 75,888 | 5,978 | +426.2 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 75,620 | 59,277 | +275.0 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 74,187 | 23,661 | +187.1 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 73,901 | 12,132 | +111.4 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,256 | 5,936 | +23.0 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 69,591 | 6,900 | +39.8 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,147 | 13,420 | +5.9 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 64,273 | 13,725 | +59.7 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,162 | 13,103 | +48.2 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 63,805 | 9,307 | +201.9 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 61,654 | 7,800 | +82.7 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 60,782 | 7,682 | +19.0 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 60,551 | 7,112 | +124.6 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 60,087 | 4,847 | +183.0 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 59,846 | 9,188 | +89.5 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 59,282 | 4,509 | +148.6 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 59,192 | 5,158 | +119.6 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 59,187 | 5,042 | +72.5 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 57,699 | 4,659 | +282.8 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 55,758 | 6,380 | +30.9 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,611 | 25,096 | +2.4 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 55,608 | 3,942 | +168.4 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 53,908 | 11,244 | +74.6 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 53,826 | 4,348 | +220.0 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 52,848 | 12,951 | +57.7 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 50,679 | 7,350 | +57.6 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,483 | 8,789 | +25.4 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,338 | 5,210 | +15.5 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 49,457 | 4,155 | +50.9 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 48,911 | 5,166 | +109.2 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,168 | 10,463 | +14.7 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 47,820 | 3,720 | +79.1 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 47,739 | 9,856 | +37.9 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | 47,619 | 1,830 | +187.3 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 47,071 | 2,782 | +62.4 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 46,886 | 10,219 | +47.0 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 45,673 | 7,913 | +47.2 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 44,708 | 7,499 | +245.6 |
| [yetone/magpie](https://github.com/yetone/magpie) | 44,354 | 4,080 | +567.4 |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,116 | 4,574 | +34.9 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43,103 | 3,613 | +61.2 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 42,977 | 4,233 | +17.3 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,587 | 4,385 | +12.3 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 41,747 | 5,477 | +36.6 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 41,693 | 5,475 | +124.5 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,219 | 3,582 | +1.8 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,151 | 3,663 | +22.5 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 40,316 | 4,700 | +97.6 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 40,197 | 5,977 | +62.0 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,905 | 6,229 | +2.3 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 39,526 | 2,568 | +33.1 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 39,465 | 4,216 | +92.9 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 39,440 | 6,407 | +70.1 |
| [google/langextract](https://github.com/google/langextract) 💤 | 39,429 | 2,770 | +6.8 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 38,818 | 3,476 | +24.4 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 38,592 | 5,447 | +81.3 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,373 | 3,329 | +42.0 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,500 | 6,893 | +6.5 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 37,016 | 4,534 | +54.7 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 36,161 | 1,739 | +779.1 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 36,051 | 2,635 | +0.9 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 34,659 | 2,397 | +52.5 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,619 | 9,125 | +12.7 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 34,611 | 3,622 | +21.6 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 33,967 | 4,080 | +290.1 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 33,716 | 2,314 | +27.2 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,664 | 5,063 | +19.3 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 33,388 | 2,542 | +72.0 |
| [decolua/9router](https://github.com/decolua/9router) | 33,067 | 6,482 | +42.7 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,009 | 3,000 | +16.0 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,594 | 2,025 | +18.8 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 32,096 | 2,932 | +122.3 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 32,036 | 3,793 | +159.6 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 31,728 | 4,489 | +29.4 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 31,702 | 3,215 | +1965.0 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 31,538 | 3,087 | +24.3 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,303 | 3,074 | +33.0 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 30,720 | 2,743 | +22.1 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,785 | 2,653 | +5.7 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 29,424 | 4,188 | +115.8 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 29,411 | 3,266 | +119.2 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,339 | 1,353 | +9.1 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,054 | 2,721 | +14.1 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | 28,880 | 3,073 | +11.0 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,695 | 2,659 | — |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 28,520 | 10,282 | +1903.0 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 28,453 | 2,559 | +156.1 |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,315 | 2,346 | +13.6 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 27,672 | 2,070 | +344.5 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,707 | 4,064 | +6.3 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 26,692 | 3,067 | +131.7 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 25,932 | 3,237 | +22.4 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,677 | 1,123 | +2.9 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 25,125 | 3,390 | +209.5 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 24,398 | 1,805 | +229.0 |
| [jundot/omlx](https://github.com/jundot/omlx) | 24,147 | 2,247 | +29.9 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 23,649 | 3,122 | +433.0 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,524 | 835 | +21.1 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,510 | 2,283 | +19.5 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 23,194 | 1,380 | +154.8 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 22,740 | 2,384 | +32.2 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,478 | 1,707 | +1.6 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,470 | 3,590 | +23.7 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 22,212 | 2,613 | +27.6 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 21,974 | 2,900 | +5.7 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,840 | 3,146 | +1.7 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 20,830 | 1,912 | +40.9 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 20,650 | 2,581 | +33.0 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,561 | 1,981 | +9.4 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 20,262 | 1,608 | +61.9 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) | 19,945 | 8,627 | +26.9 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 19,913 | 1,212 | +4.1 |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) | 19,695 | 2,877 | +12.2 |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,331 | 1,920 | +17.9 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) | 19,096 | 692 | +68.8 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,019 | 1,737 | +5.3 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 18,837 | 1,550 | +14.1 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,300 | 2,282 | +1.9 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,083 | 1,759 | +31.8 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 17,860 | 4,153 | +19.4 |
| [tradecatlabs/vibe-coding-cn](https://github.com/tradecatlabs/vibe-coding-cn) | 17,751 | 1,791 | +36.1 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) | 17,488 | 1,807 | +11.2 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) | 17,441 | 1,756 | +1.3 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,417 | 2,560 | +23.7 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,313 | 2,548 | +11.4 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 17,313 | 2,380 | +160.5 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,141 | 1,773 | +3.4 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,045 | 1,542 | +41.2 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,115 | 1,800 | +6.2 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 16,097 | 1,809 | +88.1 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,033 | 1,246 | +20.6 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,684 | 8,615 | +14.3 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,398 | 1,578 | +4.5 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,932 | 3,262 | +0.6 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,647 | 1,106 | +2.0 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,521 | 1,164 | +108.3 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,141 | 2,879 | +25.7 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 14,072 | 2,928 | +27.0 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,036 | 988 | +9.6 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,801 | 1,479 | +2.1 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,719 | 618 | +7.8 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 13,234 | 1,831 | +58.6 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 12,703 | 1,831 | +43.1 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 12,648 | 1,042 | +706.0 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) | 12,553 | 1,138 | +11.3 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) | 11,966 | 916 | +11.0 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) | 11,913 | 3,234 | +32.1 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) 💤 | 11,850 | 1,478 | +7.3 |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,568 | 1,034 | +19.0 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,327 | 718 | — |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,258 | 1,021 | +14.9 |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,196 | 5,628 | +2.2 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 11,136 | 2,055 | +116.0 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,073 | 1,807 | +1.1 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,000 | 1,824 | +37.7 |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 10,884 | 1,424 | +65.4 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 10,860 | 806 | +33.0 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,494 | 1,781 | +25.0 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,414 | 834 | +3.9 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,357 | 7,633 | +0.8 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) | 10,353 | 905 | +3.1 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,162 | 1,111 | +3.7 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 9,975 | 734 | +12.5 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 9,937 | 341 | +6.8 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,739 | 724 | +0.6 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 8,988 | 1,102 | +21.4 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,934 | 914 | — |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,750 | 848 | +1.2 |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) | 8,576 | 748 | +13.4 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) | 8,520 | 547 | +22.0 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,463 | 651 | +1.1 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) | 8,312 | 890 | +7.8 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 8,299 | 597 | +36.8 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 8,259 | 296 | +151.0 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,129 | 199 | +0.2 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,581 | 1,134 | — |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 7,427 | 687 | +129.4 |
| [ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil) | 7,411 | 644 | +13.5 |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,234 | 570 | +3.8 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,174 | 598 | +2.4 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,092 | 2,439 | +4.0 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,894 | 466 | +4.0 |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,893 | 384 | +2.7 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,674 | 653 | +2.0 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,629 | 253 | +2.8 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,453 | 894 | +7.0 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) | 6,390 | 285 | +10.8 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,261 | 610 | +0.8 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,237 | 497 | +8.0 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,060 | 419 | — |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 5,984 | 866 | +444.0 |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,011 | 402 | +39.3 |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 4,761 | 389 | +472.0 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,171 | 1,027 | +8.0 |
| [re4/LibreCode](https://github.com/re4/LibreCode) 💤 | 86 | 4 | — |
<!-- AUTOGEN-REPOS-END -->

---

## What it does

- Collects daily snapshots of stars, forks, watchers and open issues for every tracked repo
- Discovers new trending repos automatically every Monday using the GitHub Search API
- Shows each repo's GitHub description and topics in the dashboard, refreshed with every daily snapshot
- Writes a weekly report every Monday to [`reports/`](./reports/README.md): top 10 by stars gained, top 10 by growth rate, newly tracked repos; unusual jumps (over 50% in a week or 25% in a day) are marked ⚠️
- Stores all history as plain JSON — no database, no backend
- Renders a live dashboard via GitHub Pages — updates daily, zero maintenance

Star counts come from the GitHub API as they are. A viral launch, bulk starring or a repo rename can all show up as a jump; check the repo before quoting a number.

## Tracked repos

Data lives in [`data/`](./data) — one folder per repo, one `history.json` per entry.  
The full watch list is in [`repos.json`](./repos.json).

## Fork & use it for yourself

This is my personal tracker — the watch list reflects what I find interesting. If you want to track different repos, the best path is to **fork this repo and run your own**.

### Setup

1. Fork this repo to your account
2. Clear my data and set your own watch list. The fork brings my full history (one folder per repo in `data/`, plus `reports/`), which would mix into your charts:
   ```bash
   git rm -r -q data reports
   ```
   Then replace the contents of [`repos.json`](./repos.json) with the repos you want to track (or leave one entry — `discover.yml` auto-adds more every Monday) and commit.
3. Go to **Settings → Pages** and enable GitHub Pages from the `main` branch
4. Go to **Actions**, enable workflows (GitHub disables them on forks by default) and run **Collect Repo Stats** once manually to seed your first data point
5. Your dashboard will be live at `https://YOUR-USERNAME.github.io/rising-repos-tracker/`

That's it — daily collection, weekly discovery and the Monday report run automatically on schedule. Zero ongoing maintenance.

### Repo descriptions

Clicking a repo in the dashboard shows its GitHub description and topics, taken from the daily snapshot. Until 2026 the tracker also generated AI summaries with GitHub Models; GitHub retired that service on 2026-07-30. The summaries generated before then stay in `data/<owner>/<repo>/summary.json` and are shown below the description, dated; no new ones are generated.

### Customizing what gets discovered

Edit [`scripts/discover.js`](./scripts/discover.js) to change:

- `MIN_STARS` — minimum star threshold for candidates
- `MAX_AGE_DAYS` — how recent a repo must be
- `MAX_NEW_REPOS` — how many to add per discovery run
- The `queries` array — GitHub Search API queries that define what "trending" means to you

### Adding a repo manually

Just edit `repos.json` directly:

```json
{
  "owner": "OWNER",
  "repo": "REPO",
  "added": "YYYY-MM-DD",
  "notes": "why you're tracking this",
  "created_at": "YYYY-MM-DD"
}
```

`created_at` (the repo's creation date) is optional; without it the repo only shows under "all ages" in the dashboard's age filter. The next daily collect run picks it up automatically.

## Stack

- **GitHub Actions** — scheduling and automation
- **GitHub Pages** — dashboard hosting
- **GitHub API** — data source
- **Chart.js** — star growth visualization
- **Mermaid** — architecture diagram (rendered by GitHub)
- Collecting, reports and README use Node built-ins only; the screenshot workflow installs Puppeteer. No build step, no database

## License

MIT
