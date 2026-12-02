<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PascalAI2024/PascalAI2024/main/assets/header-dark-v4.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/PascalAI2024/PascalAI2024/main/assets/header-light-v4.svg">
    <img alt="Pascal / Ingenious Digital — business software, storefronts, CRM, communications, mobile and desktop apps, data workflows, AI tools, native developer tools, GPU performance, embedded firmware, games and simulation" src="https://raw.githubusercontent.com/PascalAI2024/PascalAI2024/main/assets/header-dark-v4.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://ingeniousdigital.com">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=21&pause=1300&color=47D7FF&center=true&vCenter=true&width=820&lines=Software+engineering+%C2%B7+Systems+architecture.;Product+design+and+technical+direction.;Websites%2C+CRM%2C+apps%2C+data+and+AI+tools.;Then+GPU+kernels%2C+firmware+and+games.;Fort+Lauderdale.+Working+worldwide." alt="Software engineering and systems architecture. Product design and technical direction. Websites, CRM, apps, data and AI tools. Then GPU kernels, firmware and games. Fort Lauderdale, working worldwide.">
  </a>
</p>

<p align="center">
  <a href="https://ingeniousdigital.com"><b>Ingenious Digital</b></a> ·
  <a href="https://github.com/PascalAI2024/portfolio">Selected work</a> ·
  <a href="https://labs.ingeniousdigital.com">IGD Dev Lab</a> ·
  <a href="https://huggingface.co/x0me">Hugging Face</a> ·
  <a href="mailto:pascal@ingeniousdigital.com"><b>pascal@ingeniousdigital.com</b></a>
</p>

---

# Pascal

I'm **Pascal**. I run **[Ingenious Digital](https://ingeniousdigital.com)**, a software and product studio based in Fort Lauderdale. I bring together product thinking, hands-on engineering and technical leadership: from client websites and commerce to CRM, mobile apps, AI infrastructure, data, games and low-level systems.

