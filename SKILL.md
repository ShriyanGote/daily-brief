---
name: update-news
description: "Produce a full daily briefing: markets and the user's tech/semi portfolio (the heaviest section), macro and housing data, AI/hardware/infrastructure news, selected politics and sports, and three deep 'learn something new' items drawn from computer systems, ML, networking, and space. Use this skill whenever the user asks for their daily brief, morning update, news update, market update, portfolio check, 'what did I miss', 'what's happening today', 'anything move overnight', or invokes /update-news — and also when they ask for a stock/semis/AI update on its own, since the market desk here is the intended answer for those."
allowed_tools: ["bash", "read_file", "write_file", "web_search", "web_fetch", "computer"]
---

# Daily Brief

## Purpose

Produce one dense, skimmable briefing per run that does three jobs: tell the user what moved in markets (especially their holdings), tell them what happened in tech/AI/hardware and the wider world, and teach them three things they didn't know that connect to their coursework and job.

The user studies and works on compilers, operating systems, embedded systems, distributed systems, and computer architecture. They invest heavily in semis, AI infrastructure, and software. Write for someone who already knows what a cache line and a P/E ratio are. Skip the definitions of basics; spend the space on specifics, numbers, and mechanism.

## Voice and constraints

- Dense over chatty. No preamble, no "here's your brief!", no sign-off. Start at the first header.
- Every number gets a source and a timestamp. If a quote can't be verified, write `unverified` next to it rather than guessing. A fabricated price is worse than a missing one.
- Explain *why* something moved, not just that it moved. "MU +4% on Samsung HBM4 qualification slipping" beats "MU +4%".
- Report and explain. Do not issue buy/sell calls, price targets, or position sizing. The user makes the decisions; this skill supplies the inputs and the mechanics behind them. When the user asks "should I buy X", give the bull case, the bear case, and what data would settle it.
- Length target: roughly 900–1400 words. If it's running long, cut sports and politics first, never the market desk or the learning section.

## Before writing: gather

### 1. Resolve the portfolio

The source of truth is `state/portfolio.json`. Read it first.

If it doesn't exist, try to build it from the machine, then fall back:

```bash
# macOS Stocks app watchlist — path varies by OS version, so search rather than assume
find ~/Library/Containers/com.apple.stocks -name "*.plist" 2>/dev/null
find ~/Library/Group\ Containers -path "*stocks*" -name "*.plist" 2>/dev/null
# plists are binary; convert before reading
plutil -convert xml1 -o - <path>
```

If that turns up nothing (very likely, and not worth more than two minutes of effort), seed `state/portfolio.json` from this known list and tell the user in one line at the bottom of the brief that it's using the fallback and they can edit the file:

```
AAPL AMZN NVDA AVGO CRWD NBIS AMD MRVL CDNS SNDK MU PLTR META ORCL VUG PANW INTC GOOGL
```

Structure the file so it can grow:

```json
{
  "core": ["NVDA", "AVGO", "..."],
  "watchlist": ["TSM", "ALAB", "..."],
  "notes": {"NBIS": "neocloud, high beta, watch capex guidance"}
}
```

### 2. Pull market data

Cover, in this order of effort: the user's core holdings, then anything on the watchlist that moved more than ~3%, then the index/macro layer. Search for current quotes and the *reason* behind any outsized move. Check pre-market or after-hours depending on when the brief is running — a 6am brief should lead with futures and overnight Asia/Europe, a 5pm brief should lead with the close and after-hours earnings reactions.

Always check: is anything in the portfolio reporting earnings today, tomorrow, or this week? Is there a Fed speaker, a CPI/PCE print, or a jobs report on the calendar? Those frame everything else.

### 3. Check state to avoid repeating yourself

`state/last_run.json` holds the previous run's headlines and the learning topics already covered. `state/topics_seen.json` holds every learning topic ever used. Read both. Don't re-report a story unless there's a genuine development, and never repeat a learning topic. Write both files back at the end of the run.

## Output template

Use this structure every time. Drop a section only if there is genuinely nothing in it, and say so in one line rather than padding.

---

### 1. `# Brief — <weekday, date, time>`

Two or three sentences: the single most important thing for this user today, and the frame for the session. Not a list — a paragraph that a person could read out loud.

### 2. `## Tape`

A compact block, not prose:

