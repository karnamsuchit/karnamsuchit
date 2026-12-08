<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Suchit Karnam, Software Engineer, AI-native. Built with Claude Code agent teams." width="100%">
</picture>

I build software with Claude Code agent teams, and I write the specs, review gates and tests that decide what gets merged.

Bengaluru. B.E. Computer Science, 2026. Production support at an HR/payroll technology company.

## The commit gate

In pocket-planet-pets, a pre-commit hook hashes the exact staged diff. A reviewer agent has to write a verdict file named for that hash, and the file must end with `VERDICT: APPROVED`. Change one staged byte and the hash changes, so the old approval no longer matches and the diff needs a new review. The reviewer is an agent, so the gate proves that the committed diff is the one that was reviewed.

This is what the hook prints when nobody reviewed the diff:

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

## Projects

research-team is public. Lekka and pocket-planet-pets are private while I clean them up for release.

**Lekka**  
A Kannada-first web app for home food businesses, built for one-handed use on a phone. 1,215 pytest tests. I directed a 6-agent team.  
Django, HTMX. In development, not deployed.

**pocket-planet-pets**  
A 3D browser game for phone and desktop. I designed the 8-agent team and the commit gate above. About 1,150 Vitest cases and 13 Playwright tests.  
TypeScript, three.js. In progress.

**[research-team](https://github.com/karnamsuchit/research-team)**  
A Claude Code plugin I specified. An 8-rule checker fails when any agent's configuration drifts from the spec.  
Claude Code plugin. v0.1.0, MIT.

Also built: soc-web-platform (FastAPI and React, turns 5 log formats into ATT&CK-mapped alerts) and the-circle-writers-room (a multi-agent writing pipeline with a fresh-context editor gate).

## Earlier LLM work

- Retrieval prototype for a co-authored IEEE paper ([INSPIRE 2025](https://ieeexplore.ieee.org/document/11300486/), third author). A 1,124-article Karnataka monument corpus, `nomic-embed-text-v1` embeddings in FAISS, top-5 retrieval grounding Llama 3.2. Notebook prototype, no evals. Image identification was a teammate's.

## Next

<!-- CURRENTLY-BUILDING:START -->
Planned: KnowBridge v2 (syllabus PDF in, cited MCQs out, evals in CI) and Monument Lens.
<!-- CURRENTLY-BUILDING:END -->

## Tools

**Languages** Python, TypeScript, Bash. **Web** Django, HTMX, FastAPI, React, three.js. **Testing** pytest, Vitest, Playwright, JSON Schema validation, git hooks. **Agent tooling** Claude Code (subagents, skills, plugins, hooks).

[LinkedIn](https://www.linkedin.com/in/suchit-karnam/) · [suchitkarnam@gmail.com](mailto:suchitkarnam@gmail.com)
