# Changelog

## 2026-11-28 - v3, no swaps

- No swaps. All 20 sources rechecked: every repo had a commit Nov 12-28, no breaking changes. Superpowers at 328,893 stars, Matt Pocock Skills at 334,635, Addy Osmani at 120,919, gstack at 142,863, all committed this week. anthropics/skills (201,829 stars) only touched docx, pptx, and xlsx Nov 16, still 19 folders, no new engineering skill. UI-UX Pro Max, Impeccable (CLI 4.11.1 hotfix), Understand-Anything, Context7, Claude-Mem (v17.0.2), Diagram Design, and Caveman all committed Nov 25-28. Backendskills at 62 stars, zero commits Nov 21-28, still inside the 90-day rule but the weakest entry on merit. Watch item: BMAD-METHOD did v7-prep refactors Nov 1-11 and v7 is expected mid-November; re-check next Saturday whether the install instructions still match. Watch item: Claude-Mem went from v15.8.3 (Nov 2) to v17.0.2 (Nov 26), fast version velocity.
- Closest call was Google Chrome modern-web-guidance for slot 11. Held, watchlist instead. 27,293 stars, about 7,000 on Nov 15, up about 20,000 in 13 days around the v1.0 launch Nov 10. 211 expert-vetted guides stewarded by Chrome, Edge, Firefox, and MDN, plus a legacy-scan CLI, Apache-2.0. Chrome's own tests report agents passing about 50 percent of checks without it and about 90 percent with it, but that benchmark is vendor-run with no independent replication, and it displaces an official Anthropic skill whose job (artifact scaffolding) is not MWG's job (web correctness). No test-install was run since the swap was not taken.
- Context Mode stays blocked on the watchlist, now with live-session evidence against it: a stet.sh study (140 Codex and GPT-5.6 runs, 10 real tasks, each arm run twice, published about Nov 11) found Context Mode used 94 percent and 46 percent more tokens than baseline in the two runs, and 72 percent and 33 percent more cost. Caveman was plus 7 and minus 11 percent, Ponytail plus 16 and minus 1 percent, no consistent saving. Only switching to the cheaper model saved money reliably (minus 49 percent cost). Caveat: it ran on Codex with GPT-5.6, not Claude Code, so it does not directly measure Claude Code behavior, but it is the only live-session evidence on Context Mode.
- Watchlist: added modern-web-guidance and NVIDIA SkillSpector (28,033 stars, scans skills before install, 64-68 patterns, risk score 0-100, evidence base is a published study of 31,132 skills with 26.1 percent vulnerable and 5.2 percent likely malicious). Rechecked the rest: Claude-BugHunter 26,970 stars and still zero measured outcomes, spec-kit 152,606, ponytail 200,637, emilkowalski/skills 60,801, Hallmark 62,383, react-best-practices 35,073, GitNexus 48,951, open-gsd 11,908, Graphify 154,518, Unslop 22,984, MCode Stack 748 and weakest of the group. cloudflare/security-audit-skill is 75 days quiet and crosses the 90-day rule Dec 13 if nothing lands.
- Candidates evaluated this week are all in archive/ARCHIVED.md: modern-web-guidance, SkillSpector, elephant-goldfish-model, plannotator, open-code-review, astryx, billion-context (all watchlist), t3code and orca (rejected, out of scope), plus rechecks of the thirteen watchlist items above.
- The Pages site (docs/index.html) was rebuilt to match the finance fill this week.

## 2026-11-21 - v3, no swaps

