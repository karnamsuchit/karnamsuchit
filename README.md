# Software Engineer, AI-native: tested software built with AI agent teams

I ship software with AI agent teams, and I engineer the guardrails (specs, review gates, tests) that keep their output correct.

**How I work:** spec → agents build test-first → review gate → tests. I write the specs and gates; agents write the code.

## Featured work

- **pocket-planet-pets** (in progress): a TypeScript/three.js browser game. I designed its 8-agent team and a pre-commit hook that hashes the staged diff and blocks commits no reviewer agent approved. ~1,150 Vitest cases, 13 Playwright tests.
- **Lekka** (in development, not deployed): a Kannada-first Django + HTMX app for home food businesses: money in integer paise, per-user query scoping. I directed a 6-agent team. 1,215 pytest tests.
- **research-team**: a Claude Code plugin I specified: one slash command in, one cited report out; an 8-rule checker catches spec drift.
- **soc-web-platform**: FastAPI + React: 5 log formats in, ATT&CK-mapped alerts out.
- **the-circle-writers-room**: a multi-agent writing pipeline: JSON continuity state, a fresh-context editor gate, human sign-off on premise and bible (later gates delegated and logged).

## AI features I've built

- **Retrieval prototype** for my co-authored IEEE paper ([INSPIRE 2025](https://ieeexplore.ieee.org/document/11300486/), third author): 1,124-article Karnataka monument corpus, `nomic-embed-text-v1` embeddings in FAISS, top-5 retrieval grounding Llama 3.2. Notebook prototype, no evals. Image identification was a teammate's.
- **LLM-as-judge:** a fresh-context editor agent scores drafts on an 8-dimension rubric (chapter 1: 3.875 → 4.375).

## Next up

<!-- CURRENTLY-BUILDING:START -->
- **KnowBridge v2** (planned; no spec yet): syllabus PDF in, cited MCQs out, evals in CI.
- **Monument Lens** (planned, after KnowBridge v2): photo in, cited landmark history out; tool-calling agent + MCP server, rebuilding the IEEE project.
<!-- CURRENTLY-BUILDING:END -->

## Stack

Python · TypeScript · Django · FastAPI · React · three.js · pytest · Vitest · Playwright · Git hooks · Claude Code (subagents, skills, plugins, hooks)

Day job: production support at an HR/payroll technology company.

[LinkedIn](https://www.linkedin.com/in/suchit-karnam/) · [suchitkarnam@gmail.com](mailto:suchitkarnam@gmail.com)
