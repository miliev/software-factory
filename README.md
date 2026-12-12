# software-factory

A minimal, reusable "software factory" for GitHub repositories, built on the
[Claude Code GitHub Action](https://github.com/anthropics/claude-code-action) (`v1`).

Label an issue `factory` and it gets planned, split if it is too big, implemented on a
branch, tested, opened as a pull request, and reviewed. **A human approves and merges
every pull request.** The factory never merges.

```
issue labeled "factory"
        │
        ▼
   ┌─────────┐  needs_info ──► comments questions on the issue, stops
   │ planner │  split ───────► creates sub-issues (labels the unblocked ones "factory")
   └────┬────┘                         └──► each sub-issue re-enters the pipeline
        │ implement
        ▼
 ┌─────────────┐
 │ implementer │  branch factory/…, code + tests, runs CLAUDE.md commands,
 └──────┬──────┘  opens PR "Closes #N" labeled "factory"
        ▼
  ┌──────────┐
  │ reviewer │  inline comments + one verdict comment (never approves)
  └────┬─────┘
       ▼
  human review ──► "@claude fix …" (assist) ──► new commits ──► reviewer again
       │
       ▼
  human approves + merges   (enforced by branch protection)
```

## What's in here

| Path | What it is |
|---|---|
| [`.github/workflows/factory-pipeline.yml`](.github/workflows/factory-pipeline.yml) | Reusable workflow: planner + implementer (prompts inline) |
| [`.github/workflows/factory-review.yml`](.github/workflows/factory-review.yml) | Reusable workflow: automated PR review |
| [`.github/workflows/factory-assist.yml`](.github/workflows/factory-assist.yml) | Reusable workflow: `@claude` follow-ups on PRs and issues |
| [`examples/.github/workflows/factory.yml`](examples/.github/workflows/factory.yml) | The caller workflow you copy into a target repo |
| [`templates/CLAUDE.md`](templates/CLAUDE.md) | Template for the target repo's `CLAUDE.md` (commands, conventions, boundaries) |
| [`docs/branch-protection.md`](docs/branch-protection.md) | How to require human approval on every PR |
| [`docs/phase-4-auto-merge.md`](docs/phase-4-auto-merge.md) | Future design: auto-merge for low-risk PRs (not implemented) |

## Onboarding a repository (about 10 minutes)

1. **Install the Claude GitHub App** on the target repository:
   <https://github.com/apps/claude>. (Or run `/install-github-app` from Claude Code in
   that repo, which also sets the secret.)
2. **Add a secret** in the target repo (Settings → Secrets and variables → Actions):
   - `ANTHROPIC_API_KEY` (from console.anthropic.com), **or**
   - `CLAUDE_CODE_OAUTH_TOKEN` (Pro/Max subscription, created with `claude setup-token`).
     If you use this one, change the `secrets:` blocks in the caller workflow to pass it instead.
3. **Create the label**:
   ```bash
   gh label create factory --color 5319E7 --description "Hand this issue to the software factory"
   ```
4. **Add the caller workflow**: copy
   [`examples/.github/workflows/factory.yml`](examples/.github/workflows/factory.yml) to
   `.github/workflows/factory.yml`, and set `setup_script` and `implementer_allowed_tools`
   for your stack (see below). Merge it to the default branch; the action only runs
   workflows that exist on the default branch.
5. **Add `CLAUDE.md`** at the repo root from [`templates/CLAUDE.md`](templates/CLAUDE.md).
   The test/lint/build commands in it are what the implementer runs before opening a PR.
6. **Protect the default branch** so every PR needs one human approval:
   [`docs/branch-protection.md`](docs/branch-protection.md).
7. **Smoke test**: open a small issue with clear acceptance criteria and add the `factory`
   label. Watch the Actions tab; within a few minutes you should see a progress comment on
   the issue and then a PR with a review comment.

### Stack examples for the caller

```yaml
# Node
with:
  setup_script: "npm ci"
  implementer_allowed_tools: "Bash(npm test:*),Bash(npm run lint:*),Bash(npm run build:*)"

# Python
with:
  setup_script: "pip install -e '.[dev]'"
  implementer_allowed_tools: "Bash(pytest:*),Bash(ruff:*)"
```

## Configuration

All inputs are optional.

**factory-pipeline.yml**: `label` (default `factory`), `model`, `base_branch`,
`setup_script`, `extra_instructions`, `implementer_allowed_tools`,
`auto_start_sub_issues` (default `true`), `allowed_bots` (default `claude[bot]`),
`planner_max_turns` (30), `implementer_max_turns` (120), `runs_on`.

**factory-review.yml**: `model`, `only_label` (e.g. `factory` to review only factory PRs;
default reviews every PR), `extra_instructions`, `allowed_bots`, `max_turns`, `runs_on`.

**factory-assist.yml**: `model`, `trigger_phrase` (default `@claude`), `setup_script`,
`allowed_tools`, `max_turns`, `runs_on`.

Pin the reusable workflows to a tag or commit SHA (`@v1`, `@<sha>`) once a release exists.
`@main` always runs the latest factory.

## How it works and why

- **Planner** runs the action with a prompt and `--json-schema`, so its decision
  (`implement` / `split` / `needs_info`) is a structured output the workflow branches on,
  not text to parse. It can only read code and manage issues.
- **Sub-issues** carry `Part of #N` and a hidden `<!-- factory:sub-issue -->` marker. The
  marker makes the next run skip the planner, so splitting never recurses. Only sub-issues
  with no `Blocked by` dependency are labeled; label the rest yourself when their blocker merges.
- **Implementer** runs in the action's tag mode on the labeled issue (`track_progress`),
  so it gets its own `factory/…` branch and a live progress comment, then opens the PR
  with `gh pr create`. Because the PR and the sub-issue labels are created with the
  Claude App's token (not `GITHUB_TOKEN`), they trigger your CI and the next factory stage.
- **Reviewer** posts inline comments and one verdict comment
  (`LGTM` / `minor issues` / `changes needed` + risk level). It cannot submit approvals.
- **Guardrails** (all three stages): `gh pr merge`, `gh pr review` and `gh api` are denied;
  force pushes are denied; the Claude App cannot edit `.github/workflows`. Branch protection
  is the real gate.

## Security notes

- Only people with write access can label issues or trigger `@claude`, so only they can
  start the factory. `claude[bot]` is allowed as an actor so the factory can chain itself.
- Issue and PR text reach the model. The prompts tell it to treat that text as data, but
  read issues from outside contributors before labeling them.
- The implementer runs in the action's auto permission mode (a safety review decides tool
  calls) so it can run your tests. Use `implementer_allowed_tools` to pre-approve the exact
  commands; see the action's [security docs](https://github.com/anthropics/claude-code-action/blob/main/docs/security.md).

## Known gaps / to verify on the pilot repo

- First end-to-end run on a real repo has not happened yet. Expect to tune prompts and turn limits.
- Calling the action from a **reusable** workflow in another repository is not covered by the
  action's docs. If the Claude App token exchange rejects it ("workflow validation"), the fallback
  is a small GitHub App of your own passed via the action's `github_token` input.
- Concurrent sub-issues can produce PRs that conflict; merge in order and ask `@claude` to update.

## Roadmap

- Phase 1-3 (this repo): implement from issue, split big issues, automated review, human approval.
- Phase 4: auto-merge for low-risk PRs, see [`docs/phase-4-auto-merge.md`](docs/phase-4-auto-merge.md).
