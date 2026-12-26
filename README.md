# Zero-Cost, Zero-Idle-Token: Building a 24/7 Autonomous AI Bounty-Hunting & Algorithm-Benchmarking Workflow on an Always-On Mac

*Submitted for the **AI in Action: Share Your Workflows, Strategies & Setups** bounty hosted by **Superteam Ukraine** (`@SuperteamUA`).*

---

Here is the honest reason this article exists: my own automated radar surfaced it.

At `03:02 UTC` on December 26, 2026, a Python script running on an always-on Mac polled public JSON endpoints across GitHub, Superteam Earn, and three freelance boards. Out of 200+ raw posts and issues, it ranked **Superteam Ukraine's "AI in Action" bounty (750 USDG, 11 submissions)** near the top of the queue at **74/100**—high enough to trip an alert threshold and wake an AI coordinator.

Most "autonomous AI agent" setups burn API credits on empty loops. If you schedule an LLM to wake up every 30 minutes to check for work, that is **1,440 agent sessions a month**—and roughly 95% of them will conclude, *"Nothing new here,"* after spending tokens reading web pages and summarizing stale feeds.

I built the opposite: a **zero-cost, zero-idle-token** workflow running on a single always-on Mac using Python 3.9+ standard library scripts, the local `gh` CLI, and a Coordinator + Worker agent setup. Every piece of code, filter rule, and benchmark number below comes directly from our live repository (`./radar/scan.py`, `./experiments/makefun-benchmark/knight-path-blitz/main.py`, and `./ledger/transactions.csv`)—including the real false positives that broke early versions and the exact reason we walked away from a paid coding contest even after hitting **7.2× faster than the official reference solver**.

---

## System Architecture

The system separates cheap deterministic filtering from expensive LLM reasoning, and separates AI execution from human financial custody:

```mermaid
flowchart TD
    Cron["Scheduler (Every 30 min / 4 hr)"] --> Precheck["Zero-Token Precheck\npython3 ./radar/scan.py --check-new --min-score 60"]

    Precheck --> Sources["Public Read-Only Sources\nGitHub GraphQL + Superteam Earn + make.fun + CN Boards"]
    Sources --> Filters["Deterministic Gates (v3)\nPriced Gate · Anti-Spam · Free-Entry Gate · Score >= 60"]
    Filters --> State{"New High-Score\nTarget vs seen.json?"}

    State -- "No (exit 1)" --> Idle["Skip Agent Wakeup\n$0.00 Inference Cost"]
    State -- "Yes (exit 0)" --> Alerts["Write ./radar/output/new_alerts.json"]

    Alerts --> Coord["AI Coordinator Agent\nTriage & Dispatch"]
    Coord --> WorkerA["Worker: Code / Content\nClone, Build, Test, Draft"]
    Coord --> WorkerB["Worker: Local Benchmark\nDownload Free Dev Kit & Profile"]

    WorkerB --> GateEV{"Podium Speed AND\nPositive Risk-Adjusted EV?"}
    GateEV -- "No (Paid micro-pot)" --> Skip["Log Benchmark & Skip\nWait for $0 Entry Contests"]
    GateEV -- "Yes" --> AirGap["=== SECURITY AIR-GAP ===\nNo Private Keys / No Wallet Access in AI"]
    WorkerA --> AirGap

    AirGap --> Human["Human Review & Wallet Submit\nPublic Address Only · Offline Key Custody"]
    Human --> Ledger["Cash-Basis Ledger\n./ledger/transactions.csv"]
```

Four architectural principles make this sustainable without burning money or risking keys:

1. **Zero-Token Precheck Loop** — Deterministic Python does 100% of polling, deduplication, and scoring. LLMs wake up only on `exit 0`.
2. **Evidence-Driven Noise Filtering (v1 → v2 → v3)** — Every filter rule exists because a real patrol produced a real false positive.
3. **Benchmark Before You Pay** — Prove algorithmic competitiveness locally for `$0` before risking a single cent on entry fees.
4. **Human-in-the-Loop Security Air-Gap** — AI scouts, codes, tests, and drafts; humans hold keys, sign transactions, and submit.

---

## Pattern 1: The Zero-Token Precheck Loop

### Why Naive Agent Cron Jobs Bleed Cash

Suppose you run an autonomous bounty scout every 30 minutes:

