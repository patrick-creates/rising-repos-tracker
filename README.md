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

> Auto-updated daily — last refreshed 2026-12-18

| Metric | Value |
|---|---|
| Repos tracked | **255** (56 stalled 💤) |
| Total stars | **13,192,187** |
| Total forks | **1,889,057** |
| Fastest growing | **orca** (+2165.5/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | 193,483 | +2165.5 |
| 2 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 104,396 | +1319.4 |
| 3 | [morluto/rea](https://github.com/morluto/rea) | 503,477 | +1197.2 |
| 4 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 62,641 | +1193.0 |
| 5 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 45,623 | +1055.9 |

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
| [morluto/rea](https://github.com/morluto/rea) | 503,477 | 120,488 | +1197.2 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 396,390 | 83,249 | +55.5 |
| [obra/superpowers](https://github.com/obra/superpowers) | 340,101 | 30,278 | +678.6 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 324,519 | 47,449 | +613.5 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 274,087 | 62,593 | +322.6 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 215,737 | 12,660 | +733.2 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 202,562 | 15,542 | +203.7 |
| [stablyai/orca](https://github.com/stablyai/orca) | 193,483 | 12,505 | +2165.5 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,598 | 45,771 | +17.2 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 180,283 | 22,872 | +83.1 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 165,180 | 17,313 | +466.8 |
| [langgenius/dify](https://github.com/langgenius/dify) | 163,269 | 25,885 | +61.6 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 162,316 | 10,534 | +227.9 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 162,302 | 15,682 | +411.6 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 161,410 | 23,392 | +79.8 |
| [github/spec-kit](https://github.com/github/spec-kit) | 156,128 | 14,003 | +190.6 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 150,939 | 25,325 | +36.5 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 130,716 | 8,866 | +418.5 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 129,656 | 14,598 | +546.0 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 127,940 | 7,809 | +509.9 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 127,394 | 7,465 | +206.2 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 125,611 | 67,893 | +60.4 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 123,288 | 10,828 | +171.3 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 122,800 | 20,520 | +269.5 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 121,842 | 11,065 | +295.8 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 112,675 | 12,640 | +147.2 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 112,029 | 7,674 | +479.1 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 109,860 | 10,238 | +785.3 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 107,688 | 14,024 | +104.2 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 104,396 | 17,500 | +1319.4 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 99,547 | 2,890 | +668.2 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 99,081 | 26,411 | +64.1 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 95,814 | 12,885 | +69.3 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 95,515 | 14,628 | +154.5 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 94,766 | 15,104 | +207.0 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 90,249 | 5,866 | +107.3 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 90,174 | 11,262 | +95.2 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 89,415 | 12,241 | +264.7 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 89,280 | 16,212 | +193.4 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,972 | 58,206 | — |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,749 | 16,434 | +32.7 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 85,522 | 7,741 | +529.3 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 84,644 | 9,960 | +87.7 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 84,557 | 7,920 | +160.9 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 83,539 | 15,071 | +136.7 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82,256 | 6,528 | +75.5 |
| [blader/humanizer](https://github.com/blader/humanizer) | 82,000 | 6,523 | +378.1 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 81,842 | 10,388 | +68.6 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 81,797 | 12,995 | +40.2 |
| [usestrix/strix](https://github.com/usestrix/strix) | 80,945 | 9,483 | +150.4 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 80,899 | 8,837 | +24.0 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 78,438 | 13,182 | +40.3 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 77,528 | 60,103 | +141.7 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 77,353 | 5,299 | +73.4 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 76,482 | 24,104 | +136.7 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 74,850 | 12,206 | +105.5 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 73,045 | 7,122 | +128.3 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,570 | 5,873 | +19.5 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,229 | 13,407 | +4.9 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 66,981 | 10,019 | +194.1 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 65,270 | 14,193 | +59.7 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,561 | 13,161 | +25.7 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 63,901 | 4,611 | +191.3 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 63,114 | 8,027 | +74.6 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 62,641 | 2,422 | +1193.0 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 61,726 | 7,296 | +102.1 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 61,085 | 4,628 | +120.8 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 60,997 | 7,689 | +13.2 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 60,906 | 5,299 | +108.1 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 60,896 | 9,318 | +65.7 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 60,273 | 5,100 | +66.5 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 59,615 | 4,718 | +183.8 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 59,205 | 4,108 | +201.9 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,224 | 6,417 | +31.1 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 55,819 | 4,499 | +137.3 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,623 | 25,078 | +1.6 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,119 | 11,244 | +15.3 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 53,720 | 13,189 | +52.1 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 51,705 | 7,544 | +59.0 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,850 | 8,826 | +22.4 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,511 | 5,190 | +11.6 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 50,141 | 5,348 | +83.9 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 50,131 | 4,173 | +43.8 |
| [yetone/magpie](https://github.com/yetone/magpie) | 50,112 | 4,728 | +385.9 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 48,555 | 3,834 | +46.8 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,403 | 10,477 | +13.7 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 48,345 | 9,972 | +34.3 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 47,846 | 2,782 | +51.6 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 47,714 | 10,398 | +48.2 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 47,690 | 10,155 | +195.0 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | 47,483 | 1,846 | +32.5 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 46,481 | 8,095 | +45.7 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 45,623 | 16,424 | +1055.9 |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,906 | 4,643 | +41.9 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43,836 | 3,716 | +47.3 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 43,575 | 5,763 | +115.1 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,221 | 4,245 | +15.9 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,802 | 4,429 | +13.0 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 42,339 | 2,791 | +269.1 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 42,244 | 5,604 | +31.2 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 41,516 | 2,731 | +81.4 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,394 | 3,683 | +15.7 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 41,369 | 4,950 | +66.1 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 41,292 | 6,074 | +62.0 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,269 | 3,592 | +2.9 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 40,545 | 4,359 | +72.7 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 40,233 | 6,526 | +58.5 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,919 | 6,228 | +1.8 |
| [google/langextract](https://github.com/google/langextract) | 39,731 | 2,797 | +13.0 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 39,675 | 5,684 | +64.6 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 39,341 | 3,635 | +533.6 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 39,124 | 3,510 | +20.4 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,506 | 3,375 | +19.3 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 37,702 | 4,632 | +45.1 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,589 | 6,881 | +4.9 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 36,185 | 4,701 | +187.4 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 35,929 | 2,644 | — |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 34,919 | 3,665 | +18.6 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,827 | 9,142 | +13.7 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 34,716 | 2,618 | +76.2 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 34,137 | 2,354 | +23.7 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 33,884 | 3,051 | +104.5 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,819 | 5,093 | +13.9 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 33,602 | 3,264 | +81.4 |
| [decolua/9router](https://github.com/decolua/9router) | 33,531 | 6,528 | +31.1 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 33,218 | 3,969 | +88.7 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,206 | 3,029 | +12.2 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,814 | 2,050 | +14.3 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 32,090 | 4,566 | +23.1 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,544 | 3,108 | +18.0 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 30,982 | 2,772 | +17.8 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 30,894 | 4,524 | +90.7 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 30,772 | 3,411 | +101.0 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 30,737 | 4,096 | +422.1 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 29,985 | 2,746 | +108.5 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,803 | 2,640 | +3.0 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,407 | 1,362 | +5.5 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 29,241 | 2,197 | +134.7 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,236 | 2,764 | +13.8 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | 29,039 | 3,096 | +10.4 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,692 | 2,666 | — |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,658 | 2,366 | +18.1 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 27,684 | 1,401 | +281.8 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 27,542 | 2,056 | +187.4 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,308 | 3,151 | +63.8 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 26,963 | 3,701 | +143.1 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,808 | 4,075 | +6.1 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 26,322 | 3,294 | +24.0 |
| [jundot/omlx](https://github.com/jundot/omlx) | 25,943 | 2,481 | +73.9 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,736 | 1,131 | +3.3 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,816 | 2,550 | +9.7 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 24,198 | 2,505 | +60.4 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,811 | 2,337 | +20.1 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,679 | 837 | +21.4 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,815 | 3,631 | +21.6 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 22,669 | 2,682 | +26.3 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,503 | 1,704 | +1.6 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 22,101 | 2,916 | +6.0 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 21,964 | 2,020 | +61.9 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,857 | 3,149 | +1.3 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 21,044 | 1,664 | +53.8 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 20,987 | 2,622 | +35.4 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) | 20,793 | 705 | +32.6 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,690 | 1,998 | +7.6 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 20,246 | 2,031 | +107.1 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 20,017 | 1,227 | +5.1 |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) | 19,867 | 2,903 | +10.3 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,843 | 8,548 | — |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,531 | 1,939 | +12.8 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 19,128 | 1,569 | +16.2 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,123 | 1,745 | +5.0 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 18,672 | 4,612 | +35.9 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,517 | 1,855 | +27.5 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,428 | 2,327 | +185.4 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,303 | 2,276 | +1.3 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,789 | 2,599 | +19.7 |
| [tradecatlabs/vibe-coding-cn](https://github.com/tradecatlabs/vibe-coding-cn) | 17,751 | 1,791 | +36.1 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,615 | 1,866 | +8.6 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,532 | 1,585 | +38.4 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,502 | 2,532 | +10.5 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) | 17,476 | 1,754 | +1.8 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 17,360 | 1,469 | +301.0 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,174 | 1,779 | +3.2 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 16,906 | 1,875 | +49.0 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,231 | 1,805 | +6.7 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,225 | 1,253 | +14.3 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,876 | 8,614 | +12.9 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,525 | 1,606 | +6.2 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 15,319 | 2,041 | +91.2 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 15,076 | 3,167 | +45.4 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,933 | 3,260 | +0.1 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,792 | 1,208 | +24.8 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,684 | 1,114 | +1.9 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,499 | 2,961 | +21.7 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,111 | 1,000 | +5.8 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,813 | 629 | +6.0 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,813 | 1,484 | +0.7 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 13,617 | 1,925 | +46.9 |
| [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | 13,217 | 1,078 | +359.0 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,668 | 1,146 | +7.4 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 12,528 | 2,285 | +90.7 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) 💤 | 12,134 | 939 | +9.2 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) 💤 | 12,030 | 1,485 | +7.9 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,861 | 3,212 | — |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,831 | 1,057 | +16.7 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,474 | 1,039 | +16.9 |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,307 | 1,563 | +34.1 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,264 | 1,867 | +21.2 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,252 | 718 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,225 | 5,623 | +1.9 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,146 | 837 | +19.9 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,081 | 1,803 | +0.7 |
| [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) | 10,725 | 2,776 | +41.3 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,706 | 1,825 | +13.2 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,454 | 832 | +3.2 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,398 | 751 | +19.8 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) | 10,395 | 908 | +2.7 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,374 | 7,609 | +0.9 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,242 | 1,119 | +3.7 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 10,058 | 364 | +7.2 |
| [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | 9,808 | 1,257 | +193.0 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,748 | 724 | +0.4 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 9,425 | 686 | +56.8 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,300 | 1,145 | +16.2 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 9,129 | 342 | +56.7 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,952 | 920 | +0.4 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,727 | 850 | — |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) 💤 | 8,672 | 759 | +8.7 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) 💤 | 8,623 | 572 | +9.3 |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | 8,491 | 715 | +175.8 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,464 | 652 | +0.3 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 8,457 | 799 | +82.6 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) | 8,358 | 897 | +4.3 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,138 | 200 | +0.5 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 7,712 | 1,146 | +120.7 |
| [ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil) | 7,659 | 665 | +12.8 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,583 | 1,132 | — |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,294 | 574 | +3.9 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,116 | 2,444 | +1.6 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,109 | 595 | — |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,935 | 389 | +3.1 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,909 | 476 | +1.5 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,675 | 650 | +0.2 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,660 | 255 | +1.6 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,514 | 973 | +3.8 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) | 6,452 | 305 | +5.9 |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 6,428 | 534 | +118.8 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,378 | 504 | +8.3 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,265 | 609 | +0.2 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,061 | 418 | — |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,444 | 439 | +29.9 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,297 | 500 | +19.3 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,267 | 1,038 | +5.8 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,161 | 474 | +2.5 |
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
