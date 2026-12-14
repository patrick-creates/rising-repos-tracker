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

> Auto-updated daily — last refreshed 2026-12-14

| Metric | Value |
|---|---|
| Repos tracked | **255** (53 stalled 💤) |
| Total stars | **13,085,247** |
| Total forks | **1,879,197** |
| Fastest growing | **orca** (+1937.8/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | 182,781 | +1937.8 |
| 2 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 100,596 | +1368.7 |
| 3 | [morluto/rea](https://github.com/morluto/rea) ⚠️ | 499,473 | +1359.1 |
| 4 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 41,511 | +1063.9 |
| 5 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 54,070 | +1057.0 |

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
| [morluto/rea](https://github.com/morluto/rea) ⚠️ | 499,473 | 119,898 | +1359.1 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 396,177 | 83,229 | +58.3 |
| [obra/superpowers](https://github.com/obra/superpowers) | 337,853 | 30,174 | +681.1 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 322,905 | 47,247 | +675.3 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 272,255 | 62,496 | +299.0 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 213,148 | 12,719 | +751.9 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 201,902 | 15,472 | +219.4 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,519 | 45,789 | +16.5 |
| [stablyai/orca](https://github.com/stablyai/orca) | 182,781 | 11,784 | +1937.8 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 180,038 | 22,866 | +94.8 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 163,751 | 17,197 | +482.2 |
| [langgenius/dify](https://github.com/langgenius/dify) | 163,068 | 25,812 | +64.1 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 161,235 | 10,487 | +229.3 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 161,078 | 23,343 | +81.6 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 160,947 | 15,533 | +449.2 |
| [github/spec-kit](https://github.com/github/spec-kit) | 155,557 | 13,957 | +193.4 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 150,801 | 25,294 | +43.7 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 129,297 | 8,781 | +466.2 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 127,854 | 14,376 | +584.6 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 126,765 | 7,419 | +232.7 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 126,546 | 7,745 | +555.1 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 125,415 | 67,802 | +64.5 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 122,920 | 10,765 | +198.7 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 121,918 | 20,373 | +270.5 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 120,334 | 10,923 | +288.4 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 112,247 | 12,605 | +155.2 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 110,302 | 7,611 | +465.5 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 107,400 | 13,986 | +104.7 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 103,979 | 9,910 | +661.2 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 100,596 | 16,951 | +1368.7 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 98,833 | 26,210 | +63.9 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 98,316 | 2,843 | +821.4 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 95,550 | 12,840 | +69.8 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 94,744 | 14,845 | +137.4 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 94,095 | 14,945 | +226.6 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 89,932 | 11,231 | +98.6 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 89,884 | 5,824 | +111.3 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,973 | 58,247 | +0.4 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 88,530 | 16,087 | +202.1 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 87,630 | 12,017 | +241.4 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,675 | 16,426 | +38.9 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 84,451 | 7,650 | +561.3 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 84,332 | 9,920 | +88.7 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 84,024 | 7,930 | +151.6 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 83,252 | 15,005 | +149.7 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82,083 | 6,500 | +81.8 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 81,671 | 12,982 | +42.3 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 81,650 | 10,308 | +72.6 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 80,805 | 8,830 | +25.2 |
| [blader/humanizer](https://github.com/blader/humanizer) | 80,727 | 6,411 | +390.8 |
| [usestrix/strix](https://github.com/usestrix/strix) | 80,450 | 9,401 | +165.5 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 78,093 | 13,251 | +33.0 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 77,342 | 60,032 | +175.7 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 77,081 | 5,280 | +74.9 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 75,976 | 24,008 | +143.8 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 74,659 | 12,219 | +109.0 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,523 | 5,870 | +20.6 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 69,892 | 6,916 | +28.1 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,210 | 13,408 | +5.1 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 66,325 | 9,905 | +202.9 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 65,046 | 14,087 | +60.1 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,455 | 13,150 | +28.8 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 63,649 | 5,044 | +258.5 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 62,839 | 7,992 | +74.2 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 61,518 | 7,251 | +117.8 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 60,938 | 7,683 | +12.8 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 60,791 | 4,601 | +130.9 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 60,667 | 9,280 | +71.2 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 60,554 | 5,269 | +113.7 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 60,038 | 5,091 | +68.8 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 59,421 | 4,704 | +279.4 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 58,815 | 4,090 | +213.9 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,116 | 6,427 | +31.0 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,616 | 25,083 | +1.5 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 55,489 | 4,469 | +152.6 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,077 | 11,244 | +43.3 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 54,070 | 2,198 | +1057.0 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 53,490 | 13,139 | +52.7 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 51,507 | 7,502 | +60.7 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,766 | 8,826 | +23.0 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,471 | 5,181 | +11.8 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 50,017 | 4,162 | +46.5 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 49,884 | 5,301 | +87.7 |
| [yetone/magpie](https://github.com/yetone/magpie) | 48,712 | 4,571 | +411.4 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 48,415 | 3,819 | +50.6 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,342 | 10,468 | +13.9 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 48,216 | 9,952 | +36.6 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 47,623 | 2,785 | +52.7 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | 47,497 | 1,840 | +68.0 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 47,439 | 10,340 | +44.2 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 47,135 | 9,836 | +218.6 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 46,323 | 8,049 | +45.8 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43,658 | 3,690 | +47.8 |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,581 | 4,615 | +36.0 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 43,225 | 5,708 | +120.4 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,175 | 4,252 | +16.0 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,750 | 4,421 | +14.0 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 42,124 | 5,580 | +32.5 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 41,511 | 14,999 | +1063.9 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,356 | 3,685 | +18.0 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,252 | 3,587 | +2.6 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 41,148 | 4,882 | +71.9 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 41,129 | 6,056 | +66.7 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 40,715 | 2,929 | +57.7 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 40,351 | 4,331 | +84.1 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 40,258 | 2,723 | +206.3 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 40,073 | 6,506 | +62.4 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,911 | 6,227 | +1.6 |
| [google/langextract](https://github.com/google/langextract) | 39,701 | 2,795 | +13.0 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 39,472 | 5,640 | +68.5 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 39,027 | 3,499 | +20.5 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,784 | 3,368 | +35.0 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 38,411 | 3,585 | +619.6 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,563 | 6,885 | +4.4 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 37,563 | 4,608 | +48.2 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 35,962 | 2,646 | — |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 35,842 | 4,622 | +221.9 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 34,852 | 3,660 | +19.5 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,793 | 9,136 | +14.2 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 34,493 | 2,611 | +80.0 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 34,045 | 2,340 | +25.6 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,775 | 5,094 | +13.8 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 33,457 | 3,270 | +79.3 |
| [decolua/9router](https://github.com/decolua/9router) | 33,446 | 6,552 | +34.8 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 33,303 | 3,939 | +118.0 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 33,211 | 3,024 | +95.9 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,173 | 3,019 | +13.7 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,775 | 2,042 | +15.5 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 32,003 | 4,552 | +24.1 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,504 | 3,102 | +20.2 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 30,928 | 2,765 | +19.0 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 30,642 | 4,469 | +99.1 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 30,534 | 3,381 | +104.4 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,811 | 2,639 | +4.2 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 29,739 | 3,942 | +455.0 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 29,711 | 2,711 | +124.8 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,390 | 1,363 | +6.3 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,183 | 2,742 | +12.9 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 29,002 | 2,178 | +181.3 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | 28,993 | 3,095 | +10.2 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,685 | 2,664 | — |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,579 | 2,359 | +17.8 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 27,288 | 1,408 | +274.4 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,186 | 3,141 | +82.8 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 27,163 | 2,027 | +213.9 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,777 | 4,072 | +6.2 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 26,662 | 3,655 | +178.1 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 26,230 | 3,280 | +24.1 |
| [jundot/omlx](https://github.com/jundot/omlx) | 25,739 | 2,509 | +70.4 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,714 | 1,132 | +2.7 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,777 | 2,541 | +9.7 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 23,809 | 2,498 | +52.1 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,744 | 2,328 | +19.6 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,636 | 832 | +21.3 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,721 | 3,617 | +21.5 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 22,605 | 2,670 | +28.2 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,501 | 1,706 | +1.7 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 22,079 | 2,916 | +6.0 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,849 | 3,146 | +1.1 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 21,578 | 1,979 | +53.5 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 20,937 | 2,615 | +35.3 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 20,861 | 1,653 | +55.9 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) | 20,782 | 717 | +63.8 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,665 | 1,995 | +8.2 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 19,995 | 1,223 | +5.2 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 19,904 | 1,997 | +119.4 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,867 | 8,561 | — |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) | 19,838 | 2,902 | +10.8 |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,482 | 1,936 | +13.5 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,109 | 1,747 | +5.2 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 19,058 | 1,681 | +15.9 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 18,569 | 4,549 | +33.3 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,429 | 1,833 | +28.6 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,389 | 2,341 | +185.4 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,305 | 2,279 | +1.7 |
| [tradecatlabs/vibe-coding-cn](https://github.com/tradecatlabs/vibe-coding-cn) | 17,751 | 1,791 | +36.1 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,711 | 2,587 | +19.7 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,593 | 1,846 | +9.2 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) | 17,476 | 1,754 | +2.1 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,456 | 2,541 | +10.9 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,427 | 1,577 | +37.6 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,170 | 1,780 | +3.4 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 16,755 | 1,423 | +343.8 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 16,746 | 1,862 | +54.3 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,225 | 1,806 | +7.5 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,175 | 1,255 | +14.6 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,838 | 8,618 | +13.7 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,506 | 1,605 | +6.6 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,927 | 3,260 | +0.1 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 14,869 | 1,992 | +84.4 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,729 | 1,190 | +44.0 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,671 | 1,112 | +1.6 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 14,479 | 3,049 | +29.9 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,384 | 2,941 | +21.0 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,109 | 1,001 | +6.5 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,814 | 1,482 | +1.0 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,786 | 630 | +6.3 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 13,549 | 1,904 | +50.4 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,641 | 1,145 | +8.1 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 12,235 | 2,241 | +98.0 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) | 12,110 | 940 | +10.3 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) 💤 | 12,000 | 1,485 | +7.7 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,868 | 3,213 | — |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,795 | 1,054 | +17.6 |
| [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | 11,781 | 930 | +435.6 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,470 | 1,040 | +17.9 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,317 | 719 | — |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,228 | 1,527 | +37.6 |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,216 | 5,627 | +1.8 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,198 | 1,854 | +22.1 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,085 | 826 | +22.9 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,079 | 1,804 | +0.9 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,668 | 1,815 | +14.2 |
| [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) | 10,560 | 2,735 | +220.0 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,441 | 832 | +3.3 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) | 10,396 | 908 | +3.2 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,374 | 749 | +20.2 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,368 | 7,610 | +0.7 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,230 | 1,118 | +3.6 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 10,030 | 360 | +6.7 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,752 | 724 | +0.7 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,258 | 1,137 | +16.2 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 9,145 | 668 | +54.3 |
| [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | 9,036 | 1,182 | +34.2 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 9,034 | 331 | +66.1 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,951 | 919 | +0.7 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,771 | 850 | +1.0 |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) | 8,652 | 757 | +10.2 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) | 8,593 | 566 | +11.8 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,466 | 651 | +0.4 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) | 8,350 | 899 | +4.8 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 8,263 | 771 | +89.1 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,136 | 200 | +0.3 |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | 7,788 | 666 | +48.0 |
| [ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil) | 7,615 | 661 | +12.9 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,579 | 1,134 | — |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 7,553 | 1,116 | +143.8 |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,276 | 572 | +3.6 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,183 | 602 | +1.2 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,109 | 2,447 | +1.5 |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,930 | 386 | +3.2 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,907 | 478 | +3.5 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,674 | 650 | +0.1 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,661 | 255 | +1.9 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) | 6,497 | 296 | +9.2 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,496 | 954 | +3.6 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,347 | 504 | +8.4 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,262 | 609 | +0.2 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,060 | 419 | — |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 5,948 | 492 | +118.5 |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,356 | 436 | +31.4 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,361 | 519 | +39.4 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,247 | 1,038 | +6.0 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,149 | 473 | +2.1 |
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
