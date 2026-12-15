# TODO

Agent task tracking for this repo. One entry per line:

```markdown
- [ ] **Title** `[role]` - one sentence saying what the work is. (origin)
```

`[role]` is one of `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. Sub-items and findings go in indented bullets beneath an entry. The PR that finishes an entry deletes it; git history is the record of what shipped.

GitHub Issues are the surface for external contributors. Human-facing work lives in Asana.

A finding from a port running the corpus goes straight to a PR where `CODECS.md` already decides the fix, and that PR body is the record. Where it needs a call the document does not make, it goes here first as `[needs-triage]` and waits.

- [ ] **Corpus for compact-encoding: CODECS.md, fixtures, and a rule-coverage gate** `[ready-for-agent]` - the umbrella: a specification a port can be built from, fixtures generated from the pinned reference, and a build that fails when a rule has no fixture. (was #1)
  - [ ] the 1.0.0 gate is met: every family has a passing run recorded under `test/agents/`
- [ ] **Run the corpus against every implementation** `[ready-for-human]` - each port runs the corpus fixtures in a harness in its own language and declares the capabilities it does not support. (was #19)
- [ ] **The example report in the contract drifts** `[ready-for-agent]` - the JSON block in CONFORMANCE.md is hand-maintained output of `npm run conformance -- --json`, so its version and counts go stale silently; a test could hold it to the real report. (review of #213)
- [ ] **Trim the answers CODECS.md quotes** `[needs-triage]` - 65 of 233 answers appear verbatim in the document (`npm run quoted`), and a finish run that matches one proves transcription, not derivation; cutting them strengthens the finish test but changes the text a family's run certified, so each family needs a fresh run. (review of compact-encoding-swift#31)
  - CODECS.md stays the normative document rather than the fixtures, so that a finish run still has something to derive from; simplifying it means cutting what drifts (#229) and, here, what duplicates an answer, not moving rules into fixtures.
  - floats first: 23 of its 34 answers are quoted.