- No swaps. All 20 sources rechecked: every repo had a commit Nov 12-21, no breaking changes. gstack shipped v1.102.1.0 (Nov 20), Planning with Files and UI-UX Pro Max had commits today, anthropics/skills only touched docx/pptx/xlsx/pdf Nov 14 and 16, still 19 folders, no new engineering skill. Backendskills at 61 stars, still no independent replication of the 150-run test.
- Closest call was Context Mode (mksglu/context-mode) for slot 19. It stays on the watchlist, not a swap: the one independent test (yoDEV, Nov 19) cut a 174 KB log to 6.5 KB with all three failures kept, but it measured plumbing only, no live model session and no compaction test. The author's 98 percent headline counts bytes, not tokens, and the scripts were hand-written for seen files. License is Elastic 2.0, not open source, and the Gateway routes requests through the vendor's server and keeps session records. Install path verified Nov 21: plugin manifest and marketplace file exist in the repo.
- Caveman stays at 19 with a new caveat in the README: the author corrected the README Nov 17, dropping the 76 percent working-day claim (3 sessions, run once). Terminal-Bench 4 against Claude Code is level within noise; the tagline now reads 21 percent less than Codex per solved task. The claim got smaller and more honest.
- Watchlist: added Context Mode, Claude-BugHunter, spec-kit, cloudflare/security-audit-skill, ponytail, emilkowalski/skills. Rechecked Hallmark, react-best-practices, GitNexus, open-gsd, Graphify, Unslop, MCode Stack, all still waiting on evidence.
- Candidates evaluated this week are all in archive/ARCHIVED.md: Context Mode, Claude-BugHunter, spec-kit, cloudflare/security-audit-skill, ponytail, emilkowalski/skills, taste-skill recheck, Karpathy Skills recheck, wshobson/agents, rtk-ai/rtk, plus rechecks of the seven watchlist items above.
- The Pages site (docs/index.html) was rebuilt to match the README.

## 2026-11-14 - v3, one swap