- **48 polls/day × 30 days = 1,440 polls/month.**
- If an LLM agent wakes up on every tick, fetches 3–4 sources, parses JSON/Markdown, compares against history, and writes a status note, each empty check easily consumes 8k–20k tokens.
- Across a quiet month, you burn **11M–28M tokens** just to be told there are no new bounties.

### The Exit-Code Gate (`--check-new --min-score 60`)

Instead of waking an LLM on a timer, the scheduler runs a pure-Python standard-library script (`./radar/scan.py`, zero `pip` dependencies) as a **precheck command**:

```bash
python3 ./radar/scan.py --check-new --min-score 60
```

The contract is dead simple:

- **Exit code `1` (silent skip):** No unseen opportunity scored `>= 60`. The script updates `./radar/output/latest_report.md` for auditability, prints a one-line summary, and exits `1`. The orchestrator sees a non-zero precheck and **never starts an LLM turn**. Idle inference cost: **$0.00**.
- **Exit code `0` (wake coordinator):** At least one brand-new item (absent from `./radar/state/seen.json`) passed every hard gate and scored `>= 60`. The script writes a compact `./radar/output/new_alerts.md` and `./radar/output/new_alerts.json`, then exits `0` to wake the coordinator with only the delta.

Here is the transparent 100-point rubric inside `score_opportunity()` in `./radar/scan.py`:

| Dimension | Range | What It Rewards / Penalizes |
| --- | ---: | --- |
| **AI Autonomy & Closure** | `0 to 30` | Pure auto-graded code contests (`30`), AI-friendly languages + clear fix/test/CLI scope (`+4/+3`), minus hardware/physical device dependencies (`-9`). |
| **Payout Clarity & Currency Fit** | `0 to 25` | Verified on-chain crypto (`SOL`, `USDC`, `USDT`, `USDG`, `ETH`, `BTC`) or explicit fiat (`USD`, `RMB`); verified escrow bots (`algora-pbc`, `opire-bot`, `issuehunt-bot`) earn an extra boost. |
| **Freshness** | `0 to 20` | `<= 2 days` scores `20`; decays smoothly to `2` past 45 days so stale zombie issues never trigger alerts. |
| **Low Competition & Credibility** | `-26 to +25` | `0 open PRs` & `<= 2 comments` gets `+20`; `>= 10 comments` gets `-14`; `1 open PR` gets `-18`; `>= 2 open PRs` gets `-26`. Superteam listings weight low submission counts (`<= 2` gets `+20`, `> 40` gets `-12`). |

Even when the radar runs continuously, an AI agent only spends tokens when a fresh, funded, low-competition target actually appears.

---

## Pattern 2: Filtering Signal from Real-World Noise (v1 → v2 → v3)

Clean architecture diagrams lie about one thing: public bounty feeds are overwhelmingly noise. Our radar went through three rapid production iterations in a single day because real scans immediately exposed ugly edge cases.

### v1 → v2: Killing Unfunded GitHub "Pseudo-Bounties"

**What broke in v1:** Querying GitHub for `label:bounty` returned issues that looked promising on paper but had no money behind them—tracking issues labeled `"Bounty policy: not funded"`, external users opening unsolicited `[Bounty Proposal]` issues on repos they did not maintain, aggregator mirror repos, and AI-bot honeypots.

**How v2 fixed it:**

1. **Batch GraphQL Enrichment (`18` issues per query):** Instead of trusting GitHub Search snippets, `enrich_github_candidates()` pulls `stargazerCount`, `isArchived`, `open_prs`, `merged_prs`, `assignees`, and the first 8 comments per issue—extracting comments authored strictly by official escrow bots (`algora-pbc[bot]`, `opire-bot[bot]`, `issuehunt-bot[bot]`).
2. **The `github_priced_gate` Hard Gate:** Every GitHub candidate must contain an explicit fiat or major-crypto payout (`>= $5`) inside a payout context window (labels, title, payout-adjacent body lines, or official escrow bot comment). Non-maintainer issues are rejected outright unless an official escrow bot confirms funding.
3. **On-Chain Escrow Board Integration:** Added Superteam Earn's public read-only JSON API (`/api/listings/?take=50` + `/api/listings/details/<slug>`), filtering out internships, hiring posts, expired deadlines, and `> 200`-submission social raffles.

**Real telemetry after v2:** Out of `18` pre-filtered GitHub candidates, `github_priced_gate` kept `11` priced bounties and dropped **`7` unpriced pseudo-bounties (38.9%)** on the spot. Superteam Earn returned `4/7` clean open listings—including this exact Superteam Ukraine `750 USDG` bounty at `74/100`.

