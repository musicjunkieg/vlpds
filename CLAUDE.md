# vlpds

> Created from `Work-Right/project-template` on 2026-12-17

<!--
  This file gives Claude Code context for THIS project AND carries the
  cross-project conventions that used to live in ~/.claude/CLAUDE.md.

  Why the duplication: claude.ai cloud sessions read this file from the
  repo at session start, but they DO NOT read your local ~/.claude/CLAUDE.md.
  So anything the cloud session needs to know — workflow norms, deploy
  target, GitHub org — has to live in the repo. Local Mac mini sessions
  read both this file and ~/.claude/CLAUDE.md; the local file keeps
  machine-specific stuff (Safehouse sandbox, M-series hardware, installed
  toolchain inventory). This file owns the portable parts.

  Sections below are scaffolds — delete the ones that don't apply,
  expand the ones that do.
-->

## Cross-project conventions

These hold across every project Bryan owns. Cloud sessions need them in-repo;
local sessions get them from both here and `~/.claude/CLAUDE.md`.

- **Architect / implementer split.** Bryan describes *what* and *why*. You
  figure out *how* and execute. When you hit an ambiguous decision, make the
  call and document it — don't block.
- **Commits.** Conventional commits. `feat:`, `fix:`, `chore:`, `docs:`,
  `refactor:`, `test:`, `perf:`, `style:`. Commit frequently. Push to a
  branch, not main.
- **PRs.** All work goes through PRs — direct commits and pushes to main
  are blocked.
- **Review before the PR.** When the work on a branch is done, run
  `/code-review <branch>` on that branch and fix what it finds before
  opening the PR. Say in the PR body that it ran and what you changed.
- **AI review is PR-Agent, not CodeRabbit.** CodeRabbit is gone: don't
  wait for it, `@coderabbitai` it, or treat old CodeRabbit comments as
  current. The `AI review` workflows (`.github/workflows/review-*.yml`)
  run PR-Agent on Claude, which posts one review comment per PR and
  updates it on each non-bot push. Draft PRs are skipped: the first
  review runs when the PR is marked ready. Dependabot PRs are skipped
  too (they run without the API key); comment `/review` to review one.
  A PR comment starting with
  `/` (`/review`, `/describe`, `/improve`) re-runs it on demand, but only
  from someone with write access and only on a same-repo branch, not a
  fork. Its findings are input, not orders: check each one before
  changing code.
- **Deploy.** Railway unless stated otherwise. Frontend is SvelteKit unless
  stated otherwise.
- **GitHub org.** `musicjunkieg`.
- **Issue tracking: Jira project `VLPDS`** on `makeworkbetter.atlassian.net`, through
  the Atlassian MCP. Jira is the only tracker. Before starting work, find the
  item (JQL) or create one. Put its key in the branch name and the PR title
  (`VLPDS-123: …`); the `Jira key` CI check fails a PR whose title has
  none (promotion PRs `staging` → `main` and bot PRs are exempt). Move the
  item to *In Progress* when you start. Before you stop, add a comment
  starting `Handoff:` saying where things stand and what's next. When
  resuming an item, read its latest `Handoff:` comment first. Cloud sessions
  use Jira the same way.
- **Decisions: deciduous.** Decisions via `deciduous nodes`. The
  database lives in `.deciduous/deciduous.db` (gitignored; the pre-commit
  hook backs it up to R2 — ADR 0002). `scripts/restore-dbs.sh` restores a
  fresh clone from the **last successful** R2 upload — the backup step is
  non-blocking, so a failed or unconfigured upload means recovery is stale
  or unavailable; heed the hook's backup warnings. Every upload also keeps
  a dated copy (`restore-dbs.sh --list`, then `--from STAMP`), and the hook
  refuses to upload a DB with under half the last backup's rows — a 🛑
  there usually means the live DB was destroyed and recreated empty:
  restore, don't commit around it. Only for an intended shrink:
  `BACKUP_ALLOW_SHRINK=1 git commit …`.
