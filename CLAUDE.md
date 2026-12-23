# marketplace-dev-admin-authenticated-resource

Backend svc 2 of 9. Admin tier, resource concern. Port 4024.

**Read parent first** — [`../../../CLAUDE.md`](https://github.com/Axiumine/fullstack-marketplace-blueprint/blob/main/CLAUDE.md)
Tier/concern split, port table, terminology, auth model live there. Not here.

| Need | File |
|---|---|
| what this svc is, its GraphQL surface, its traps | [`README.md`](./README.md) |
| hook internals, gate order, node selection, mutation-gate rationale | [`REPO.md`](./REPO.md) |
| anything cross-repo | parent `CLAUDE.md` |

## ⚠️ NEVER run the mutation gate by hand

`yarn test:mutation` is **CI-only** — `.github/workflows/gates.yml` runs it, no git hook does, never a check on
one file, never to confirm a survivor is fixed. The threshold stays 100 regardless. To reproduce a survivor,
apply the mutant by hand in the source and run `yarn test` instead — seconds, and it names the tests that
should have failed. Full rationale: [`REPO.md`](./REPO.md).

## Rules

- **Never commit on `main`.** Branch first: `git switch -c <type>/<slug>`. Merge = user decision alone.
- Merged → delete branch: `git branch -d <slug>`. `-d` only. `-D` never.
- **Push-on-request:** no `git push` unless the user asked for it in that message.
- **Never lower a coverage or mutation threshold, and never remove a gate.** Threshold miss → write the
  missing test. Bypasses (`--no-verify`) are gate removals: use only when the user says so.
- Two spaces, not tabs. prettier enforces it (`useTabs: false`, `tabWidth: 2`); no eslint `indent` rule is in force (ADR-058).
- English only — identifiers, comments, fixtures. No exception.
- `osv-scanner.toml` ignores GHSA-vfj7-8cjw-p6xm (braces <= 3.0.3, dev toolchain only) until 2027-01-15 under ADR-057. The entry expires on purpose, so the Scorecard Vulnerabilities check fails again on that date and the failure is the review. Delete the entry as soon as a patched braces exists.
- Domain query/mutation → **resource** svc. Token lifecycle → **authorization** svc.

## Gates

commit → main-branch and secret guards, eslint + prettier on the staged files, `yarn typecheck`. push →
`yarn typecheck`. CI (`gates.yml`) → semgrep, trivy, lint, types, coverage, mutation; Qodana on a `v*` tag. Why:
[`REPO.md`](./REPO.md).