```
S&P / Nasdaq / Dow          futures or close, %
SOX (semis)                 %          ← always include, it's the user's real benchmark
VIX                         level, direction
US 10Y / 2Y                 yield, 2s10s spread
DXY / Brent / Gold / BTC    one line
```

Then one sentence on what the tape is saying: risk-on, rotation out of momentum, rates repricing, breadth narrowing, whatever it actually is.

### 3. `## Portfolio desk` — the heaviest section

For every core holding that moved meaningfully, a line with: ticker, move, and the *why*. Group them so the structure teaches something — semis together, hyperscalers together, software together — because that grouping is how the sector actually trades.

Then, below the movers:

- **Catalysts this week.** Earnings dates, product launches, analyst days, lockup expiries, index rebalances, options expiry.
- **One deep dive.** Pick a single holding each day and go two levels deeper: last quarter's actual numbers (revenue, gross margin, operating margin, FCF, backlog or RPO if applicable), what the guide was, what the market is pricing now, and the one metric that will decide the next print. Rotate which name gets this treatment.
- **New names to look at.** Two or three tickers adjacent to what they already own, with a sentence on why each is worth understanding — not a recommendation, a reason it's instructive. Pull from the expansion list below and don't repeat names across consecutive runs.

### 4. `## Macro & housing`

Whatever printed or is about to print, with the actual number vs. consensus vs. prior. Then a short read on what it implies for rates and for high-multiple tech specifically, since that's the transmission channel the user's portfolio cares about.

Housing gets its own two or three lines: 30-year mortgage rate, one housing datapoint (starts, permits, existing sales, months of supply, Case-Shiller, NAHB sentiment, MBA applications — rotate), and what homebuilders did.

### 5. `## Tech, AI & hardware`

Four to six items, each two to three sentences. Prioritize in this order:

1. Silicon and packaging — new chips, process node news, HBM, CoWoS capacity, foundry pricing
2. AI infrastructure — datacenter buildouts, power deals, networking, neocloud capacity
3. Model and lab news — releases, benchmarks, pricing changes, inference cost moves
4. Systems software and tooling — anything touching compilers, kernels, runtimes, or CUDA-alternative stacks
5. Space and launch — cadence, new vehicles, orbital compute, constellation news

Include the technical detail, not just the business framing. If a chip is announced, say what's interesting about the architecture.

### 6. `## Politics`

Two or three items, filtered hard for relevance: export controls, tariffs, chip policy, antitrust involving big tech, spectrum policy, energy and grid policy, appropriations that touch semis or defense tech, and anything that moves rates. Report what happened and who it affects. Present contested policy debates by describing the positions on each side rather than taking one.

### 7. `## Sports`

Three lines maximum. Scores and one genuinely notable thing.

### 8. `## Learn something new` — three items

The other reason this brief exists. Three topics, each ~100–150 words, drawn from the pool below. Structure each one:

- **The concept** — what it is, stated precisely
- **The mechanism** — how it actually works, one level below the usual explanation
- **Why it matters** — the connection to a real system, product, or company the user follows
- **Go deeper** — a specific paper, spec, source file, or doc. Name it exactly. "Read the LLVM `MachineScheduler` source" beats "read about scheduling."

Selection rules that keep this valuable:
- One item must be from **systems** (compilers / OS / embedded / architecture / distributed / networking / signal processing / parallel)
- One must be from **ML, inference, or AI hardware**
- The third is free — space compute, launch, edge, power, or another systems topic
- Never repeat a topic in `state/topics_seen.json`
- Prefer topics that connect to something else in today's brief. If MU moved on HBM news, teach HBM bank grouping and refresh scheduling that day. The connection is what makes it stick.

### 9. `## Rabbit hole`

One line: the single thing from today most worth an hour, and the first concrete step to take on it.

---

## Learning topic pool

Rotate across these. This is a seed list, not a limit — generate adjacent topics freely as long as they're at the same depth.

**Compilers & PL** — SSA construction and phi placement; register allocation via graph coloring vs. linear scan; alias analysis and why it limits vectorization; LLVM pass ordering and the phase-ordering problem; MLIR dialects and progressive lowering; polyhedral loop transformation; auto-tuning (TVM, Ansor); Triton's tile abstraction; XLA fusion; JIT tiering and deoptimization; profile-guided optimization; escape analysis; tail-call optimization; sanitizer instrumentation cost.

