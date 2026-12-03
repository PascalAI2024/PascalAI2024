# Pascal Ledesma

I run **[Ingenious Digital](https://ingeniousdigital.com)**, a small software studio in Fort Lauderdale. We build client websites and stores, a CRM, mobile apps, AI tooling, data pipelines and a few games, and I do the architecture and a good share of the code.

Studio products and client work are on [ingeniousdigital.com](https://ingeniousdigital.com), with longer write-ups in [portfolio](https://github.com/PascalAI2024/portfolio). To talk about a project, write to [pascal@ingeniousdigital.com](mailto:pascal@ingeniousdigital.com).

## Studio work

- **[ButlerCRM](https://ingeniousdigital.com/work/butler-crm).** Contacts, deals, email, calendar and tasks in one workspace that updates live. Elixir and Phoenix; I designed the architecture.
- **[Overwatch](https://ingeniousdigital.com/work/overwatch).** Shows how a site is found in search, AI answers and the local map, then proposes fixes. A person approves each one.
- **[NexusDialer](https://ingeniousdigital.com/work/nexus-dialer).** Outbound calling, the contact record and an AI assistant on one screen.
- **[Asteria](https://ingeniousdigital.com/work/asteria).** A birth-chart learning product with a Rust engine and a React client.
- **[CallCue](https://play.google.com/store/apps/details?id=com.ingeniousdigital.callcue)** and **[ZeroInbox](https://play.google.com/store/apps/details?id=com.igddev.zeroinbox).** Two mobile apps on Google Play, built with Biruk and Mati.
- **Client sites.** WordPress and Shopify work for local businesses, such as [Healthy Glow Aesthetics](https://healthyglowaesthetics.com/).

## Current focus

Most of my recent time has gone into tooling for working with AI coding agents: an MCP server that gives agents tools and shared memory, and the checks around them. Write-up in [portfolio](https://github.com/PascalAI2024/portfolio/blob/main/case-studies/jarvismcp.md).

## Public projects

**[ah-mechanic-eval](https://github.com/PascalAI2024/ah-mechanic-eval).** A 4B Linux admin agent (Qwen3.5-4B, LoRA SFT then DPO) and an open eval of 40 tasks in throwaway containers. The test set was written after training and locked by hash. On it the fine-tune is no better than its base model at getting work done; its one gain is declining some harmful requests. An earlier, smaller test made it look better, and the repo keeps both results and explains the gap.

**[haru-voice](https://github.com/Ingenious-Digital-LLC/haru-voice).** A test of whether Haru-4B, an open full-duplex speech model, can run a short appointment call over phone-quality audio on one 8 GB GPU. At 8-bit it fits in 6.9 GB of VRAM and keeps up with the caller, but it passed neither phone script, so our current voice stack stays. Both test calls are in the repo.

**[fplbench](https://github.com/PascalAI2024/fplbench).** A leakage-safe Fantasy Premier League dataset and benchmark. Predictions are frozen before the deadline and scored against verified results. There is a [live board](https://huggingface.co/spaces/x0me/fplbench-board).

**[JarvisNano](https://github.com/PascalAI2024/JarvisNano).** ESP32-S3 firmware in C for a voice-first desk companion with a round touch display, using Gemini Live for voice. The hardware verification gates are still open.

**[kintunnel](https://github.com/PascalAI2024/kintunnel).** Self-hosted WireGuard access for people you trust, as a Docker-native manager in TypeScript. It is a dry-run MVP; validation against a live server is still open.

**[verrow](https://github.com/PascalAI2024/verrow).** A data-quality workbench prototype for raw lead files. Rust CSV ingestion and column mapping work; the rest is early.

More on [GitHub](https://github.com/PascalAI2024?tab=repositories) and [Hugging Face](https://huggingface.co/x0me).

## Stack

Elixir and Phoenix, TypeScript, Python, Rust, Zig and C; PostgreSQL; Flutter and React Native; WordPress and Shopify; Cloudflare, Docker and GitHub Actions; MCP servers and agent tooling.

<sub>Fort Lauderdale, working worldwide</sub>