- **Git guardrails** are Claude Code permissions (`permissions.deny` in
  `.claude/settings.json`): rebase, reset, cherry-pick, tag, branch
  delete/rename, clean, am, apply, `checkout .`, `restore .`, force-push and
  turning the git hooks off (`--no-verify`, `core.hooksPath`) are refused
  in their common spellings. These are pattern rules, not a sandbox:
  `git -C <dir> …`, wrappers (`env`, `xargs`, `sh -c`) and `GIT_CONFIG_*`
  variables get past them. Treat the rules as the policy, not the limit.
  `git merge` is allowed. Don't work around a refusal; say so instead.
  The rules match anywhere in a command, so a commit message or PR body
  that quotes a denied flag is refused too: describe it, or pass the text
  from a file (`git commit -F`, `gh pr create --body-file`).
- **Test environment for hooks.** The pre-push hook runs the test suite
  without `.env`. Variables the tests need go in `.hookenv` (gitignored,
  `KEY=value` lines), which the hook loads first.
- **Generated-file merges.** The pre-commit hook snapshots the deciduous
  docs exports into every commit, which would make every PR conflict on
  them. `.gitattributes` defuses this with per-clone merge drivers
  (config, not attributes, so `scripts/install-hooks.sh` wires them):
  the deciduous docs exports use `keep-ours` (safe — deciduous's
  git-merged event files are the real source of truth; the export
  regenerates next commit) and `CHANGELOG.md` uses the built-in union
  driver. Both auto-resolve on `git pull`, no manual step. GitHub cannot
  run custom drivers server-side, so a PR that still shows conflicts
  clears with a local `git pull --no-rebase origin main`, then push.
- **Project-specific gitignore.** The shipped `.gitignore` is
  template-managed — `update-project-from-template` overwrites it. Put
  project-only ignore patterns (credentials, build outputs, research
  scratch dirs, ML models, etc.) in `.gitignore.local` instead. The
  shipped `.gitignore` already lists `.gitignore.local` so it never
  gets committed. Git does NOT read `.gitignore.local` automatically,
  so `scripts/install-hooks.sh` (run at scaffold time and on every
  clone) symlinks `.git/info/exclude` → `.gitignore.local` — that's
  git's per-clone extension point, and the symlink means edits
  propagate live. If you add a `.gitignore.local` for the first time
  after scaffolding, re-run `./scripts/install-hooks.sh` to wire it up.
  Migrate any project-specific patterns from `.gitignore` before the
  next template backfill.
- **Tool reach for risky actions.** Pause and confirm before destructive
  git operations, force-pushes, deletions, or actions visible to others
  (PR comments, etc.). The "executing actions with care" pattern applies.

## Cloudflare CLI - cf - v20260928

`cf` is Cloudflare's current CLI and covers the whole Cloudflare platform. Prefer it over Wrangler: create projects with `cf init`, develop with `cf dev`, deploy with `cf deploy`, and manage account resources with `cf <product> …` (for example `cf d1 list`).

Wrangler is only for projects that already use it – a `wrangler.jsonc`, `wrangler.json` or `wrangler.toml` file – or when the user asks for it. Keep using Wrangler in those projects unless asked to migrate, and use `cf migrate` in this case.

`cf` commands differ from Wrangler's; check `cf --help` or `cf cli search <what you want to do>` instead of guessing. If a `cf` command fails in a project that doesn't use Wrangler, don't fall back to Wrangler (including `npx wrangler`) without offering to report it.

A migrated project wins over the Wrangler-file rule: if the project has a
`cloudflare.config.ts` or lists `cf` in its `package.json`, use `cf` even
when a Wrangler config file is still present.