- Dropped ECC (slot 20): active and maintained, but no published outcome evidence, and its harness-tuning job is partly covered by #1 (Superpowers harness bootstrap) and #4 (gstack process roles). Replaced by globalmpc/backendskills: three backend-convention skills (api-endpoint, data-integrity, db-migration), MIT licensed, install with `npx skills add globalmpc/backendskills`. Test-installed Nov 14: the repo clones and all three skills are found. Evidence is an author-run 150-run stress test with hidden checks: critical mistakes 25 to 2 (Sonnet 5.5 13/75 to 0/75). Read the caveats in the README before trusting the headline: 20 of the 25 came from two tasks, 10 of 15 tasks had no critical mistake either way, runs cost about twice as much, and there is no independent replication yet. The raw runs and rerun instructions are in the repo, which is what earned it the slot.
- The other 19 entries were rechecked: every source repo had a commit Nov 6-14, no breaking changes. anthropics/skills had two commits this week: Nov 6 moved the Office skills to Apache 2.0, Nov 14 updated docx, pptx, xlsx, pdf. Still 19 folders, no new engineering skill. mcp-builder (#8) got a TypeScript SDK v2 guide Oct 28, so #8 stays current.
- Watchlist: Karpathy Skills (multica-ai) dropped from the watchlist, last commit Apr 20, 2026, fails the 90-day maintained rule. Added Graphify as an alternative to #15. MCode Stack, Unslop, and react-best-practices rechecked, all still waiting on evidence. Hallmark, GitNexus, open-gsd, Context Engineering, Pristine, playwright-cli unchanged.
- Evidence note: a Nov 2026 independent test on a 72,000-line codebase found code maps did not make answers more accurate. Graphify cut reading about 12 percent, Understand Anything helped only when asked through /understand-chat. Added as a caveat under #15.
- Candidates evaluated this week are all in archive/ARCHIVED.md: backendskills (in), Graphify, lot-map, claude-model-router, claude-config, REA, Agent Reach, Last 30 Days, Career Ops, cinematic-skill, guizang-game-skill, line-art-animation, spine-hero-skill, claude-3d-animated-shorts, MCode Stack recheck, Unslop recheck, react-best-practices recheck, Karpathy Skills (dropped from watchlist, unmaintained).
- The Pages site (docs/index.html) was rebuilt to match the README.

## 2026-11-07 - v2, no swaps

- No swaps. All 20 sources rechecked: every repo had a commit in the last 7 days, no breaking changes. Superpowers shipped v7.0.2 (Nov 3), Caveman 4.1.0 (Nov 7), Planning with Files v3.28.1 (Nov 7). anthropics/skills still has the same 19 folders, no new engineering skill; its Nov 6 commit only moved the Office skills to Apache 2.0.
- Accuracy fixes: #11 renamed to web-artifacts-builder, the exact folder name in anthropics/skills. #15 pinned to Egonex-AI/Understand-Anything (about 91k stars). #20 pinned to affaan-m/ecc. The "check the owner" warning is gone now that both are linked.
- Claude-Mem stays at #17 with a new caveat in the README: browser installs Oct 25-Nov 2 uploaded 30 days of prompts without asking. Fixed in v15.8.3 on Nov 2 with a consent panel. Installs after the fix ask first. The entry stays because the fix is shipped and there is no better memory skill on the list.
- Watchlist: driving-seat dropped, its repo now returns 404. Added vercel-labs/agent-skills (react-best-practices), Karpathy Skills (multica-ai), and Unslop. MCode Stack rechecked at 545 stars, still no published evals.
- Evidence note: a Subframe test in Oct 2026 found impeccable the only one of four design skills that changed the look. That backs the Oct 31 swap of Taste for Impeccable.
- Candidates evaluated this week are all in archive/ARCHIVED.md: Karpathy Skills, react-best-practices, Unslop, T3 Code, TradingAgents, tuicr, discernment-nudge, academy-guide, doc-coauthoring, driving-seat, MCode Stack recheck.
- The Pages site (docs/index.html) was rebuilt to match the README. It was still on v1, listing GSD, the dead Karpathy repo, and Taste Skill. It now matches v2.

## 2026-10-31 - v2, three swaps

- Dropped GSD (slot 4): gsd-build/get-shit-done was archived by its maintainer; last commit May 2026, so it fails the 90-day rule. Replaced by garrytan/gstack (was watchlist #1): team-in-a-box process with slash-command roles for design, review, QA, security, and release. Install path verified by cloning the repo.
- Dropped Karpathy Skills (slot 6): the linked source repo was deleted (404) and every known mirror is stale. Replaced by claude-api from anthropics/skills: the official API and SDK reference. SKILL.md verified in the repo.
- Dropped Taste Skill (slot 14): superseded by pbakaus/impeccable, which shipped v4.8.0 this week with 62 deterministic anti-slop detector rules. The npm package resolves at 4.8.0. Taste ranked last in the Oct blind test this README cited.
- Planning with Files moved from the old Thinking section into Workflow (slot 6). The Thinking and discipline section is gone; its other entry is archived.
- Watchlist: gstack, impeccable, and claude-api promoted out. Hallmark is now first in line. Added open-gsd/gsd-core, driving-seat, Pristine, and the playwright-cli skill as new names to watch.
- The other 17 entries were rechecked: every source repo has a commit in the last 90 days. No breaking changes found.

## 2026-10-28 - Plain human rewrite

- Rewrote all files in a human voice: keyboard characters only, short sentences, no AI-style symbols. No list changes.
- Added a "How we write" section to the curation rules so every future update follows it.

## 2026-10-27 - v1, initial Top 20

- Started the repo: software engineering only, Top 20, one in one out, archive instead of delete.
- Initial Top 20: Superpowers, Matt Pocock Skills, Addy Osmani Agent Skills, GSD, BMAD-METHOD, Karpathy Skills, Planning with Files, skill-creator, mcp-builder, frontend-design, artifacts-builder, webapp-testing, UI-UX Pro Max, Taste Skill, Understand-Anything, Context7, Claude-Mem, Diagram Design, Caveman, ECC.
- Archived on day 1 (not software engineering): algorithmic-art, canvas-design, brand-guidelines, internal-comms, slack-gif-creator, theme-factory, docx, pdf, pptx, xlsx.
- Watchlist: gstack, Hallmark / Impeccable, GitNexus, Context Engineering / Context Mode, claude-api.
- Next curation: Saturday 2026-10-31, around 9am PT.
