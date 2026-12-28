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

> Auto-updated daily — last refreshed 2026-12-28

| Metric | Value |
|---|---|
| Repos tracked | **260** (64 stalled 💤) |
| Total stars | **13,595,296** |
| Total forks | **1,936,214** |
| Fastest growing | **orca** (+2530.1/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | 219,207 | +2530.1 |
| 2 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 82,911 | +1638.2 |
| 3 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) ⚠️ | 45,983 | +1193.9 |
| 4 | [anomalyco/blood](https://github.com/anomalyco/blood) | 18,635 | +1158.4 |
| 5 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 115,016 | +1078.9 |

### 🆕 Recently added

- [anomalyco/blood](https://github.com/anomalyco/blood) — added 2026-12-28 — A stupidly fast language for building anything.
- [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) — added 2026-12-28 — f*ck_data_brokers.py is a free, open-source Python script that sends opt-out and deletion requests to data brokers on your behalf.
- [yc-software/qm](https://github.com/yc-software/qm) — added 2026-12-28 — Multiplayer agent harness for teams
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
    tests_yml["Tests<br/><i>manual</i>"]:::workflow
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
| `tests.yml` | Manual | Tests |

> All workflows commit results directly back to the repo. Schedules are best-effort — GitHub Actions cron can drift by a few minutes.
<!-- AUTOGEN-WORKFLOWS-END -->

<!-- AUTOGEN-REPOS-START -->
## 📋 All tracked repos

| Repo | Stars | Forks | Stars/day (30d) |
|---|---:|---:|---:|
| [morluto/rea](https://github.com/morluto/rea) ⚠️ | 513,566 | 121,750 | +1059.8 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 396,967 | 83,308 | +53.2 |
| [obra/superpowers](https://github.com/obra/superpowers) | 344,832 | 30,568 | +535.8 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 330,783 | 48,167 | +619.8 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 276,861 | 63,652 | +339.3 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 220,903 | 13,141 | +679.5 |
| [stablyai/orca](https://github.com/stablyai/orca) | 219,207 | 14,296 | +2530.1 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 205,016 | 15,798 | +206.4 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,795 | 45,751 | +19.5 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 181,707 | 22,969 | +98.5 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 174,391 | 18,076 | +632.5 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 165,816 | 16,049 | +378.8 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 164,659 | 10,665 | +229.7 |
| [langgenius/dify](https://github.com/langgenius/dify) | 163,869 | 26,024 | +60.9 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 162,329 | 23,513 | +86.8 |
| [github/spec-kit](https://github.com/github/spec-kit) | 157,349 | 14,102 | +160.0 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 151,290 | 25,408 | +39.7 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 136,946 | 15,368 | +577.4 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 134,460 | 9,145 | +398.1 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 132,005 | 8,096 | +455.6 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 129,148 | 7,558 | +190.0 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 128,062 | 11,575 | +417.8 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 126,139 | 68,204 | +55.5 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 124,940 | 20,840 | +240.1 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 124,394 | 11,021 | +135.7 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 115,409 | 11,090 | +785.9 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 115,016 | 18,841 | +1078.9 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 114,886 | 7,913 | +457.6 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 113,806 | 12,715 | +128.1 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 110,681 | 14,245 | +176.5 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 102,605 | 3,019 | +429.3 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 99,760 | 26,944 | +67.0 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 97,203 | 15,597 | +211.2 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 96,577 | 13,013 | +69.5 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 96,324 | 14,761 | +168.3 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 91,568 | 12,550 | +252.7 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 91,472 | 5,953 | +112.7 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 91,259 | 16,441 | +198.0 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 91,246 | 11,366 | +103.6 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,970 | 58,073 | — |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 88,321 | 7,850 | +389.3 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,985 | 16,519 | +25.3 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 85,541 | 8,034 | +171.0 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 85,511 | 10,051 | +97.6 |
| [blader/humanizer](https://github.com/blader/humanizer) | 85,247 | 6,801 | +357.2 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 84,458 | 15,279 | +116.6 |
| [usestrix/strix](https://github.com/usestrix/strix) | 82,913 | 9,790 | +160.4 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 82,911 | 3,447 | +1638.2 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82,692 | 6,582 | +54.9 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 82,392 | 10,618 | +63.2 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 82,124 | 13,023 | +37.0 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 81,058 | 8,841 | +21.3 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 78,905 | 60,457 | +126.3 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 78,796 | 13,253 | +41.6 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 77,974 | 5,319 | +67.8 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 77,289 | 24,232 | +116.1 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 76,579 | 7,379 | +236.8 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 75,497 | 12,239 | +75.0 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,655 | 5,858 | +16.3 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 68,965 | 10,345 | +194.9 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,274 | 13,405 | +5.0 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 66,284 | 14,487 | +74.0 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 64,895 | 4,615 | +173.8 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,833 | 13,197 | +24.5 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 63,942 | 8,135 | +83.6 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 62,420 | 7,400 | +75.4 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 62,203 | 4,825 | +172.9 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 62,030 | 4,704 | +103.6 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 62,011 | 5,408 | +108.1 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 61,423 | 9,402 | +59.3 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 61,169 | 7,723 | +14.1 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 60,948 | 5,149 | +65.9 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 60,119 | 4,170 | +187.4 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 56,723 | 4,556 | +111.8 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,537 | 6,478 | +31.2 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 55,890 | 19,993 | +1045.5 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 55,652 | 7,970 | +172.5 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,630 | 25,060 | +1.0 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,570 | 11,301 | +23.2 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 54,325 | 13,294 | +55.0 |
| [yetone/magpie](https://github.com/yetone/magpie) | 53,038 | 5,080 | +342.7 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 51,050 | 8,861 | +21.3 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 50,808 | 5,493 | +76.2 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,638 | 5,217 | +11.6 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 50,430 | 4,198 | +38.6 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 50,164 | 11,483 | +219.8 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 48,932 | 3,906 | +41.8 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 48,684 | 10,033 | +35.8 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,561 | 10,515 | +14.8 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 48,453 | 2,783 | +52.6 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 48,281 | 10,547 | +51.7 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) 💤 | 47,316 | 1,864 | — |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 46,909 | 8,198 | +46.0 |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) ⚠️ | 45,983 | 7,532 | +1193.9 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 44,960 | 2,960 | +346.8 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 44,858 | 5,977 | +119.8 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 44,498 | 6,971 | +178.6 |
| [wshobson/agents](https://github.com/wshobson/agents) | 44,204 | 4,686 | +40.1 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 44,187 | 3,796 | +40.5 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,358 | 4,247 | +14.9 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,885 | 4,455 | +10.8 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 42,510 | 5,666 | +28.8 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 42,123 | 5,091 | +68.4 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 42,058 | 2,782 | +86.8 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 41,595 | 6,072 | +55.5 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,451 | 3,692 | +11.4 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,314 | 3,620 | +3.1 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 41,232 | 3,565 | +410.5 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 41,170 | 4,425 | +65.8 |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 40,970 | 3,133 | +879.1 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 40,188 | 5,800 | +59.2 |
| [google/langextract](https://github.com/google/langextract) | 39,997 | 2,834 | +20.3 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,923 | 6,220 | +0.9 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 39,311 | 3,530 | +18.9 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,793 | 3,390 | +17.2 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 38,289 | 4,738 | +47.0 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,632 | 6,879 | +4.9 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 37,137 | 4,871 | +138.5 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 35,835 | 2,645 | — |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 35,228 | 2,657 | +72.6 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 35,064 | 3,678 | +16.8 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,895 | 9,133 | +11.0 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 34,827 | 3,131 | +102.4 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 34,370 | 2,367 | +24.3 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 34,059 | 4,522 | +393.1 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) 💤 | 33,930 | 5,133 | +9.6 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 33,892 | 3,310 | +84.6 |
| [decolua/9router](https://github.com/decolua/9router) | 33,727 | 6,570 | +26.2 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 33,719 | 4,051 | +65.8 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,319 | 3,051 | +11.7 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,953 | 2,066 | +13.5 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 32,286 | 4,598 | +21.3 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,721 | 3,144 | +16.0 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 31,627 | 4,644 | +82.4 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 31,371 | 3,458 | +77.8 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 31,163 | 2,807 | +17.0 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 30,928 | 2,852 | +97.2 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,823 | 2,637 | +1.7 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 29,671 | 2,233 | +82.7 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,456 | 1,366 | +4.4 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,333 | 2,792 | +11.0 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) 💤 | 29,094 | 3,094 | +8.3 |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,848 | 2,382 | +19.3 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,673 | 2,669 | — |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 28,524 | 2,135 | +155.5 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 28,041 | 1,351 | +185.8 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 27,989 | 3,850 | +115.9 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,636 | 3,187 | +46.5 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 27,010 | 3,385 | +38.5 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,860 | 4,080 | +5.6 |
| [jundot/omlx](https://github.com/jundot/omlx) | 26,461 | 2,557 | +80.1 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,774 | 1,133 | +3.4 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,903 | 2,565 | +9.2 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 24,886 | 2,557 | +74.7 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 24,202 | 2,825 | +69.2 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,947 | 2,377 | +17.9 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) 💤 | 23,763 | 840 | +9.2 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,982 | 3,643 | +20.3 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 22,906 | 2,116 | +74.6 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,498 | 1,705 | +1.2 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 22,197 | 2,916 | +8.0 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,873 | 3,144 | +1.4 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 21,410 | 1,692 | +45.5 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 21,241 | 2,148 | +103.5 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 21,115 | 2,627 | +25.5 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,751 | 2,005 | +7.3 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 20,026 | 1,228 | +4.0 |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) 💤 | 19,925 | 2,900 | +8.9 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,778 | 8,484 | — |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,601 | 1,944 | +10.7 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) | 19,363 | 1,776 | +11.8 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) 💤 | 19,245 | 684 | — |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 19,233 | 1,595 | +15.2 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 19,192 | 4,951 | +52.1 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,675 | 1,902 | +22.6 |
| [anomalyco/blood](https://github.com/anomalyco/blood) | 18,635 | 769 | +1158.4 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 18,623 | 1,565 | +238.6 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,459 | 2,216 | +72.8 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,291 | 2,271 | +0.2 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 18,072 | 2,643 | +23.5 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,755 | 1,617 | +28.8 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,689 | 1,916 | +7.7 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) 💤 | 17,576 | 2,530 | +9.9 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) 💤 | 17,482 | 1,750 | +1.6 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 17,231 | 1,894 | +42.6 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,176 | 1,779 | +1.3 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 17,072 | 3,456 | +103.4 |
| [yc-software/qm](https://github.com/yc-software/qm) | 16,728 | 2,077 | +110.8 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,291 | 1,248 | +10.2 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,286 | 1,802 | +6.2 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 16,101 | 2,142 | +101.2 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,943 | 8,594 | +11.5 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,573 | 1,623 | +6.4 |
| [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | 14,967 | 1,290 | +227.6 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,945 | 3,249 | +0.3 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,917 | 1,257 | +15.5 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,722 | 2,993 | +22.4 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,695 | 1,116 | +1.6 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,221 | 1,023 | +6.8 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 14,084 | 1,977 | +48.9 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,849 | 641 | +4.9 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,806 | 1,488 | +0.3 |
| [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) | 13,645 | 960 | +438.8 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 13,150 | 2,407 | +76.0 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,719 | 1,155 | +6.4 |
| [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) | 12,550 | 3,210 | +142.1 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) 💤 | 12,208 | 960 | +9.0 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) | 12,159 | 1,509 | +10.9 |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,892 | 1,075 | +11.9 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,829 | 3,183 | — |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,714 | 1,660 | +32.1 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,483 | 1,049 | +11.0 |
| [superdesigndev/treg](https://github.com/superdesigndev/treg) | 11,423 | 1,369 | +33.6 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,412 | 1,885 | +17.8 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,266 | 852 | +16.2 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,260 | 716 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,255 | 5,623 | +2.2 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,082 | 1,801 | +0.4 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) | 10,835 | 1,147 | +22.6 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,807 | 1,836 | +12.1 |
| [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | 10,586 | 1,356 | +110.7 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,584 | 766 | +21.1 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,470 | 832 | +2.3 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) 💤 | 10,427 | 904 | +2.9 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,380 | 7,590 | +1.1 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 10,099 | 371 | +5.8 |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | 10,050 | 822 | +161.6 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 9,760 | 718 | +52.3 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,751 | 724 | +0.3 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,366 | 1,152 | +13.5 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 9,313 | 361 | +43.0 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,963 | 919 | +0.9 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 8,741 | 826 | +55.3 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,728 | 852 | — |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) 💤 | 8,724 | 777 | +5.8 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) 💤 | 8,645 | 575 | +5.4 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,465 | 653 | +0.1 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) 💤 | 8,388 | 901 | +3.9 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,138 | 197 | +0.3 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 8,117 | 1,219 | +92.0 |
| [ZSeven-W/op-studio](https://github.com/ZSeven-W/op-studio) | 8,116 | 700 | +24.1 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,584 | 1,128 | +0.0 |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,322 | 575 | +3.3 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,206 | 2,457 | +4.2 |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 7,139 | 627 | +101.8 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,108 | 595 | — |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,954 | 399 | +2.5 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,925 | 475 | +1.4 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,682 | 257 | +1.9 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,679 | 651 | +0.3 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,541 | 1,029 | +3.4 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) 💤 | 6,501 | 319 | +5.0 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,424 | 505 | +7.0 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,266 | 608 | +0.2 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,064 | 420 | — |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,552 | 455 | +22.1 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,480 | 494 | +18.8 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,303 | 1,044 | +5.0 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,177 | 478 | +2.0 |
| [re4/LibreCode](https://github.com/re4/LibreCode) 💤 | 84 | 4 | — |
<!-- AUTOGEN-REPOS-END -->

---

## What it does

- Collects daily snapshots of stars, forks, watchers and open issues for every tracked repo
- Discovers new trending repos automatically every Monday using the GitHub Search API
- Shows each repo's GitHub description and topics in the dashboard, refreshed with every daily snapshot
- Writes a weekly report every Monday to [`reports/`](./reports/README.md): top 10 by stars gained, top 10 by growth rate, newly tracked repos; unusual jumps (over 50% in a week or 25% in a day) are marked ⚠️
- Fails the run when no repo could be collected (bad token, no network), and checks the live dashboard layout at 1440, 1024, 768 and 390 px after each collect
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