Cloud sessions: the `cloud-setup.sh` SessionStart hook installs a pinned
`cf` only when it is missing or not the pinned version, and reports that
install or why it failed; when the pinned `cf` is already present it stays
silent. Installing is not
authenticating: account commands need `CLOUDFLARE_API_TOKEN` set as an
**environment variable** in the cloud environment (a scoped account API
token), a `CLOUDFLARE_API_TOKEN` line in the project's `.env`, or a
configured `cf` auth profile (`cf auth whoami`). The environment's network
access must also reach `api.cloudflare.com`: if it restricts outbound
hosts, add that one. A claude.ai
network secret does not work for `cf`: `cf` refuses to run without a local
token, and the proxy does not replace an `Authorization` header `cf` has
already set. `cf` caches account details in `.cloudflare/` (gitignored).

## What this project is

<!-- One paragraph: what does this project do, who is it for? -->

vlpds ("Very Large PDS") is an atproto PDS that uses an object store (S3, R2, GCS, MinIO) as its
only durable database; nodes keep caches. This repo is Bryan's fork of
[`jazware/vlpds`](https://github.com/jazware/vlpds). Bryan runs it at `vl.airlock.ltd`
(the host is `palanthas`, reached through the PDS-manager project). The fork exists to carry
fixes (conformance, ops) and send the general ones upstream. Keep the diff from upstream small and
mergeable: put fork-only changes in their own commits.

## Architecture at a glance

<!--
  Mental model first: how should Claude reason about this codebase?
  System diagram or short description of the moving parts.
-->

One Rust binary (`src/`) serves XRPC, OAuth (DPoP), the merged sync 1.1 firehose, account
pages, `/migrate`, the operator console (`ui/`, built into the binary) and the docs (`docs/`).
Writes are group-committed into log segments with conditional PUTs; each shard's state is
SlateDB on the same bucket; nodes own shards through leases and CAS on bucket objects (no
coordinator). Start with `README.md`, `docs/overview.md` and `docs/architecture.md`;
`DESIGN.md` is the long-form design. `checker/` (Go) and `checker-rs/` are conformance
checkers, `bench/` holds load and fault harnesses, `deploy/ansible` and `ops/` the
deployment and alerting/runbooks.

## How to work on this

<!--
  Project-specific workflow on top of the cross-project conventions above.
  Examples: which feature flags to use, which commands run tests,
  which environments to deploy to, what NOT to touch without checking.
-->

### Quick reference

```
# Run tests
just test            # cargo tests (see tests/STATUS.md, tests/E2E.md)

# Run dev server
just dev             # build (incl. ui) and run locally
just minio           # local MinIO bucket for multi-node work
just checker http://127.0.0.1:2620   # run the protocol checker against a server

# Deploy
just docker-build    # image; deploy/ansible has the playbooks
```

### Hot zones

<!--
  Areas that need extra care. Things where a "normal" change has
  surprising consequences. Examples: schema migrations, public APIs,
  pricing logic, OAuth flows.
-->

- Durability path: log segments, conditional PUTs, shard leases and SlateDB state. A
  wrong change here loses acknowledged writes.
- Feature levels and rolling upgrades (`tests/level_gating.rs`, `just upgrade-ci`).
- OAuth/DPoP, passkeys, account deletion holds: security-sensitive and user-facing.
- Anything that changes wire format against the reference PDS: check it with the checkers.

## Decision log

Architecturally significant decisions live in `docs/decisions/` as ADRs.
Lightweight in-the-moment decisions are captured in deciduous (`deciduous nodes`).

To capture a new decision: `/decision` (slash command).

## Notes for Claude

<!--
  Hard-won lessons that should NOT be re-learned.
  Examples: "the auth module looks like it should use X but it can't because Y",
  or "always run cargo fmt after editing parser.rs because the macros confuse
  rustfmt the first time."
-->

- Branches: `main` tracks releases; `staging` is the integration branch. Open PRs
  against `staging`.
- `.gitignore` keeps a block of upstream vlpds entries at the bottom. Preserve it when
  running `update-project-from-template` (the fork has to stay mergeable with upstream, so
  they don't move to `.gitignore.local`).
