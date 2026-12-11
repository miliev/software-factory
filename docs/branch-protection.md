# Requiring human approval

The factory never merges: every workflow denies `gh pr merge`, `gh pr review` and
`gh api`, and the prompts forbid merging. That is a guardrail, not a guarantee.
The guarantee comes from GitHub: protect the default branch so that **no pull
request can merge without an approving review from a human**.

Note: on a **private** repository owned by a personal account, branch protection
and rulesets need GitHub Pro (or a Team/Enterprise organization). Public
repositories get them for free.

## Option A: ruleset (recommended)

Settings → Rules → Rulesets → New ruleset → New branch ruleset

- Name: `protect-default`, Enforcement status: **Active**
- Bypass list: leave empty (add yourself only if you accept merging without review)
- Target branches: **Include default branch**
- Rules:
  - ✅ Restrict deletions
  - ✅ Block force pushes
  - ✅ Require a pull request before merging
    - Required approvals: **1**
    - ✅ Dismiss stale pull request approvals when new commits are pushed
    - ✅ Require approval of the most recent reviewable push
    - ✅ Require conversation resolution before merging
  - ✅ Require status checks to pass (add your CI job, once it has run once)

Or from the command line (replace OWNER/REPO):

```bash
gh api -X POST repos/OWNER/REPO/rulesets --input - <<'JSON'
{
  "name": "protect-default",
  "target": "branch",
  "enforcement": "active",
  "conditions": { "ref_name": { "include": ["~DEFAULT_BRANCH"], "exclude": [] } },
  "rules": [
    { "type": "deletion" },
    { "type": "non_fast_forward" },
    { "type": "pull_request", "parameters": {
        "required_approving_review_count": 1,
        "dismiss_stale_reviews_on_push": true,
        "require_code_owner_review": false,
        "require_last_push_approval": true,
        "required_review_thread_resolution": true } }
  ]
}
JSON
```

## Why this is enough

- Factory PRs are authored by `claude[bot]`. The approval must come from someone else,
  and the reviewer workflow is not allowed to submit reviews at all.
- "Require approval of the most recent reviewable push" means a follow-up commit
  from `@claude` after your approval needs a fresh approval.
- Optional: add a `CODEOWNERS` file and tick "Require review from Code Owners" to
  name exactly who may approve.

## Phase 4 hook

Auto-merge for low-risk PRs (see [phase-4-auto-merge.md](phase-4-auto-merge.md))
keeps this ruleset. It adds a narrowly scoped approver instead of removing the rule.
