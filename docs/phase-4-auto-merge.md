# Phase 4: auto-merge for low-risk PRs (design, not implemented)

Status: **proposal**. Nothing in this repository merges today. Turn this on per
repository only after the factory has a track record there (suggested: 20+
factory PRs merged with no reverts).

## Goal
Let the factory merge a small class of pull requests without waiting for a human,
while every other PR still needs a human approval.

## Eligibility (all must hold)
1. PR carries the `factory` label and was opened by `claude[bot]`.
2. A human added the `factory:auto-merge-ok` label **to the issue** before work
   started (opt-in per ticket, never inferred by the agent).
3. Diff touches only paths in an allowlist, e.g. `docs/**`, `**/*.md`,
   `tests/**`, dependency patch bumps; and nothing in a denylist
   (`.github/**`, `infra/**`, migrations, lockfile majors, auth code).
4. Size limits: ≤ 200 changed lines, ≤ 10 files.
5. All required status checks green.
6. Factory reviewer verdict is `LGTM` with risk `low`, emitted as structured output
   (`--json-schema`) rather than parsed from comment text.

## Mechanism
- New reusable workflow `factory-automerge.yml`, triggered by `check_suite`/`workflow_run`
  completion and by the reviewer finishing.
- Rules 1-5 are checked by **deterministic shell steps** (`gh pr view --json files,labels,author`),
  not by the model. The model only contributes rule 6.
- If eligible, a dedicated GitHub App (not `claude[bot]`, so author ≠ approver)
  submits an approving review and enables GitHub auto-merge (`squash`).
  The branch ruleset stays as is; the App is just a second, narrowly scoped approver.
  Optionally list that App in CODEOWNERS only for the allowlisted paths.
- Anything not eligible: post "needs human review" and stop.

## Safety
- Kill switch: repository variable `FACTORY_AUTOMERGE=off` short-circuits the job.
- Every auto-merged PR gets the `factory:auto-merged` label for weekly audit.
- Revert budget: if an auto-merged PR is reverted, the workflow disables itself
  (sets the kill switch) and opens an issue.
