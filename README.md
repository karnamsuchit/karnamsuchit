<p align="center">
  <img src="assets/banner.svg" alt="Suchit Karnam: Software Engineer, AI-native" width="100%">
</p>

# Software Engineer, AI-native: tested software built with AI agent teams

I ship software with AI agent teams, and I engineer the guardrails (specs, review gates, tests) that keep their output correct.

| 1,215 | ~1,150 | 13 | 8 |
|:---:|:---:|:---:|:---:|
| pytest tests (Lekka) | Vitest cases (pocket-planet-pets) | Playwright tests (pocket-planet-pets) | agents in one team (pocket-planet-pets) |

## How I work

**spec → agents build test-first → review gate → tests.** I write the specs and gates; agents write the code.

```mermaid
flowchart LR
    A["Spec"] --> B["Agents build test-first"]
    B --> C["Review gate"]
    C --> D["Tests"]
```

## Featured work

| Project | What it is | Stack | Status |
|---|---|---|---|
| **pocket-planet-pets** | A browser game. I designed its 8-agent team and a pre-commit hook that hashes the staged diff and blocks commits no reviewer agent approved. ~1,150 Vitest cases, 13 Playwright tests. | TypeScript, three.js | In progress |
| **Lekka** | A Kannada-first app for home food businesses: money in integer paise, per-user query scoping. I directed a 6-agent team. 1,215 pytest tests. | Django, HTMX | In development, not deployed |
| **research-team** | A Claude Code plugin I specified: one slash command in, one cited report out; an 8-rule checker catches spec drift. | Claude Code plugin | - |
| **soc-web-platform** | 5 log formats in, ATT&CK-mapped alerts out. | FastAPI, React | - |
| **the-circle-writers-room** | A multi-agent writing pipeline: JSON continuity state, a fresh-context editor gate, human sign-off on premise and bible (later gates delegated and logged). | Multi-agent pipeline | - |

## AI features I've built

- **Retrieval prototype** for my co-authored IEEE paper ([INSPIRE 2025](https://ieeexplore.ieee.org/document/11300486/), third author): 1,124-article Karnataka monument corpus, `nomic-embed-text-v1` embeddings in FAISS, top-5 retrieval grounding Llama 3.2. Notebook prototype, no evals. Image identification was a teammate's.
- **LLM-as-judge:** a fresh-context editor agent scores drafts on an 8-dimension rubric (chapter 1: 3.875 → 4.375).

## Next up

<!-- CURRENTLY-BUILDING:START -->
- **KnowBridge v2** (planned; no spec yet): syllabus PDF in, cited MCQs out, evals in CI.
- **Monument Lens** (planned, after KnowBridge v2): photo in, cited landmark history out; tool-calling agent + MCP server, rebuilding the IEEE project.
<!-- CURRENTLY-BUILDING:END -->

## Stack

<img src="assets/stack.svg" alt="Python, TypeScript, Django, FastAPI, React, three.js, pytest, Vitest, Playwright, Git hooks, Claude Code (subagents, skills, plugins, hooks)" width="100%">

Day job: production support at an HR/payroll technology company.

[LinkedIn](https://www.linkedin.com/in/suchit-karnam/) · [suchitkarnam@gmail.com](mailto:suchitkarnam@gmail.com)
