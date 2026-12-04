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

> Auto-updated daily — last refreshed 2026-12-04

| Metric | Value |
|---|---|
| Repos tracked | **247** (52 stalled 💤) |
| Total stars | **12,694,061** |
| Total forks | **1,830,807** |
| Fastest growing | **rea** ⚠️ (+1984.1/day) |

### 🔥 Top 5 by velocity

> ⚠️ unusually fast growth (1,000+ stars/day over its lifetime and the last week): check before trusting. 💤 stalled repos are left out.

| # | Repo | Stars | Stars/day (30d) |
|---|---|---:|---:|
| 1 | [morluto/rea](https://github.com/morluto/rea) ⚠️ | 488,782 | +1984.1 |
| 2 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 88,734 | +1470.1 |
| 3 | [stablyai/orca](https://github.com/stablyai/orca) | 154,885 | +1328.6 |
| 4 | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 34,694 | +1239.3 |
| 5 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 31,506 | +1222.3 |

### 🆕 Recently added

- [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) — added 2026-11-30 — Rewrite your app in Rust, piece by piece, checked against the original at every step. Works with TypeScript, JavaScript, Python, Go, Ruby, Java, C, PHP, C#, Kotlin and PowerShell.
- [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) — added 2026-11-30 — Actively maintained ARTEX: AI autonomous penetration testing system. Self-hosted, model-agnostic, evidence-backed findings. Community continuation of Autumn-27/ARTEX, AGPL-3.0.
- [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) — added 2026-11-30 — Open-source plugin for designing and reviewing software with agents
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
| [morluto/rea](https://github.com/morluto/rea) ⚠️ | 488,782 | 118,175 | +1984.1 |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 395,633 | 83,074 | +58.5 |
| [obra/superpowers](https://github.com/obra/superpowers) | 332,394 | 29,749 | +674.1 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 316,092 | 46,305 | +640.2 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 268,144 | 61,086 | +257.2 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 204,409 | 11,739 | +674.4 |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 199,701 | 15,215 | +195.7 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,274 | 45,809 | +12.6 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 179,225 | 22,797 | +115.4 |
| [langgenius/dify](https://github.com/langgenius/dify) | 162,391 | 25,650 | +66.7 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 160,186 | 23,238 | +81.5 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 159,074 | 10,381 | +244.0 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 158,351 | 16,675 | +444.2 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 156,770 | 15,078 | +487.6 |
| [stablyai/orca](https://github.com/stablyai/orca) | 154,885 | 9,945 | +1328.6 |
| [github/spec-kit](https://github.com/github/spec-kit) | 153,713 | 13,818 | +225.5 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | 150,370 | 25,230 | +45.6 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 125,299 | 8,481 | +516.7 |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 124,810 | 67,442 | +61.6 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 124,764 | 7,307 | +245.8 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 122,371 | 13,682 | +726.4 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 121,678 | 7,343 | +654.3 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 121,654 | 10,601 | +306.7 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 119,291 | 19,878 | +276.8 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 117,021 | 10,561 | +279.4 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | 110,942 | 12,499 | +169.4 |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | 106,010 | 13,857 | +122.6 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 103,074 | 7,043 | +324.9 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 98,159 | 25,704 | +62.2 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 95,499 | 9,019 | +560.8 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 94,843 | 12,730 | +74.0 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 93,812 | 2,670 | +1121.1 |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 92,105 | 14,460 | +255.9 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 91,466 | 14,214 | +44.2 |
| [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) 💤 | 88,989 | 58,358 | +1.7 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 88,734 | 15,365 | +1470.1 |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 88,730 | 5,725 | +106.5 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 88,676 | 11,088 | +88.7 |
| [lobehub/lobehub](https://github.com/lobehub/lobehub) | 86,419 | 16,396 | +86.0 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 86,403 | 15,792 | +212.3 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 85,404 | 11,677 | +305.3 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 82,838 | 9,766 | +66.6 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 81,533 | 14,681 | +157.9 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 81,467 | 6,426 | +88.4 |
| [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | 81,297 | 12,946 | +47.8 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 80,953 | 10,043 | +74.7 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 80,738 | 7,563 | +56.4 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 80,553 | 8,809 | +25.2 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 80,362 | 7,414 | +460.0 |
| [usestrix/strix](https://github.com/usestrix/strix) | 78,968 | 9,170 | +176.1 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 77,635 | 13,106 | +22.9 |
| [blader/humanizer](https://github.com/blader/humanizer) | 76,800 | 6,049 | +404.8 |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | 76,371 | 5,248 | +82.4 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 75,892 | 59,423 | +278.3 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | 74,478 | 23,710 | +166.1 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 74,065 | 12,190 | +110.7 |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | 71,320 | 5,944 | +21.0 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 69,645 | 6,904 | +37.0 |
| [xtekky/gpt4free](https://github.com/xtekky/gpt4free) 💤 | 67,147 | 13,419 | +4.8 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 64,455 | 13,806 | +59.1 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 64,242 | 9,489 | +193.5 |
| [tw93/Pake](https://github.com/tw93/Pake) | 64,220 | 13,113 | +47.1 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | 61,771 | 7,825 | +79.3 |
| [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 60,809 | 7,686 | +15.2 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | 60,734 | 7,149 | +120.4 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 60,403 | 4,858 | +187.8 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 59,992 | 9,200 | +83.9 |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 59,584 | 4,522 | +142.3 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 59,491 | 5,183 | +114.3 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 59,347 | 5,047 | +70.8 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 58,107 | 4,623 | +290.0 |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 56,149 | 3,964 | +180.6 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 55,862 | 6,390 | +31.6 |
| [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) 💤 | 55,610 | 25,086 | +2.1 |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 54,137 | 4,376 | +204.2 |
| [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | 53,941 | 11,248 | +73.3 |
| [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 52,987 | 12,992 | +54.9 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 50,806 | 7,373 | +55.8 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | 50,537 | 8,799 | +23.9 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 50,358 | 5,157 | +14.0 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 49,581 | 4,169 | +49.5 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 49,098 | 5,193 | +101.3 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48,212 | 10,463 | +14.2 |
| [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) | 47,925 | 3,737 | +66.0 |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | 47,813 | 9,866 | +36.3 |
| [ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi) | 47,589 | 1,833 | +140.8 |
| [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) | 47,183 | 2,781 | +59.5 |
| [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | 46,978 | 10,237 | +42.5 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 45,798 | 7,935 | +45.0 |
| [yetone/magpie](https://github.com/yetone/magpie) | 45,463 | 4,184 | +530.0 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 45,340 | 8,421 | +204.9 |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,202 | 4,578 | +34.0 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 43,191 | 3,623 | +56.0 |
| [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) | 43,021 | 4,241 | +16.3 |
| [chatboxai/chatbox](https://github.com/chatboxai/chatbox) | 42,616 | 4,393 | +12.1 |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 41,908 | 5,509 | +110.1 |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 41,821 | 5,495 | +34.5 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) 💤 | 41,212 | 3,585 | +1.8 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41,195 | 3,669 | +21.3 |
| [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | 40,536 | 6,022 | +65.1 |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | 40,482 | 4,734 | +91.0 |
| [mindsdb/mindshub](https://github.com/mindsdb/mindshub) 💤 | 39,912 | 6,228 | +2.6 |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 39,658 | 4,249 | +90.9 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 39,596 | 6,435 | +65.9 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | 39,589 | 2,573 | +31.6 |
| [google/langextract](https://github.com/google/langextract) 💤 | 39,466 | 2,775 | +6.8 |
| [PDFMathTranslate/PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | 38,846 | 3,476 | +21.9 |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | 38,806 | 5,497 | +78.2 |
| [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) | 38,479 | 3,338 | +38.0 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 37,764 | 1,790 | +738.3 |
| [songquanpeng/one-api](https://github.com/songquanpeng/one-api) 💤 | 37,517 | 6,892 | +6.1 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 37,129 | 4,557 | +52.4 |
| [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) 💤 | 36,038 | 2,643 | — |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 34,744 | 2,400 | +43.8 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 34,694 | 3,389 | +1239.3 |
| [Twigpine/openclaude](https://github.com/Twigpine/openclaude) | 34,657 | 9,128 | +12.9 |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 34,653 | 3,636 | +20.8 |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 34,558 | 4,329 | +268.1 |
| [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) | 33,766 | 2,318 | +24.6 |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | 33,683 | 2,557 | +79.2 |
| [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) | 33,678 | 5,069 | +18.5 |
| [decolua/9router](https://github.com/decolua/9router) | 33,126 | 6,502 | +40.0 |
| [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) | 33,036 | 3,007 | +15.0 |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | 32,630 | 2,028 | +17.6 |
| [t8y2/dbx](https://github.com/t8y2/dbx) | 32,377 | 2,966 | +110.8 |
| [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 32,346 | 3,834 | +147.9 |
| [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) | 31,787 | 4,503 | +27.0 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 31,589 | 3,091 | +24.0 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 31,506 | 11,247 | +1222.3 |
| [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 31,339 | 3,082 | +30.3 |
| [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 30,758 | 2,753 | +21.0 |
| [alibaba/page-agent](https://github.com/alibaba/page-agent) 💤 | 29,795 | 2,656 | +5.6 |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 29,630 | 3,282 | +113.4 |
| [every-app/open-seo](https://github.com/every-app/open-seo) | 29,582 | 4,229 | +108.7 |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) 💤 | 29,354 | 1,353 | +8.6 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,082 | 2,722 | +13.3 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | 28,910 | 3,075 | +10.7 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 28,728 | 2,591 | +147.6 |
| [voideditor/void](https://github.com/voideditor/void) 💤 | 28,693 | 2,662 | — |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28,354 | 2,343 | +13.5 |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 27,995 | 2,086 | +316.1 |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 26,819 | 3,085 | +123.1 |
| [zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) 💤 | 26,715 | 4,066 | +5.9 |
| [pascalorg/editor](https://github.com/pascalorg/editor) | 25,977 | 3,244 | +22.0 |
| [toon-format/toon](https://github.com/toon-format/toon) 💤 | 25,686 | 1,124 | +2.6 |
| [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 25,421 | 3,442 | +196.2 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 25,070 | 3,312 | +444.1 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | 24,771 | 1,832 | +150.5 |
| [jundot/omlx](https://github.com/jundot/omlx) | 24,215 | 2,262 | +29.0 |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | 23,622 | 1,396 | +153.4 |
| [steipete/CodexBar](https://github.com/steipete/CodexBar) | 23,568 | 2,289 | +19.6 |
| [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | 23,546 | 834 | +20.8 |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 22,787 | 2,391 | +28.3 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,511 | 3,596 | +21.9 |
| [winfunc/opcode](https://github.com/winfunc/opcode) 💤 | 22,486 | 1,706 | +1.7 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | 22,290 | 2,627 | +27.6 |
| [NirDiamant/agents-towards-production](https://github.com/NirDiamant/agents-towards-production) 💤 | 21,985 | 2,899 | +5.5 |
| [coze-dev/coze-studio](https://github.com/coze-dev/coze-studio) 💤 | 21,838 | 3,145 | +1.1 |
| [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) | 20,958 | 1,919 | +41.7 |
| [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | 20,731 | 2,594 | +34.5 |
| [datawhalechina/easy-vibe](https://github.com/datawhalechina/easy-vibe) 💤 | 20,575 | 1,982 | +7.9 |
| [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 20,389 | 1,616 | +58.7 |
| [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) 💤 | 19,938 | 8,613 | +3.3 |
| [tanweai/pua](https://github.com/tanweai/pua) 💤 | 19,930 | 1,212 | +4.5 |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) | 19,723 | 2,880 | +11.1 |
| [browser-use/browser-harness](https://github.com/browser-use/browser-harness) | 19,372 | 1,925 | +17.1 |
| [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) | 19,274 | 705 | +67.7 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) 💤 | 19,031 | 1,738 | +4.5 |
| [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) | 18,873 | 1,542 | +13.5 |
| [RightNow-AI/openfang](https://github.com/RightNow-AI/openfang) 💤 | 18,305 | 2,282 | +2.0 |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | 18,147 | 1,775 | +28.9 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 18,091 | 2,435 | +179.8 |
| [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 17,961 | 4,205 | +18.6 |
| [tradecatlabs/vibe-coding-cn](https://github.com/tradecatlabs/vibe-coding-cn) | 17,751 | 1,791 | +36.1 |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) | 17,507 | 1,812 | +10.5 |
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,467 | 2,565 | +19.3 |
| [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts) | 17,444 | 1,757 | +1.2 |
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,343 | 2,554 | +11.1 |
| [cft0808/edict](https://github.com/cft0808/edict) 💤 | 17,151 | 1,773 | +3.4 |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,126 | 1,548 | +41.0 |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 16,217 | 1,818 | +81.1 |
| [Anionex/banana-slides](https://github.com/Anionex/banana-slides) 💤 | 16,129 | 1,798 | +6.3 |
| [miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | 16,063 | 1,249 | +17.7 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,715 | 8,611 | +13.8 |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 💤 | 15,411 | 1,581 | +4.5 |
| [kyegomez/OpenMythos](https://github.com/kyegomez/OpenMythos) 💤 | 14,935 | 3,260 | +0.3 |
| [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) 💤 | 14,660 | 1,108 | +2.0 |
| [openai/codex-security](https://github.com/openai/codex-security) | 14,563 | 1,169 | +108.7 |
| [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) | 14,201 | 2,901 | +23.1 |
| [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 14,142 | 2,953 | +26.8 |
| [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) 💤 | 14,048 | 990 | +8.2 |
| [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) 💤 | 13,804 | 1,479 | +1.9 |
| [sirmalloc/ccstatusline](https://github.com/sirmalloc/ccstatusline) 💤 | 13,730 | 620 | +7.1 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 13,566 | 1,139 | +406.0 |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | 13,324 | 1,846 | +54.0 |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | 12,758 | 1,848 | +38.0 |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) | 12,573 | 1,139 | +10.8 |
| [getagentseal/codeburn](https://github.com/getagentseal/codeburn) | 11,998 | 919 | +10.6 |
| [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) 💤 | 11,913 | 3,232 | +6.6 |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) 💤 | 11,856 | 1,480 | +5.9 |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,604 | 1,039 | +17.7 |
| [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | 11,438 | 2,088 | +114.2 |
| [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | 11,346 | 1,030 | +16.5 |
| [holaboss-ai/holaOS](https://github.com/holaboss-ai/holaOS) 💤 | 11,328 | 719 | — |
| [aden-hive/hive](https://github.com/aden-hive/hive) 💤 | 11,204 | 5,629 | +2.1 |
| [ValueCell-ai/valuecell](https://github.com/ValueCell-ai/valuecell) 💤 | 11,076 | 1,806 | +1.2 |
| [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup) | 11,045 | 1,834 | +30.3 |
| [makecindy/cindy](https://github.com/makecindy/cindy) | 10,974 | 1,446 | +58.1 |
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 10,917 | 814 | +30.5 |
| [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 10,533 | 1,789 | +16.0 |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) 💤 | 10,420 | 835 | +3.9 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) | 10,363 | 905 | +3.2 |
| [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) 💤 | 10,360 | 7,630 | +0.8 |
| [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) 💤 | 10,168 | 1,111 | +3.2 |
| [open-slide/open-slide](https://github.com/open-slide/open-slide) | 9,990 | 737 | +12.0 |
| [modem-dev/hunk](https://github.com/modem-dev/hunk) 💤 | 9,954 | 345 | +6.7 |
| [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) 💤 | 9,741 | 724 | +0.7 |
| [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) | 9,066 | 1,109 | +18.9 |
| [iflytek/astron-agent](https://github.com/iflytek/astron-agent) 💤 | 8,936 | 915 | — |
| [EvoMap/evolver](https://github.com/EvoMap/evolver) 💤 | 8,753 | 848 | +1.2 |
| [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI) | 8,597 | 750 | +11.8 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) | 8,547 | 550 | +20.5 |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | 8,513 | 305 | +101.3 |
| [MiroMindAI/MiroThinker](https://github.com/MiroMindAI/MiroThinker) 💤 | 8,462 | 649 | +0.9 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 8,349 | 603 | +31.3 |
| [OpenCoworkAI/open-codesign](https://github.com/OpenCoworkAI/open-codesign) | 8,318 | 890 | +6.2 |
| [mmulet/term.everything](https://github.com/mmulet/term.everything) 💤 | 8,130 | 200 | +0.2 |
| [ValueCell-ai/ClawX](https://github.com/ValueCell-ai/ClawX) 💤 | 7,585 | 1,135 | — |
| [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | 7,554 | 697 | +105.6 |
| [ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil) | 7,435 | 644 | +12.6 |
| [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) 💤 | 7,241 | 571 | +3.7 |
| [TokenRhythm/opensquilla](https://github.com/TokenRhythm/opensquilla) 💤 | 7,175 | 598 | +2.4 |
| [open-multi-agent/open-multi-agent](https://github.com/open-multi-agent/open-multi-agent) | 7,096 | 2,438 | +2.0 |
| [steipete/summarize](https://github.com/steipete/summarize) 💤 | 6,898 | 468 | +3.8 |
| [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) 💤 | 6,897 | 384 | +2.6 |
| [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | 6,677 | 653 | +1.3 |
| [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) 💤 | 6,629 | 253 | +2.7 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 6,614 | 948 | +268.5 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 6,460 | 902 | +3.5 |
| [EverMind-AI/Raven](https://github.com/EverMind-AI/Raven) | 6,413 | 287 | +9.9 |
| [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | 6,272 | 500 | +10.8 |
| [microsoft/fara](https://github.com/microsoft/fara) 💤 | 6,262 | 610 | +0.6 |
| [UfoMiao/zcf](https://github.com/UfoMiao/zcf) 💤 | 6,060 | 419 | — |
| [heartleo/zlib](https://github.com/heartleo/zlib) | 5,117 | 426 | +207.0 |
| [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch) | 5,107 | 417 | +37.3 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | 4,186 | 1,028 | +5.8 |
| [re4/LibreCode](https://github.com/re4/LibreCode) 💤 | 86 | 4 | — |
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