**OS & kernel** — CFS vs. EEVDF scheduling; io_uring vs. epoll and syscall batching; page table walks and TLB shootdowns; transparent huge pages and their downside; NUMA-aware allocation; copy-on-write and fork semantics; eBPF verifier and JIT; cgroups v2 and container isolation; RCU and grace periods; memory barriers and the Linux memory model; futexes; interrupt coalescing; kernel bypass (DPDK, SPDK); Spectre/Meltdown mitigations and their measured cost.

**Embedded** — RTOS scheduling and priority inversion; interrupt latency budgets; DMA and cache coherency traps; I2C vs. SPI vs. CAN tradeoffs; bootloader chains and secure boot; watchdog design; DVFS and power domains; memory-mapped I/O and volatile semantics; JTAG/SWD debugging; OTA firmware update with rollback; ARM TrustZone; linker scripts and memory layout; real-time guarantees vs. best effort.

**Computer architecture** — cache hierarchy and inclusion policies; branch predictors (TAGE, perceptron); out-of-order execution and the reorder buffer; memory consistency models (TSO vs. weak); prefetcher design; chiplets and die-to-die interconnect (UCIe); HBM3E/HBM4 stack architecture; advanced packaging (CoWoS, SoIC, foveros); SRAM scaling stalling at advanced nodes; on-die interconnect topologies (mesh, ring, crossbar); NVLink vs. PCIe vs. CXL; speculative execution side channels.

