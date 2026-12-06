# Vaibhav Singh

> Final-year B.Tech student in Production and Industrial Engineering at IIT Delhi (graduating May 2027), based in New Delhi, India. Builds software across tooling, ML and systems. Open to 2027 new-grad engineering roles.

- Name: Vaibhav Singh
- Status: current B.Tech student; this profile last updated 29 Nov 2026
- Location: New Delhi, India (IST, UTC+5:30)
- Education: B.Tech, Production and Industrial Engineering, IIT Delhi, expected May 2027

> Final-year B.Tech student in Production and Industrial Engineering at IIT Delhi (graduating May 2027), based in New Delhi, India. Builds software across tooling, ML and systems. Open to 2027 new-grad engineering roles.

- Name: Vaibhav Singh
- Status: current B.Tech student; this profile last updated 7 Dec 2026
- Location: New Delhi, India (IST, UTC+5:30)
- Education: B.Tech, Production and Industrial Engineering, IIT Delhi, expected May 2027

> Final-year B.Tech student in Production and Industrial Engineering at IIT Delhi (graduating May 2027), based in New Delhi, India. Builds software across tooling, ML and systems. Open to 2027 new-grad engineering roles.

- Name: Vaibhav Singh
- Status: current B.Tech student; this profile last updated 7 Dec 2026
- Location: New Delhi, India (IST, UTC+5:30)
- Education: B.Tech, Production and Industrial Engineering, IIT Delhi, expected May 2027
- Looking for: new-grad engineering roles starting 2027
- Contact: vaibhavsinghiitd28@gmail.com, +91 81304 43870
- Resume (PDF): https://vaibhav11123.github.io/assets/resume.pdf
- Resume (text): https://vaibhav11123.github.io/resume.txt

## What he can help with

- Product and backend engineering (Python, TypeScript): shipped and maintained a VS Code extension with public users (MCP Watchdog, 100+ active developers) and a published PyPI package (AgentCOGS), a Flask inference API and a Next.js front end (Hublet ALPS), a MongoDB-backed job queue (Searchlook), a real-time WebSocket aggregator (Eterna).
- Applied AI and agent systems: a three-agent LangGraph RAG system over 35+ COBOL programs with RAGAS evaluation (EY GDS); per-customer AI cost and margin tracking from model-call usage (AgentCOGS); an LLM governance control plane with policy, entitlements and tamper-evident audit logging (Wardyn).
- Reliability, testing and developer tools: live probing of MCP servers with a verified-fix workflow and 414 unit tests (MCP Watchdog); incident investigation and automated diagnostics on Linux (HCLTech); a 731-test suite and CI for Wardyn.
- ML and ML systems: a fused mixture-of-experts kernel in JAX Pallas on a TPU v5e with measured speedups; a from-scratch transformer and Chinchilla-style scaling sweeps in JAX; real-estate price models with ResNet-50 features; a graph ranking model over river networks (RivRank).
- Data and pipelines: scraping, cleaning and ETL (Hublet ALPS, PG pipeline); Exa neural search plus Google Maps grid scraping; entity-linked knowledge graphs from chat exports.
- Community, ownership and communication: founded the Claude Builder Club at IIT Delhi (500 at the first session, 3,000+ members now), first Claude Student Ambassador in Asia, co-overall coordinator at SINC IIT Delhi, writes essays on his blog, led Hublet ALPS, his own startup project supported by India's Ministry of Education and IIT Delhi, as student PI.
- Operations and industrial background: B.Tech in Production and Industrial Engineering; wrote YAML-to-drawing tooling for hydraulic and electropneumatic circuit sheets (Sequence Circuit) for an IIT Delhi course.

## Projects (featured)

Provenance: Hublet ALPS is his own startup project; Wardyn was commissioned by a VC firm (private repository); RivRank is B.Tech research (private repository). Metrics are dated where a date is known.