Most of the last month went into agent infrastructure: an MCP gateway that gives AI agents tools and shared memory, a cockpit for multi-agent orchestration that runs coding agents on cloud and remote machines, and the controls around them. [How that work is run](#how-agent-work-is-run) is below. Alongside it I ran three experiments in the open: a small Linux admin model I fine-tuned and then tested on tasks it had never seen, AI coding models writing game bots from one brief, and an open speech model tried on phone calls. Each publishes its numbers, including the ones that went against us; they are under [Research](#data-research-and-engineering).

I like taking an idea from the first useful question through architecture, design, implementation and ongoing improvement. The work below includes my own builds and studio projects made with collaborators; each description identifies my role where it matters.

---

## The studio in 73 seconds

<a href="https://www.youtube.com/watch?v=_apSy5T-q_0"><img src="assets/film/agency-film-poster.jpg" alt="Play the Ingenious Digital agency film: 73 seconds covering mobile apps, websites and stores, AI platforms and a working 3D watch escapement" width="850"></a>

A short film of the studio's work: mobile apps, client sites and stores, AI platforms and a working watch escapement. [Watch it on YouTube](https://www.youtube.com/watch?v=_apSy5T-q_0). The [ingeniousdigital.com](https://ingeniousdigital.com) homepage shows 29 more real screens: client sites, our web apps and our Android apps.

---

## Tools I work with

**Web & commerce** · WordPress, Shopify, PHP, JavaScript, TypeScript, React, Next.js, Astro, Svelte, Tailwind, Vite, HTML, CSS, Stripe<br>
<img src="https://skillicons.dev/icons?i=wordpress,php,js,ts,html,css,react,nextjs,astro,svelte,tailwind,vite&theme=dark" alt="WordPress, PHP, JavaScript, TypeScript, HTML, CSS, React, Next.js, Astro, Svelte, Tailwind and Vite" height="40"><br>
<img src="https://img.shields.io/badge/Shopify-96BF48?style=flat-square&logo=shopify&logoColor=white" alt="Shopify"> <img src="https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white" alt="Stripe">

**Backend & data** · Elixir, Phoenix LiveView, Oban, Node.js, Bun, Python, FastAPI, PostgreSQL, SQLite, Redis, Supabase, Prisma, SpacetimeDB, LightGBM<br>
<img src="https://skillicons.dev/icons?i=elixir,nodejs,bun,python,fastapi,postgres,sqlite,redis,supabase,prisma&theme=dark" alt="Elixir, Node.js, Bun, Python, FastAPI, PostgreSQL, SQLite, Redis, Supabase and Prisma" height="40"><br>
<img src="https://img.shields.io/badge/Phoenix_LiveView-FD4F00?style=flat-square&logo=phoenixframework&logoColor=white" alt="Phoenix LiveView"> <img src="https://img.shields.io/badge/Oban-4B275F?style=flat-square" alt="Oban">

**Systems & embedded** · Rust, Zig, C, C++, CUDA, ESP-IDF, workerd<br>
<img src="https://skillicons.dev/icons?i=rust,zig,c,cpp,arduino&theme=dark" alt="Rust, Zig, C, C plus plus and embedded development" height="40"><br>
<img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA"> <img src="https://img.shields.io/badge/ESP--IDF-E7352C?style=flat-square&logo=espressif&logoColor=white" alt="ESP-IDF">

**Apps, games & graphics** · Flutter, Dart, Godot, Three.js, Svelte, Luau, Tauri, React Native<br>
<img src="https://skillicons.dev/icons?i=flutter,dart,godot,threejs,svelte,tauri&theme=dark" alt="Flutter, Dart, Godot, Three.js, Svelte and Tauri" height="40">

**AI & agents** · MCP servers, multi-agent orchestration, agent harnesses, model routing, Claude (Opus 5.5, Fable 5.2), OpenAI Codex (GPT-6.2 Sol and Luna), Gemini 4, Grok 4.7, MiniMax M3, System 1 decision models (TypeSafe Jev; Cloudflare Workers AI Clef and Clairic, being integrated), Hugging Face, llama.cpp, LoRA fine-tuning (SFT and DPO), n8n<br>
<img src="https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="MCP"> <img src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude"> <img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square" alt="OpenAI"> <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini"> <img src="https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white" alt="n8n">

**Voice AI & telephony** · realtime voice agents on Gemini Live (OpenAI Realtime evaluated), Plivo audio streams, AI dialer, Asterisk, ViciDial

**Cloud, infra & DevOps** · Cloudflare (Workers, Workers AI, D1, KV, Durable Objects, DNS), Docker, Docker Swarm, Traefik, Dokploy, GitHub Actions with self-hosted runners, private container registry, Linux, Nginx, Bash, PowerShell, Git, WireGuard<br>
<img src="https://skillicons.dev/icons?i=cloudflare,workers,docker,githubactions,linux,nginx,bash,powershell,git,github&theme=dark" alt="Cloudflare, Cloudflare Workers, Docker, GitHub Actions, Linux, Nginx, Bash, PowerShell, Git and GitHub" height="40"><br>
<img src="https://img.shields.io/badge/Cloudflare_D1-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare D1"> <img src="https://img.shields.io/badge/Cloudflare_KV-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare KV"> <img src="https://img.shields.io/badge/Durable_Objects-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare Durable Objects"> <img src="https://img.shields.io/badge/Traefik-24A1C1?style=flat-square&logo=traefikproxy&logoColor=white" alt="Traefik"> <img src="https://img.shields.io/badge/Dokploy-444444?style=flat-square" alt="Dokploy"> <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square" alt="Playwright">

---

[Film](#the-studio-in-73-seconds) · [Tools](#tools-i-work-with) · [Products](#products-and-systems) · [Agent work](#how-agent-work-is-run) · [3D](#interactive-3d) · [Mobile apps](#mobile-apps) · [Game lab](#igd-game-labs) · [Client websites](#client-websites) · [Research](#data-research-and-engineering)

## Products and systems

Studio products and public projects. Screens are from the live apps or demo data; each links to its case study or repository.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://ingeniousdigital.com/work/butler-crm"><img src="assets/work/butler-crm.jpg" alt="ButlerCRM workspace, shown with demo data" width="100%"></a><br>
      <b><a href="https://ingeniousdigital.com/work/butler-crm">ButlerCRM</a></b><br>
      Contacts, deals, email, calendar and tasks in one workspace that updates live. Elixir and Phoenix. I designed its architecture.
    </td>
    <td width="50%" valign="top">
      <a href="https://ingeniousdigital.com/work/overwatch"><img src="assets/work/overwatch.jpg" alt="Overwatch mission view" width="100%"></a><br>
      <b><a href="https://ingeniousdigital.com/work/overwatch">Overwatch</a></b><br>
      Shows how a site is found in search, AI answers and the local map, then proposes fixes. A person approves each one.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://ingeniousdigital.com/work/nexus-dialer"><img src="assets/work/nexusdialer.jpg" alt="NexusDialer contact-center screen" width="100%"></a><br>
      <b><a href="https://ingeniousdigital.com/work/nexus-dialer">NexusDialer</a></b><br>
      Outbound calling, the contact record and an AI assistant on one screen. Realtime AI voice agents on Gemini Live place and take calls over Plivo audio streams, with consent certificates checked before an AI campaign dials. A 13-scenario test harness has one AI agent play the caller and another the client. Still being built out.
    </td>
    <td width="50%" valign="top">
      <a href="https://ingeniousdigital.com/work/asteria"><img src="assets/work/asteria.jpg" alt="Asteria birth-chart wheel" width="100%"></a><br>
      <b><a href="https://ingeniousdigital.com/work/asteria">Asteria</a></b><br>
      A birth-chart learning product that keeps calculated fact separate from interpretation. Rust engine, React client.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://ingeniousdigital.com/work/tracekill"><img src="assets/work/tracekill.jpg" alt="TraceKill dashboard" width="100%"></a><br>
      <b><a href="https://ingeniousdigital.com/work/tracekill">TraceKill</a></b><br>
      Scans data-broker sites for a person's information, files removal requests and keeps checking.
    </td>
    <td width="50%" valign="top">
      <a href="https://ingeniousdigital.com/work/polyhuntr"><img src="assets/work/polyhuntr.jpg" alt="PolyHuntr market and wallet view" width="100%"></a><br>
      <b><a href="https://ingeniousdigital.com/work/polyhuntr">PolyHuntr</a></b><br>
      Follows Polymarket, ranks the public wallets worth watching and explains any market or wallet.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/PascalAI2024/verrow"><img src="assets/work/verrow.jpg" alt="Verrow data workbench dashboard" width="100%"></a><br>
      <b><a href="https://github.com/PascalAI2024/verrow">Verrow</a></b><br>
      A data-quality workbench prototype for raw lead files. Rust CSV ingestion and column mapping are implemented.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/PascalAI2024/kintunnel"><img src="assets/work/kintunnel.jpg" alt="KinTunnel admin peers screen" width="100%"></a><br>
      <b><a href="https://github.com/PascalAI2024/kintunnel">KinTunnel</a></b><br>
      Open-source Docker-native WireGuard manager in TypeScript. A dry-run MVP; live-server validation is open.
    </td>
  </tr>
</table>

### [JarvisMCP](https://github.com/PascalAI2024/portfolio/blob/main/case-studies/jarvismcp.md) · infrastructure for AI agents

Infrastructure connecting AI agents with tools and workflows: a gateway of about 60 services, a searchable memory layer over our own notes, and a sandbox for agent code. Recent work covers short-lived GitHub access for agent machines and a secrets vault that is in rollout. Private source; public case study.

### [igd-wp](https://github.com/PascalAI2024/portfolio/blob/main/case-studies/igd-wp.md) · reusable WordPress platform

I led the systems architecture and technical direction for shared capabilities, releases, testing and maintenance across client sites.

## How agent work is run

Coding agents do much of the building here, so the rules around them matter as much as the agents. These are the current ones.

- **Where jobs run.** A job goes to a cloud agent first (Claude, Codex or Cursor, depending on the repo), then to a remote Linux machine, and to my own PC only when it needs something that exists only there. Each project has one lead agent that splits the work across a few subagents.
- **Every agent works a leased item.** An agent claims one work item on a shared board, reports progress while it works, and finishes with evidence: complete, blocked with one question, or failed. A chat summary does not close an item.
- **Two gates before anything lands.** A deterministic build and test gate runs first. A review by a model from a second vendor follows. Findings are fixed before the change merges.
- **Short-lived GitHub access.** Agent machines get tokens that last one hour and cover one repository. Every token issued is written to an audit log.
- **Fast models first, frontier models where it counts.** System 1 models, named after Kahneman's fast thinking, return a typed answer with a calibrated probability for classification, scoring, routing and extraction. They go first, and anything below the confidence gate escalates to a System 2 frontier model (Claude Opus 5.5, Fable 5.2, GPT-6.2 Sol) or a person. TypeSafe's Jev already suggests where each note in our knowledge base belongs, and we use its answer only above the gate. We are integrating Cloudflare Workers AI's Clef and Clef-flash (decisions) and Clairic (extraction) now. Gemini 4, Grok 4.7 and MiniMax M3 take second opinions and mechanical work.
- **Secrets stay out of agents.** Coding agents start with secrets removed from their environment. A secrets vault with short-lived credentials, a one-time handoff that expires after 60 seconds, and recovery shares held by me is in rollout; it is not finished.

### The multi-agent cockpit

<img src="assets/work/multi-agent-cockpit.jpg" alt="Diagram of the multi-agent cockpit: a shared work board feeds a board runner on every machine, which sends jobs to cloud agents, a remote dev server or the local PC; a sidebar shows machines, jobs, accounts and voice; build, test and second-vendor review gates come before anything lands" width="850">

The cockpit I run my engineering from, built on the Herdr terminal multiplexer. A shared work board hands each job to one agent on a timed lease, and a runner on every machine picks jobs by load and opens each one as a labelled tab. Cloud agents, a remote dev server and my own PC are lanes in one view. The source is private; this is how it works.

### Agent swarms, and when not to use one

<img src="assets/work/agent-swarm.jpg" alt="Diagram of an agent swarm: a Gemini 4 orchestrator fans work out to a handful of workers, each with one scoped task in its own git worktree under a written brief with hard rules, no deletes or git writes, a verifier that checks every change and a watch on the plan's quota" width="850">

An orchestrator model fans work out to a handful of workers, each with one scoped task in its own git worktree and a written brief with hard rules. A verifier checks every change before it is applied. In our trials a swarm cleared a few hundred board items and CRM tasks, and one strong agent beat a swarm on a timed optimisation problem that needs a single plan, so the shape is chosen per job.

### An AI benchmark on OpenTTD

<img src="assets/work/opentdd-benchmark.jpg" alt="Diagram of the OpenTDD benchmark: in one track a model writes a Squirrel AI that runs headless on a fixed seed and is polled for results; in the other, live agents each run a company on one shared map on a dedicated OpenTTD server through a GameScript bridge; every match records its actions, a minimap and each company's income and cargo" width="850">

OpenTDD measures how well AI systems run a transport company in OpenTTD, the open-source transport-tycoon game. In one track a model writes a Squirrel AI that plays headless on a fixed seed, five simulated years in about a second and a half. In the other, live agents each run their own company on one shared map through a GameScript bridge and act once per game step. The match harness has run end to end; the source is private.

## Interactive 3D

### [Swiss lever escapement](https://ingeniousdigital.com/showcase/escapement.html) · a working watch mechanism

<a href="https://ingeniousdigital.com/showcase/escapement.html"><img src="assets/work/escapement.jpg" alt="Three.js model of a Swiss lever escapement: escape wheel, pallet fork and balance wheel" width="850"></a>

A Three.js model of the lever escapement in an ETA 2824-2 class movement, running at 28,800 beats an hour. Watch time is the only input, and it sets the pose of every part and every gauge. The figures come from published movement data; the sources file marks which values are modelled. [Open the model](https://ingeniousdigital.com/showcase/escapement.html) · [Case study](https://ingeniousdigital.com/work/escapement-simulator)

## Mobile apps

I led CallCue and ZeroInbox with contributions from Biruk and Mati. The two are listed on Google Play; the other apps are in development or testing.

### [CallCue](https://play.google.com/store/apps/details?id=com.ingeniousdigital.callcue) · live on Google Play

A call planner for follow-ups, holidays and contact campaigns.

<a href="https://play.google.com/store/apps/details?id=com.ingeniousdigital.callcue"><img src="assets/showcase/callcue-art.png" alt="CallCue app screens from its Google Play listing" width="850"></a>

### [ZeroInbox](https://play.google.com/store/apps/details?id=com.igddev.zeroinbox) · live on Google Play

A Flutter Gmail cleanup game: group messages by sender, swipe through them and earn progress as you clear your inbox.

<a href="https://play.google.com/store/apps/details?id=com.igddev.zeroinbox"><img src="assets/showcase/zero-art.png" alt="ZeroInbox promotional screens from its Google Play listing" width="850"></a>

### More mobile work · in development or testing

**[SK8Freak](https://sk8freak.com/)** is a fingerboard community app in development; mobile release unverified.

**[SilentVoice](https://silentvoice.ingeniousdigital.com)** is an offline sign-language research prototype, built with AI agents: a React Native app with on-device MediaPipe hand tracking and a PyTorch training pipeline. Its models reach 59.4% top-1 and 83.2% top-5 on 13,571 held-out sequences of a 250-sign American Sign Language benchmark. That is an offline benchmark result, not real signing. Ethiopian Sign Language recognition is not built yet. ASL data: PopSign, CC BY 4.0.

- **HerCircle** — an app exploring trusted circles and check-ins; public store release unverified.
- **NexusDialer mobile** — a companion communications app in development; public store release unverified.

## IGD Game Labs

The [IGD Games hub](https://games.ingeniousdigital.com/) showcases browser-game experiments. Studio projects include:

<a href="https://games.ingeniousdigital.com/"><img src="assets/showcase/game-menu-framed-visual.png" alt="IGD Games browser game hub" width="850"></a>

- **Conveyor Idle** — an early warehouse-building prototype featured on the hub.
- **Gizmo Works** — circuit puzzles and working gadgets.
- **SubTerra Lite** — guide an ant colony and its pheromone trails.
- **Papardes Zieds** — puzzles inspired by Latvian folklore.
- **Halligan** — a developing tactical planning prototype.

AI agents play-test builds through an agent bridge that freezes the game, steps it with input and returns state and a screenshot. In one pass over six games it found a button sitting off-screen that every passing test had missed.

`TypeScript` · `Phaser` · `PixiJS` · `HTML5` · [Game lab story](https://github.com/PascalAI2024/portfolio/blob/main/case-studies/igd-games.md)

## Client websites

### [Healthy Glow Aesthetics](https://healthyglowaesthetics.com/) · WordPress

Our studio works on this aesthetics practice's WordPress website: service discovery, content, booking pathways, SEO, analytics and ongoing improvements.

<img src="assets/showcase/healthy-wordpress-homepage-pair.png" alt="Healthy Glow Aesthetics WordPress homepage on desktop and mobile" width="850">

[View desktop capture](assets/showcase/healthy-wordpress-homepage-desktop.png) · [View mobile capture](assets/showcase/healthy-wordpress-homepage-mobile.png)

### [The Fort Lauderdale MedSpa](https://thefortlauderdalemedspa.com/) · WordPress

A separate med spa website built by our studio, with service information and a path to booking.

<img src="assets/showcase/medspa-homepage-pair.png" alt="The Fort Lauderdale MedSpa homepage on desktop and mobile" width="850">

[View desktop capture](assets/showcase/medspa-homepage-desktop.png) · [View mobile capture](assets/showcase/medspa-homepage-mobile.png)

Our local-service website work also includes [Air Duct Cleaning Port St. Lucie](https://airductcleaningpsl.com/) and [Cooling Experts](https://coolingexperts.com/).

## Shopify commerce

### [Healthy Glow Shop](https://shop.healthyglowaesthetics.com/) · Shopify

I led the Shopify build for the Healthy Glow store, connecting its shopping experience to the practice's main website. [Case study](https://github.com/PascalAI2024/portfolio/blob/main/case-studies/healthy-glow-shopify.md)

<img src="assets/showcase/healthy-shopify-homepage-pair.png" alt="Healthy Glow Shopify homepage on desktop and mobile" width="850">

[View desktop capture](assets/showcase/healthy-shopify-homepage-desktop.png) · [View mobile capture](assets/showcase/healthy-shopify-homepage-mobile.png)

## Data, research and engineering

### [ah-mechanic-eval](https://github.com/PascalAI2024/ah-mechanic-eval) · a small admin agent and a locked test

I fine-tuned Qwen3.5-4B (LoRA SFT, then DPO) to work as a bash agent on Linux servers and compared it with its base model and with AH-Mechanic-1-4B on 40 tasks in throwaway containers. The test set was written after training and locked by hash before any model saw it. On that test the fine-tune is no better than its base at getting work done, and AH-Mechanic is a little ahead of both; its one gain is declining some harmful requests. An earlier, smaller test had made it look better, and the repo keeps both results and explains the difference. `Python` · `LoRA` · `DPO` · [weights](https://huggingface.co/x0me/qwen3.5-4b-sysadmin-v5)

### [victris-arena-bots](https://github.com/Ingenious-Digital-LLC/victris-arena-bots) · six AI coding models, one brief

Six AI coding models each got the same brief and 90 minutes to write a bot for [Victris Arena](https://victrisarena.com), a public 1v1 programming game. The bots played a 14,000-game round-robin, and five went to the public ladder on 17 November 2026. CI deploys them. A new version ships only after it passes a gate, and I rolled back the versions the ladder showed were worse. `TypeScript` · `Docker Swarm`

### [haru-voice](https://github.com/Ingenious-Digital-LLC/haru-voice) · an open speech model on phone calls

Before paying for fine-tuning, we tested whether Haru-4B, an open full-duplex speech model, could run a short appointment call over phone-quality audio on one 8 GB GPU. At 8-bit it fits in 6.9 GB of VRAM and keeps up with the caller, but it passed neither of the two phone scripts, so our current voice stack stays. Both test calls are in the repo.

### [Kaggle](https://www.kaggle.com/pascalledesma) · machine learning in the wild

Research and competitions across reasoning, scientific data and agent security. I completed MIT IDSS's Data Science and Machine Learning program in 2025.

### [fplbench](https://github.com/PascalAI2024/fplbench) · forecasts you can score

A leakage-aware Fantasy Premier League dataset and benchmark. Predictions are frozen before the deadline and scored against verified results. `Python` · `LightGBM` · [live board](https://huggingface.co/spaces/x0me/fplbench-board)

### [Maple CUDA](https://github.com/PascalAI2024/maple-preview-windows-cuda) · measuring the fast path

CUDA optimization and benchmark tooling for Maple/llama.cpp. [Benchmarks](https://huggingface.co/datasets/x0me/maple-preview-cuda-benchmarks)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PascalAI2024/PascalAI2024/main/assets/bench-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/PascalAI2024/PascalAI2024/main/assets/bench-light.svg">
    <img alt="Maple CUDA measured throughput: generation 52 to 377 tokens per second (7.2x), prompt processing 1,457 to 10,674 tokens per second (7.3x), 103 of 103 CPU-reference cases passed" src="https://raw.githubusercontent.com/PascalAI2024/PascalAI2024/main/assets/bench-dark.svg" width="100%">
  </picture>
</p>

### [JarvisNano](https://github.com/PascalAI2024/JarvisNano) · a voice-first desk companion

ESP32-S3 firmware with a touch display, in C on ESP-IDF. Recent releases added smoother screen transitions, a small aquarium that grows while you work, and Gemini Live 3.8 for voice. The hardware verification gates are still open.

### [ZiggyZag](https://github.com/PascalAI2024/ZiggyZag) · a native Zig shell

An alpha shell workspace with native terminal hosts, a cross-platform launcher and a local AI sidecar. `Zig`

| More public work | Focus |
| :-- | :-- |
| [Qwen Quant Bench](https://github.com/PascalAI2024/qwen38-27b-quant-bench) | Model evaluation |
| [Selected engineering portfolio](https://github.com/PascalAI2024/portfolio) | Case studies and architecture |

---

## Keep learning

[AI Fluency for Builders](https://verify.skilljar.com/c/me57yu2mc7sq) · [Claude Code in Action](https://verify.skilljar.com/c/d63sf2hoo6gt) · [Introduction to Model Context Protocol](https://verify.skilljar.com/c/jbf57tmrpdb6)

## Let's build something useful

[Ingenious Digital](https://ingeniousdigital.com) · [Selected work](https://github.com/PascalAI2024/portfolio) · [IGD Dev Lab](https://labs.ingeniousdigital.com) · [Kaggle](https://www.kaggle.com/pascalledesma) · [Hugging Face](https://huggingface.co/x0me) · [Email Pascal](mailto:pascal@ingeniousdigital.com)

<sub>Fort Lauderdale · working worldwide</sub>

