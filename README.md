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
| Repos tracked | **255** (54 stalled 💤) |
| Total stars | **13,140,958** |
| Total forks | **1,885,020** |
| Fastest growing | **orca** (+2061.1/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | 188,214 | +2061.1 |
| 2 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 102,621 | +1345.0 |
| 3 | [morluto/rea](https://github.com/morluto/rea) | 501,492 | +1274.9 |
| 4 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 58,742 | +1142.2 |
| 5 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 43,657 | +1065.0 |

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
| [morluto/rea](https://github.com/morluto/rea) | 501,492 | 120,203 | +1274.9 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 396,303 | 83,221 | +57.9 |
| [obra/superpowers](https://github.com/obra/superpowers) | 339,051 | 30,246 | +690.0 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 323,806 | 47,365 | +653.4 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 273,442 | 62,669 | +321.5 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 214,465 | 12,742 | +753.7 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 202,275 | 15,515 | +220.0 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,538 | 45,779 | +16.0 |
| [stablyai/orca](https://github.com/stablyai/orca) | 188,214 | 12,143 | +2061.1 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 180,144 | 22,872 | +83.8 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 164,436 | 17,252 | +473.4 |
| [langgenius/dify](https://github.com/langgenius/dify) | 163,157 | 25,855 | +62.9 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 161,829 | 10,513 | +231.6 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 161,660 | 15,610 | +429.6 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 161,235 | 23,373 | +80.7 |
| [github/spec-kit](https://github.com/github/spec-kit) | 155,830 | 13,988 | +193.2 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 150,868 | 25,308 | +40.9 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 129,897 | 8,816 | +443.8 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 128,879 | 14,505 | +572.6 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 127,209 | 7,765 | +536.1 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 127,037 | 7,438 | +213.2 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 125,519 | 67,847 | +61.9 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 123,105 | 10,803 | +185.4 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 122,344 | 20,444 | +269.4 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 121,261 | 11,001 | +301.6 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 112,450 | 12,618 | +152.7 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 111,340 | 7,647 | +476.5 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 108,101 | 10,184 | +769.4 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 107,552 | 14,009 | +104.1 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 102,621 | 17,244 | +1345.0 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 98,992 | 2,866 | +735.2 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 98,947 | 26,328 | +64.1 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 95,677 | 12,854 | +69.9 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 95,155 | 14,790 | +147.0 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 94,430 | 15,010 | +215.6 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 90,095 | 5,851 | +112.3 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 90,064 | 11,256 | +97.5 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,974 | 58,223 | +0.2 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 88,963 | 12,160 | +269.5 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 88,934 | 16,142 | +199.1 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,721 | 16,430 | +36.5 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 84,994 | 7,714 | +571.4 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 84,467 | 9,944 | +87.2 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 84,338 | 7,956 | +157.9 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 83,385 | 15,043 | +142.3 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82,164 | 6,515 | +78.7 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 81,748 | 12,989 | +42.5 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 81,747 | 10,349 | +70.6 |
| [blader/humanizer](https://github.com/blader/humanizer) | 81,377 | 6,472 | +388.0 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 80,850 | 8,833 | +24.3 |
| [usestrix/strix](https://github.com/usestrix/strix) | 80,711 | 9,434 | +160.5 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 78,374 | 13,270 | +39.5 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 77,417 | 60,060 | +157.1 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 77,210 | 5,286 | +74.7 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 76,275 | 24,061 | +142.2 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 74,758 | 12,200 | +107.1 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,537 | 5,870 | +19.9 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 70,903 | 7,002 | +60.0 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,212 | 13,409 | +4.7 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 66,689 | 9,967 | +199.4 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 65,148 | 14,146 | +60.2 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,504 | 13,154 | +27.8 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 63,792 | 5,035 | +211.6 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 63,004 | 8,010 | +75.2 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 61,606 | 7,275 | +110.4 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 60,960 | 7,691 | +12.8 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 60,938 | 4,620 | +127.6 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 60,782 | 9,313 | +69.1 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 60,727 | 5,280 | +110.4 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 60,147 | 5,094 | +67.3 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 59,516 | 4,711 | +227.6 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 59,035 | 4,103 | +204.3 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⚠️ | 58,742 | 2,311 | +1142.2 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56,165 | 6,419 | +30.8 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 55,637 | 4,479 | +143.9 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,620 | 25,082 | +1.7 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 54,101 | 11,242 | +20.5 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 53,625 | 13,163 | +53.9 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 51,596 | 7,521 | +60.3 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,791 | 8,828 | +22.3 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,486 | 5,185 | +11.5 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 50,080 | 4,169 | +45.3 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 50,002 | 5,316 | +85.8 |
| [yetone/magpie](https://github.com/yetone/magpie) | 49,472 | 4,652 | +400.5 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 48,490 | 3,829 | +48.5 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,368 | 10,476 | +14.0 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 48,279 | 9,968 | +36.4 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 47,745 | 2,784 | +52.8 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 47,599 | 10,370 | +47.3 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | 47,484 | 1,843 | +49.2 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 47,367 | 9,971 | +221.0 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 46,392 | 8,072 | +45.6 |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,817 | 4,639 | +41.5 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43,744 | 3,705 | +48.0 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 43,657 | 15,725 | +1065.0 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 43,422 | 5,744 | +118.5 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,191 | 4,250 | +15.9 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,781 | 4,425 | +14.4 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 42,175 | 5,592 | +32.0 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 41,663 | 2,767 | +249.9 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,375 | 3,687 | +17.2 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 41,279 | 2,970 | +75.5 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,273 | 3,590 | +3.0 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 41,254 | 4,921 | +69.5 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 41,189 | 6,064 | +64.3 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 40,449 | 4,348 | +79.1 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 40,123 | 6,510 | +58.5 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,915 | 6,227 | +1.8 |
| [google/langextract](https://github.com/google/langextract) | 39,714 | 2,796 | +13.1 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 39,565 | 5,664 | +67.6 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 39,088 | 3,509 | +21.1 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 38,897 | 3,628 | +572.5 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,420 | 3,371 | +20.2 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 37,635 | 4,620 | +46.9 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,578 | 6,881 | +4.7 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 36,019 | 4,668 | +204.1 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 35,944 | 2,647 | — |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 34,882 | 3,662 | +18.8 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,812 | 9,142 | +13.8 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 34,600 | 2,615 | +77.7 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 34,085 | 2,342 | +24.5 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,797 | 5,095 | +14.0 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 33,549 | 3,023 | +101.6 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 33,537 | 3,275 | +80.9 |
| [decolua/9router](https://github.com/decolua/9router) | 33,478 | 6,537 | +32.4 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,182 | 3,024 | +13.0 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 33,039 | 3,950 | +97.9 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,794 | 2,048 | +15.2 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 32,037 | 4,558 | +23.7 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,522 | 3,107 | +19.5 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 30,955 | 2,769 | +18.4 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 30,768 | 4,489 | +95.7 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 30,657 | 3,393 | +102.8 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 30,258 | 4,024 | +438.0 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 29,860 | 2,724 | +116.7 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,794 | 2,640 | +3.3 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,399 | 1,363 | +6.1 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,209 | 2,746 | +13.8 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 29,129 | 2,192 | +154.6 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | 29,018 | 3,096 | +10.4 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,691 | 2,665 | — |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,618 | 2,364 | +17.9 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 27,448 | 1,403 | +276.8 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 27,366 | 2,045 | +199.8 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,232 | 3,146 | +70.6 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 26,834 | 3,681 | +166.1 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,788 | 4,074 | +6.0 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 26,255 | 3,287 | +23.7 |
| [jundot/omlx](https://github.com/jundot/omlx) | 25,850 | 2,521 | +72.9 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,726 | 1,131 | +3.1 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,796 | 2,541 | +9.7 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 23,942 | 2,492 | +54.6 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,776 | 2,330 | +19.8 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,656 | 835 | +21.2 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,764 | 3,622 | +21.4 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 22,642 | 2,677 | +27.7 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,498 | 1,705 | +1.5 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 22,082 | 2,916 | +5.7 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,851 | 3,149 | +1.2 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 21,773 | 1,994 | +57.7 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 20,963 | 2,621 | +35.2 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 20,963 | 1,660 | +55.6 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,678 | 1,997 | +8.0 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) | 20,290 | 697 | +31.7 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 20,060 | 2,009 | +110.2 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 20,003 | 1,223 | +5.0 |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) | 19,861 | 2,902 | +10.6 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,857 | 8,557 | — |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,513 | 1,937 | +13.8 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,117 | 1,746 | +5.2 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 19,098 | 1,605 | +16.3 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 18,625 | 4,586 | +34.5 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,478 | 1,846 | +28.2 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,412 | 2,342 | +186.0 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,304 | 2,277 | +1.7 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,751 | 2,594 | +20.1 |
| [tradecatlabs/vibe-coding-cn](https://github.com/tradecatlabs/vibe-coding-cn) | 17,751 | 1,791 | +36.1 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) 💤 | 17,605 | 1,855 | +8.9 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,484 | 2,531 | +11.1 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) | 17,479 | 1,754 | +2.1 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,476 | 1,581 | +38.3 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,171 | 1,780 | +3.2 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 17,043 | 1,440 | +318.8 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 16,833 | 1,870 | +51.6 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,230 | 1,805 | +7.2 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,201 | 1,254 | +14.5 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,860 | 8,613 | +13.2 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,515 | 1,604 | +6.4 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 15,107 | 2,019 | +89.0 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,931 | 3,260 | +0.0 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,762 | 1,203 | +36.3 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,677 | 1,113 | +1.8 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 14,515 | 3,064 | +29.0 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,442 | 2,945 | +21.4 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,107 | 999 | +6.1 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,813 | 1,483 | +0.9 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,799 | 629 | +6.3 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 13,576 | 1,918 | +48.8 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) 💤 | 12,656 | 1,146 | +8.0 |
| [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | 12,517 | 1,018 | +368.0 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 12,405 | 2,261 | +96.7 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) 💤 | 12,125 | 939 | +9.7 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) 💤 | 12,019 | 1,484 | +7.9 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,863 | 3,213 | — |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,810 | 1,056 | +16.8 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,471 | 1,040 | +17.4 |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 11,263 | 1,549 | +34.9 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,250 | 719 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,219 | 5,627 | +1.9 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,215 | 1,855 | +21.3 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,116 | 829 | +21.6 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,077 | 1,803 | +0.7 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,687 | 1,822 | +13.6 |
| [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) | 10,664 | 2,758 | +52.0 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,448 | 834 | +3.4 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) | 10,391 | 908 | +2.7 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 10,384 | 749 | +19.9 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,371 | 7,610 | +0.9 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,238 | 1,119 | +3.8 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 10,051 | 362 | +7.2 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,748 | 724 | +0.5 |
| [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | 9,551 | 1,226 | +257.5 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 9,324 | 679 | +57.3 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,284 | 1,142 | +16.5 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 9,067 | 337 | +59.9 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,956 | 920 | +0.7 |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,721 | 850 | — |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) | 8,666 | 757 | +10.1 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) | 8,614 | 569 | +10.4 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,465 | 652 | +0.4 |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 8,386 | 790 | +86.7 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) | 8,351 | 898 | +4.4 |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | 8,283 | 693 | +247.5 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,136 | 200 | +0.4 |
| [ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil) | 7,624 | 662 | +12.4 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 7,616 | 1,128 | +129.8 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,582 | 1,134 | — |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,287 | 572 | +3.9 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,110 | 597 | — |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,109 | 2,446 | +1.3 |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,932 | 387 | +3.1 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,911 | 476 | +2.4 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,674 | 650 | +0.1 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,661 | 255 | +1.8 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,503 | 965 | +3.6 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) | 6,442 | 303 | +6.0 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,361 | 503 | +8.3 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,263 | 610 | +0.3 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,059 | 419 | — |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 6,047 | 502 | +109.9 |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,371 | 436 | +29.3 |
| [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) | 4,289 | 500 | +22.7 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,252 | 1,038 | +5.6 |
| [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp) | 4,155 | 474 | +2.3 |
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
