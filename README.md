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

> Auto-updated daily — last refreshed 2026-12-20

| Metric | Value |
|---|---|
| Repos tracked | **254** (57 stalled 💤) |
| Total stars | **13,220,451** |
| Total forks | **1,893,248** |
| Fastest growing | **orca** (+2237.3/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | 197,706 | +2237.3 |
| 2 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 106,117 | +1296.6 |
| 3 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 66,383 | +1253.2 |
| 4 | [morluto/rea](https://github.com/morluto/rea) | 505,148 | +1140.0 |
| 5 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 47,151 | +1026.7 |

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
| [morluto/rea](https://github.com/morluto/rea) | 505,148 | 120,723 | +1140.0 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 396,491 | 83,254 | +53.3 |
| [obra/superpowers](https://github.com/obra/superpowers) | 341,068 | 30,351 | +617.1 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 325,385 | 47,577 | +594.0 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 274,694 | 62,773 | +326.7 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 216,891 | 12,771 | +719.6 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 202,996 | 15,590 | +193.8 |
| [stablyai/orca](https://github.com/stablyai/orca) | 197,706 | 12,801 | +2237.3 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,632 | 45,773 | +17.1 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 180,403 | 22,884 | +81.7 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 165,850 | 17,376 | +460.8 |
| [langgenius/dify](https://github.com/langgenius/dify) | 163,378 | 25,897 | +60.5 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 162,981 | 15,770 | +401.1 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 162,682 | 10,561 | +222.8 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 161,560 | 23,426 | +80.6 |
| [github/spec-kit](https://github.com/github/spec-kit) | 156,328 | 14,020 | +185.0 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 150,980 | 25,345 | +33.9 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 131,478 | 8,934 | +410.4 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 130,696 | 14,751 | +519.3 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 128,686 | 7,860 | +496.0 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 127,753 | 7,497 | +201.6 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 125,690 | 67,926 | +59.7 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 123,520 | 10,871 | +165.3 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 123,190 | 20,582 | +260.7 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 122,342 | 11,112 | +295.3 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 112,862 | 12,642 | +141.2 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 112,537 | 7,735 | +476.7 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 110,764 | 10,351 | +782.7 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 107,826 | 14,042 | +105.0 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 106,117 | 17,752 | +1296.6 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 100,147 | 2,912 | +610.9 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 99,179 | 26,501 | +63.8 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 95,922 | 12,910 | +67.5 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 95,810 | 14,665 | +161.0 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 95,138 | 15,190 | +201.4 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 90,440 | 5,891 | +106.3 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 90,247 | 11,266 | +91.4 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 89,857 | 12,316 | +265.7 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 89,590 | 16,256 | +189.7 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,978 | 58,180 | — |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,790 | 16,457 | +29.1 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 86,000 | 7,798 | +493.1 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 84,789 | 9,973 | +88.2 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 84,743 | 7,938 | +163.9 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 83,708 | 15,120 | +135.0 |
| [blader/humanizer](https://github.com/blader/humanizer) | 82,655 | 6,589 | +370.4 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82,354 | 6,540 | +71.9 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 81,947 | 10,433 | +67.6 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 81,839 | 12,998 | +38.9 |
| [usestrix/strix](https://github.com/usestrix/strix) | 81,262 | 9,524 | +149.8 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 80,930 | 8,842 | +23.2 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 78,526 | 13,199 | +42.6 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 77,687 | 60,183 | +138.3 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 77,454 | 5,305 | +71.0 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 76,636 | 24,148 | +129.9 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 74,938 | 12,217 | +92.4 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 74,202 | 7,188 | +164.8 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,603 | 5,866 | +19.4 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 67,334 | 10,083 | +189.8 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,234 | 13,406 | +4.9 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 66,383 | 2,526 | +1253.2 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 65,364 | 14,238 | +58.5 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,607 | 13,169 | +24.3 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 63,982 | 4,622 | +183.7 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 63,255 | 8,047 | +76.1 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 61,803 | 7,303 | +96.5 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 61,260 | 4,646 | +113.5 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 61,067 | 5,311 | +105.2 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 61,043 | 7,693 | +13.5 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 61,017 | 9,330 | +64.9 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 60,394 | 5,105 | +65.7 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 59,688 | 4,724 | +171.8 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 59,378 | 4,120 | +203.2 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,281 | 6,431 | +30.5 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 55,979 | 4,513 | +132.3 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,625 | 25,076 | +1.5 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,141 | 11,245 | +14.5 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 53,819 | 13,204 | +51.7 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 52,395 | 7,615 | +78.8 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,882 | 8,832 | +21.9 |
| [yetone/magpie](https://github.com/yetone/magpie) | 50,607 | 4,800 | +372.2 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,541 | 5,198 | +11.6 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 50,276 | 5,364 | +82.9 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 50,186 | 4,181 | +42.4 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 48,618 | 3,854 | +45.4 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,426 | 10,480 | +13.5 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 48,397 | 9,988 | +34.4 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 48,256 | 10,554 | +198.4 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 47,979 | 2,784 | +51.9 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 47,800 | 10,425 | +47.8 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | 47,458 | 1,848 | +37.7 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 47,151 | 16,977 | +1026.7 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 46,539 | 8,115 | +44.9 |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,969 | 4,647 | +41.4 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43,879 | 3,730 | +45.2 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 43,807 | 5,809 | +115.2 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,249 | 4,249 | +15.8 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 43,015 | 2,835 | +289.4 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,826 | 4,434 | +12.7 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 42,284 | 5,609 | +30.0 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 41,691 | 2,743 | +85.2 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 41,523 | 4,966 | +66.6 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,401 | 3,684 | +14.3 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 41,332 | 6,073 | +59.8 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,289 | 3,597 | +3.4 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 40,939 | 6,596 | +78.1 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 40,607 | 4,372 | +68.8 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,918 | 6,229 | +1.7 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 39,791 | 3,662 | +502.7 |
| [google/langextract](https://github.com/google/langextract) | 39,746 | 2,800 | +13.3 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 39,717 | 5,695 | +61.2 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 39,136 | 3,515 | +19.1 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,559 | 3,380 | +17.8 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 37,803 | 4,650 | +45.2 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,593 | 6,879 | +4.7 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 36,358 | 4,733 | +176.7 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 35,918 | 2,645 | — |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 34,945 | 3,672 | +18.1 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,847 | 9,135 | +13.5 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 34,801 | 2,621 | +73.7 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 34,167 | 2,356 | +23.0 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 34,014 | 3,062 | +99.1 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,834 | 5,104 | +10.4 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 33,645 | 3,272 | +81.6 |
| [decolua/9router](https://github.com/decolua/9router) | 33,573 | 6,541 | +30.3 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,227 | 3,031 | +11.4 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 33,214 | 3,985 | +79.2 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,843 | 2,052 | +14.4 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 32,114 | 4,577 | +21.4 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,556 | 3,111 | +16.2 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 31,225 | 4,169 | +408.9 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 31,025 | 4,557 | +86.9 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 31,018 | 2,777 | +17.4 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 30,885 | 3,422 | +100.3 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 30,096 | 2,770 | +102.4 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,805 | 2,638 | +2.7 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,424 | 1,362 | +5.0 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 29,317 | 2,205 | +121.1 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,253 | 2,770 | +13.7 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | 29,060 | 3,099 | +10.2 |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,688 | 2,370 | +17.9 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,678 | 2,663 | — |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 27,794 | 1,354 | +292.3 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 27,702 | 2,060 | +176.7 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,348 | 3,156 | +56.7 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 27,106 | 3,722 | +137.2 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,817 | 4,080 | +6.1 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 26,410 | 3,309 | +25.3 |
| [jundot/omlx](https://github.com/jundot/omlx) | 26,013 | 2,496 | +75.0 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,738 | 1,132 | +3.2 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,827 | 2,553 | +9.1 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 24,282 | 2,510 | +61.9 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,847 | 2,342 | +20.4 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,705 | 836 | +22.1 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 22,848 | 2,707 | +30.4 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,846 | 3,633 | +21.0 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,502 | 1,704 | +1.7 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 22,134 | 2,040 | +64.5 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 22,114 | 2,917 | +6.1 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,865 | 3,148 | +1.6 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 21,085 | 1,666 | +52.4 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 21,014 | 2,621 | +35.5 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) | 20,898 | 704 | +21.2 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,704 | 1,996 | +7.5 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 20,417 | 2,054 | +103.8 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 20,016 | 1,228 | +4.7 |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) 💤 | 19,873 | 2,898 | +9.3 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,831 | 8,535 | — |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,541 | 1,940 | +12.5 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 19,151 | 1,578 | +15.8 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,123 | 1,747 | +4.6 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 18,753 | 4,666 | +38.4 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,531 | 1,865 | +26.0 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,442 | 2,327 | +168.4 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,302 | 2,275 | +1.1 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,809 | 2,606 | +19.4 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 17,674 | 1,495 | +286.6 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,628 | 1,874 | +8.5 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,570 | 1,592 | +38.3 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,512 | 2,536 | +10.5 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) | 17,473 | 1,753 | +1.6 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,180 | 1,778 | +2.9 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 16,974 | 1,877 | +47.9 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,257 | 1,252 | +14.4 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,238 | 1,805 | +6.4 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 15,984 | 3,288 | +73.5 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,889 | 8,613 | +12.9 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,531 | 1,611 | +6.1 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 15,474 | 2,055 | +93.1 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,934 | 3,257 | — |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,805 | 1,211 | +19.8 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,683 | 1,115 | +1.8 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,560 | 2,967 | +22.5 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,116 | 1,001 | +5.5 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,824 | 629 | +5.8 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,815 | 1,484 | +0.6 |
| [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | 13,759 | 1,143 | +329.7 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 13,658 | 1,939 | +45.3 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,679 | 1,153 | +7.2 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 12,633 | 2,306 | +85.1 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) 💤 | 12,147 | 937 | +9.2 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) 💤 | 12,042 | 1,486 | +7.8 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,855 | 3,204 | — |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,847 | 1,061 | +16.4 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,476 | 1,043 | +16.9 |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,333 | 1,571 | +33.5 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,300 | 1,873 | +21.0 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,253 | 718 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,234 | 5,623 | +2.2 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,160 | 840 | +18.4 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,081 | 1,801 | +0.6 |
| [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) | 10,783 | 2,786 | +37.2 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,723 | 1,825 | +12.7 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,459 | 832 | +3.1 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,407 | 751 | +19.7 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) | 10,398 | 907 | +2.6 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,373 | 7,607 | +0.8 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,253 | 1,117 | +3.8 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 10,063 | 365 | +6.9 |
| [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | 9,943 | 1,278 | +151.2 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,751 | 724 | +0.4 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 9,512 | 693 | +55.8 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,312 | 1,146 | +15.7 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 9,163 | 351 | +52.8 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,952 | 919 | +1.1 |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | 8,734 | 734 | +157.7 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,725 | 849 | — |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) 💤 | 8,682 | 761 | +8.6 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) 💤 | 8,632 | 570 | +8.6 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 8,527 | 805 | +79.1 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,463 | 653 | +0.3 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) | 8,363 | 896 | +4.2 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,140 | 200 | +0.5 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 7,814 | 1,157 | +113.7 |
| [ZSeven-W/op-studio](https://github.com/ZSeven-W/op-studio) | 7,672 | 668 | +12.2 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,584 | 1,130 | — |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,296 | 576 | +3.6 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,117 | 2,446 | +1.4 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,103 | 596 | — |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,937 | 389 | +3.0 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,912 | 476 | +1.4 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,674 | 255 | +1.8 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,674 | 652 | +0.1 |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 6,620 | 559 | +116.5 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,515 | 979 | +3.5 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) | 6,464 | 307 | +5.9 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,390 | 504 | +8.1 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,265 | 609 | +0.2 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,064 | 419 | — |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,468 | 442 | +28.6 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,273 | 1,037 | +5.5 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,263 | 492 | +13.7 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,164 | 474 | +2.3 |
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
