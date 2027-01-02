# Top 20 Claude skills for finance

A weekly curated list for retail investors and traders. Ranked by outcomes, not checklists.

Last updated Jan 2, 2027 (v2, one swap). 19 of 20 slots filled. Slot 18 changed Jan 2 (see changelog); slot 20 still open on purpose. We do not pad.

Star counts in the table checked Nov 28, 2026, except #18 checked Jan 2, 2027 (2,143 stars). All 19 entries were direct-checked Jan 2. Stars move daily. Treat them as an adoption signal, not proof of quality.

## The honest part first

No skill on this list has a verified performance record. Not one publishes an audited track record or an independently replicated backtest. That is the state of this whole category in November 2026.

So the ranking runs on what can be checked: disclosed methodology, real risk controls, paper-first defaults, maintenance, and adoption. Where a skill is one person's method or a vendor's front door, the entry says so. Research only, not financial advice.

## Scope

In: investing research, trading tooling that is paper-first, personal finance.
Out: crypto pump bots, guaranteed-returns hype, signal-selling, anything that places real-money orders without human approval. Full rules in [../CURATION.md](../CURATION.md).

## The list

| # | Skill | Lane | Stars | What it does |
|---|---|---|---|---|
| 1 | [Claude for Financial Services](https://github.com/anthropics/financial-services) | Investing research | 41.6k | Anthropic's official finance plugins: comps, DCF, LBO, earnings, 3-statement models, plus named research agents |
| 2 | [Claude Trading Skills](https://github.com/tradermonty/claude-trading-skills) | Investing process | 11.3k | 74 skills for individual investors: regime checks, screeners, position sizing, trade planning, journaling, postmortems |
| 3 | [Day Trader Skill](https://github.com/Jakeschincariol/day-trader-skill) | Trading | 10.0k | 11 skills: chart scanner, news monitor, entry timer, exit planner, a 10,000-replay setup tester, risk and budget gates |
| 4 | [Finance Skills](https://github.com/himself65/finance-skills) | Investing research | 3.6k | Analysis library: correlation, liquidity, market analysis, TradingView reader |
| 5 | [Trader Skill](https://github.com/Jakeschincariol/trader-skill) | Investing research | 2.2k | 13F copycat portfolios from SEC filings, Congress trade tracker, earnings analyst, tax lots, rebalancing |
| 6 | [A-Stock Data](https://github.com/simonlin1212/a-stock-data) | Data layer | 12.1k | Full China A-share data stack in one SKILL.md: 87 endpoints, 34 sources, almost no API keys |
| 7 | [Trading Skills](https://github.com/staskh/trading_skills) | Trading, options | 422 | About 25 skills: options advisor with Greeks and roll candidates, insider tracker, stock reports |
| 8 | [OpenMobius Skill](https://github.com/MobiusQuant/OpenMobius-skill) | Trading methodology | 737 | 2,008 curated ICT/SMC knowledge cards, live data, chart generation. Analysis only |
| 9 | [AI Berkshire](https://github.com/xbtlin/ai-berkshire) | Investing research | 17.3k | Value-investing deep research through four named investor lenses (Buffett, Munger, Duan Yongping, Li Lu) that must produce a forced pass or fail with price bands. 22 skills, 2,299 published reports across 114 companies |
| 10 | [OpenAccountants](https://github.com/openaccountants/openaccountants) | Personal finance, tax | 514 | 2,132 tax skills across 249 jurisdictions, every rate and deadline cited to its legal source |
| 11 | [FinLab AI Skill](https://github.com/koreal6803/finlab-ai) | Trading, backtesting | 427 | Backtest Taiwan and US stocks on FinLab's real engine and adjusted data, no hand-rolled code |
| 12 | [Agentii Investment Intelligence](https://github.com/agentii-ai/agentii-investment-intelligence) | Investing research | 214 | 25 skills: SEC filings and XBRL financials, earnings, volatility analysis |
| 13 | [InvestSkill](https://github.com/yennanliu/InvestSkill) | Investing research | 296 | US stock analysis frameworks, no API keys, no subscriptions |
| 14 | [Finance Assistant](https://github.com/googlarz/finance-assistant) | Personal finance | 55 | Local-first money copilot: real tax statute on your numbers, bank statement parsing, Monte Carlo FIRE planning |
| 15 | [Stock Skill](https://github.com/xiongcp/stock-skill) | Trading, technicals | 123 | Deterministic K-line structure analysis for A-shares, HK, and US. Same input, same output |
| 16 | [Longbridge Skills](https://github.com/longbridge/skills) | Broker data | 75 | Official Longbridge skills: market data, fundamentals, valuation, your own portfolio across HK, US, A-share, Singapore |
| 17 | [Anti-Gambling Trader](https://github.com/mars-tw/anti-gambling-trader-tw) | Trading, risk | 1.2k | Discipline toolkit: paper broker by default, local trade statistics. Built to stop bad trades, not find more |
| 18 | [Global Stock Data](https://github.com/simonlin1212/global-stock-data) | Data layer | 2.1k | US and HK market data stack in one SKILL.md: 18 layers, 60+ endpoints, 28 sources, zero auth, compliance tier labeled per source |
| 19 | [Portfolio123 Skill](https://github.com/cmoralesm/P123-Claude-Skill) | Investing, quant | 23 | Portfolio123 from an agent: 464 functions, 4,456 factors, reference checked line by line against the official docs |
| 20 | Open | - | - | Nothing else passed the bar this week |

## Notes and caveats

- **1, Financial Services:** built for professionals. Its data connectors (CapIQ, FactSet, Morningstar) need paid subscriptions. Agents draft work for human sign-off, they do not recommend or execute.
- **2, Trading Skills:** explicitly not a signal service, places no orders. Many screeners need an FMP API key. The starter path runs on free data.
- **3, Day Trader Skill:** flag: no commit since Oct 20, 74 days quiet as of Jan 2, stars still climbing to 14,163. Stars are not maintenance. Crosses the 90-day rule Jan 18, 2027 if it stays quiet. Paper trading is the default and no order goes through without your yes. One reviewer rates it high risk if you connect the broker. The 10,000-replay tester is a disclosed Monte Carlo method, not a track record.
- **5, Trader Skill:** flag: no commit since Oct 14, 80 days quiet as of Jan 2. Crosses the 90-day rule Jan 12, 2027 if it stays quiet. Replacement gets decided at the Jan 9 curation.
- **4, Finance Skills:** revived. It shipped again Dec 26 after 62 quiet days, so the Jan 23 crossing is off. 3,780 stars at the Jan 2 check.
- **6, A-Stock Data:** a data layer, not a strategy. It makes no decision claims. US-only investors may prefer slot 18, its US and HK sibling by the same author.
- **7, Trading Skills (options):** one stop-loss skill can place orders, only with an explicit flag. Approval-gated, not autonomous.
- **8, OpenMobius:** ICT/SMC is a contested methodology. Listed as a knowledge base, not as proof of anything.
- **9, AI Berkshire:** research only, it places no orders. Read the caveats before you trust it: most reports and the main README are Chinese (the framework docs are translated, the research output is not), US coverage is partial and the framework is strongest on HK, A-share, and Taiwan names, and its published "Real Track Record" (+69.29% in 2024, +66.38% in 2025) is self-published screenshots from a brokerage account, not an audited track record and not independently replicated. Do not treat those numbers as results. The README also suggests running Claude Code with --dangerously-skip-permissions; do not do that, keep approval gates on. Install with `scripts/install-claude-commands.sh` (test-installed Nov 28: 22 command files land cleanly). MIT licensed, 22 skills verified in the repo, last commit Dec 18, very active.
- **10, OpenAccountants:** AGPL-3.0 license, the one licensing caveat on this list. Its verification method is the strongest here: answers sourced to law, not model memory.
- **11, FinLab:** no LICENSE file found in the repo as of Nov 15. Vendor platform, full use needs a FinLab account.
- **14, Finance Assistant:** tiny adoption (55 stars). It is here because the personal finance lane is nearly empty and this one is genuinely built: deterministic calculators, data never leaves your machine, 1,630 tests claimed by the author.
- **16, Longbridge:** portfolio features need a Longbridge account. A data and access layer, not advice. Dec 23 docs added time-condition orders (--delayed-until); approval gating for those was not direct-verified Dec 26, so check before you use them.
- **17, Anti-Gambling Trader:** Traditional Chinese, Taiwan-market focused. Revived Dec 30 with v0.4.4 after 58 quiet days, so the Jan 31 crossing is off.
- **18, Global Stock Data:** a data layer, not a strategy, same author as slot 6. It took the slot Jan 2 from Serenity Stock Choke, which stayed quiet since Oct 6 and would cross the 90-day rule Jan 4; Serenity is in archive, not deleted. Caveats: the SKILL.md is one very large file (about 241 KB at the Jan 2 test install), so it costs real context, and data-source terms vary by source. The repo labels each source with a compliance tier and quotes the terms. Read those before you use it commercially. Apache-2.0, last commit Dec 14 (v2.4.0), test-installed Jan 2: root SKILL.md present with valid frontmatter, no scripts run.
- **19, Portfolio123:** needs a paid Portfolio123 subscription. 25 stars is minimal adoption, the weakest pass on this list, and now 63 days quiet since Oct 31. Crosses the 90-day rule Jan 29, 2027 if it stays quiet.

January warning, updated Jan 2: three entries still cross the 90-day rule in January 2027 if nobody ships: Trader Skill Jan 12, Day Trader Jan 18, Portfolio123 Jan 29. Finance Skills (Dec 26) and Anti-Gambling Trader (Dec 30) shipped again and cleared their crossings. Serenity left Jan 2 before its Jan 4 crossing. Replacements get decided the Saturday before each crossing, not after.

## Watchlist for next Saturday

Did not make v1. First in line if a slot opens:

- risk-aware-trading-agents (jackson-cmd/risk-aware-trading-agents): AI trading agents for US stocks with minute-level news replay, no look-ahead bias, frozen 2020/2022/2026 markets, paper-trading agents ranked vs SPY on a public leaderboard. 577 stars, last commit Dec 17. Root listing and code search checked direct Dec 26: still no SKILL.md anywhere. The leaderboard is honest: the best LLM is +7.2% in 2026 vs SPY +12.1%, buying the market won. Still blocked: it is a pip package and MCP server, not a native Claude skill. First in line if it ships one
- UZI-Skill (wbh604/UZI-Skill): value-investing research, 22-dimension reports and 66 investor personas, 7,915 stars, MIT, active again Dec 31 with v3.10.0. Held: overlaps 9 and 4, mostly Chinese, no performance record, and one scanner flagged it dangerous with 168 findings (author claims false positives, unresolved). Needs a direct code read and test-install before any slot talk
- AlphaGBM Skills (AlphaGBM/skills): 3,683 stars, MIT, last commit Dec 19, 28-29 stock and options skills. Honest labeling (scores are not win rates, synthetic demo labeled). Held: vendor front door, live data needs an API key and burns account quota, overlaps 7 and 4, no performance record
- quant-trading-math (51bodila/quant-trading-math): deterministic trading math functions instead of LLM arithmetic, SKILL.md plus MCP server, MIT. Created Dec 9, 4,310 stars, still quiet since Dec 10. Tests folder has 12 test files, not run yet, so passing is unverified. Distinct job, too young and quiet since launch week. Revisit early Jan with a test run and test-install
- Kansoku (kansoku-trade/kansoku): trading discipline skills inside a Mac stock app. 339 stars, v0.43.6 desktop release Nov 16. License unclear, app-first, not a skill pack
- MAIA Skill (soyenriquerocha/maia-skill, owner renamed from Hainrixz): multi-agent market analysis, multi-asset including crypto, overlaps 4. Dec 10 commit is the rename chore only; substantive work still June. Effectively stale, likely leaves the watchlist in January
- Fadacai Portfolio (PatrickSUDO/fadacai-portfolio): research framework with a thesis ledger. Traditional Chinese. Extremely active with honest methodology: pre-registered shadow-account conditions, published "no edge" findings. But it is a personal system (clone a workspace, fill .env with your own keys and broker creds, Telegram auto-push, scheduled runners), not a distributable skill, and a Dec 17 commit of 16 auto-exec safety fixes confirms automatic order placement is live and central. Stays watchlist until it ships as an installable skill without auto-exec
- Alpha Skills (mphinance/alpha-skills): backtesting and edge research, 33 stars, edge claims unverified. New order-lifecycle-safety skill and a skill-warden linter are a good safety angle, still thin
- Oddly (KorroAi/oddly): SEC odd-lot tender offer scanner with backtest. 18 stars, AGPL, quiet since Oct 10, 84 days. Genuinely distinct niche, minimal adoption, crosses the 90-day rule Jan 8, 2027 if no commit, then it leaves the watchlist
- Excel Analyst Pro (jeremylongshore/excel-analyst-pro-skill-md): DCF and modeling toolkit, overlaps 1, license not standardized, quiet since Oct 14, 80 days, crosses 90 days Jan 12, 2027
- alva-ai/skills: one skill that signs the agent into the Alva platform, 250+ data sources, cloud backtesting. 47 stars, active Dec 17. Vendor front door with connected accounts, far less adoption than AlphaGBM or Longbridge. Watch, do not add
- GAJETOso/financeskills: 56 stars, last commit Dec 18. License now verified MIT, with INSTALLATION.md and a marketplace, but 48 skills are mostly corporate accounting and only about 6 are personal finance. Overlaps 1, 10, and 14, no outcome evidence. Still watchlist

- Canadian Finance Planner (cjpatten/canadian-finance-planner-skill): Canadian personal finance with dated figures checked Dec 3 and test scenarios. 78 stars, last commit Dec 3. Distinct lane, Canada-only, no outcome evidence. Watchlist

## Left out on purpose

See archive/ARCHIVED.md. Short version: autonomous real-money trading harnesses, crypto execution tooling, everything-dump collections, full apps that are not skill packs, stale repos, and prediction-market bots.
