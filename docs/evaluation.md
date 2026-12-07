# Evaluation boundary

s-stack contains skills, installation tooling, and deterministic package tests. [jstack-evals](https://github.com/JeremyPVTG/jstack-evals) owns task fixtures, grading, versioned suites, run receipts, and published behavioral results.

The evaluation repository pins an exact clean s-stack commit and records model, host, tools, budgets, and evaluation revision. Public development cases are hill-climb targets, not hidden tests. Release evidence must include separate held-out tasks and complete results, including regressions.

Current status (2026-11-21): package checks and installer tests pass. Behavioral results for s-research, s-build, s-review with s-deliver, s-scope, j-verify and jvault search are in the [jstack-evals results table](https://github.com/JeremyPVTG/jstack-evals#results). Native host discovery remains uncertified. No improvement is claimed beyond the recorded results.

Keep the repositories as sibling directories named s-stack and jstack-evals; from the latter, see PROTOCOL.md and docs/hill-climb.md. This is a repository relationship, not an installation dependency; using s-stack does not require its evaluation tooling.
