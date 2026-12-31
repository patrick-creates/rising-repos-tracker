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

> Auto-updated daily — last refreshed 2026-12-31

| Metric | Value |
|---|---|
| Repos tracked | **260** (73 stalled 💤) |
| Total stars | **13,701,109** |
| Total forks | **1,948,908** |
| Fastest growing | **blood** ⚠️ (+4056.3/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [anomalyco/blood](https://github.com/anomalyco/blood) ⚠️ | 30,804 | +4056.3 |
| 2 | [stablyai/orca](https://github.com/stablyai/orca) | 227,627 | +2608.1 |
| 3 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 86,853 | +1689.7 |
| 4 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 119,027 | +1093.8 |
| 5 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 60,519 | +1066.6 |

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
| [morluto/rea](https://github.com/morluto/rea) ⚠️ | 517,939 | 122,348 | +1062.7 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 397,187 | 83,333 | +55.3 |
| [obra/superpowers](https://github.com/obra/superpowers) | 346,432 | 30,689 | +529.3 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 332,488 | 48,360 | +598.4 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 278,484 | 64,000 | +365.4 |
| [stablyai/orca](https://github.com/stablyai/orca) | 227,627 | 14,880 | +2608.1 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 223,005 | 13,304 | +669.1 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 205,744 | 15,877 | +214.3 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,848 | 45,744 | +20.0 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 181,881 | 22,983 | +94.8 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 177,090 | 18,287 | +671.6 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 167,403 | 16,162 | +384.2 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 165,484 | 10,704 | +232.4 |
| [langgenius/dify](https://github.com/langgenius/dify) | 164,032 | 26,074 | +59.7 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 162,591 | 23,542 | +86.6 |
| [github/spec-kit](https://github.com/github/spec-kit) | 157,727 | 14,134 | +146.3 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 151,392 | 25,426 | +38.0 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 138,635 | 15,552 | +574.0 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 135,753 | 9,236 | +386.9 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 134,467 | 8,228 | +472.1 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 131,599 | 11,799 | +504.6 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 129,697 | 7,612 | +182.2 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 126,316 | 68,312 | +54.4 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 125,851 | 20,934 | +237.9 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 124,741 | 11,075 | +118.5 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 119,027 | 19,359 | +1093.8 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 117,420 | 11,462 | +777.2 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 116,157 | 7,979 | +467.0 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 114,218 | 12,740 | +120.7 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 110,950 | 14,270 | +171.8 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 103,702 | 3,051 | +383.9 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 99,959 | 27,101 | +66.1 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 98,254 | 15,787 | +219.5 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 96,760 | 13,056 | +68.7 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 96,628 | 14,802 | +174.5 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 92,196 | 12,630 | +242.9 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 91,955 | 5,981 | +117.0 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 91,908 | 16,550 | +198.6 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 91,522 | 11,394 | +104.6 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 89,115 | 7,943 | +340.0 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,961 | 58,032 | — |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 87,034 | 16,516 | +23.2 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 86,853 | 3,579 | +1689.7 |
| [blader/humanizer](https://github.com/blader/humanizer) | 86,217 | 6,868 | +344.3 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 86,153 | 8,090 | +185.0 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 85,804 | 10,088 | +101.8 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 84,767 | 15,337 | +113.4 |
| [usestrix/strix](https://github.com/usestrix/strix) | 83,606 | 9,941 | +166.7 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82,844 | 6,601 | +52.4 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 82,564 | 10,680 | +58.9 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 82,218 | 13,032 | +34.2 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 81,118 | 8,849 | +20.7 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 79,198 | 60,568 | +119.3 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 78,871 | 13,260 | +42.4 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 78,133 | 5,330 | +64.6 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 77,472 | 24,227 | +109.5 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 77,313 | 7,422 | +257.4 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 75,732 | 12,263 | +61.0 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,674 | 5,865 | +13.9 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 70,288 | 10,520 | +216.1 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,279 | 13,396 | +4.4 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 66,466 | 14,593 | +73.1 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 65,050 | 4,629 | +165.4 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,905 | 13,212 | +24.8 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 64,184 | 8,164 | +84.3 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 62,627 | 7,424 | +69.2 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 62,427 | 4,864 | +157.6 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 62,284 | 5,426 | +103.1 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 62,281 | 4,723 | +100.0 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 61,571 | 9,414 | +57.5 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 61,216 | 7,726 | +14.5 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 61,152 | 5,156 | +65.5 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 60,519 | 21,827 | +1066.6 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 60,343 | 4,185 | +157.8 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 57,029 | 4,572 | +106.8 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,621 | 6,481 | +28.8 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 56,102 | 8,052 | +180.8 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,637 | 25,051 | +0.9 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,617 | 11,303 | +23.6 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 54,488 | 13,340 | +54.7 |
| [yetone/magpie](https://github.com/yetone/magpie) | 53,950 | 5,179 | +319.9 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 51,137 | 8,879 | +21.8 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 51,021 | 5,522 | +70.3 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,658 | 5,227 | +10.7 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 50,515 | 4,215 | +35.3 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 50,475 | 11,672 | +192.2 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 49,040 | 3,937 | +40.7 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 48,797 | 10,056 | +35.3 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,632 | 10,546 | +15.5 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 48,576 | 2,787 | +50.2 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 48,442 | 10,587 | +51.9 |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 48,078 | 7,839 | +1045.2 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) 💤 | 47,295 | 1,869 | — |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 47,061 | 8,225 | +46.3 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 45,418 | 2,986 | +358.6 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 45,278 | 6,063 | +119.5 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 45,064 | 7,013 | +187.5 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 44,337 | 3,823 | +41.1 |
| [wshobson/agents](https://github.com/wshobson/agents) | 44,304 | 4,698 | +39.6 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,397 | 4,251 | +14.0 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,916 | 4,468 | +11.0 |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 42,908 | 3,297 | +809.2 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 42,587 | 5,689 | +28.0 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 42,298 | 5,130 | +66.1 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 42,226 | 2,797 | +90.0 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 41,707 | 6,077 | +50.3 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,484 | 3,695 | +11.1 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 41,403 | 4,455 | +64.6 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 41,375 | 3,586 | +322.4 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,312 | 3,629 | +3.1 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 40,355 | 5,830 | +58.8 |
| [google/langextract](https://github.com/google/langextract) | 40,160 | 2,855 | +24.4 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,922 | 6,224 | +0.6 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 39,366 | 3,536 | +18.3 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,850 | 3,400 | +15.9 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 38,426 | 4,763 | +47.0 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,645 | 6,878 | +4.8 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 37,395 | 4,916 | +114.3 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 35,805 | 2,646 | — |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 35,539 | 3,189 | +114.8 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 35,350 | 2,666 | +65.4 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 35,100 | 3,682 | +16.3 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) 💤 | 34,904 | 9,125 | +9.5 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 34,836 | 4,626 | +372.9 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 34,414 | 2,373 | +23.3 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 33,995 | 3,329 | +81.9 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) 💤 | 33,961 | 5,143 | +9.9 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 33,915 | 4,066 | +62.6 |
| [decolua/9router](https://github.com/decolua/9router) | 33,809 | 6,603 | +24.7 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,347 | 3,066 | +11.3 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,987 | 2,074 | +13.1 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 32,333 | 4,610 | +20.2 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 31,839 | 4,675 | +80.5 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,763 | 3,149 | +15.3 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 31,559 | 3,480 | +71.6 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 31,328 | 2,892 | +95.8 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 31,212 | 2,809 | +16.4 |
| [anomalyco/blood](https://github.com/anomalyco/blood) ⚠️ | 30,804 | 1,527 | +4056.3 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,883 | 2,640 | +3.3 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 29,779 | 2,242 | +70.2 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,464 | 1,368 | +4.2 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,358 | 2,799 | +10.1 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) 💤 | 29,128 | 3,095 | +8.3 |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,897 | 2,390 | +19.4 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 28,781 | 2,164 | +146.1 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,675 | 2,669 | — |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 28,311 | 3,924 | +106.2 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 28,089 | 1,358 | +163.2 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,704 | 3,193 | +33.7 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 27,135 | 3,405 | +40.1 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,882 | 4,083 | +5.8 |
| [jundot/omlx](https://github.com/jundot/omlx) | 26,626 | 2,587 | +82.6 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,798 | 1,132 | +4.0 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 25,003 | 2,565 | +75.4 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,942 | 2,571 | +9.7 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 24,304 | 2,850 | +69.7 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,998 | 2,380 | +16.3 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) 💤 | 23,780 | 839 | +8.5 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 23,103 | 2,132 | +75.8 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 23,033 | 3,653 | +18.8 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,498 | 1,707 | +0.7 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 22,210 | 2,913 | +7.9 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,880 | 3,142 | +1.3 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 21,847 | 2,202 | +115.8 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 21,575 | 1,703 | +43.8 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 21,175 | 2,630 | +17.5 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,769 | 2,011 | +6.9 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 20,027 | 1,228 | +3.8 |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) 💤 | 19,945 | 2,906 | +8.3 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,763 | 8,477 | — |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,645 | 1,947 | +10.5 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) | 19,389 | 1,779 | +12.3 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 19,374 | 5,082 | +50.5 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) 💤 | 19,358 | 687 | +8.7 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 19,264 | 1,597 | +14.2 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 18,960 | 1,599 | +210.4 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,715 | 1,920 | +21.1 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,469 | 2,216 | +38.5 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,289 | 2,270 | — |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 18,146 | 2,652 | +24.3 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,784 | 1,626 | +24.6 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,718 | 1,930 | +7.7 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) 💤 | 17,607 | 2,528 | +9.8 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 17,549 | 3,560 | +115.9 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) 💤 | 17,486 | 1,747 | +1.5 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 17,304 | 1,901 | +40.2 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,180 | 1,778 | +1.3 |
| [yc-software/qm](https://github.com/yc-software/qm) | 16,752 | 2,083 | +8.0 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 16,337 | 2,169 | +103.4 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) 💤 | 16,306 | 1,248 | +9.1 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,299 | 1,804 | +6.1 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) 💤 | 15,961 | 8,594 | +9.2 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,585 | 1,633 | +6.2 |
| [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | 15,501 | 1,342 | +218.8 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,960 | 1,275 | +14.6 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,947 | 3,247 | +0.5 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,768 | 2,996 | +20.9 |
| [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) | 14,716 | 1,026 | +357.0 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,702 | 1,114 | +1.8 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,244 | 1,032 | +6.9 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 14,148 | 1,985 | +48.2 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,854 | 643 | +4.5 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,812 | 1,488 | +0.4 |
| [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) | 13,595 | 3,435 | +178.5 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 13,369 | 2,435 | +74.4 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,737 | 1,159 | +6.1 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) 💤 | 12,228 | 968 | +8.7 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) | 12,199 | 1,516 | +11.6 |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,919 | 1,084 | +11.7 |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,882 | 1,694 | +33.3 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,814 | 3,180 | — |
| [superdesigndev/treg](https://github.com/superdesigndev/treg) | 11,787 | 1,423 | +59.9 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,490 | 1,896 | +16.3 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) 💤 | 11,482 | 1,048 | +7.5 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,297 | 854 | +14.6 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,261 | 716 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,260 | 5,622 | +2.1 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) | 11,112 | 1,171 | +31.7 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,083 | 1,801 | +0.3 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,843 | 1,835 | +11.6 |
| [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | 10,778 | 1,386 | +102.5 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,603 | 771 | +20.9 |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | 10,481 | 868 | +158.4 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,475 | 832 | +2.0 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) 💤 | 10,440 | 905 | +2.9 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,385 | 7,588 | +0.9 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 10,117 | 377 | +6.0 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 9,812 | 727 | +50.4 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,753 | 725 | +0.5 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,436 | 1,153 | +14.9 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 9,377 | 368 | +37.3 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,965 | 922 | +1.0 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 8,791 | 830 | +45.5 |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) 💤 | 8,742 | 778 | +5.5 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,731 | 851 | — |
| [thinkrail/thinkrail](https://github.com/thinkrail/thinkrail) 💤 | 8,664 | 574 | +4.8 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) 💤 | 8,531 | 921 | +7.3 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,465 | 654 | +0.1 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 8,226 | 1,244 | +74.7 |
| [ZSeven-W/op-studio](https://github.com/ZSeven-W/op-studio) | 8,177 | 707 | +25.5 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,138 | 197 | +0.3 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,581 | 1,129 | — |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 7,532 | 658 | +92.4 |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,331 | 577 | +3.2 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) 💤 | 7,210 | 2,457 | +3.9 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,108 | 597 | — |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,965 | 401 | +2.4 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,930 | 479 | +1.2 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,684 | 259 | +1.8 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) 💤 | 6,682 | 652 | +0.3 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) 💤 | 6,547 | 1,051 | +3.1 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) 💤 | 6,523 | 321 | +4.4 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) 💤 | 6,451 | 508 | +7.1 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,266 | 608 | +0.2 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,065 | 420 | +0.2 |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,574 | 454 | +18.8 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,737 | 495 | +27.2 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) 💤 | 4,308 | 1,048 | +4.6 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,183 | 484 | +2.0 |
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