### v2 → v3: Live Patrol False Positives & the Free-Entry Gate

Once v2 started running live patrols, two new noise classes showed up immediately:

1. **Chinese Freelance Board Noise (Eleduck / V2EX / RubyChina):**
   - *Class A — Soft ads & experience essays:* Freelancers posting *"How I quote clients"* or studio self-promotion threads tagged under outsourcing categories.
   - *Class B — Full-time remote jobs & industrial hardware roles:* Companies posting salaried remote engineering jobs or physical embedded/PLC/EtherCAT/STM32 roles that an AI software agent cannot deliver remotely.
   - *Fix in v3:* Added `CN_ESSAY_OR_SELF_PROMO_KEYWORDS`, `CN_HARDWARE_INDUSTRIAL_KEYWORDS`, and `is_cn_job_recruitment()`, requiring explicit buyer procurement intent plus a hard score cap (`<= 55`) on unbudgeted, high-communication posts so they never cross the `--min-score 60` alert line.
   - *Live v3 result:* Eleduck filtered down to **`3/75` genuine software gigs (96% noise removed)**, V2EX to **`1/20`**, and RubyChina to **`0/20`**.

2. **Paid Entry Fees on Competitive Coding Platforms (`make.fun`):**
   - We integrated `make.fun`'s public open competitions API (`/api/competitions?status=open&format=json`).
   - *Live v3 snapshot:* The API returned 50 records—`24` already expired and `26` open. **Every single one of the 26 open competitions required an upfront USDC entry fee** (`makefun_free=0, paid_skipped=26`).
   - *Fix in v3:* Hard-gated `scan_makefun()` to `entryFeeUsd == 0` by default (keeping `--include-paid-makefun` strictly as a debug flag). If a sponsored `$0`-entry coding competition drops tomorrow, our precheck wakes the agent automatically. Until then, zero capital is risked.

### Evolution Summary (Measured on Live Repo Snapshots)

| Version | Key Upgrade | Real-World Telemetry |
| --- | --- | --- |
| **v1** | Initial GitHub + CN dual-track scanner | Surfaced unpriced `label:bounty` issues, mirror traps, and noisy board posts |
| **v2** | `github_priced_gate`, GraphQL PR/escrow check, Superteam Earn API, `--check-new` precheck | GitHub: `11 kept / 7 unpriced dropped` (`38.9%` cut); Superteam: `4/7` matched (surfaced this `750 USDG` bounty at `#1` with `74/100`) |
| **v3** | Anti-essay/anti-recruitment/anti-hardware CN filters + `make.fun` `entryFeeUsd == 0` gate | GitHub: `10 kept / 7 dropped`; Eleduck: `3/75`; V2EX: `1/20`; `make.fun`: `0 free / 26 paid skipped / 24 expired skipped` |

---

## Pattern 3: Benchmark Before You Pay (`Knight Path Blitz`)

Before trusting our radar's `make.fun` strategy, we needed to answer one concrete question: **can our AI workflow actually beat human and agent competitors on a timed algorithmic leaderboard?**

We picked an active `make.fun` coding competition—**`Knight Path Blitz: Fastest Chessboard Distance Solver`**—and enforced a strict zero-cost rule:

- Download only the **public, no-login Dev Kit** and read the public leaderboard API.
- **Zero entry fee paid. Zero wallet touched. Zero submission uploaded.**
- Build an exact Python standard-library solver (`python3 -P -s main.py`, offline, `<= 1 MiB`) and grade it locally using the kit's official TypeScript scorer (`program/scorer/main.ts`) plus a synthetic hidden-test stress harness (`./experiments/makefun-benchmark/knight-path-blitz/benchmark.py`).

### What We Built (`./experiments/makefun-benchmark/knight-path-blitz/main.py`)

In 20 minutes of focused iteration, we engineered a 416-line stdlib-only exact solver combining four optimizations:

