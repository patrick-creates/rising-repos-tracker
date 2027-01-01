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

> Auto-updated daily — last refreshed 2027-01-01

| Metric | Value |
|---|---|
| Repos tracked | **260** (73 stalled 💤) |
| Total stars | **13,726,037** |
| Total forks | **1,952,129** |
| Fastest growing | **blood** ⚠️ (+3850.3/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [anomalyco/blood](https://github.com/anomalyco/blood) ⚠️ | 34,036 | +3850.3 |
| 2 | [stablyai/orca](https://github.com/stablyai/orca) | 229,192 | +2652.3 |
| 3 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 88,249 | +1763.0 |
| 4 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 119,994 | +1116.8 |
| 5 | [morluto/rea](https://github.com/morluto/rea) ⚠️ | 518,914 | +1081.6 |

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
| [morluto/rea](https://github.com/morluto/rea) ⚠️ | 518,914 | 122,475 | +1081.6 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 397,241 | 83,363 | +57.0 |
| [obra/superpowers](https://github.com/obra/superpowers) | 346,779 | 30,737 | +523.5 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 332,914 | 48,427 | +602.8 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 278,680 | 64,085 | +373.4 |
| [stablyai/orca](https://github.com/stablyai/orca) | 229,192 | 15,014 | +2652.3 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 223,528 | 13,363 | +681.6 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 205,939 | 15,910 | +220.8 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,867 | 45,743 | +21.2 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 181,914 | 22,985 | +95.6 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 177,691 | 18,341 | +687.9 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 167,819 | 16,190 | +394.7 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 165,641 | 10,711 | +235.1 |
| [langgenius/dify](https://github.com/langgenius/dify) | 164,066 | 26,088 | +60.1 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 162,649 | 23,558 | +87.9 |
| [github/spec-kit](https://github.com/github/spec-kit) | 157,861 | 14,149 | +148.6 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 151,425 | 25,429 | +38.0 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 139,135 | 15,609 | +594.2 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 136,119 | 9,274 | +389.7 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 134,911 | 8,273 | +477.6 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 132,002 | 11,854 | +525.3 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 129,829 | 7,628 | +183.7 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 126,347 | 68,333 | +55.3 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 126,088 | 20,964 | +243.6 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 124,843 | 11,095 | +117.7 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 119,994 | 19,472 | +1116.8 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 117,938 | 11,567 | +794.9 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 116,550 | 8,004 | +479.4 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 114,303 | 12,751 | +121.2 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 111,030 | 14,280 | +176.2 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 104,057 | 3,057 | +377.6 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 99,997 | 27,128 | +66.4 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 98,620 | 15,843 | +232.2 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 96,819 | 13,064 | +70.2 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 96,718 | 14,826 | +182.3 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 92,402 | 12,659 | +250.2 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 92,144 | 16,593 | +204.2 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 92,058 | 5,990 | +118.8 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 91,550 | 11,397 | +103.9 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 89,268 | 7,966 | +329.7 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,967 | 58,018 | — |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 88,249 | 3,623 | +1763.0 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 87,043 | 16,518 | +22.8 |
| [blader/humanizer](https://github.com/blader/humanizer) | 86,433 | 6,891 | +346.9 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 86,378 | 8,114 | +197.0 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 85,904 | 10,095 | +107.3 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 84,819 | 15,352 | +115.5 |
| [usestrix/strix](https://github.com/usestrix/strix) | 83,746 | 9,983 | +170.8 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82,893 | 6,605 | +51.2 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 82,608 | 10,701 | +59.5 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 82,235 | 13,031 | +33.9 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 81,129 | 8,850 | +21.0 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 79,269 | 60,589 | +121.2 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 78,912 | 13,266 | +44.5 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 78,166 | 5,329 | +64.4 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 77,542 | 24,240 | +109.6 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 77,464 | 7,433 | +270.2 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 75,789 | 12,265 | +61.8 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,679 | 5,869 | +13.2 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 70,486 | 10,553 | +221.8 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,289 | 13,399 | +4.9 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 66,500 | 14,615 | +73.3 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 65,094 | 4,635 | +167.2 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,928 | 13,216 | +25.0 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 64,256 | 8,177 | +87.7 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 62,673 | 7,430 | +69.7 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 62,460 | 4,871 | +156.1 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 62,348 | 5,425 | +102.8 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 62,339 | 4,732 | +99.8 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 61,596 | 9,420 | +57.6 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 61,431 | 22,193 | +1079.1 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 61,240 | 7,725 | +15.3 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 61,204 | 5,155 | +66.0 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 60,402 | 4,186 | +155.3 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 57,098 | 4,586 | +107.4 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,645 | 6,488 | +28.8 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 56,220 | 8,072 | +188.4 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,635 | 25,054 | +0.9 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,626 | 11,298 | +24.1 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 54,517 | 13,351 | +54.7 |
| [yetone/magpie](https://github.com/yetone/magpie) | 54,160 | 5,200 | +315.1 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 51,165 | 8,881 | +22.4 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 51,058 | 5,535 | +70.2 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,675 | 5,232 | +11.5 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 50,533 | 4,219 | +34.5 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 50,498 | 11,700 | +185.2 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 49,063 | 3,939 | +40.8 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 48,809 | 10,057 | +35.8 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,661 | 10,554 | +16.3 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 48,605 | 2,786 | +51.1 |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 48,564 | 7,892 | +994.4 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 48,453 | 10,595 | +51.9 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) 💤 | 47,291 | 1,865 | — |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 47,087 | 8,226 | +46.3 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 45,521 | 2,995 | +373.0 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 45,383 | 6,080 | +122.8 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 45,114 | 7,022 | +192.2 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 44,352 | 3,828 | +41.1 |
| [wshobson/agents](https://github.com/wshobson/agents) | 44,329 | 4,702 | +40.0 |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 43,423 | 3,341 | +782.5 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,409 | 4,253 | +14.0 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,919 | 4,469 | +10.7 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 42,609 | 5,696 | +28.0 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 42,346 | 5,144 | +66.8 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 42,297 | 2,804 | +94.6 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 41,746 | 6,074 | +46.2 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,491 | 3,695 | +11.1 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 41,463 | 4,461 | +65.2 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 41,440 | 3,599 | +277.3 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,313 | 3,628 | +3.5 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 40,651 | 5,875 | +67.0 |
| [google/langextract](https://github.com/google/langextract) | 40,172 | 2,861 | +24.9 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,925 | 6,223 | +0.5 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 39,373 | 3,534 | +18.7 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,862 | 3,401 | +15.0 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 38,456 | 4,769 | +47.7 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,647 | 6,876 | +4.8 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 37,446 | 4,925 | +108.5 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 35,796 | 2,643 | — |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 35,646 | 3,196 | +117.0 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 35,386 | 2,671 | +62.3 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 35,106 | 3,683 | +16.3 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 35,013 | 4,656 | +366.3 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) 💤 | 34,901 | 9,123 | +8.9 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 34,429 | 2,374 | +23.6 |
| [anomalyco/blood](https://github.com/anomalyco/blood) ⚠️ | 34,036 | 1,749 | +3850.3 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 34,011 | 3,335 | +84.4 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,979 | 5,144 | +10.7 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 33,979 | 4,074 | +61.1 |
| [decolua/9router](https://github.com/decolua/9router) | 33,844 | 6,612 | +25.7 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,353 | 3,066 | +11.3 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,990 | 2,077 | +12.9 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 32,341 | 4,608 | +19.6 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 31,896 | 4,687 | +82.4 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,780 | 3,151 | +15.8 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 31,598 | 3,486 | +71.6 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 31,449 | 2,910 | +97.9 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 31,231 | 2,810 | +16.7 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,906 | 2,641 | +3.9 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 29,815 | 2,243 | +68.9 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,470 | 1,368 | +4.3 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,373 | 2,800 | +10.4 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) 💤 | 29,136 | 3,095 | +8.4 |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,912 | 2,391 | +19.7 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 28,819 | 2,172 | +145.0 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,675 | 2,668 | — |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 28,426 | 3,943 | +107.7 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 27,869 | 1,359 | +153.1 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,715 | 3,194 | +32.8 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 27,154 | 3,407 | +41.3 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,881 | 4,083 | +5.7 |
| [jundot/omlx](https://github.com/jundot/omlx) | 26,670 | 2,595 | +86.1 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,802 | 1,132 | +4.1 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 25,024 | 2,567 | +77.5 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,955 | 2,573 | +9.8 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 24,339 | 2,856 | +71.9 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 24,006 | 2,382 | +15.9 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) 💤 | 23,787 | 841 | +8.7 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 23,132 | 2,137 | +76.8 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 23,044 | 3,654 | +19.0 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,495 | 1,707 | +0.4 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 22,219 | 2,913 | +8.2 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 21,913 | 2,215 | +113.8 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,877 | 3,141 | +1.4 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 21,604 | 1,704 | +43.4 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 21,189 | 2,631 | +17.1 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,774 | 2,012 | +6.9 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 20,027 | 1,227 | +3.7 |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) 💤 | 19,948 | 2,905 | +8.2 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,762 | 8,472 | — |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) 💤 | 19,654 | 1,947 | +10.3 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 19,432 | 5,113 | +53.0 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) | 19,391 | 1,777 | +12.7 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) 💤 | 19,343 | 688 | +4.8 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 19,267 | 1,599 | +14.1 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 19,062 | 1,609 | +202.2 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,733 | 1,926 | +21.1 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,471 | 2,217 | +27.3 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,285 | 2,269 | — |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 18,159 | 2,658 | +24.8 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,791 | 1,627 | +24.0 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,718 | 1,934 | +7.6 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) 💤 | 17,613 | 2,530 | +9.7 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 17,607 | 3,580 | +120.2 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) 💤 | 17,489 | 1,747 | +1.6 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 17,327 | 1,903 | +40.1 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,184 | 1,778 | +1.3 |
| [yc-software/qm](https://github.com/yc-software/qm) | 16,759 | 2,086 | +7.8 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 16,414 | 2,174 | +108.0 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) 💤 | 16,311 | 1,248 | +8.9 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,301 | 1,802 | +6.1 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) 💤 | 15,968 | 8,591 | +8.9 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,591 | 1,633 | +6.4 |
| [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | 15,581 | 1,355 | +211.1 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,967 | 1,276 | +14.6 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,948 | 3,248 | +0.4 |
| [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) | 14,903 | 1,043 | +314.5 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,786 | 2,996 | +21.5 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,702 | 1,114 | +1.6 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,251 | 1,033 | +7.2 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 14,158 | 1,984 | +48.6 |
| [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) | 13,896 | 3,482 | +185.3 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,854 | 643 | +4.4 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,809 | 1,489 | +0.2 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 13,441 | 2,446 | +76.3 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,741 | 1,159 | +6.1 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) 💤 | 12,231 | 968 | +8.6 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) | 12,200 | 1,515 | +12.1 |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,924 | 1,085 | +11.7 |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,903 | 1,696 | +33.3 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,815 | 3,178 | — |
| [superdesigndev/treg](https://github.com/superdesigndev/treg) | 11,807 | 1,435 | +56.3 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,508 | 1,898 | +16.6 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) 💤 | 11,486 | 1,049 | +5.7 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,324 | 857 | +15.1 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,263 | 716 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,262 | 5,621 | +2.1 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) | 11,155 | 1,171 | +34.2 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,085 | 1,800 | +0.3 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,853 | 1,837 | +11.4 |
| [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | 10,816 | 1,400 | +98.9 |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | 10,616 | 876 | +157.1 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,607 | 772 | +21.5 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,476 | 832 | +2.0 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) 💤 | 10,443 | 905 | +2.9 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,383 | 7,584 | +0.9 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 10,116 | 378 | +5.9 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 9,826 | 731 | +51.5 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,753 | 725 | +0.4 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,438 | 1,153 | +14.9 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 9,386 | 367 | +34.1 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,966 | 922 | +1.0 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 8,803 | 831 | +44.5 |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) 💤 | 8,746 | 780 | +5.5 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,731 | 850 | — |
| [thinkrail/thinkrail](https://github.com/thinkrail/thinkrail) 💤 | 8,664 | 575 | +4.8 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) 💤 | 8,589 | 926 | +9.5 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,464 | 652 | — |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 8,268 | 1,249 | +67.2 |
| [ZSeven-W/op-studio](https://github.com/ZSeven-W/op-studio) | 8,187 | 708 | +26.2 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,139 | 197 | +0.3 |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 7,680 | 669 | +91.8 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,581 | 1,128 | — |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,333 | 576 | +3.2 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) 💤 | 7,212 | 2,456 | +4.0 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,109 | 600 | — |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,966 | 401 | +2.5 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,932 | 479 | +1.2 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,685 | 259 | +1.9 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) 💤 | 6,682 | 653 | +0.2 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) 💤 | 6,553 | 1,055 | +3.3 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) 💤 | 6,524 | 321 | +4.2 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) 💤 | 6,453 | 508 | +6.9 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,266 | 608 | +0.1 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,066 | 421 | +0.2 |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,582 | 454 | +18.2 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,852 | 496 | +30.7 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) 💤 | 4,309 | 1,048 | +4.4 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,183 | 483 | +2.0 |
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
