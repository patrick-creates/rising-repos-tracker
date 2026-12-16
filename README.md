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

> Auto-updated daily — last refreshed 2026-12-16

| Metric | Value |
|---|---|
| Repos tracked | **255** (56 stalled 💤) |
| Total stars | **13,118,422** |
| Total forks | **1,882,304** |
| Fastest growing | **orca** (+1989.5/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | 186,067 | +1989.5 |
| 2 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 101,883 | +1320.4 |
| 3 | [morluto/rea](https://github.com/morluto/rea) | 500,611 | +1245.5 |
| 4 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 56,847 | +1079.1 |
| 5 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 42,893 | +1017.3 |

### 🆕 Recently added

- [microsoft/FreeHand](https://github.com/microsoft/FreeHand) — added 2026-12-14 — The bitter lesson, applied to agent harnesses: preset workflows help weaker models but hold frontier ones back. Freehand keeps only one bash tool, a ~200-word prompt, a context the model manages itself, and a meter for context, cost and time, and leaves the rest to the model.
- [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) — added 2026-12-14 — Open-source AI Character Reference Workbench (React/TS/Cloudflare Workers) & ComfyUI Custom Node Plugin — Pose, Costume & Portrait 3-in-1 studio with OpenAI GPT Image, Gemini, PixAI & ComfyUI support (中文 / EN / ไทย)
- [arjun988/blender-skills](https://github.com/arjun988/blender-skills) — added 2026-12-14 — 94 specialist Blender skills for Cursor, Claude Code, Kiro & Codex -> MCP-powered production pipeline from blockout to engine export.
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
| [morluto/rea](https://github.com/morluto/rea) | 500,611 | 120,049 | +1245.5 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 396,256 | 83,209 | +56.3 |
| [obra/superpowers](https://github.com/obra/superpowers) | 338,522 | 30,207 | +672.3 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 323,495 | 47,316 | +643.0 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 273,031 | 62,567 | +307.8 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 213,947 | 12,698 | +736.4 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 202,130 | 15,492 | +215.2 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,526 | 45,783 | +15.6 |
| [stablyai/orca](https://github.com/stablyai/orca) | 186,067 | 11,975 | +1989.5 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 180,100 | 22,869 | +82.4 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 164,148 | 17,232 | +463.8 |
| [langgenius/dify](https://github.com/langgenius/dify) | 163,126 | 25,843 | +61.9 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 161,557 | 10,500 | +222.5 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 161,397 | 15,579 | +420.9 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 161,165 | 23,361 | +78.4 |
| [github/spec-kit](https://github.com/github/spec-kit) | 155,701 | 13,972 | +188.9 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 150,832 | 25,309 | +39.7 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 129,682 | 8,799 | +436.6 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 128,489 | 14,457 | +559.6 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 126,960 | 7,750 | +527.8 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 126,920 | 7,429 | +209.3 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 125,470 | 67,824 | +60.2 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 123,033 | 10,784 | +183.0 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 122,194 | 20,420 | +264.4 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 120,659 | 10,955 | +281.5 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 112,352 | 12,613 | +149.4 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 110,968 | 7,617 | +464.1 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 107,476 | 13,995 | +101.5 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 106,762 | 10,087 | +724.8 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 101,883 | 17,136 | +1320.4 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 98,901 | 26,281 | +62.5 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 98,703 | 2,857 | +725.5 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 95,620 | 12,847 | +68.0 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 95,009 | 14,773 | +142.2 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 94,298 | 14,974 | +211.2 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 90,011 | 5,840 | +109.5 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 90,004 | 11,241 | +95.5 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,976 | 58,232 | +0.2 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 88,772 | 16,119 | +193.7 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 88,646 | 12,128 | +259.0 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,707 | 16,427 | +36.0 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 84,781 | 7,693 | +564.3 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 84,428 | 9,940 | +85.9 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 84,222 | 7,945 | +154.0 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 83,315 | 15,024 | +140.0 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82,139 | 6,511 | +77.9 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 81,715 | 12,989 | +41.4 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 81,707 | 10,330 | +69.2 |
| [blader/humanizer](https://github.com/blader/humanizer) | 81,136 | 6,449 | +380.0 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 80,824 | 8,833 | +23.4 |
| [usestrix/strix](https://github.com/usestrix/strix) | 80,623 | 9,410 | +157.5 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 78,339 | 13,270 | +38.3 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 77,379 | 60,044 | +155.8 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 77,152 | 5,280 | +72.8 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 76,167 | 24,037 | +138.6 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 74,704 | 12,198 | +105.3 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,531 | 5,869 | +19.7 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 70,486 | 6,975 | +46.1 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,210 | 13,407 | +4.6 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 66,557 | 9,947 | +195.0 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 65,095 | 14,123 | +58.4 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,484 | 13,150 | +27.2 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 63,737 | 5,031 | +209.8 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 62,959 | 8,006 | +73.7 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 61,544 | 7,267 | +108.3 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 60,954 | 7,688 | +12.6 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 60,888 | 4,613 | +126.0 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 60,734 | 9,294 | +67.5 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 60,658 | 5,278 | +108.1 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 60,102 | 5,093 | +65.8 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 59,462 | 4,705 | +225.8 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 58,938 | 4,095 | +201.1 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 56,847 | 2,261 | +1079.1 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,141 | 6,418 | +30.0 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,616 | 25,082 | +1.6 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 55,575 | 4,469 | +141.8 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,096 | 11,241 | +20.4 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 53,562 | 13,154 | +51.8 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 51,561 | 7,515 | +59.1 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,777 | 8,824 | +21.8 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,479 | 5,183 | +11.3 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 50,049 | 4,166 | +44.3 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 49,952 | 5,312 | +84.2 |
| [yetone/magpie](https://github.com/yetone/magpie) | 49,133 | 4,615 | +389.2 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 48,466 | 3,826 | +47.7 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,350 | 10,472 | +13.4 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 48,252 | 9,967 | +35.5 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 47,689 | 2,784 | +50.9 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 47,525 | 10,351 | +44.1 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | 47,490 | 1,841 | +49.4 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 47,291 | 9,922 | +218.4 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 46,365 | 8,067 | +44.7 |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,707 | 4,626 | +37.8 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43,707 | 3,698 | +46.8 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 43,345 | 5,729 | +115.1 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,185 | 4,250 | +15.7 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 42,893 | 15,426 | +1017.3 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,765 | 4,424 | +13.9 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 42,162 | 5,589 | +31.6 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,369 | 3,686 | +17.0 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,265 | 3,589 | +2.7 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 41,209 | 4,901 | +68.0 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 41,193 | 2,726 | +234.2 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 41,158 | 6,061 | +63.3 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 41,147 | 2,957 | +71.1 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 40,400 | 4,340 | +77.5 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 40,099 | 6,508 | +57.7 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,915 | 6,227 | +1.8 |
| [google/langextract](https://github.com/google/langextract) | 39,709 | 2,797 | +12.9 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 39,529 | 5,654 | +66.4 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 39,065 | 3,505 | +20.3 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 38,714 | 3,611 | +561.1 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,403 | 3,370 | +19.6 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 37,622 | 4,616 | +46.5 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,566 | 6,882 | +4.3 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 35,958 | 4,651 | +202.1 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 35,948 | 2,648 | — |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 34,874 | 3,661 | +18.5 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,808 | 9,142 | +13.7 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 34,563 | 2,613 | +76.1 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 34,064 | 2,343 | +23.8 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,788 | 5,094 | +13.7 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 33,500 | 3,272 | +79.6 |
| [decolua/9router](https://github.com/decolua/9router) | 33,473 | 6,529 | +32.2 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 33,386 | 3,015 | +96.2 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,180 | 3,019 | +12.9 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 32,966 | 3,941 | +95.5 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,788 | 2,047 | +15.0 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 32,022 | 4,556 | +23.2 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,511 | 3,104 | +19.1 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 30,945 | 2,766 | +18.1 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 30,730 | 4,482 | +94.5 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 30,609 | 3,391 | +101.2 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 30,051 | 3,990 | +429.0 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 29,803 | 2,716 | +114.8 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,792 | 2,640 | +3.2 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,398 | 1,363 | +6.1 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,200 | 2,741 | +13.5 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 29,084 | 2,185 | +153.1 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) 💤 | 29,004 | 3,095 | +9.9 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,686 | 2,664 | — |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,596 | 2,362 | +17.0 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 27,364 | 1,398 | +274.0 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 27,296 | 2,041 | +195.4 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,211 | 3,144 | +69.9 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,786 | 4,071 | +5.9 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 26,770 | 3,672 | +164.0 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 26,239 | 3,282 | +23.1 |
| [jundot/omlx](https://github.com/jundot/omlx) | 25,800 | 2,519 | +71.2 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,720 | 1,131 | +2.9 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,789 | 2,540 | +8.9 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 23,878 | 2,487 | +52.5 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,758 | 2,329 | +19.2 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,645 | 832 | +20.9 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,746 | 3,617 | +20.8 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 22,630 | 2,673 | +27.3 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,497 | 1,705 | +1.5 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 22,077 | 2,915 | +5.5 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,852 | 3,147 | +1.3 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 21,669 | 1,988 | +54.2 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 20,954 | 2,618 | +34.9 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 20,913 | 1,655 | +54.0 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,668 | 1,994 | +7.7 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) | 20,040 | 696 | +23.4 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 19,998 | 1,222 | +4.9 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 19,982 | 2,001 | +101.6 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,864 | 8,563 | — |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) | 19,852 | 2,902 | +10.3 |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,503 | 1,937 | +13.5 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,116 | 1,747 | +5.2 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 19,076 | 1,603 | +15.3 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 18,604 | 4,570 | +33.8 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,461 | 1,841 | +27.5 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,403 | 2,340 | +185.7 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,305 | 2,278 | +1.8 |
| [tradecatlabs/vibe-coding-cn](https://github.com/tradecatlabs/vibe-coding-cn) | 17,751 | 1,791 | +36.1 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,738 | 2,591 | +19.6 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,602 | 1,855 | +8.8 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) | 17,476 | 1,754 | +2.0 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,466 | 2,529 | +10.5 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,454 | 1,579 | +37.5 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,167 | 1,780 | +3.0 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 16,928 | 1,439 | +311.6 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 16,797 | 1,865 | +50.4 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,226 | 1,805 | +7.1 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,187 | 1,255 | +13.9 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,850 | 8,614 | +12.8 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,512 | 1,604 | +6.3 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 14,981 | 2,001 | +84.8 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,928 | 3,260 | — |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,750 | 1,198 | +35.9 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,676 | 1,112 | +1.7 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 14,503 | 3,057 | +28.6 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,421 | 2,942 | +20.7 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,099 | 998 | +5.8 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,813 | 1,483 | +0.9 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,792 | 629 | +6.1 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 13,539 | 1,914 | +47.5 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,650 | 1,144 | +7.8 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 12,360 | 2,255 | +95.2 |
| [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | 12,289 | 984 | +254.0 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) 💤 | 12,122 | 939 | +9.6 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) 💤 | 12,010 | 1,485 | +7.6 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,867 | 3,214 | — |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,804 | 1,055 | +16.6 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,470 | 1,040 | +17.3 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,250 | 719 | — |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,240 | 1,542 | +34.2 |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,218 | 5,629 | +1.9 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,207 | 1,854 | +21.0 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,098 | 828 | +21.0 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,078 | 1,804 | +0.7 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,679 | 1,820 | +13.1 |
| [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) | 10,621 | 2,754 | +30.5 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,443 | 833 | +3.2 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) | 10,390 | 908 | +2.7 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,381 | 749 | +19.8 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,370 | 7,611 | +0.9 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,236 | 1,118 | +3.8 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 10,047 | 362 | +7.0 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,749 | 724 | +0.5 |
| [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | 9,381 | 1,203 | +172.5 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 9,289 | 678 | +55.8 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,270 | 1,141 | +16.0 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 9,058 | 331 | +59.4 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,954 | 920 | +0.6 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,720 | 850 | — |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) 💤 | 8,659 | 757 | +9.9 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) | 8,607 | 569 | +10.2 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,465 | 652 | +0.4 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) | 8,350 | 899 | +4.3 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 8,343 | 783 | +84.8 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,136 | 200 | +0.4 |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | 8,134 | 681 | +173.0 |
| [ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil) | 7,617 | 661 | +12.1 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 7,588 | 1,122 | +128.0 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,579 | 1,134 | — |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,281 | 572 | +3.7 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,110 | 2,447 | +1.4 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,109 | 597 | — |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,932 | 386 | +3.1 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,909 | 477 | +2.3 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,674 | 650 | +0.1 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,661 | 255 | +1.8 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,501 | 960 | +3.4 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) | 6,433 | 299 | +5.6 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,354 | 503 | +7.8 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,262 | 610 | +0.2 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,059 | 419 | — |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 6,002 | 500 | +107.1 |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,366 | 436 | +29.1 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,284 | 501 | +22.1 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,250 | 1,038 | +5.4 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,154 | 473 | +2.2 |
| [re4/LibreCode](https://github.com/re4/LibreCode) 💤 | 84 | 4 | — |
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
