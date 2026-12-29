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

> Auto-updated daily — last refreshed 2026-12-29

| Metric | Value |
|---|---|
| Repos tracked | **260** (63 stalled 💤) |
| Total stars | **13,630,141** |
| Total forks | **1,940,351** |
| Fastest growing | **blood** ⚠️ (+2780.0/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [anomalyco/blood](https://github.com/anomalyco/blood) ⚠️ | 21,415 | +2780.0 |
| 2 | [stablyai/orca](https://github.com/stablyai/orca) | 222,100 | +2583.8 |
| 3 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 84,246 | +1660.8 |
| 4 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) ⚠️ | 46,732 | +1138.3 |
| 5 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 116,403 | +1097.4 |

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
| [morluto/rea](https://github.com/morluto/rea) ⚠️ | 515,066 | 121,951 | +1073.0 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 397,012 | 83,299 | +52.7 |
| [obra/superpowers](https://github.com/obra/superpowers) | 345,377 | 30,608 | +527.8 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 331,443 | 48,234 | +622.5 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 277,197 | 63,755 | +342.6 |
| [stablyai/orca](https://github.com/stablyai/orca) | 222,100 | 14,497 | +2583.8 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 221,590 | 13,195 | +680.8 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 205,268 | 15,831 | +210.8 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,817 | 45,749 | +20.0 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 181,766 | 22,974 | +97.4 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 175,437 | 18,167 | +654.9 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 166,259 | 16,076 | +381.0 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 164,940 | 10,671 | +233.2 |
| [langgenius/dify](https://github.com/langgenius/dify) | 163,934 | 26,047 | +60.9 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 162,424 | 23,524 | +87.7 |
| [github/spec-kit](https://github.com/github/spec-kit) | 157,491 | 14,117 | +155.2 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 151,332 | 25,417 | +39.8 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 137,591 | 15,438 | +582.1 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 134,858 | 9,185 | +399.8 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 132,545 | 8,132 | +458.2 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 129,664 | 11,653 | +462.2 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 129,371 | 7,576 | +191.4 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 126,211 | 68,246 | +56.1 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 125,146 | 20,856 | +235.3 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 124,502 | 11,043 | +131.4 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 116,403 | 19,015 | +1097.4 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 116,062 | 11,214 | +788.2 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 115,245 | 7,927 | +462.9 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 113,966 | 12,723 | +127.6 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 110,773 | 14,257 | +176.6 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 102,889 | 3,027 | +415.9 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 99,823 | 26,986 | +66.9 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 97,569 | 15,651 | +216.3 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 96,650 | 13,034 | +70.2 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 96,421 | 14,774 | +170.2 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 91,803 | 12,577 | +253.0 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 91,647 | 5,964 | +115.7 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 91,499 | 16,477 | +201.2 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 91,362 | 11,376 | +105.8 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,964 | 58,056 | — |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 88,623 | 7,871 | +380.9 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 87,007 | 16,521 | +25.1 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 85,689 | 8,044 | +173.6 |
| [blader/humanizer](https://github.com/blader/humanizer) | 85,609 | 6,820 | +357.9 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 85,591 | 10,061 | +98.3 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 84,596 | 15,306 | +116.0 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 84,246 | 3,495 | +1660.8 |
| [usestrix/strix](https://github.com/usestrix/strix) | 83,166 | 9,846 | +164.7 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82,729 | 6,588 | +53.7 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 82,445 | 10,635 | +62.7 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 82,166 | 13,027 | +37.1 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 81,071 | 8,843 | +21.1 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 78,933 | 60,470 | +121.2 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 78,816 | 13,256 | +41.9 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 78,042 | 5,324 | +69.0 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 77,345 | 24,227 | +114.6 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 76,827 | 7,392 | +244.2 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 75,552 | 12,246 | +65.8 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,669 | 5,859 | +16.3 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 69,295 | 10,399 | +199.8 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,283 | 13,406 | +5.0 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 66,354 | 14,522 | +74.7 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 64,944 | 4,623 | +172.1 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,853 | 13,199 | +24.7 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 64,023 | 8,141 | +84.4 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 62,497 | 7,413 | +76.0 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 62,319 | 4,847 | +171.8 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 62,120 | 5,415 | +106.9 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 62,108 | 4,708 | +103.8 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 61,482 | 9,408 | +59.7 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 61,187 | 7,725 | +14.4 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 61,019 | 5,151 | +66.1 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 60,214 | 4,171 | +178.4 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 57,406 | 20,558 | +1061.7 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 56,814 | 4,561 | +111.4 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,565 | 6,484 | +30.4 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 55,882 | 8,001 | +178.0 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,633 | 25,057 | +1.1 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,594 | 11,301 | +24.1 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 54,395 | 13,313 | +56.2 |
| [yetone/magpie](https://github.com/yetone/magpie) | 53,288 | 5,117 | +338.5 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 51,067 | 8,864 | +21.2 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 50,889 | 5,508 | +75.2 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,648 | 5,223 | +11.4 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 50,455 | 4,203 | +37.8 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 50,303 | 11,564 | +214.8 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 48,979 | 3,917 | +42.1 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 48,731 | 10,040 | +36.5 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,582 | 10,522 | +15.1 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 48,503 | 2,784 | +52.0 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 48,326 | 10,565 | +51.8 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) 💤 | 47,307 | 1,866 | — |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 46,964 | 8,204 | +46.5 |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) ⚠️ | 46,732 | 7,655 | +1138.3 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 45,134 | 2,969 | +351.6 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 44,987 | 6,005 | +120.7 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 44,764 | 6,989 | +182.7 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 44,250 | 3,811 | +41.5 |
| [wshobson/agents](https://github.com/wshobson/agents) | 44,240 | 4,690 | +39.9 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,377 | 4,247 | +14.2 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,893 | 4,454 | +10.8 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 42,540 | 5,674 | +29.1 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 42,181 | 5,104 | +68.4 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 42,105 | 2,783 | +87.3 |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 41,661 | 3,182 | +855.6 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 41,629 | 6,074 | +53.8 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,461 | 3,694 | +11.3 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,317 | 3,625 | +3.2 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 41,286 | 3,574 | +398.2 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 41,240 | 4,430 | +65.5 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 40,236 | 5,809 | +59.8 |
| [google/langextract](https://github.com/google/langextract) | 40,090 | 2,840 | +22.8 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,926 | 6,221 | +0.8 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 39,324 | 3,531 | +18.8 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,823 | 3,390 | +17.1 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 38,339 | 4,749 | +47.4 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,638 | 6,878 | +5.0 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 37,216 | 4,885 | +133.9 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 35,828 | 2,644 | — |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 35,268 | 2,661 | +70.6 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 35,076 | 3,678 | +16.8 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 34,992 | 3,148 | +105.8 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,903 | 9,129 | +10.6 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 34,379 | 2,368 | +24.0 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 34,330 | 4,558 | +388.5 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) 💤 | 33,937 | 5,137 | +9.7 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 33,933 | 3,314 | +85.1 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 33,788 | 4,060 | +64.7 |
| [decolua/9router](https://github.com/decolua/9router) | 33,744 | 6,578 | +25.4 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,326 | 3,058 | +11.8 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,959 | 2,068 | +13.0 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 32,299 | 4,602 | +21.1 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,741 | 3,145 | +16.0 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 31,712 | 4,653 | +82.2 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 31,423 | 3,461 | +76.1 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 31,179 | 2,807 | +17.0 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 31,101 | 2,868 | +98.4 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,832 | 2,634 | +1.7 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 29,713 | 2,237 | +79.6 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,452 | 1,367 | +4.1 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,338 | 2,796 | +11.2 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) 💤 | 29,102 | 3,095 | +8.4 |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,861 | 2,383 | +19.3 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,674 | 2,670 | — |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 28,622 | 2,146 | +153.6 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 28,085 | 3,879 | +114.7 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 28,062 | 1,354 | +179.3 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,664 | 3,191 | +44.8 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 27,072 | 3,393 | +39.9 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,869 | 4,081 | +5.8 |
| [jundot/omlx](https://github.com/jundot/omlx) | 26,538 | 2,569 | +82.0 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,785 | 1,134 | +3.8 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 24,949 | 2,560 | +75.9 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,918 | 2,565 | +9.5 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 24,251 | 2,836 | +70.0 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,966 | 2,381 | +17.3 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) 💤 | 23,769 | 839 | +8.9 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 23,004 | 3,646 | +20.5 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 22,972 | 2,121 | +75.4 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,497 | 1,706 | +0.8 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 22,204 | 2,916 | +8.0 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,877 | 3,143 | +1.4 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 21,456 | 1,694 | +45.6 |
| [anomalyco/blood](https://github.com/anomalyco/blood) ⚠️ | 21,415 | 923 | +2780.0 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 21,369 | 2,160 | +104.6 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 21,132 | 2,627 | +23.0 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,758 | 2,006 | +7.2 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 20,028 | 1,228 | +4.1 |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) 💤 | 19,938 | 2,899 | +9.0 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,775 | 8,480 | — |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,618 | 1,946 | +10.6 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) | 19,377 | 1,775 | +12.0 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) 💤 | 19,304 | 684 | — |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 19,280 | 5,009 | +52.7 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 19,246 | 1,594 | +15.3 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 18,707 | 1,573 | +233.3 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,686 | 1,909 | +22.6 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,463 | 2,217 | +63.1 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,290 | 2,270 | +0.1 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 18,110 | 2,647 | +24.3 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,769 | 1,620 | +28.0 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,701 | 1,918 | +7.9 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,587 | 2,530 | +10.0 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) 💤 | 17,483 | 1,750 | +1.7 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 17,260 | 1,899 | +42.1 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 17,225 | 3,486 | +107.8 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,174 | 1,778 | +1.3 |
| [yc-software/qm](https://github.com/yc-software/qm) | 16,736 | 2,078 | +8.0 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,297 | 1,249 | +10.0 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,289 | 1,801 | +6.1 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 16,154 | 2,144 | +100.9 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,952 | 8,596 | +11.0 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,574 | 1,625 | +6.2 |
| [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | 15,082 | 1,307 | +220.1 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,946 | 3,250 | +0.4 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,929 | 1,266 | +15.1 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,736 | 2,994 | +22.0 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,700 | 1,115 | +1.7 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,228 | 1,025 | +6.8 |
| [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) | 14,200 | 994 | +555.0 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 14,107 | 1,980 | +49.0 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,847 | 641 | +4.5 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,811 | 1,488 | +0.4 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 13,213 | 2,413 | +75.4 |
| [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) | 12,969 | 3,315 | +160.6 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,725 | 1,155 | +6.4 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) 💤 | 12,214 | 963 | +9.0 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) | 12,172 | 1,510 | +11.0 |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,897 | 1,079 | +11.7 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,828 | 3,181 | — |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,768 | 1,675 | +32.4 |
| [superdesigndev/treg](https://github.com/superdesigndev/treg) | 11,680 | 1,398 | +61.5 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,485 | 1,048 | +10.9 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,428 | 1,885 | +16.3 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,279 | 851 | +16.3 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,260 | 716 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,256 | 5,623 | +2.1 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,081 | 1,801 | +0.4 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) | 10,972 | 1,161 | +27.1 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,822 | 1,835 | +12.2 |
| [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | 10,648 | 1,366 | +107.5 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,594 | 768 | +21.1 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,471 | 832 | +2.0 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) 💤 | 10,430 | 904 | +2.9 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,380 | 7,590 | +1.0 |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | 10,198 | 839 | +160.7 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 10,105 | 372 | +5.9 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 9,780 | 724 | +51.6 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,752 | 723 | +0.3 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,392 | 1,154 | +14.2 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 9,336 | 362 | +42.3 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,963 | 919 | +0.9 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 8,760 | 829 | +53.2 |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) 💤 | 8,733 | 777 | +5.8 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,729 | 852 | — |
| [thinkrail/thinkrail](https://github.com/thinkrail/thinkrail) 💤 | 8,649 | 574 | +5.2 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,466 | 653 | +0.1 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) 💤 | 8,393 | 902 | +3.8 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 8,155 | 1,229 | +90.2 |
| [ZSeven-W/op-studio](https://github.com/ZSeven-W/op-studio) | 8,145 | 702 | +24.8 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,137 | 197 | +0.3 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,584 | 1,128 | — |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,328 | 577 | +3.3 |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 7,221 | 633 | +101.1 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,208 | 2,456 | +4.1 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,109 | 596 | — |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,958 | 398 | +2.4 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,928 | 477 | +1.5 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,682 | 652 | +0.3 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,681 | 257 | +1.7 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,543 | 1,037 | +3.3 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) 💤 | 6,510 | 319 | +4.9 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,430 | 505 | +6.9 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,265 | 608 | +0.1 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,064 | 420 | — |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,561 | 458 | +21.9 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,543 | 494 | +20.8 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,305 | 1,047 | +4.9 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,182 | 481 | +2.2 |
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
