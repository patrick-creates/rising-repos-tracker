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

> Auto-updated daily — last refreshed 2026-12-19

| Metric | Value |
|---|---|
| Repos tracked | **255** (57 stalled 💤) |
| Total stars | **13,213,450** |
| Total forks | **1,891,890** |
| Fastest growing | **orca** (+2198.7/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | 195,463 | +2198.7 |
| 2 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 105,256 | +1308.5 |
| 3 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 64,535 | +1220.2 |
| 4 | [morluto/rea](https://github.com/morluto/rea) | 504,342 | +1165.5 |
| 5 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 46,438 | +1043.2 |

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
| [morluto/rea](https://github.com/morluto/rea) | 504,342 | 120,605 | +1165.5 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 396,433 | 83,257 | +54.4 |
| [obra/superpowers](https://github.com/obra/superpowers) | 340,643 | 30,316 | +629.4 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 324,859 | 47,496 | +595.9 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 274,390 | 62,696 | +324.2 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 216,269 | 12,718 | +721.8 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 202,706 | 15,569 | +193.0 |
| [stablyai/orca](https://github.com/stablyai/orca) | 195,463 | 12,653 | +2198.7 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,612 | 45,774 | +17.0 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 180,350 | 22,880 | +82.4 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 165,492 | 17,338 | +462.6 |
| [langgenius/dify](https://github.com/langgenius/dify) | 163,326 | 25,898 | +60.9 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 162,588 | 15,716 | +405.1 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 162,484 | 10,544 | +224.4 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 161,477 | 23,402 | +79.8 |
| [github/spec-kit](https://github.com/github/spec-kit) | 156,234 | 14,007 | +186.9 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 150,936 | 25,331 | +34.8 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 131,161 | 8,903 | +413.7 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 130,060 | 14,655 | +539.3 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 128,284 | 7,835 | +500.8 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 127,557 | 7,484 | +203.3 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 125,653 | 67,904 | +60.0 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 123,393 | 10,843 | +168.2 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 123,007 | 20,551 | +266.8 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 122,059 | 11,087 | +294.5 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 112,765 | 12,640 | +143.7 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 112,243 | 7,695 | +476.3 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 110,331 | 10,292 | +783.4 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 107,759 | 14,029 | +104.8 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 105,256 | 17,628 | +1308.5 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 99,803 | 2,899 | +636.3 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 99,132 | 26,456 | +64.2 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 95,862 | 12,893 | +67.8 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 95,651 | 14,643 | +157.2 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 94,940 | 15,149 | +203.8 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 90,345 | 5,875 | +106.1 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 90,211 | 11,261 | +93.2 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 89,620 | 12,276 | +264.5 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 89,430 | 16,236 | +190.8 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,973 | 58,196 | — |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,773 | 16,449 | +30.7 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 85,765 | 7,767 | +506.8 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 84,719 | 9,968 | +87.9 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 84,671 | 7,924 | +163.2 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 83,632 | 15,098 | +135.5 |
| [blader/humanizer](https://github.com/blader/humanizer) | 82,325 | 6,555 | +373.9 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82,302 | 6,529 | +72.2 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 81,885 | 10,412 | +67.5 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 81,820 | 12,996 | +39.2 |
| [usestrix/strix](https://github.com/usestrix/strix) | 81,090 | 9,500 | +148.6 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 80,917 | 8,841 | +23.7 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 78,484 | 13,187 | +41.2 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 77,589 | 60,124 | +137.5 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 77,409 | 5,302 | +71.8 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 76,565 | 24,122 | +134.6 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 74,887 | 12,213 | +105.1 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 73,914 | 7,168 | +156.3 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,581 | 5,868 | +19.4 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,228 | 13,402 | +4.9 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 67,144 | 10,051 | +191.2 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 65,312 | 14,213 | +59.0 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,588 | 13,164 | +24.5 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 64,535 | 2,470 | +1220.2 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 63,949 | 4,617 | +188.0 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 63,181 | 8,036 | +74.9 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 61,768 | 7,300 | +98.6 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 61,168 | 4,641 | +114.9 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 61,029 | 7,690 | +13.7 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 60,985 | 5,306 | +105.5 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 60,959 | 9,327 | +65.1 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 60,333 | 5,102 | +66.1 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 59,655 | 4,722 | +177.8 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 59,294 | 4,113 | +202.4 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,252 | 6,425 | +30.9 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 55,892 | 4,505 | +134.8 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,623 | 25,079 | +1.7 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,130 | 11,243 | +14.8 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 53,761 | 13,195 | +51.2 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 51,784 | 7,569 | +60.0 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,864 | 8,831 | +22.0 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,528 | 5,193 | +11.5 |
| [yetone/magpie](https://github.com/yetone/magpie) | 50,349 | 4,757 | +378.3 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 50,210 | 5,358 | +83.7 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 50,168 | 4,181 | +43.3 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 48,577 | 3,842 | +46.1 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,409 | 10,477 | +13.4 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 48,374 | 9,981 | +34.3 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 47,910 | 2,783 | +51.5 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 47,897 | 10,323 | +192.1 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 47,753 | 10,418 | +47.8 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | 47,474 | 1,847 | +33.2 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 46,503 | 8,102 | +44.9 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 46,438 | 16,716 | +1043.2 |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,941 | 4,643 | +41.7 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43,851 | 3,726 | +46.1 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 43,696 | 5,781 | +115.3 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,233 | 4,252 | +15.8 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,814 | 4,434 | +12.7 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 42,683 | 2,811 | +279.6 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 42,266 | 5,609 | +30.5 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 41,601 | 2,736 | +83.3 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 41,440 | 4,951 | +65.8 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,400 | 3,685 | +15.0 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 41,316 | 6,073 | +60.7 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,281 | 3,596 | +3.3 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 40,574 | 4,366 | +70.6 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 40,286 | 6,546 | +58.8 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,916 | 6,228 | +1.6 |
| [google/langextract](https://github.com/google/langextract) | 39,739 | 2,798 | +13.2 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 39,698 | 5,691 | +63.3 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 39,571 | 3,648 | +517.6 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 39,126 | 3,513 | +19.7 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,537 | 3,378 | +18.8 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 37,768 | 4,641 | +45.7 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,590 | 6,880 | +4.8 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 36,263 | 4,710 | +181.1 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 35,922 | 2,645 | — |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 34,932 | 3,668 | +18.5 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,832 | 9,142 | +13.5 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 34,753 | 2,618 | +74.7 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 34,157 | 2,354 | +23.3 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 33,951 | 3,056 | +101.7 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,821 | 5,100 | +10.9 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 33,617 | 3,267 | +81.0 |
| [decolua/9router](https://github.com/decolua/9router) | 33,552 | 6,535 | +30.7 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,217 | 3,030 | +11.9 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 33,128 | 3,974 | +80.6 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,821 | 2,050 | +14.1 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 32,097 | 4,568 | +21.8 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,548 | 3,111 | +17.1 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 31,003 | 2,772 | +18.0 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 30,963 | 4,541 | +88.0 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 30,960 | 4,135 | +414.4 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 30,814 | 3,417 | +99.8 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 30,031 | 2,760 | +104.1 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,802 | 2,639 | +2.8 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,420 | 1,362 | +5.4 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 29,270 | 2,200 | +126.5 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,242 | 2,769 | +13.7 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | 29,050 | 3,100 | +10.1 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,683 | 2,663 | — |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,676 | 2,369 | +18.1 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 27,606 | 2,058 | +180.9 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 27,565 | 1,349 | +312.5 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,322 | 3,153 | +59.5 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 27,033 | 3,712 | +138.8 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,810 | 4,079 | +6.1 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 26,374 | 3,305 | +25.2 |
| [jundot/omlx](https://github.com/jundot/omlx) | 25,977 | 2,488 | +74.0 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,735 | 1,130 | +3.1 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,823 | 2,551 | +9.5 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 24,241 | 2,507 | +61.0 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,829 | 2,342 | +20.1 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,692 | 835 | +21.8 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,827 | 3,631 | +21.3 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 22,690 | 2,687 | +26.2 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,500 | 1,704 | +1.6 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 22,108 | 2,917 | +5.9 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 22,035 | 2,032 | +62.7 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,862 | 3,147 | +1.5 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 21,060 | 1,665 | +53.2 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 20,995 | 2,624 | +35.2 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) | 20,745 | 702 | +23.6 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,699 | 1,996 | +7.4 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 20,331 | 2,044 | +105.3 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 20,015 | 1,227 | +4.9 |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) 💤 | 19,867 | 2,895 | +9.8 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,836 | 8,542 | — |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,531 | 1,940 | +12.5 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 19,142 | 1,571 | +16.1 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,122 | 1,745 | +4.7 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 18,712 | 4,650 | +37.1 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,526 | 1,859 | +26.8 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,434 | 2,327 | +183.2 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,301 | 2,277 | +1.0 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,799 | 2,604 | +19.6 |
| [tradecatlabs/vibe-coding-cn](https://github.com/tradecatlabs/vibe-coding-cn) | 17,751 | 1,791 | +36.1 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,621 | 1,871 | +8.6 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,548 | 1,590 | +38.1 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 17,515 | 1,485 | +293.3 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,508 | 2,533 | +10.5 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) | 17,474 | 1,753 | +1.7 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,178 | 1,779 | +3.1 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 16,944 | 1,876 | +48.6 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,244 | 1,252 | +14.5 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,236 | 1,805 | +6.5 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,880 | 8,615 | +12.7 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,527 | 1,611 | +6.1 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 15,395 | 2,048 | +91.8 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 15,352 | 3,235 | +53.4 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,933 | 3,259 | +0.1 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,795 | 1,211 | +20.7 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,683 | 1,114 | +1.9 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,520 | 2,965 | +21.7 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,113 | 1,000 | +5.8 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,819 | 630 | +5.8 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,813 | 1,483 | +0.6 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 13,577 | 1,930 | +44.2 |
| [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | 13,512 | 1,116 | +346.2 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,672 | 1,147 | +7.4 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 12,578 | 2,294 | +87.5 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) 💤 | 12,140 | 936 | +9.1 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) 💤 | 12,036 | 1,487 | +8.0 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,855 | 3,206 | — |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,837 | 1,060 | +16.5 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,475 | 1,042 | +16.9 |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,322 | 1,565 | +34.0 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,284 | 1,869 | +21.0 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,254 | 718 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,227 | 5,623 | +1.9 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,155 | 839 | +19.0 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,081 | 1,802 | +0.6 |
| [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) | 10,753 | 2,781 | +38.6 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,719 | 1,826 | +13.2 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,456 | 832 | +3.2 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,402 | 751 | +19.7 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) | 10,397 | 908 | +2.7 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,370 | 7,607 | +0.7 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,248 | 1,119 | +3.8 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 10,058 | 364 | +6.9 |
| [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | 9,868 | 1,269 | +166.4 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,749 | 724 | +0.4 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 9,474 | 689 | +56.5 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,303 | 1,145 | +15.8 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 9,145 | 347 | +54.6 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,952 | 919 | +0.5 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,722 | 850 | — |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) 💤 | 8,677 | 761 | +8.7 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) 💤 | 8,626 | 570 | +9.0 |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | 8,601 | 722 | +162.6 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 8,494 | 802 | +80.8 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,463 | 652 | +0.3 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) | 8,359 | 896 | +4.2 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,137 | 200 | +0.4 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 7,770 | 1,155 | +117.4 |
| [ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil) | 7,668 | 667 | +12.4 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,582 | 1,130 | — |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,296 | 574 | +3.9 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,119 | 2,445 | +1.6 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,102 | 595 | — |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,936 | 389 | +3.1 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,910 | 476 | +1.4 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,674 | 652 | +0.1 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,671 | 255 | +1.8 |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 6,534 | 547 | +118.2 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,514 | 977 | +3.6 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) | 6,456 | 306 | +5.8 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,383 | 504 | +8.1 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,265 | 609 | +0.2 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,064 | 418 | — |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,459 | 441 | +29.3 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,273 | 1,038 | +5.8 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,254 | 492 | +14.1 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,162 | 474 | +2.3 |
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