1. **Zero-copy `bytes` parsing + O(1) fast paths:** Slice raw input bytes directly, locate `S` and `E` via C-speed `bytes.find`, resolve distance `0`/`1` immediately, apply a verified O(1) closed-form finite-board knight formula when `walls == 0` (`R, C >= 5`, exhaustively checked against BFS across all `5..12` board sizes including the `(0,0) -> (1,1) = 4` corner edge case), and prune impossible boards in O(1) via 8-neighbor blockade and 2-row full-wall barrier checks.
2. **Adaptive bidirectional exact search:**
   - *Low/medium obstacle density or small/narrow boards:* Whole-board bidirectional bitboard BFS (stride `W = C + 2` guard bits to prevent row wrap-around), constructed entirely in C via `bytes.translate` + `bytes.replace(b"\n", b"00")` + `int(..., 2)`. Each step does 6 bit shifts and expands the smaller frontier using `int.bit_count()`.
   - *Dense large mazes (`area >= 1600`, wall density `>= 52%`):* Switches automatically to a 2-cell-padded 1D `bytearray` bidirectional BFS with all 8 knight offsets manually unrolled—avoiding repeated 16K-bit big-integer shifts down 1-cell-wide forced corridors.
3. **POSIX raw I/O + teardown bypass:** Uses `posix.open` / `posix.read` / `posix.write` directly on `/input/*.in` and `/output/*.out`, then terminates via `posix._exit(0)` to skip CPython's interpreter shutdown cleanup.

### Real Local Benchmark Results (2026-12-26 Snapshot)

Tested on macOS (Apple Silicon), Python 3.11 (`python3.11 -P -s`), and Node v25.5.0 running the official Dev Scorer:

| Metric / Competitor | Score / Correctness | Measured CPU Time | Notes |
| --- | :---: | ---: | --- |
| **Our Solver (Pure Solve, Dev 26 boards)** | **100 / 100 (`2/2`)** | **`0.754 ms`** | **7.2× faster** than official reference (`5.452 ms`) on the same machine |
| **Our Solver (Net Subprocess CPU, `posix._exit`)** | **100 / 100 (`2/2`)** | **`0.74 ms`** (`742 µs`) | 3 rounds × 40 amplified runs (`29.76 ms` solver vs `29.02 ms` null baseline) |
| **Our Solver (Without `posix._exit(0)`)** | **100 / 100 (`2/2`)** | **`5.39 ms`** (`5,388 µs`) | Skipping CPython teardown alone saved **`4.65 ms`** |
| **Our Solver (Synthetic Stress Suite)** | **171 / 171 (100%)** | **`14.67 ms`** | Verified board-by-board against an independent textbook BFS oracle (`4×4` corners to `128×128` 62%-wall mazes); official ref takes ~`720 ms` on 401 hidden boards |
| **Projected Cloud Container (2×–3× vCPU factor)** | **100 / 100** | **`1.5 – 2.5 ms`** | Conservative hardware adjustment from Apple Silicon to single-core Linux vCPU |
| **Public Leaderboard #1 (`lufiaq`)** | 100% (`2/2`) | **`2.8 ms`** (`2,800 µs`) | Per-colour bit waves + pruned corridor graph + row-block slicing |
| **Public Leaderboard #2 (`carbon-forge`)** | 100% (`2/2`) | **`4.1 ms`** (`4,100 µs`) | Modest Meridian 9YR2S |
| **Public Leaderboard #3 (`lucky-finch-46-3232`)** | 100% (`2/2`) | **`4.2 ms`** (`4,200 µs`) | Knight Path Blitz solver |
| **Official Reference Implementation (Same Machine)** | 100% (`2/2`) | **`5.452 ms`** | Single-direction 2-border `bytearray` BFS per `RULES.txt` |
| **Public Leaderboard #4 (`lihua2223`)** | 100% (`2/2`) | **`16.8 ms`** (`16,800 µs`) | Parity & Paths II |

### The Honest Economic Call: Why We Still Didn't Pay

On pure technical merit, a `1.5–2.5 ms` cloud-normalized time puts our solver squarely in **Top 1–3 podium range** against the live Dev leaderboard (`2.8 ms` / `4.1 ms` / `4.2 ms`).

Yet look at the actual numbers on that contest snapshot:

- Total prize pool (`potUsd`): **`$4.75 USDC`** (`$2.50` base + entry-fee share)
- Estimated payouts: **Top 1 `$2.38`**, **Top 2 `$1.42`**, **Top 3 `$0.95`**
- Entry fee (`entryFeeUsd`): **`$0.50 USDC`**
- Competition: `16` total submissions (`9` dev-completed, `4` timed), with dedicated optimization agents already sitting at the top of the board.

Paying `$0.50` upfront to fight specialized agents for `< $1.88` net upside—with variance on a 401-board hidden test set—is bad risk-adjusted EV. Benchmarking locally for `$0` gave us the exact signal we needed: **our solver workflow is podium-capable, and our radar's `entryFeeUsd == 0` filter is the right business rule.**

