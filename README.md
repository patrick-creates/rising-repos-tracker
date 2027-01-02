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

> Auto-updated daily — last refreshed 2027-01-02

| Metric | Value |
|---|---|
| Repos tracked | **260** (71 stalled 💤) |
| Total stars | **13,753,062** |
| Total forks | **1,955,566** |
| Fastest growing | **blood** ⚠️ (+3698.0/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [anomalyco/blood](https://github.com/anomalyco/blood) ⚠️ | 37,125 | +3698.0 |
| 2 | [stablyai/orca](https://github.com/stablyai/orca) | 230,845 | +2619.0 |
| 3 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 89,548 | +1747.5 |
| 4 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 120,985 | +1112.6 |
| 5 | [morluto/rea](https://github.com/morluto/rea) ⚠️ | 520,138 | +1086.3 |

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
| [morluto/rea](https://github.com/morluto/rea) ⚠️ | 520,138 | 122,632 | +1086.3 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 397,296 | 83,376 | +56.9 |
| [obra/superpowers](https://github.com/obra/superpowers) | 347,192 | 30,768 | +519.8 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 333,398 | 48,509 | +598.8 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 278,937 | 64,210 | +369.5 |
| [stablyai/orca](https://github.com/stablyai/orca) | 230,845 | 15,147 | +2619.0 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 224,192 | 13,427 | +681.0 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 206,122 | 15,940 | +219.5 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,882 | 45,741 | +21.0 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 181,963 | 22,998 | +94.1 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 178,277 | 18,398 | +684.5 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 168,379 | 16,247 | +400.2 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 165,797 | 10,718 | +232.5 |
| [langgenius/dify](https://github.com/langgenius/dify) | 164,117 | 26,103 | +59.8 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 162,729 | 23,559 | +87.7 |
| [github/spec-kit](https://github.com/github/spec-kit) | 157,994 | 14,164 | +148.1 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 151,451 | 25,431 | +37.6 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 139,566 | 15,661 | +588.8 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 136,451 | 9,311 | +387.8 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 135,296 | 8,309 | +474.5 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 132,444 | 11,897 | +522.5 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 129,990 | 7,641 | +182.9 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 126,387 | 68,352 | +54.8 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 126,356 | 21,008 | +244.4 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 124,940 | 11,110 | +117.0 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 120,985 | 19,591 | +1112.6 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 118,560 | 11,701 | +789.1 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 117,049 | 8,034 | +480.1 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 114,393 | 12,759 | +120.2 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 111,106 | 14,275 | +172.9 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 104,429 | 3,064 | +377.4 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 100,067 | 27,165 | +66.5 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 99,043 | 15,908 | +238.6 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 96,852 | 13,072 | +69.0 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 96,797 | 14,835 | +178.9 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 92,634 | 12,706 | +249.6 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 92,383 | 16,623 | +205.4 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 92,260 | 6,005 | +121.6 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 91,590 | 11,407 | +101.7 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 89,548 | 3,652 | +1747.5 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 89,431 | 7,995 | +324.2 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,966 | 58,002 | — |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 87,055 | 16,521 | +22.5 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 86,785 | 8,145 | +204.0 |
| [blader/humanizer](https://github.com/blader/humanizer) | 86,670 | 6,919 | +343.2 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 85,993 | 10,101 | +106.7 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 84,864 | 15,369 | +113.1 |
| [usestrix/strix](https://github.com/usestrix/strix) | 83,923 | 10,002 | +171.0 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82,962 | 6,618 | +51.8 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 82,656 | 10,710 | +59.1 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 82,255 | 13,034 | +33.5 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 81,143 | 8,849 | +20.7 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 79,331 | 60,637 | +119.2 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 78,935 | 13,267 | +43.8 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 78,197 | 5,331 | +63.3 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 77,647 | 7,439 | +267.3 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 77,624 | 24,257 | +108.6 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 75,833 | 12,272 | +61.2 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,690 | 5,868 | +13.1 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 70,682 | 10,587 | +220.9 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,289 | 13,396 | +4.8 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 66,528 | 14,640 | +71.8 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 65,155 | 4,641 | +163.7 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,942 | 13,222 | +24.6 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 64,357 | 8,190 | +88.1 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 62,705 | 7,439 | +68.4 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 62,512 | 4,872 | +152.6 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 62,425 | 5,434 | +101.9 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 62,407 | 4,738 | +98.7 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 62,276 | 22,496 | +1071.3 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 61,670 | 9,434 | +58.1 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 61,271 | 5,159 | +66.0 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 61,261 | 7,727 | +15.5 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 60,452 | 4,191 | +151.8 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 57,180 | 4,592 | +106.6 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,685 | 6,496 | +29.2 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 56,295 | 8,088 | +184.7 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,636 | 25,049 | +0.9 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,647 | 11,297 | +24.0 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 54,543 | 13,358 | +53.7 |
| [yetone/magpie](https://github.com/yetone/magpie) | 54,321 | 5,214 | +309.9 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 51,189 | 8,890 | +22.5 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 51,124 | 5,545 | +70.1 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,678 | 5,233 | +11.2 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 50,619 | 11,792 | +183.1 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 50,556 | 4,221 | +34.1 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 49,096 | 3,946 | +40.6 |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 49,037 | 7,942 | +950.9 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 48,835 | 10,067 | +35.4 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,694 | 10,565 | +16.9 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 48,635 | 2,787 | +50.4 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 48,476 | 10,600 | +50.9 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) 💤 | 47,290 | 1,867 | — |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 47,134 | 8,237 | +46.3 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 45,722 | 3,009 | +367.2 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 45,532 | 6,101 | +123.7 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 45,210 | 7,043 | +189.0 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 44,380 | 3,839 | +40.7 |
| [wshobson/agents](https://github.com/wshobson/agents) | 44,357 | 4,707 | +39.6 |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 44,046 | 3,403 | +769.2 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,411 | 4,252 | +13.6 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,929 | 4,473 | +10.7 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 42,649 | 2,820 | +103.2 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 42,631 | 5,697 | +27.8 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 42,398 | 5,159 | +66.3 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 41,775 | 6,073 | +45.6 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 41,518 | 3,611 | +270.7 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 41,503 | 4,467 | +64.3 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,502 | 3,697 | +11.1 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,322 | 3,631 | +3.7 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 40,761 | 5,890 | +68.4 |
| [google/langextract](https://github.com/google/langextract) | 40,205 | 2,867 | +25.2 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,928 | 6,223 | +0.6 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 39,387 | 3,535 | +18.5 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,874 | 3,406 | +14.9 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 38,488 | 4,778 | +47.2 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,647 | 6,874 | +4.6 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 37,520 | 4,935 | +107.3 |
| [anomalyco/blood](https://github.com/anomalyco/blood) ⚠️ | 37,125 | 1,967 | +3698.0 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 35,792 | 2,643 | — |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 35,718 | 3,207 | +115.5 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 35,419 | 2,672 | +61.3 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 35,259 | 4,691 | +362.3 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 35,108 | 3,683 | +15.8 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) 💤 | 34,914 | 9,118 | +9.0 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 34,446 | 2,374 | +23.3 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 34,033 | 3,342 | +82.3 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 34,020 | 4,079 | +60.4 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,998 | 5,150 | +11.0 |
| [decolua/9router](https://github.com/decolua/9router) | 33,874 | 6,614 | +25.9 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,359 | 3,070 | +11.1 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,994 | 2,076 | +12.6 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 32,353 | 4,609 | +19.4 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 31,971 | 4,707 | +82.1 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,786 | 3,152 | +15.5 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 31,643 | 3,488 | +70.7 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 31,582 | 2,921 | +99.1 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 31,245 | 2,810 | +16.6 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,932 | 2,647 | +4.6 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 29,832 | 2,249 | +67.1 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,470 | 1,370 | +4.2 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,384 | 2,800 | +10.5 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) 💤 | 29,144 | 3,095 | +8.4 |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,925 | 2,392 | +19.5 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 28,875 | 2,179 | +142.0 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,673 | 2,667 | — |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 28,572 | 3,968 | +109.0 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 27,878 | 1,362 | +148.3 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,733 | 3,196 | +32.3 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 27,182 | 3,410 | +40.9 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,887 | 4,082 | +5.7 |
| [jundot/omlx](https://github.com/jundot/omlx) | 26,705 | 2,598 | +84.4 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,807 | 1,132 | +4.1 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 25,046 | 2,572 | +75.7 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,968 | 2,573 | +10.0 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 24,370 | 2,857 | +70.5 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 24,018 | 2,386 | +15.8 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) 💤 | 23,793 | 842 | +8.6 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 23,154 | 2,142 | +75.0 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 23,056 | 3,655 | +18.8 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,496 | 1,707 | +0.4 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 22,226 | 2,912 | +8.1 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 22,000 | 2,219 | +112.8 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,877 | 3,141 | +1.4 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 21,626 | 1,706 | +42.7 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 21,210 | 2,635 | +17.2 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,780 | 2,013 | +6.9 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 20,026 | 1,226 | +3.5 |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) 💤 | 19,947 | 2,905 | +7.9 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,758 | 8,472 | — |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,657 | 1,950 | +10.0 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 19,481 | 5,152 | +52.8 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) | 19,395 | 1,779 | +12.4 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) 💤 | 19,351 | 690 | +4.9 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 19,267 | 1,603 | +13.7 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 19,186 | 1,620 | +199.6 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,750 | 1,928 | +21.0 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,471 | 2,218 | +26.4 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,284 | 2,269 | — |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 18,177 | 2,658 | +24.6 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,803 | 1,628 | +23.6 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,719 | 1,937 | +7.4 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 17,710 | 3,604 | +119.6 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) 💤 | 17,616 | 2,533 | +9.5 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) 💤 | 17,488 | 1,747 | +1.5 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 17,349 | 1,903 | +39.5 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,189 | 1,778 | +1.4 |
| [yc-software/qm](https://github.com/yc-software/qm) | 16,762 | 2,087 | +6.8 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 16,535 | 2,184 | +108.5 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) 💤 | 16,312 | 1,250 | +8.6 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,304 | 1,802 | +6.0 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) 💤 | 15,974 | 8,587 | +8.8 |
| [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | 15,719 | 1,372 | +207.3 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,592 | 1,635 | +6.2 |
| [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) | 15,085 | 1,054 | +288.0 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,981 | 1,279 | +14.6 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,947 | 3,247 | +0.4 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,809 | 3,000 | +21.5 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,706 | 1,113 | +1.7 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,252 | 1,034 | +7.0 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 14,168 | 1,984 | +47.3 |
| [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) | 14,117 | 3,519 | +187.2 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,854 | 643 | +4.2 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,818 | 1,490 | +0.5 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 13,497 | 2,453 | +75.6 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,748 | 1,160 | +6.1 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) 💤 | 12,238 | 976 | +8.5 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) | 12,203 | 1,518 | +11.8 |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,927 | 1,084 | +11.4 |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,924 | 1,700 | +32.9 |
| [superdesigndev/treg](https://github.com/superdesigndev/treg) | 11,825 | 1,440 | +53.1 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,808 | 3,178 | — |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,555 | 1,910 | +17.6 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) 💤 | 11,488 | 1,049 | +5.5 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,344 | 866 | +15.2 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,263 | 716 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,261 | 5,619 | +2.0 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) | 11,203 | 1,181 | +34.6 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,086 | 1,800 | +0.3 |
| [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | 10,883 | 1,411 | +97.2 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,862 | 1,837 | +11.3 |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | 10,720 | 885 | +154.3 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,607 | 772 | +20.8 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,479 | 833 | +2.0 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) 💤 | 10,447 | 905 | +2.9 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,385 | 7,582 | +1.0 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 10,118 | 378 | +5.8 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 9,844 | 733 | +50.4 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,754 | 724 | +0.4 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,444 | 1,156 | +14.6 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 9,400 | 367 | +33.5 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,965 | 922 | +1.0 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 8,818 | 832 | +43.5 |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) 💤 | 8,748 | 780 | +5.4 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,729 | 850 | — |
| [thinkrail/thinkrail](https://github.com/thinkrail/thinkrail) 💤 | 8,660 | 576 | +4.5 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) | 8,624 | 930 | +10.3 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,463 | 652 | — |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 8,289 | 1,258 | +65.6 |
| [ZSeven-W/op-studio](https://github.com/ZSeven-W/op-studio) | 8,200 | 710 | +25.8 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,138 | 197 | +0.3 |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 7,715 | 671 | +89.9 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,581 | 1,127 | — |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,336 | 576 | +3.2 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) 💤 | 7,216 | 2,457 | +4.0 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,107 | 601 | — |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,972 | 402 | +2.6 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,933 | 479 | +1.2 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,687 | 259 | +1.9 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) 💤 | 6,680 | 654 | +0.1 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) 💤 | 6,555 | 1,062 | +3.3 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) 💤 | 6,525 | 322 | +4.1 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) 💤 | 6,457 | 508 | +6.8 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,266 | 608 | +0.1 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,066 | 421 | +0.2 |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,587 | 454 | +17.7 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,947 | 497 | +33.2 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) 💤 | 4,309 | 1,048 | +4.3 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,183 | 484 | +1.9 |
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
