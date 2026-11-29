# Outcome check

Strict, offline supplied-evidence outcome checker. Read README.md and docs/contract.md
before behavior changes. Python 3.11+, stdlib runtime; uv manages the dev lock.

- Work on a feature branch; preserve unrelated changes.
- Write meaningful contract and negative tests before changing behavior.
- Use `just check` for product lint, tests and build. No workspace audit required.
- Runtime never calls a network, model, subprocess or agent executor.
- Unsigned supplied observations are not authenticated; signatures bind bytes only; action and outcome stay separate.
- Escape imported text in HTML; reject malformed input without dropping records.
- Preserve input/output identity checks, including existing hard links.
- Examples are synthetic, AI-assisted, non-client, CC0 data. No adoption claim.
- Do not edit the lock manually or expose secrets. Inference spending follows canonical policy.

## Publishing

Follow [AG-001](https://github.com/alawein/.github/blob/main/docs/system/agents.md#safety-floor) for each task.
See [Release readiness](docs/release.md) for release history and retry rules.
Report the observed results of release actions.
Never force-push, bypass a hook, or weaken branch protection. Preserve existing release tags and feature branches.

Exclude the entire Dependabot family: do not enable or modify its alerts,
security updates, version-update configuration, or PR automation. Use existing
report-only dependency audits instead. Credentials remain owner-entered and
managed through the established secret owner. Never print or commit them.

## Review guidelines

Apply [`REVIEW.md`](REVIEW.md) and the shared [reviewer policy](https://github.com/alawein/.github/blob/main/docs/system/reviewers.md). Kilo Code reviews automatically; CodeRabbit only where the owner allow-lists this repository; Bugbot, Codex, Claude and Copilot run only on a named owner request.
