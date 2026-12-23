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

> Auto-updated daily — last refreshed 2026-12-23

| Metric | Value |
|---|---|
| Repos tracked | **256** (63 stalled 💤) |
| Total stars | **13,329,079** |
| Total forks | **1,911,644** |
| Fastest growing | **orca** (+2422.7/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | 206,801 | +2422.7 |
| 2 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) ⚠️ | 41,066 | +1720.0 |
| 3 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 109,350 | +1175.4 |
| 4 | [morluto/rea](https://github.com/morluto/rea) | 508,446 | +1108.9 |
| 5 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 50,340 | +1031.4 |

### 🆕 Recently added

- [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) — added 2026-12-21 — The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + screen agent for macOS that works with any model.
- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) — added 2026-12-21 — A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server
- [superdesigndev/treg](https://github.com/superdesigndev/treg) — added 2026-12-21 — OpenRouter for agent tools. Join community here: https://discord.gg/6mQYYfFMAn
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
| [morluto/rea](https://github.com/morluto/rea) | 508,446 | 121,128 | +1108.9 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 396,656 | 83,271 | +52.4 |
| [obra/superpowers](https://github.com/obra/superpowers) | 342,645 | 30,344 | +595.4 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 327,183 | 47,741 | +593.7 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 275,622 | 63,080 | +334.0 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 218,588 | 12,930 | +707.7 |
| [stablyai/orca](https://github.com/stablyai/orca) | 206,801 | 13,427 | +2422.7 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 203,863 | 15,672 | +194.2 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,683 | 45,763 | +17.6 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 180,645 | 22,899 | +77.6 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 167,945 | 17,558 | +492.7 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 164,219 | 15,869 | +394.8 |
| [langgenius/dify](https://github.com/langgenius/dify) | 163,586 | 25,947 | +61.4 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 163,451 | 10,593 | +227.6 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 161,828 | 23,461 | +82.8 |
| [github/spec-kit](https://github.com/github/spec-kit) | 156,647 | 14,044 | +184.1 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 151,127 | 25,386 | +39.0 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 134,474 | 15,085 | +582.3 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 132,684 | 9,029 | +405.8 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 129,974 | 7,958 | +484.4 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 128,357 | 7,528 | +200.3 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 125,865 | 68,019 | +59.8 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 123,917 | 10,924 | +155.7 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 123,870 | 20,684 | +255.2 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 123,117 | 11,196 | +297.1 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 113,559 | 7,825 | +484.5 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 113,188 | 12,664 | +135.4 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 112,561 | 10,592 | +794.3 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 109,954 | 14,167 | +167.4 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 109,350 | 18,141 | +1175.4 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 101,152 | 2,962 | +542.6 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 99,387 | 26,685 | +66.1 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 96,177 | 12,944 | +67.7 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 96,075 | 14,702 | +165.8 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 95,810 | 15,329 | +200.7 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 90,887 | 5,912 | +110.4 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 90,764 | 11,317 | +100.8 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 90,578 | 12,407 | +265.0 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 90,198 | 16,318 | +194.4 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,985 | 58,154 | — |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 86,967 | 7,747 | +457.6 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,866 | 16,482 | +27.4 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 85,015 | 9,990 | +90.0 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 85,011 | 7,971 | +165.0 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 83,962 | 15,176 | +134.8 |
| [blader/humanizer](https://github.com/blader/humanizer) | 83,762 | 6,680 | +370.6 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82,500 | 6,556 | +62.2 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 82,119 | 10,516 | +66.0 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 81,942 | 13,004 | +38.2 |
| [usestrix/strix](https://github.com/usestrix/strix) | 81,822 | 9,606 | +153.5 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 80,984 | 8,842 | +22.5 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 78,654 | 13,227 | +40.7 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 78,604 | 60,364 | +155.8 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 77,685 | 5,317 | +71.3 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 76,901 | 24,177 | +126.5 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 75,315 | 7,289 | +198.9 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 75,079 | 12,218 | +85.9 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,627 | 5,862 | +18.2 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 67,942 | 10,183 | +191.7 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,250 | 13,404 | +5.0 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 65,589 | 14,330 | +60.6 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,667 | 13,172 | +23.4 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 64,136 | 4,577 | +171.8 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 63,490 | 8,078 | +76.4 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 61,996 | 7,337 | +80.7 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 61,574 | 4,673 | +111.3 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 61,481 | 5,356 | +109.2 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 61,182 | 9,371 | +62.5 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 61,107 | 7,706 | +14.5 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 60,587 | 5,113 | +64.3 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 60,213 | 4,666 | +153.1 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 59,694 | 4,137 | +205.2 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,395 | 6,450 | +31.7 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 56,251 | 4,530 | +126.3 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,624 | 25,068 | +1.1 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 54,518 | 7,799 | +144.1 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,456 | 11,293 | +22.7 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 54,074 | 13,258 | +55.8 |
| [yetone/magpie](https://github.com/yetone/magpie) | 51,547 | 4,903 | +371.4 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,944 | 8,843 | +21.9 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,575 | 5,202 | +11.6 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 50,470 | 5,413 | +81.0 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 50,340 | 18,166 | +1031.4 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 50,295 | 4,180 | +40.8 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 49,684 | 11,237 | +231.1 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 48,725 | 3,866 | +44.4 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 48,519 | 10,002 | +35.6 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,471 | 10,489 | +14.0 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 48,179 | 2,783 | +52.7 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 48,002 | 10,479 | +49.7 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | 47,366 | 1,855 | +13.8 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 46,691 | 8,153 | +46.1 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 44,156 | 5,870 | +115.3 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 44,056 | 2,898 | +321.3 |
| [wshobson/agents](https://github.com/wshobson/agents) | 44,053 | 4,656 | +40.6 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 44,012 | 3,751 | +45.2 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,295 | 4,251 | +15.7 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,845 | 4,445 | +11.6 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 42,831 | 6,778 | +136.6 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 42,379 | 5,631 | +30.1 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 41,859 | 2,763 | +86.6 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 41,847 | 5,013 | +70.7 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 41,431 | 6,072 | +58.9 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,416 | 3,683 | +12.8 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,312 | 3,609 | +3.9 |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) ⚠️ | 41,066 | 6,860 | +1720.0 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 40,760 | 4,390 | +64.1 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 40,495 | 3,519 | +467.7 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,920 | 6,225 | +1.3 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 39,902 | 5,736 | +60.8 |
| [google/langextract](https://github.com/google/langextract) | 39,769 | 2,806 | +14.0 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 39,192 | 3,517 | +19.3 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,688 | 3,382 | +18.6 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 38,037 | 4,690 | +47.1 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,609 | 6,879 | +4.8 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 36,665 | 4,797 | +161.3 |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 36,508 | 2,799 | +846.0 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 35,883 | 2,646 | — |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 35,007 | 2,644 | +73.2 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 34,988 | 3,678 | +17.8 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,877 | 9,133 | +12.8 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 34,397 | 3,090 | +106.0 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 34,239 | 2,357 | +23.4 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,895 | 5,118 | +10.2 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 33,742 | 3,287 | +83.4 |
| [decolua/9router](https://github.com/decolua/9router) | 33,634 | 6,557 | +28.4 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 33,468 | 4,005 | +75.6 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,268 | 3,036 | +11.8 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,892 | 2,061 | +14.6 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 32,354 | 4,303 | +405.6 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 32,187 | 4,590 | +21.7 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,633 | 3,121 | +17.2 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 31,216 | 4,598 | +84.3 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 31,073 | 3,438 | +94.9 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 31,062 | 2,786 | +17.2 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 30,406 | 2,795 | +100.4 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,809 | 2,638 | +2.2 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 29,464 | 2,214 | +105.3 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,436 | 1,360 | +4.8 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,289 | 2,778 | +12.5 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) 💤 | 29,075 | 3,098 | +9.4 |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,750 | 2,373 | +18.1 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,678 | 2,664 | — |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 28,040 | 1,356 | +261.5 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 28,037 | 2,092 | +168.2 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,488 | 3,165 | +51.8 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 27,478 | 3,776 | +130.8 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,830 | 4,083 | +5.8 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 26,778 | 3,354 | +36.1 |
| [jundot/omlx](https://github.com/jundot/omlx) | 26,161 | 2,520 | +76.5 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,758 | 1,132 | +3.5 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,861 | 2,556 | +9.5 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 24,528 | 2,528 | +68.3 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,882 | 2,351 | +19.4 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 23,860 | 2,783 | +61.8 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,729 | 838 | +13.0 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,910 | 3,637 | +21.1 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,500 | 1,705 | +1.3 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 22,475 | 2,072 | +71.5 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 22,160 | 2,916 | +7.3 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,865 | 3,147 | +1.3 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 21,244 | 1,678 | +53.1 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) 💤 | 21,101 | 709 | +5.6 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 21,049 | 2,624 | +35.7 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,726 | 1,998 | +7.4 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 20,722 | 2,079 | +103.4 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 20,021 | 1,227 | +4.8 |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) 💤 | 19,890 | 2,901 | +9.1 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,808 | 8,521 | — |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,568 | 1,942 | +11.9 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 19,189 | 1,578 | +15.5 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,132 | 1,749 | +4.5 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 18,871 | 4,746 | +42.4 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,583 | 1,876 | +25.1 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,452 | 2,214 | +125.4 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,297 | 2,274 | +0.7 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 18,124 | 1,520 | +268.8 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,868 | 2,612 | +19.0 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,659 | 1,604 | +38.3 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,654 | 1,887 | +8.4 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,544 | 2,534 | +10.6 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) 💤 | 17,476 | 1,752 | +1.5 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,178 | 1,780 | +2.0 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 17,069 | 1,887 | +45.9 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 16,493 | 3,366 | +88.2 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,277 | 1,248 | +13.6 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,259 | 1,805 | +6.4 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,917 | 8,601 | +12.8 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 15,752 | 2,085 | +98.0 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,543 | 1,614 | +6.1 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,939 | 3,252 | +0.2 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,861 | 1,226 | +18.5 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,686 | 1,113 | +1.8 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,625 | 2,982 | +22.9 |
| [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | 14,310 | 1,206 | +281.0 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,142 | 1,011 | +5.4 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 13,860 | 1,956 | +48.0 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,834 | 634 | +5.4 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,808 | 1,485 | +0.4 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 12,797 | 2,337 | +79.6 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,687 | 1,152 | +6.7 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) 💤 | 12,166 | 942 | +9.1 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) 💤 | 12,098 | 1,495 | +9.5 |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,867 | 1,067 | +13.7 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,844 | 3,193 | — |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,479 | 1,042 | +16.8 |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,431 | 1,597 | +31.7 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,348 | 1,878 | +20.2 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,256 | 716 | — |
| [superdesigndev/treg](https://github.com/superdesigndev/treg) | 11,253 | 1,343 | +32.5 |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,243 | 5,621 | +2.6 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,201 | 842 | +17.3 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,083 | 1,800 | +0.6 |
| [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) | 10,917 | 2,822 | +39.7 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,761 | 1,828 | +12.7 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,465 | 833 | +3.3 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,416 | 756 | +18.7 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) 💤 | 10,405 | 908 | +2.6 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,378 | 7,604 | +1.1 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,264 | 1,119 | +3.8 |
| [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | 10,125 | 1,293 | +121.0 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 10,077 | 367 | +6.6 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,750 | 725 | +0.4 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 9,651 | 704 | +54.9 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,332 | 1,148 | +15.9 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 9,230 | 354 | +48.8 |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | 9,174 | 763 | +154.0 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,956 | 921 | +1.1 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,729 | 849 | — |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) 💤 | 8,703 | 773 | +7.3 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 8,635 | 819 | +74.8 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) 💤 | 8,633 | 568 | +7.2 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,463 | 653 | +0.3 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) 💤 | 8,372 | 896 | +4.1 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,137 | 199 | +0.4 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 7,934 | 1,194 | +104.1 |
| [ZSeven-W/op-studio](https://github.com/ZSeven-W/op-studio) | 7,890 | 683 | +18.5 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,584 | 1,127 | — |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,309 | 576 | +3.7 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,190 | 2,452 | +4.4 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,106 | 596 | — |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,946 | 389 | +3.1 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,919 | 474 | +1.5 |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 6,851 | 585 | +111.4 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,678 | 254 | +1.8 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,676 | 651 | +0.2 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,529 | 1,001 | +3.6 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) 💤 | 6,479 | 313 | +5.8 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,405 | 505 | +7.7 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,265 | 609 | +0.1 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,063 | 420 | — |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,494 | 451 | +26.6 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,537 | 497 | +28.3 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,283 | 1,038 | +5.2 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,168 | 472 | +2.1 |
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