- [MCP Watchdog](https://github.com/vaibhav11123/mcp-watchdog): VS Code / Cursor extension that independently probes every MCP server you approved each cycle (process state, transport, protocol negotiation, tool discovery, config, auth), shows health in the status bar and names the cause when one goes quiet while the editor still lists its tools. Its test harness reproduced a stale tool-catalog failure in Codex CLI 0.174.0 (5/5 controlled seeds, filed as openai/codex#66039, https://github.com/openai/codex/issues/66039) and a stale tool-catalog failure in Claude Code 2.1.337 (filed as anthropics/claude-code#114451, https://github.com/anthropics/claude-code/issues/114451); outside users have commented on both. In plain terms: MCP is the protocol AI coding clients use to call tools, and a stale catalog is a tool list that shows removed tools or misses new ones. v0.6.1 adds an opt-in, reversible Catalog Guard that stops an out-of-date in-flight response from overwriting a newer one; in a real VS Code 1.149.0 run a tool added mid-discovery stayed visible and callable, and the config restores byte for byte. A doctor workflow gives host-specific fixes, verifies recovery ("Verified" on the Overview) and produces redacted incident reports. TypeScript, 414 unit tests (68 files), MIT licence, built and maintained by him (113 of the repo's contributions). Works in Cursor, Windsurf, VS Code and VSCodium. Published on Open VSX (https://open-vsx.org/extension/mcp-watchdog/mcp-watchdog) and the VS Code Marketplace. 100+ active developers run it, with 4,698 downloads on Open VSX (7 Dec 2026) and 109 installs on the VS Marketplace (Nov 2026). The site shows one recorded session in two steps, healthy then search-api failing on test servers: it names the cause (the process closed the connection) and reports the editor's own session as unknown. Shows: shipping a developer tool to real users, reliability engineering, product positioning.
- [AgentCOGS](https://github.com/vaibhav11123/agentcogs): fault-tolerant cost accounting and budget admission for multi-tenant AI products: an open-source Python SDK that tags model calls with a customer id so AI spend, budgets and contribution margin show up per account, so a B2B AI company can see which customers stop making money before the month ends. Captures usage from OpenAI and Anthropic client calls, prices them against a price book, enforces budget caps that hold through crashes, duplicates and Redis loss (zero ledger discrepancy over 180,000 benchmarked requests), and comes with a self-hosted dashboard. On PyPI (https://pypi.org/project/agentcogs/): v0.3.1, 3,000+ downloads. Live demo (https://agentcogs.vercel.app/) runs on fictional sample data. The site has a labeled simulation (made-up costs, no real calls) of the budget check: enforcement is off by default; when on, run() raises CustomerBudgetExceededError before the call once spent plus a hold of the typical recent run cost reaches the budget. Shows: SDK design, unit economics, Python packaging and distribution.
- [JAX MoE kernel](https://github.com/vaibhav11123/jax-transformer-vlad): fused mixture-of-experts expert projections in JAX Pallas for a TPU v5e, written as part of Vlad Feinberg's frontier-lab roadmap. Fusing keeps the intermediate on-chip instead of round-tripping through HBM. Measured on TPU v5e, median of 50 runs: full forward 0.432 ms unfused vs 0.396 ms fused (1.09x); projection 0.400 ms vs 0.331 ms (1.21x). Recorded with jax 0.11.2 on a Colab TPU v5e (T=8192 tokens, E=256 experts, bf16, 10 warm-up runs, baseline jax.lax.ragged_dot); the repo's requirements.txt pins jax 0.10.2 for the training code, so the benchmark needs its own 0.11.2 environment. These timings alone do not explain why the saving differs between the two scopes; a profile is needed. To run: python -m moe_pallas.benchmark --kernel both --bt 32 --reuse 1 --figure. Uses synthetic expert assignments, not a learned router. The same repo has a from-scratch digit-addition transformer (about 10.6M parameters, JAX / Flax NNX / Optax, 100% exact match on 512 held-out sums) and Chinchilla-style scaling sweeps, all screen-recorded. Recorded walkthroughs: https://www.youtube.com/playlist?list=PLQHXISqfzAx8 and https://youtu.be/ji2_hHj-UI4 . Shows: accelerator programming, benchmarking discipline, learning in public.
- Wardyn (private repository, commissioned by a VC firm): LLM governance control plane. He implemented entitlement filtering, policy configuration, session and token accounting, audit-before-response enforcement with HMAC hash-chained, tamper-evident, fail-closed audit records, and a CI workflow, with a 731-test suite. Shows: backend and security-minded design for enterprise AI.
- RivRank (private repository, B.Tech research project): graph-based ranking over river networks. A directed MixHop ranking model, evaluated on 252 Mekong queries across three seeds (mean MRR 0.918); a Mekong-trained checkpoint beat nearest-centroid ranking on 10 of 11 other networks after at most three fine-tuning epochs. Shows: graph ML and careful evaluation.
- Hublet ALPS ([repo](https://github.com/vaibhav11123/Hublet-ALPS)): end-to-end analytics for coworking and office rent prices across Indian cities: scraping (MagicBricks, MyHQ), model training, ResNet-50 features from listing photos, a Flask prediction API with model-drift monitoring, and a Next.js 14 + Firebase front end for users, sellers and admins. His own startup project, supported by India's Ministry of Education and IIT Delhi (Hublet ALPS), built as Lead ML Engineer and Student PI: 10 signed letters of intent and INR 250,000 of institutional funding (DIC and IRD). MVP demo video, 3:34, recorded Oct 2025 (listing form and image-based price prediction on a MagicBricks office listing in Bangalore): https://www.loom.com/share/9c5d70eff4584a2493255358ab097313 Shows: ML to production, project leadership.

## Case study: stale MCP tool catalogs in AI coding clients

A reachable MCP server can still leave an AI coding client with an out-of-date tool list when a catalog change lands while a tools/list request is in flight: the older response overwrites the newer state. MCP Watchdog's Catalog Guard fences each response with a generation counter at the proxy, so a stale in-flight result is never published downstream. To test it I built barrier-controlled schedules with an independent reference model, mutation checks, replay and minimization, and local capture of the tool list each client sends to the model. Results on pinned versions: Codex CLI 0.174.0 kept a stale catalog after a failed startup prewarm in 5/5 controlled seeds (openai/codex#66039, repro pack MCP-004); Claude Code 2.1.337 retained a removed tool in scenarios B and E (anthropics/claude-code#114451, repro pack MCP-003). With the Guard on, the tested schedules pass; removing it restores the failure; the config restores byte for byte. The Guard only controls traffic that passes through it. Source: https://github.com/vaibhav11123/mcp-watchdog (docs/engineering/SUPPORT-MATRIX.md).

## Other projects

- [Claude Knowledge Vault](https://github.com/vaibhav11123/claude-knowledge-vault): turns claude.ai exports into an entity-linked Obsidian vault. 2026.
- [Eterna](https://github.com/vaibhav11123/eterna-meme-coin-aggregator): real-time Solana meme-coin aggregator, WebSocket under 200 ms median. Demo: https://youtu.be/G21dH75YuZU . 2025.
- [Cold outreach system](https://github.com/vaibhav11123/coldemail-outreach-system): cold-email infrastructure with strict data normalization. 2026.
- [PG pipeline](https://github.com/vaibhav11123/noida-pg-pipeline): 4-phase ETL using Exa neural search and Google Maps grid scraping for PG listings. 2026.
- [DisputePoint](https://github.com/vaibhav11123/disputepoint-ship): Delhi waterlogging incident coordination, WeMakeDevs environmental hackathon. 2026.
- [Sequence Circuit](https://github.com/vaibhav11123/mcl431-circuits): YAML spec in, exam-style hydraulic and electropneumatic sheets out, an IIT Delhi course project. 2026.
- [IPL analytics](https://github.com/vaibhav11123/ipl-analytics): T20 cricket analysis notebooks. 2025.
- [Loan default modeling](https://github.com/vaibhav11123/Loan-Default-Modeling): loan default prediction on a Kaggle dataset. 2025.

## Writing

- [A Machine Does Not Contain Its Future](https://vaibhav11123.github.io/a-machine-does-not-contain-its-future/): Hero of Alexandria's steam sphere, hindsight, and how we read AI capability. Nov 2026.
- Quoted in Storyboard18 (press), Mar 10, 2026: "'Human intelligence is indispensable': India's tech graduates chase AI beyond traditional IT". Storyboard18 spoke to him about AI careers and his selection as an Anthropic student ambassador. https://www.storyboard18.com/how-it-works/human-intelligence-is-indispensable-indias-tech-graduates-chase-ai-beyond-traditional-it-ws-l-91657.htm

## Experience

- Anthropic Claude Student Ambassador (Feb to Sep 2026) and founder of the Claude Builder Club, IIT Delhi (2026 to present, club ongoing). First Claude Student Ambassador in Asia. The club's first session drew 500 people and it has about 3,000 registered members; its hackathon had 300+ participants, 83 submissions and INR 2.15 lakh+ in prizes. The hackathon was part of a global hackathon across 78 universities and 12 countries; those two figures belong to the global event, not the club. Write-up: https://www.linkedin.com/posts/vaibhav-singh-vs23_what-the-last-few-weeks-building-claude-activity-7449841112854306816-1rH1
- EY GDS, AI and Automation Intern, May to Jul 2026 (pre-placement offer received). Built a three-agent LangGraph retrieval-augmented generation system over 35+ legacy COBOL programs with Azure OpenAI GPT-4o, text-embedding-3-large, FAISS and BM25. Resolved five failure modes, raising the internal retrieval-confidence score from about 0.5 to above 0.75 across 200+ RAGAS-evaluated queries; added JSONL execution tracing to debug retrieval and generation failures.
- HCLTech, Systems Engineering Intern, Oct to Dec 2025. Enterprise infrastructure work: incident investigation, Linux monitoring and automated diagnostic checks for recurring operational issues.
- Searchlook, Software Engineering Intern (distributed systems), Aug to Sep 2025. Built a MongoDB-backed ingestion pipeline with idempotent writes and dynamic proxy rotation. In benchmark runs, job completion rose from 75% to 95% and ingestion throughput by 40%.
- Hublet ALPS, founder and Lead ML Engineer (Student PI), Apr to Dec 2025. His own startup project, supported by India's Ministry of Education and IIT Delhi. A multimodal rent-prediction system for coworking and office space across 15 cities (XGBoost with ResNet-50 image features; about 0.80 R2, 15% lower MAE, sub-50 ms p95 inference). Secured 10 signed letters of intent and INR 250,000 in institutional funding (DIC and IRD). MVP demo video: https://www.loom.com/share/9c5d70eff4584a2493255358ab097313 Details under Projects above.
- SINC IIT Delhi, Co-Overall Coordinator (previously technical coordinator), Jun 2026 to present. Leads a 50+ member team supporting 300+ startup founders; established partnerships with South Park Commons and Entrepreneurs First.

## Skills (each tied to work above)

- Languages: Python (advanced; SDKs, Flask APIs, ML), TypeScript and JavaScript (VS Code extension, Next.js), C++ (coursework) and SQL.
- ML and accelerators: JAX, Flax NNX, Optax, Pallas, PyTorch, CUDA, Triton, XGBoost, ResNet-50 feature extraction, scaling-law experiments.
- Agents and retrieval: LangGraph, RAG, FAISS, BM25, RAGAS, Azure OpenAI, tool-calling clients (OpenAI, Anthropic).
- Systems and data: Docker, MongoDB, PostgreSQL, Flask, WebSockets, GitHub Actions CI, scraping with Selenium and Google Maps grids, Linux monitoring.
- Practices: test-first reliability work (414 and 731 test suites), benchmark methodology (median of 50 runs), writing and screen-recording walkthroughs.

## Recognition

- YC AI Startup School 2026 participant
- Harvard HPAIR Asia Conference 2026 national delegate
- JEE 2023: JEE Main 99.77 percentile · JEE Advanced AIR 3,115 · out of 1.11 million candidates

## Photographs

- [Mechanical pencil](https://vaibhav11123.github.io/mechanical-pencil/): an interactive four-bar linkage on graph paper. Turn the crank and a pencil draws a curve; drag the pivots to draw another.
- [Photographs](https://vaibhav11123.github.io/photos/): his own photography, night streets and rain mostly.

## Links

- [Home](https://vaibhav11123.github.io/)
- [GitHub](https://github.com/vaibhav11123)
- [LinkedIn](https://www.linkedin.com/in/vaibhav-singh-vs23/)
- [X](https://x.com/AyoVaibhav)
