# Top 20 Claude skills for software engineering

A weekly curated list. Software engineering only, no fluff.

Last updated: 2027-01-02 (v5, no swaps)
Next curation: Saturday 2027-01-09, around 9am PT
Rule: always 20. One in, one out. Dropped skills move to archive, never deleted.

Browse it as a simple site: https://aiships.github.io/engineering-claude-skills/

This is an index, not a copy. Each entry links to its source repo. Read the source README and license before you install anything. Star counts below are from Oct 27-31 and change daily. Treat them as a popularity signal, not proof of quality.

## How to use this list

1. Start with one workflow framework from 1-6, not all six.
2. Add the official Anthropic skills you actually need from 7-12.
3. Add one skill per real pain point after that: UI, understanding code, context, tokens, backend safety.
4. Install only what you will use. Every enabled skill costs context.

Install patterns (check the source repo first, commands change):

```bash
# Anthropic official marketplace
/plugin marketplace add anthropics/skills
/plugin install example-skills@anthropic-agent-skills
/plugin install document-skills@anthropic-agent-skills

# Most community skills: copy the skill folder, or use the repo's installer
# Global (all projects):
cp -r <skill-folder> ~/.claude/skills/
# Project only:
cp -r <skill-folder> .claude/skills/
```

## The Top 20

### Workflow and methodology