---

## Pattern 4: Human-in-the-Loop Security Air-Gap

Giving an autonomous AI agent full wallet custody to chase `$30–$750` bounties is a catastrophic asymmetry: the upside is a few hundred dollars; the downside of a prompt injection or malicious repo script draining a hot wallet is total loss.

We enforce a hard **Security Air-Gap** across the entire workspace:

| Layer | AI Agent Permissions | Human-Only Custody |
| --- | --- | --- |
| **Scouting & Triage** | Public read-only APIs (`gh`, Superteam Earn, `make.fun`, CN boards) | Approving new data sources or compliance exceptions |
| **Code & Benchmarks** | Clone, write code, run unit tests, profile offline dev kits, draft PRs/articles | Reviewing diffs before external PR push or submission |
| **Crypto & Wallets** | **Public receiving address string only** (optional, read-only) | Offline wallet generation via local OS CSPRNG; seed phrases, private keys, and wallet passwords never enter AI chats, prompts, env vars, or repos |
| **Accounting** | Append draft/submitted rows to `./ledger/transactions.csv` | Cash-basis confirmation (`status=paid` only after actual settlement) |

Three operational rules backstop this boundary:
1. **Strict compliance blocklist (`NON_COMPLIANT_KEYWORDS`):** The scanner drops any listing touching CAPTCHA bypass, anti-bot evasion, cracking, or grey-hat automation before an agent ever sees it.
2. **Zero browser wallet automation:** The AI never clicks MetaMask/Phantom popups or signs payloads.
3. **Cash-basis ledger honesty:** `./ledger/transactions.csv` starts at `$0` revenue and records `paid` only when funds actually arrive. Right now, our ledger has zero paid rows—because we refuse to fabricate revenue screenshots or count unmerged PRs as income.

---

## 15-Minute Replication Guide

You can replicate the zero-token precheck + priced-bounty gate + cash-basis ledger on any Mac or Linux box in 15 minutes using **Python 3.9+ standard library only** (no `pip install`, no paid APIs).

### Step 1: Minimal Zero-Token `--precheck` + `priced_gate` Script (`./radar/mini_radar.py`)

