# Submission

Fill this in, commit it to your public repo, and link the repo on DoraHacks. Your email address
goes in the DoraHacks form, not here: this file is public.

## 1. Fight card

# Fight card: Otari Fight Night

**knowledge-clean-check** beat the stock team by **+8.6 points**: net repair 54.8% vs 46.2% on 50 rows (56 messy, 93 problems), preset `medium`. Generated 2026-11-30T03:14:17+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

## Machine

- OS: Linux 7.0.0-44-generic (x86_64)
- CPU: AMD EPYC 9D25 126-Core Processor
- RAM: 8 GB
- GPU: none detected
- Ollama 0.40.19, Otari unknown at http://localhost:8000

## Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams/stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b`, `qwen2.5:1.5b` |
| Net repair | 46.2% | **54.8%** (+8.6) |
| Problems fixed | 50 / 93 | 60 / 93 |
| Clean cells broken | 7 | 9 |
| Cells exactly right (reference) | 80.4% | 83.2% |
| Duplicates kept | 0 | 0 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 1 | 0 |
| Rows a model lost or garbled (kept as-is) | 4 | 1 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 44 | 30 |
| Request seconds (including failures) | 3904.4 | 4217.2 |
| Requests | 12 | 13 |
| Model weights loaded | 1.93 GB | 2.92 GB |
| Net repair per GB | 23.9 | 18.8 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 70.8%, vendor 5.6%, amount 94.7%, category 40.0%, note 57.1%

Repair rate per column, yours: date 58.3%, vendor 44.4%, amount 84.2%, category 72.0%, note 57.1%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 13 |
| Errors | 0 | 0 |
| Prompt tokens | 17490 | 22938 |
| Completion tokens | 6538 | 8070 |
| Avg gateway latency (ms) | 324832 | 323883 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| clean | qwen2.5:3b | 6 | 56 | 2258.7 | 1 | 0 |
| check | qwen2.5:1.5b | 7 | 53 | 1958.5 | 0 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| clean | 11903 | 3299 | 49.0% | 53.6% | ollama: 6 |
| check | 11035 | 4771 | 51.0% | 46.4% | ollama: 7 |

Most request time: **clean** (53.6%). Most tokens: **check** (51.0%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `8ee98ac`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c, `qwen2.5:1.5b` 65ec06548149
- Otari reached Ollama at `http://localhost:11434`
- Prompt bytes: stock 1746, yours 4413
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=20261201 PRESET=medium ROWS=50 make fight`. Messy file sha256 `4e1eb26e1c5c`. Team file sha256 `98c314dc3f73`, stock `13571dac3037`.

## 2. Team

Your `team.yml` and every prompt it uses are in the repo. The team sha256 on your card must match
them. In a few sentences: why did you split the job this way, and which stage made the difference?

The team is two stages. **clean** (qwen2.5:3b, batch 10) does the main repair
with a prompt that carries the generator knowledge the rules allow: the full
vendor list with categories, the synonym table, the date formats with a
month-number table, and the amount-format rules (including the "$ 129.49"
space-after-$ form). Category comes from the vendor table, so it is set here
too. **check** (qwen2.5:1.5b, batch 10, one retry) re-checks every row
against the same tables, including the category-must-match-vendor rule, and
re-asks rows it flags; the kit's own experiment showed the verifier is what
keeps broken-cell penalties down. The verifier runs the smaller model
because verification is mostly format checking against the tables, and this
CPU-only machine needs the speed: the fight took about 2.2 hours of wall
clock. Total model weights 2.92 GB, inside the 16 GB rule.

An earlier three-stage design added a two-model vote on the category column
between clean and check. On a 20-row test fight it scored +48.4 points over
stock (84.8% vs 36.4% net repair), but it roughly doubled the team's
runtime, and the 50-row scored fight would not finish in one sitting on
this machine, so the vote is out. The vote design is kept in git history.

Which stage made the difference: the clean stage's vendor table. Vendor
repair went from stock's 5.6% to 44.4% and category from 40.0% to 72.0%,
and the team lost only 1 row to garbling against stock's 4. The honest
weakness is the other side of the trade: the 1.5B verifier broke 9 clean
cells against stock's 7, and date and amount repair trailed stock (58.3%
vs 70.8% and 84.2% vs 94.7%). The points this team gives back are in date
and amount handling, not in the columns the tables cover.

## 3. Feedback (the friction log)

Specific beats polite.

**Where did setup or the fight slow you down or break?** Steps to reproduce if you can.

The kit assumes Docker for the Otari gateway. My build machine has no Docker
and no sudo, so `make fight` cannot work as shipped. I ran the gateway from
the official source at the same pinned version (v0.54.0) with uv instead,
which worked, but nothing in the kit README documents a no-Docker path.
Reproduce: on any machine without Docker, `make fight` fails at the `up`
target (`docker compose up -d`). Two smaller traps: the PyPI package named
`otari` is the client SDK, not the gateway, which cost me a detour; and the
fight card reads the Otari version from `docker compose logs`, so a native
gateway reports "Otari unknown" on the card even though it is the same
release. On CPU-only hardware the default TIMEOUT_SECONDS=120 is also too
low for a 3B model: I raised it to 3600 in `.env` after a stock request
timed out, because timed-out stock requests fail the organizers'
check-card, so CPU entrants have to discover and raise it themselves.

**What did you look for in Otari (dashboard, logs, config) and not find?**

A version/health endpoint the referee could read instead of shelling out to
docker logs, and a documented way to run the gateway without Docker (the
source run works fine, it just is not written down anywhere in the kit). I
also went looking for per-request token/latency detail beyond the usage
summary the card uses; the summary totals are there, but slicing them by
stage still means correlating timestamps by hand.

**Would you put Otari in front of your own local models after this? Why or why not?**

Yes, for the two things this jam actually exercised: scoped keys per caller
with usage split by key, and the provider header on every response. The
fight card's "100% served locally" claim and its usage table both come from
the gateway's own records, not from the client's say-so; that is the part
I would reuse. The dashboard bundle being a separate web build is the
friction I would want smoothed out before running it day to day.

## 4. Video

Link to your screen recording, up to 3 minutes, with your voice: `make fight` running, your fight
card, and what you changed in `team.yml` and why.

<video link to be added by the entrant>
