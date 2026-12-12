# CLAUDE.md

<!-- Copy to the root of the target repository and fill in every section.
     The factory's planner, implementer and reviewer all read this file.
     Keep it short: commands and rules, not a tour of the codebase. -->

## Project
One or two sentences on what this repository is and who uses it.

## Commands
The implementer runs these before opening a pull request. They must work on a fresh
ubuntu-latest runner after the factory's `setup_script`.

- Install: `npm ci`
- Test: `npm test`
- Lint: `npm run lint`
- Build / type check: `npm run build`

## Layout
- `src/` application code
- `tests/` tests, mirroring `src/`

## Conventions
- Language / framework versions, formatting, naming.
- How errors are handled and logged.
- Every behaviour change ships with a test.

## Boundaries
Things the factory must not do without a human asking explicitly in the issue:
- Change public APIs, database schemas or migrations.
- Add new runtime dependencies.
- Touch `infra/`, `.github/`, secrets or deployment config.

## Pull requests
- One concern per PR, ideally under 400 changed lines.
- Body: `Closes #<issue>`, summary, how it was tested, risks.