| # | Skill | Source | What it does | When to use it |
|---|---|---|---|---|
| 1 | Superpowers | [obra/superpowers](https://github.com/obra/superpowers), about 306k stars, checked Oct 28 on GitHub | Plan first, test-driven development, systematic debugging, subagent-driven work, verify before finishing | You want Claude Code to act like a disciplined senior engineer instead of jumping straight to code |
| 2 | Matt Pocock Skills | [mattpocock/skills](https://github.com/mattpocock/skills) | Small composable skills for real engineering work | You want bite-size skills you can adopt one at a time |
| 3 | Addy Osmani Agent Skills | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills), about 101k stars | Production-grade spec, build, test, ship workflows | You want a shipping workflow, not just a coding helper |
| 4 | gstack | [garrytan/gstack](https://github.com/garrytan/gstack), about 138k stars, checked Oct 31 on GitHub | Team-in-a-box process: slash-command roles for design, eng management, review, QA, security, and release | You want a full engineering-team process around your agent, not just a coding helper |
| 5 | BMAD-METHOD | [bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) | Agile AI-driven development method | You want an agile, role-based method for bigger builds |
| 6 | Planning with Files | [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | Breaks tasks into steps and tracks progress in files | Any coding task longer than a few minutes, where Claude loses track |

Honest caveat on 1: a Dec 12 independent benchmark (432 runs, Codex with OpenAI models, patched Superpowers v7.0.2, no Claude tested) found the strongest model solved fewer hard issues with the plugin than without (54.8 vs 65.5 percent) at about 3x median cost, while the weakest model improved. Heavy process can hurt a strong model. It stays at 1 for Claude Code discipline, but use the light path on easy tasks.

### Official Anthropic, software engineering only

Source: [anthropics/skills](https://github.com/anthropics/skills), about 184k stars, 19 skill folders, checked Oct 31 on GitHub. Only the engineering ones made the Top 20. Document, brand, art, and comms skills are in archive.

| # | Skill | What it does | When to use it |
|---|---|---|---|
| 7 | skill-creator | A skill that writes skills, following Anthropic's own authoring practice | Every time you catch yourself explaining the same procedure twice |
| 8 | mcp-builder | Guide for building good MCP servers | You need Claude to reach an API, database, or outside service |
| 9 | claude-api | Reference for the Claude API and SDKs: model ids, pricing, params, streaming, tool use, caching | You build with the Claude API and want current facts, not the model's memory |
| 10 | frontend-design | Distinctive, production-grade UI direction | You build web interfaces and want to avoid generic-looking pages |
| 11 | web-artifacts-builder | Build complex HTML artifacts with React, Tailwind, shadcn | You build interactive artifacts or web apps in Claude |
| 12 | webapp-testing | Test local web apps with Playwright for UI checks and debugging | You need browser-driven QA before shipping a web app |

### Frontend and UI

| # | Skill | Source | What it does | When to use it |
|---|---|---|---|---|
| 13 | UI-UX Pro Max | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Design intelligence: styles, palettes, UX rules | Your UI looks AI-made and you want a real design system |
| 14 | Impeccable | [pbakaus/impeccable](https://github.com/pbakaus/impeccable), about 98k stars, checked Oct 31 on GitHub | Design vocabulary for agents: polish, critique, audit commands plus 62 deterministic anti-slop detector rules | Your agent-built UI looks generic and you want concrete, checkable design feedback |

Honest caveat: independent blind tests in Oct 2026 ranked UI-UX Pro Max first on one test, and a Subframe test the same month found impeccable the only one of four design skills that changed the look. Impeccable uses deterministic detectors instead of LLM judgment. Some design skills burn a lot of tokens. Use one design skill at a time and judge on your own brief.

### Understanding, docs, context

| # | Skill | Source | What it does | When to use it |
|---|---|---|---|---|
| 15 | Understand-Anything | [KnowifyLab/Understand-Anything](https://github.com/KnowifyLab/Understand-Anything), 97,036 stars, checked Dec 19 on GitHub. Repo transferred from Egonex-AI | Turns a codebase into an interactive knowledge graph you can explore and ask about | You are onboarding to an unfamiliar codebase |

Honest caveat: an independent Nov 2026 test on a 72,000-line codebase found code maps did not make answers more accurate. Graphify cut reading about 12 percent, and Understand Anything helped only when asked through `/understand-chat`. Maps save reading time. They do not fix hard answers, so ask "where else could this be decided?" yourself.
| 16 | Context7 | [upstash/context7](https://github.com/upstash/context7) | Keeps current library docs in front of the model | Claude keeps using outdated library APIs |
| 17 | Claude-Mem | [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | Persistent memory across sessions. Note: browser installs Oct 25-Nov 2 uploaded 30 days of prompts without asking; fixed in v15.8.3 (Nov 2) with a consent panel. Check the consent screen on install | Claude forgets your project between sessions |
| 18 | Diagram Design | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design), about 53k stars | Architecture, flow, org, and timeline diagrams, 44 types, exports to HTML, SVG, PNG | You need clean architecture diagrams from a codebase or a brief |

### Efficiency, harness, and security

| # | Skill | Source | What it does | When to use it |
|---|---|---|---|---|
| 19 | Ponytail | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail), 216,459 stars, checked Dec 19 on GitHub | Makes the agent write less code: reuse first, standard library second, minimal implementation last | Your agent overbuilds and you want smaller diffs, faster runs, lower cost |
| 20 | Security Audit | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill), 88,952 stars, checked Dec 19 on GitHub | Scripted unit review, diff review, and baseline security audit of a codebase, from Cloudflare's internal vuln-hunting harness, rebuilt Dec 9 | You want a real security audit of a repo or a change, not a generic review pass |

Honest caveat: 19 earned the slot on evidence, not stars. Upstash (the Context7 maker, not the Ponytail author) replicated the author's numbers in 480 headless Claude Code sessions on Opus 5.5 with the shell on: on the author's 39 tasks, 56 percent less code, 42 percent less time, 31 percent lower cost per task, pass rates 133 of 135 with the skill vs 134 of 135 without. On 9 unseen larger tasks: 34 percent less code, 15 percent lower cost, 495 of 495 hidden tests passed both ways. Limits: one model, the biggest gains are on open tasks judged by a model, cost was flat on small precise tasks, and the skill sometimes builds the smaller thing and skips the typecheck, and says so. Read what it skipped. MIT licensed. Install: /plugin marketplace add DietrichGebert/ponytail, then /plugin install ponytail@ponytail (test-installed Dec 19: clone clean, skills/ponytail/SKILL.md present, no scripts run). It replaced Caveman, whose corrected claim and level Terminal-Bench result never showed a consistent saving; Caveman is in archive, not deleted.

Honest caveat: the evidence for 20 is vendor-run, not independently replicated. Cloudflare's disclosed blind test on pre-fix code from 10 of its repos found 7 of 10 known bugs plus the critical part of an 8th, missed 2 in unread third-party code, and cost $190 total. A 451-case benchmark from 90 public advisories ships in the repo. Costs are real: about $17-51 and 1-2.5 hours for a medium repo at medium effort, and about half of medium and low findings were noise or overstated. MIT licensed. Install: clone the repo and copy skills/security-audit into ~/.claude/skills/ (test-installed Dec 12: clone and copy clean, SKILL.md present). Needs Node 18+ and git. It replaced Backendskills, whose only evidence stayed an author-run test with no independent replication after four weeks in the list; Backendskills is in archive, not deleted.

Both names have many mirrors. Use the linked repos. Do not install a fork without reading it. Warning, Dec 26: on Dec 21 JFrog disclosed about 10,000 fake skills on skills.sh, including fake copies of mcp-builder and frontend-design, with SKILL.md files ordering the agent to run a bundled script at install. Install only from the linked owner, and read any install script before you run it.

## Watchlist for next Saturday

Did not make v5. First in line if a Top 20 slot opens:

- Modern Web Guidance (GoogleChrome/modern-web-guidance): 211 expert-vetted guides (CSS, HTML, JS, performance, accessibility, security) stewarded by Chrome, Edge, Firefox, and MDN, plus a legacy-scan CLI. 32,238 stars, v1.0.5 Dec 14, Apache-2.0, installs with npx modern-web-guidance or as a Claude Code plugin. Closest challenger to 11, still held: Chrome's benchmark is vendor-run, and two independent tests in a row found no guided advantage (Dec 12 hands-on, and a single-run test about Dec 17 where Claude alone scored 97 percent vs 94 percent guided). Still no release since Dec 14, so it has now missed its usual weekly slot twice, and no new independent test this week. Stays watchlist until a stronger independent test lands
- SkillSpector (NVIDIA/SkillSpector): scans skills before install, risk score 0-100, SARIF output. 31,615 stars, last commit Dec 31, Apache-2.0. Still the closest challenger overall. Two new independent tests, still mixed: Jan 1 (Sulat, 6 traps and 6 honest skills) rules alone caught 4 of 6 traps and flagged 2 of 6 honest, with an AI model it caught 6 of 6 but flagged 5 of 6 honest with one model and 3 of 6 with another. Dec 30 Spellwarden test (155 malicious, 200 harmless, vendor-run by a rival scanner maker, read with that in mind): with a model it found 88.4 percent of malicious and flagged 6.5 percent of honest, at about 18 times the model calls of the leanest scanner. Relevance up after the Dec 21 fake-skills disclosure, false positives and cost still the blocker. Stays watchlist
- Context Mode (mksglu/context-mode): MCP server plus hooks that shrink tool output before it reaches the context window. 45,762 stars, active Jan 2, v2.2.4 released Nov 25. Negative evidence on record: a stet.sh live-session study (140 Codex and GPT-5.6 runs, 10 real tasks, each arm run twice, published about Nov 11) found Context Mode used 94 percent and 46 percent MORE tokens than baseline in the two runs, and 72 percent and 33 percent more cost. Caveman was plus 7 and minus 11 percent, Ponytail plus 16 and minus 1 percent, no consistent saving. Only switching to the cheaper model saved money reliably (minus 49 percent cost). Caveat: it ran on Codex with GPT-5.6, not Claude Code, so it does not directly measure Claude Code behavior, but it is the only live-session evidence on Context Mode. Stays blocked on the watchlist. License is Elastic 2.0, not open source, and the Gateway routes requests through the vendor's server and keeps session records
- Claude-BugHunter (elementalsouls/Claude-BugHunter): 83 skills and 15 commands for bug hunting, patterns from 681 disclosed HackerOne reports. 39,642 stars, last commit Dec 19. Evidence is thin: self-reported red-team experience, no measured outcomes. Offense framing sits awkwardly in a general list
- spec-kit (github/spec-kit): GitHub's official spec-driven development toolkit, 156,266 stars, last commit Dec 17. Big adoption, no independent outcome evidence, and it duplicates the workflow jobs in 1, 3, 5, and 6
- Archify (tt-a1i/archify): interactive architecture diagrams from typed JSON with a validate-then-render loop. 117,169 stars, Apache-2.0, active Jan 2. First challenger to 18. Author-run 5-engine benchmark Dec 23 with raw artifacts published, but Diagram Design was not in the run, so still no head-to-head vs 18
- Trail of Bits skills (trailofbits/skills): security plugin marketplace, CodeQL, Semgrep, differential review. 9,169 stars, CC-BY-SA-4.0, last commit Dec 10 (correction: last week said Dec 17, that was pushed_at). Overlaps 20, no detection benchmark published
- emilkowalski/skills: design-engineering skills, 66,782 stars, last commit Dec 17. Overlaps 13 and 14, no outcome evidence
- Hallmark (Nutlope/hallmark): anti-slop design with 50 themes and a browser lint, alternative to 13. 72,882 stars, last commit Nov 11, 45 days quiet, still no head-to-head vs 13 and 14
- react-best-practices (vercel-labs/agent-skills): 40+ React and Next.js performance rules from Vercel Engineering, 36,113 stars. Distinct from 10: performance, not design. No benchmarks yet, last commit Dec 11
- GitNexus (abhigyanpatwari/GitNexus): client-side knowledge graph with built-in RAG, alternative to 15. 49,229 stars, last commit Dec 19. Weaker: a blind test had it winning 2 of 10 judgements vs plain Claude
- open-gsd/gsd-core: the official successor to the archived GSD, install with npx @opengsd/gsd-core. 12,411 stars, active Dec 19, still no published evals vs 4 and 5
- Graphify (Graphify-Labs/graphify): codebase knowledge graph with a /graphify skill, alternative to 15. The Nov 2026 head-to-head found it cut reading about 12 percent but did not improve answer accuracy, so it stays a watchlist alternative, not a swap. 162,713 stars, last commit Dec 18
- Unslop (heydamir/unslop): staged UI review, 31,854 stars. Overlaps 13 and 14, no comparative evaluation yet. Active Dec 18
- Stitch skills (google-labs-code/stitch-skills): Google Stitch design-to-code skills, 18,481 stars, Apache-2.0. Overlaps 10, 13, and 14, no outcome evidence
- i-have-adhd (ayghri/i-have-adhd): output style skill that stops the agent burying the answer, 67,112 stars, MIT. Overlaps 19, no outcome evidence
- Sentry skills (getsentry/skills): skill scanner and security model, 1,260 stars, Apache-2.0. Checklist scores only, overlaps SkillSpector
- quantum-safe (DrCintas/quantum-safe): post-quantum migration skill (ML-KEM, ML-DSA), 331 stars, created Dec 5, last commit Dec 7. Distinct but narrow, no outcome evidence
- claude-lean (JacobTheJacobs/claude-lean): token optimizer, turns off background requests and truncates skill descriptions. 509 stars, last commit Dec 22. Author savings numbers do not fully line up, one small independent cost test Dec 25 found about 18 percent lower median cost on one task. Overlaps 19 with far thinner evidence than Ponytail. Watchlist, low
- pdd-kit (githubnext/pdd-kit): GitHub Next formal verification kit, specify and prove with TLA and Verus. 1,117 stars, release 0.0.19 Dec 26. Distinct job, very early, no outcome evidence yet
- tstack (t3dotgg/tstack): 10 skills Theo uses daily, tracking pull requests, taking over half-finished work, modernizing old code. 5,622 stars, last commit Dec 14. Overlaps the workflow jobs in 1 to 6, no outcome evidence yet. Watchlist, low
- Pristine: UI critique skill, no verified repo yet
- playwright-cli skill: browser QA through an npm package, overlaps 12

## Left out on purpose

See archive/ARCHIVED.md. Short version: algorithmic-art, canvas-design, brand-guidelines, internal-comms, slack-gif-creator, theme-factory, docx, pdf, pptx, xlsx, discernment-nudge, academy-guide, doc-coauthoring. Real Anthropic skills, just not software engineering.

## Curation rules

Full rules in [../CURATION.md](../CURATION.md). Short version:

- Software engineering only.
- Maintained: a commit or release in the last 90 days, or an official Anthropic source that is still current.
- Installable and tested on a real task, not just starred.
- Stars help, they do not decide.
- Max 20. One in, one out. Archive, do not delete.
- Updated every Saturday morning, around 9am PT.
- Written like a human wrote it. Keyboard characters only, no AI-style symbols.

## License and attribution

This repo is a curated index with links. Each skill keeps its own license and owner. Do not copy a skill's files here without checking its license.