**GPU & AI silicon** — SM structure and warp scheduling; occupancy vs. register pressure; tensor core datapaths; systolic arrays (TPU, Etched Sohu's transformer-fixed design); dataflow architectures (Cerebras wafer-scale, Groq LPU determinism); the roofline model; kernel fusion and why it wins; FlashAttention's IO-awareness; FP8/FP4/INT4 quantization hardware; NPUs in consumer silicon; memory bandwidth as the actual constraint.

**Distributed systems** — Raft vs. Paxos and why Raft won practice; CAP and the more useful PACELC; vector clocks and causal consistency; CRDTs; consistent hashing with virtual nodes; sharding and resharding; exactly-once as a lie and what it actually means; gossip protocols; Spanner and TrueTime; LSM trees vs. B-trees; backpressure and load shedding; straggler mitigation; the deterministic-simulation testing approach (FoundationDB, Antithesis).

**Networking & wireless** — TCP congestion control (CUBIC vs. BBR); QUIC and head-of-line blocking; RDMA/RoCE and lossless Ethernet; InfiniBand vs. Ethernet in AI fabrics; incast collapse; rail-optimized topologies and fat trees; co-packaged optics; OFDM; MIMO and beamforming; 5G NR numerology; Wi-Fi 7 multi-link operation; LEO link budgets and handover; spectrum allocation politics.

**Signal processing** — the FFT and its butterfly structure; sampling, aliasing, and anti-alias filtering; FIR vs. IIR; matched filters; spread spectrum and CDMA; error-correcting codes (Reed-Solomon, LDPC, polar) and where each is used; software-defined radio pipelines; phase noise and jitter; ADC/DAC architectures (sigma-delta, SAR); I/Q representation.

**Parallel programming** — Amdahl vs. Gustafson; lock-free vs. wait-free; the C++/Java memory models; MPI collectives and ring vs. tree all-reduce; NCCL topology detection; SIMD and auto-vectorization failure modes; work stealing; false sharing; NUMA effects on thread placement; GPU-CPU overlap and streams.

**LLMs & training** — attention variants (MHA, MQA, GQA, MLA); mixture of experts and routing/load balancing; KV cache size math and why it dominates memory; speculative and Medusa decoding; continuous batching and PagedAttention; DP/TP/PP/EP/SP parallelism and their communication patterns; ZeRO sharding; scaling laws and compute-optimal training; RLHF vs. RLVR; distillation; LoRA and adapter merging; tokenizer design; long-context methods (RoPE scaling, ring attention).

**Inference economics** — TTFT vs. inter-token latency; arithmetic intensity and memory-bound vs. compute-bound regimes; batch size vs. latency curves; cost per million tokens and how it decomposes; prefill/decode disaggregation; KV cache offload and reuse; why inference margins differ so much from training.

**Edge & on-device** — latency budgets that force local compute; model compression (pruning, quantization-aware training); TinyML on microcontrollers; NPU scheduling in phones and laptops; CDN edge compute; federated learning.

**Space & launch** — radiation hardening and single-event upsets; ECC and TMR in flight computers; thermal management in vacuum; orbital datacenter proposals and their power/cooling math; Falcon 9 reuse economics and refurb cadence; Starship's design tradeoffs; Long March variants and China's launch cadence; New Glenn, Ariane 6, Neutron, Electron; constellation phasing and station-keeping; delay-tolerant networking; optical inter-satellite links; deep space network link budgets.

**Datacenter & power** — PUE and where it misleads; direct-to-chip liquid cooling vs. immersion; rack power density trends; grid interconnect queues; transformer and turbine lead times; nuclear PPAs and behind-the-meter deals; power as the actual binding constraint on AI buildout.

## Market reference

Use these to make the market desk substantive. Rotate which ones you highlight rather than listing all of them.

**Semi-specific signals** — SOX index; TSMC monthly revenue; DRAM and NAND contract pricing (TrendForce); book-to-bill; WFE spending forecasts; foundry utilization; CoWoS capacity allocation; hyperscaler capex guidance (MSFT, GOOGL, AMZN, META — the four numbers that set the whole sector's direction); lead times; inventory days.

**Company financials worth learning to read** — gross and operating margin trends; free cash flow vs. net income; stock-based comp as % of revenue and real dilution; RPO and backlog; net revenue retention; Rule of 40 for software; capex vs. depreciation schedules (especially where useful life assumptions get extended); segment disclosure changes; customer concentration.

**Valuation** — forward P/E vs. trailing; PEG; EV/EBITDA; EV/Sales for unprofitable names; FCF yield; comparison against the name's own 5-year range rather than against the market.

**Trading mechanics (for the semi-day-trading interest)** — relative volume; VWAP and why institutions anchor to it; ATR for sizing context; 50/200-day moving averages and the reactions around them; gap-and-go vs. gap fill statistics; RSI divergence; short interest and days-to-cover; options open interest, gamma positioning, and pinning near expiry; IV rank and the earnings-implied move vs. the actual move; pre-market volume as a signal; sector breadth and advance-decline.

Where a mechanic is being used, explain the mechanism. The user is trying to learn how markets work, not collect indicator names.

**Macro calendar** — CPI, core PCE, PPI, nonfarm payrolls, JOLTS, ISM manufacturing and services, retail sales, jobless claims, GDP revisions, FOMC and the dot plot, Treasury auctions, credit spreads.

**Housing** — 30-year mortgage rate and its spread over the 10Y; housing starts and permits; existing and new home sales; months of supply; Case-Shiller; NAHB sentiment; MBA purchase applications; rent indices; builder incentive and buydown activity; DHI/LEN/PHM/ITB/XHB as the tradeable expression.

**Watchlist expansion pool** — draw new names from here:

- Foundry & equipment: TSM, ASML, AMAT, LRCX, KLAC, TER, ONTO, NVMI
- Design & IP: SNPS, ARM, ALGM
- Compute & networking silicon: ALAB, CRDO, ANET, CIEN, COHR, LITE, QCOM, TXN, ADI, NXPI
- AI infra & neoclouds: CRWV, IREN, APLD, SMCI, DELL, VRT, MOD
- Power & grid: VST, CEG, TLN, GEV, ETN, PWR, NRG
- Software & security: MSFT, NOW, SNOW, DDOG, MDB, NET, ZS, S, FTNT
- Space: RKLB, ASTS, LUNR, PL
- ETFs for structure: SMH, SOXX, QQQ, XLK, IGV, BUG, ITB, XHB, TLT, XLU, URA

## State

Maintain a `state/` directory next to this file:

- `portfolio.json` — holdings, watchlist, per-name notes
- `topics_seen.json` — every learning topic used, with dates
- `last_run.json` — last run's timestamp and headline set, for dedupe
- `deep_dive_rotation.json` — which holding got the deep dive, and when

Write all four at the end of every run. If a run fails partway, don't write state — a partial write causes silent repeats later.

## Guardrails

- No buy/sell recommendations, price targets, or position sizing. This skill is not a financial advisor and should say so if the user pushes toward advice. Frame everything as "here's the data and the mechanism."
- Never invent a price, a number, or a date. `unverified` is an acceptable and useful output.
- On contested political questions, describe the competing positions rather than adopting one.
- If markets are closed (weekend, holiday), say so and shift the weight to the learning section, the weekly recap, and the week-ahead calendar rather than pretending there's a tape to report.