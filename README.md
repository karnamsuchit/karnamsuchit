Hi, I'm Suchit. I'm a software engineer in Bengaluru.

I build software with AI agent teams, and I engineer the guardrails (specs, review gates, tests) that keep their output correct.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/agent-dark.svg">
  <img src="assets/agent-light.svg" alt="A small pixel-art robot carries a change to a commit gate. A stamp says REFUSED, exit 1. It goes to get a review, comes back, and the stamp says APPROVED, exit 0." width="520">
</picture>

This page is a notebook. Each entry has a date and says what state the work is in. Public work comes first; private work follows and is not linked.

## Right now

<!-- CURRENTLY-BUILDING:START -->
2026-12-07: KnowBridge v2 (syllabus PDF in, cited MCQs out). Private, in progress, not deployed. Evals in CI are planned, not built. Next after it: Monument Lens (planned).
<!-- CURRENTLY-BUILDING:END -->

## Public: you can open these

### 2026-12-09 · pocket-planet-pets · playable preview is public, source is private

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/planet-dark.svg">
  <img src="assets/planet-light.svg" alt="A small pixel-art pet hops across the top of a tiny planet, blinks, turns around and hops back." width="520">
</picture>

**[Play the preview](https://karnamsuchit.github.io/pocket-planet-pets-play/)** (built output only, version 0.1.1). A 3D browser game for phone and desktop (TypeScript, three.js). It has about 1,200 Vitest cases and 17 Playwright tests. I designed the 8-agent team and the commit gate.

The gate is a pre-commit hook. It checks that the committed diff is the one that was reviewed. This is what it prints when nobody reviewed the diff:

```
--- hash:
19a3ad0847bbef83c024479887d7b2947c08e5b0
--- commit (no approval):
pre-commit: no ppp-reviewer approval for this exact staged diff.
  expected: .git/ppp-review/19a3ad0847bbef83c024479887d7b2947c08e5b0.md ending with the line 'VERDICT: APPROVED'
  run the ppp-reviewer agent on the staged changes, then commit again.
exit=1
```

<details>
<summary>Approved, then the diff changes</summary>

With a verdict file for that exact hash, the commit goes through:

```
[gate-demo 1fd734e] test
 1 file changed, 1 insertion(+)
 create mode 100644 scratch.txt
exit=0
```

After a soft reset, an edit to the staged file and a new commit, the hash is different and the commit is refused again:

```
new hash: 5dff945e14465434c6e2bd5918af306fd38f8c05
pre-commit: no ppp-reviewer approval for this exact staged diff.
  expected: .git/ppp-review/5dff945e14465434c6e2bd5918af306fd38f8c05.md ending with the line 'VERDICT: APPROVED'
  run the ppp-reviewer agent on the staged changes, then commit again.
exit=1
```

</details>

What I know is missing:

- The reviewer is an agent. The gate says which diff was reviewed. It does not say the review was right.
- Backup `wip/` branches skip the review and are never merged.
- The review files live in `.git/`, so the public history would show the rules but not each verdict.
- "CI" here is a local script. There is no hosted workflow yet.
- The 30 fps target has not been measured on a real phone.

### 2026-12-08 · research-team · public

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/research-dark.svg">
  <img src="assets/research-light.svg" alt="A small pixel-art robot tosses three source cards onto a report, then a CITED stamp lands on it." width="520">
</picture>

[research-team](https://github.com/karnamsuchit/research-team) is a Claude Code plugin I specified. One command produces a cited research report from a small team of agents. v0.1.0, MIT.

An 8-rule checker fails when any agent's model, tools or limits drift from the spec. It has 9 negative tests on deliberately broken copies.

What QA found:

- Live QA turned up 6 bugs. Four did not come back on a re-run. One was a Claude Code built-in that blocks subagents from writing `REPORT*.md`; it was traced into the Write tool's input validation.
- The checker reads frontmatter with awk, which is why it missed a YAML bug.
- One run overran a search cap (5 against 4). The caps are instructions, not enforced limits.

Cost, from one run on the current version (CLI estimate): `/brief` took about 211 seconds and cost $0.77.

Not done: QA covered phases 1 and 2. Three commands were run live (one on an earlier version). The other six are only checked statically.

### 2026-05-18 · soc-web-platform · public

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/soc-dark.svg">
  <img src="assets/soc-light.svg" alt="A small pixel-art shield catches falling log lines. One red line lands and an alert lamp flashes." width="520">
</picture>

[soc-web-platform](https://github.com/karnamsuchit/soc-web-platform) turns 5 log formats into ATT&CK-mapped alerts (FastAPI and React). I built it in May 2026, before my current job.

It has no automated tests. The "live" view replays three bundled sample datasets; it is not a real feed. The detection rule files document the rules, but the engine does not load them yet.

Planned: a rewrite of its README so it reads as a software project, and a fix for the upload size check.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/soc-plan-dark.svg">
  <img src="assets/soc-plan-light.svg" alt="A small pixel-art robot erases the old lines of a README sheet on a board, writes a new heading and new lines, and a green check appears." width="520">
</picture>

## Private work in progress (not linked)

### 2026-12-07 · KnowBridge v2 · private, in progress, not deployed

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/building-dark.svg">
  <img src="assets/building-light.svg" alt="A small pixel-art robot hammers red bricks onto a scaffold, one per swing, next to a PDF page. A quiz card appears and a WIP sign flips to OK." width="520">
</picture>

A syllabus PDF in, multiple-choice questions out, each with a source citation. A fresh repo, started on 2026-12-07, with no code reused from v1. Committed so far: the spec, the PDF ingest step and the LLM provider adapters.

Planned eval targets, not yet measured: faithfulness of at least 0.9, at least 95% of questions answerable from the source, at most 40% guessable.

Not done: evals in CI, a deploy.

### 2026-12-06 · Lekka · private, in development, not deployed

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/lekka-dark.svg">
  <img src="assets/lekka-light.svg" alt="A home cook at a small stall hands a paper bag to a customer and gets a coin back. A counter labelled PAISE ticks up by one." width="520">
</picture>

A Kannada-first web app for home food businesses, built for one-handed use on a phone (Django, HTMX). A personal project. I directed a 6-agent team.

On 2026-12-06, on a fresh clone of `main`, all 1,215 pytest tests passed in about 95 seconds. One test fails the build on any untranslated string.

What the reviews found:

- Phase 0 QA checked all 33 acceptance criteria and said "SHIP WITH KNOWN ISSUES", with 5 minor bugs.
- A persona review (an agent playing a fictional home-business owner) said the Kannada sounded like a textbook. It also flagged shared-phone safety and small tap targets. Two fix tasks came out of it.

Not done: some screens, a second owner review, a review by a native Kannada speaker, a deploy, and a hosted test workflow.

## Planning

### 2025-11 · Monument Lens · IEEE prototype done, rebuild planned

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/lens-dark.svg">
  <img src="assets/lens-light.svg" alt="A small pixel-art robot draws a camera, a dotted arrow and a monument on a board. It draws one roof line crooked, erases it and draws it again." width="520">
</picture>

Monument Lens is a planned rebuild (not started) of a monument project from my college team: a photo in, the landmark identified, a cited history out.

The original was a team project and a co-authored IEEE paper ([INSPIRE 2025](https://ieeexplore.ieee.org/document/11300486/), third author). My part was the retrieval side: a 1,124-article Karnataka monument corpus, `nomic-embed-text-v1` embeddings in FAISS, top-5 retrieval grounding Llama 3.2. It was a notebook prototype with no evals. Image identification was a teammate's.

The rebuild adds evals for identification accuracy and citation faithfulness. It starts after KnowBridge v2.

Not done: the rebuild, all of it. The prototype has no evals.

### 2026-11-30 · tripmesh · planning, docs only, private

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/trip-dark.svg">
  <img src="assets/trip-light.svg" alt="A small pixel-art robot pins four places on a hand-drawn map, joins them with a dotted line and sticks a TODO note on it." width="520">
</picture>

A group-trip app. So far I have written only documents: a PRD, the architecture, API contracts, a data model, a test strategy and 12 agent definitions. There is no application code; the service folders hold READMEs only.

## Earlier and paused

### 2026-12-04 · The Circle · private, paused at a human gate

A multi-agent pipeline in Claude Code that writes a serialized martial-arts webtoon, panel by panel. It has 5 human approval gates, and a fresh-context editor that never sees the writer's summary scores each draft. Chapters 0 and 1 are accepted; it is paused at gate 4 (voice lock).

Not done: automated tests. Quality control is the editor's rubric and the contradiction reports. Gates 3 to 5 were delegated to the main agent session on 2026-10-21, and that is logged.

### 2025-07 · Narrate.lang · private, paused prototype, rebuild planned

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/narrate-dark.svg">
  <img src="assets/narrate-light.svg" alt="A small pixel-art robot writes plain-English sentences on a board. Each turns into small code tokens. A debug line gets drawn and crossed out." width="520">
</picture>


A small interpreted language where each statement is a plain-English sentence, with a hand-written lexer, parser and interpreter in C++17 (about 600 lines, no parser generators). It runs variables, arithmetic, print and input, and reports a divide-by-zero error. `If ... Otherwise` works on a side branch only.

Not done: it is a prototype. Debug output is still on and the input file is hard-coded.

Planned rebuild: I plan to pick it up again and finish it properly: remove the debug output, read input properly instead of the hard-coded file, and bring the `If ... Otherwise` work over from the side branch. This is planned, not started.

### 2024 · KnowBridge v1 · private, superseded by v2

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/kb-rebuild-dark.svg">
  <img src="assets/kb-rebuild-light.svg" alt="A small pixel-art robot pushes an old wobbly quiz machine marked V1 off the edge, then pushes in a tidy new one marked V2." width="520">
</picture>


A teacher-side quiz generator (Django): OCR on uploaded documents and one LLM prompt to write the questions.

It is being rebuilt from scratch as KnowBridge v2 (a fresh repo, no code reused; see the entry above).

---

B.E. Computer Science, 2026. I work in production support at an HR/payroll technology company.

Python, TypeScript, Django, FastAPI, React, pytest, Vitest, Playwright, Claude Code.

[LinkedIn](https://www.linkedin.com/in/suchit-karnam/) · [suchitkarnam@gmail.com](mailto:suchitkarnam@gmail.com)