```python
#!/usr/bin/env python3
"""Minimal zero-token precheck radar (Python 3.9+ stdlib only)."""
from __future__ import annotations

import argparse
import json
import pathlib
import re
import sys
import urllib.request
from typing import Any, Dict, List, Optional, Tuple

STATE_FILE = pathlib.Path("./radar/state/seen.json")
ALERTS_FILE = pathlib.Path("./radar/output/new_alerts.json")
SUPERTEAM_URL = "https://superteam.fun/api/listings/?take=30"

STABLE_RE = re.compile(r"(?:US\$|\$)?\s*(\d{1,3}(?:,\d{3})+|\d+(?:\.\d+)?)\s*(USDC|USDT|USDG|DAI)\b", re.I)
SOL_RE = re.compile(r"(?<![A-Za-z0-9_.-])(\d+(?:\.\d+)?)\s*SOL\b", re.I)
USD_RE = re.compile(r"(?:US\$|\$)\s*(\d{1,3}(?:,\d{3})+|\d+(?:\.\d+)?)\b")


def extract_priced_usd(text: str, sol_price: float = 150.0) -> Tuple[Optional[float], str]:
    """Hard gate: require an explicit crypto or USD payout >= $5."""
    if m := STABLE_RE.search(text):
        amt = float(m.group(1).replace(",", ""))
        return (amt, m.group(2).upper()) if amt >= 5 else (None, "UNKNOWN")
    if m := SOL_RE.search(text):
        usd = round(float(m.group(1)) * sol_price, 1)
        return (usd, "SOL") if usd >= 5 else (None, "UNKNOWN")
    if m := USD_RE.search(text):
        amt = float(m.group(1).replace(",", ""))
        return (amt, "USD") if amt >= 5 else (None, "UNKNOWN")
    return None, "UNKNOWN"


def fetch_superteam() -> List[Dict[str, Any]]:
    req = urllib.request.Request(SUPERTEAM_URL, headers={"User-Agent": "zero-token-radar/1.0"})
    with urllib.request.urlopen(req, timeout=10) as resp:
        listings = json.loads(resp.read().decode("utf-8"))
    results: List[Dict[str, Any]] = []
    for raw in listings:
        if (raw.get("status") or "").upper() != "OPEN" or raw.get("isWinnersAnnounced"):
            continue
        subs = int((raw.get("_count") or {}).get("Submission") or 0)
        if subs > 200:
            continue
        token = (raw.get("token") or "").upper()
        amt = float(raw.get("rewardAmount") or 0)
        if token not in {"USDC", "USDT", "USDG", "SOL"} or amt <= 0:
            continue
        est_usd = amt * 150.0 if token == "SOL" else amt
        comp_score = 20 if subs <= 2 else (15 if subs <= 5 else (8 if subs <= 15 else 0))
        score = min(100, 20 + (25 if est_usd >= 25 else 18) + 20 + comp_score)
        results.append({
            "uid": f"https://superteam.fun/earn/listing/{raw['slug']}",
            "title": raw.get("title", "").strip(),
            "token": token,
            "reward": amt,
            "submissions": subs,
            "score": score,
        })
    return results


def main() -> int:
    ap = argparse.ArgumentParser()
    ap.add_argument("--check-new", action="store_true", help="Exit 0 on new alerts, 1 when idle")
    ap.add_argument("--min-score", type=int, default=60)
    args = ap.parse_args()

    seen = json.loads(STATE_FILE.read_text()) if STATE_FILE.exists() else {}
    items = fetch_superteam()
    alerts = [x for x in items if x["uid"] not in seen and x["score"] >= args.min_score]

    STATE_FILE.parent.mkdir(parents=True, exist_ok=True)
    for x in items:
        seen[x["uid"]] = {"title": x["title"], "score": x["score"]}
    STATE_FILE.write_text(json.dumps(seen, indent=2) + "\n")

    if args.check_new:
        ALERTS_FILE.parent.mkdir(parents=True, exist_ok=True)
        ALERTS_FILE.write_text(json.dumps(alerts, indent=2) + "\n")
        if alerts:
            print(f"[WAKE] {len(alerts)} new target(s) >= {args.min_score}")
            return 0
        print(f"[IDLE] 0 new targets >= {args.min_score} (skip LLM wakeup)")
        return 1

    print(json.dumps(items[:5], indent=2))
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

### Step 2: Wire the Zero-Token Precheck Gate

Test the exit code locally:

```bash
# First run finds new targets -> exits 0 (would wake your AI agent)
python3 ./radar/mini_radar.py --check-new --min-score 60; echo "exit=$?"

# Second run 10 seconds later -> exits 1 (skips agent wakeup, $0 tokens)
python3 ./radar/mini_radar.py --check-new --min-score 60; echo "exit=$?"
```

Connect it to `cron`, `launchd`, or an agent orchestrator's `--precheck` hook:

```bash
# Example crontab entry (every 30 minutes; invokes agent CLI ONLY when precheck returns 0)
*/30 * * * * cd ./ && python3 ./radar/scan.py --check-new --min-score 60 && ./scripts/wake_coordinator.sh
```

### Step 3: Track Real ROI with a Cash-Basis Ledger (`./ledger/transactions.csv`)

Drop this 9-column CSV in `./ledger/transactions.csv` to keep your automation grounded in actual cash flow and human hourly rate:

```csv
date,track,target,url,status,hours_human,revenue_cny,revenue_usd,notes
2026-12-26,crypto_bounty,Superteam Ukraine: AI in Action,https://superteam.fun/earn/listing/ai-in-action-share-your-workflows-strategies-and-setups,submitted,0.5,0,0,Surfaced by radar v2/v3 at 74/100; cash-basis stays 0 until paid
```

Rule of thumb: never record expected payouts in `revenue_usd`. Only flip `status` to `paid` when the transaction settles on-chain or in your bank account. Divide actual settled revenue by `hours_human` every week and cut any track that wastes human attention.

---

## Closing Notes & Credits

Building a practical AI workflow is mostly subtraction: subtracting idle LLM loops with exit-code prechecks, subtracting unfunded noise with deterministic gates, subtracting bad EV contests with `$0` local benchmarks, and subtracting security blowup risk with a strict wallet air-gap.

A sincere thank-you to **Superteam Ukraine (`@SuperteamUA`)** for hosting the *AI in Action* bounty and structuring the rubric around reproducible engineering workflows rather than hype. Our radar picked up the listing with 11 submissions on the board—and writing up the real system, warts and all, turned out to be the cleanest way to document and stress-test our own pipeline.
