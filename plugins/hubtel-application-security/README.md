# Hubtel Application Security

Plugin for security skills that review and remediate Hubtel applications. Review skills are read-only by
default. Remediation skills cover specific security controls, apply changes only with your approval, and tell
you what to test afterwards. They work on a Hubtel feature branch (`users/<username>/feature/<short-desc>`)
with one local commit per stage, and never push or open PRs unless you ask.

> **Status: pilot.** The `application-security` skill pack is `readyForGeneralUse: false`. Start with each
> skill's read-only modes and review its plan before approving any change.

## Contents

| Kind | Name | Pack | Covers |
|------|------|------|--------|
| Skill | `hbtl-project-security-review` | `application-security` | Read-only review of one repo, without the services it calls: identity and sessions, authorization and tenancy, money flows, abuse and logic bugs |
| Skill | `hbtl-multi-repo-security-review` | `application-security` | Full scan of one or more Azure DevOps repos, including the services they call: queues changed repos, one sub-agent per repo, related services, results repository |
| Skill | `hbtl-frontend-security` | `application-security` | C1 Sign-in & sessions · C2 Browser request integrity · Exposure (routes, secrets) |
| MCP server | `hubtel-engineering` (`npx -y @hubtel/engineering-mcp@latest`) | — | `audit_packages`, used before any dependency install |
| MCP server | `hubtel-azure-devops` (`https://eng-mcp.hbtlstaff.com/azure/mcp`) | — | Lists repositories and their latest commits for `hbtl-multi-repo-security-review` |

## Install

```shell
aqua add-plugin --plugin hubtel-application-security --agent cursor claude-code codex \
  --source /absolute/path/to/Hubtel-Agent-Repo
```

After the marketplace is published, omit `--source` to install from the org catalog.

## Runtime dependencies

- Node.js and git in the target app.
- Optional: the Snyk MCP for code scans of changed files. Skills use it when it's available.

---

## Skill: `hbtl-project-security-review`

A defensive source and configuration review of a project, service, or pull request. It's read-only unless you
ask for changes, and it never probes live targets or makes real transactions. It does not review the services the
project calls: it lists them at the end. For a full scan that includes them, use `hbtl-multi-repo-security-review`.

- Maps entry points and trust boundaries: browser and BFF code, APIs, workers, queues, webhooks, admin tools.
- Traces identity, sessions, and permissions end to end, including tenant isolation.
- Inventories every path that changes money or financial state: server authority over amounts, idempotency
  and retries, webhooks, ledgers, and reconciliation.
- Checks for ways around shared guards, and searches old commits for leaked secrets.
- Looks for abuse cases and logic bugs, including control gaps that compound across services.

It runs unattended, so the same skill works in a conversation and in a scheduled cloud run such as a Cursor
Automation. It asks no questions (it records its assumptions instead), changes no code, and writes its report to
`.hbtl/security-review/` in the target repo:

- `findings.json`: run metadata, findings, and coverage, validated by `assets/findings.schema.json`.
- `findings.csv`: one row per finding for Excel, with the columns `id`, `severity`, `classification`,
  `confidence`, `title`, `detail`, `repo_or_service`, `reproduction_steps`, `recommended_fix`, `status`, `notes`.
- `summary.md`: scope, counts, coverage, remediation order, and the assumptions it made.

Finding IDs (`SEC-` plus a hash) stay the same across runs because they use a fixed list of categories
(`references/finding-categories.md`), and the next run keeps the `status` and `notes`
from the previous `findings.json`. Set `accepted` or `false-positive` by hand; the skill never does. Output is
redacted (no secrets, personal or payment data, or internal hosts) so it can be published. Reproduction steps
are safe verification steps (code path and local tests with mocks), never exploits against running systems.

**Focused review:** ask for one kind of issue, such as "only check for hardcoded credentials". It reviews only
that and writes to `.hbtl/security-review/focused/<name>/`, so the full report does not change.

**Triggers (examples):** security review of this repo or PR, scheduled or automated security scan, vulnerability audit, release review, review
login / MFA / passkeys, check tenant isolation, review payments, payouts, refunds, wallets, or settlement.

---

## Skill: `hbtl-multi-repo-security-review`

The full scan: runs `hbtl-project-security-review` on one or more Azure DevOps repositories and on the services they
call, in one unattended run, for example a scheduled Cursor Automation. Use it for a single repo too.

1. Clones the **results repository** (`results_repo`, default `Front-End/Vulnerability-Findings`) that stores every repo's findings and a `state.json` of what was scanned at
   which revision.
2. Lists repositories through the `hubtel-azure-devops` MCP and queues those with new commits since their last
   scan, never-scanned and blocked repos first.
3. Reviews each queued repo in its **own sub-agent** (up to `max_parallel` at once, default 5). Each sub-agent
   clones the repo with its full history, to find secrets in old commits, runs the review into the repo's folder in the results
   repository, and deletes the clone. **Fallback:** without sub-agents, it reviews repos inline, up to
   `inline_cap` per run (default 10), and the next run continues the queue.
4. Finds the services those repos call (from the code, and from Datadog when its MCP is connected), matches each
   to its repo, and reviews up to `max_related` of them (default 5). It then compares the two sides, links findings
   that are worse together, and writes `related-services.md` in both
   repos' folders. It looks one call out only, and lists
   every service it could not match or review. Turn it off with `related_services=off`.
5. Suggests who to contact about each repo, from its recent git history, in an
   `owner.json` next to its findings. A person confirms or
   corrects it, and later runs keep that answer. Names and emails are kept out of every other file.
6. Commits after each repo, rebuilds a combined `findings.csv` and `summary.md`, and pushes to the
   `users/cursor/findings` branch of the results repository (created from the default branch on the first run).
   It never pushes to the results repo's default branch, never force-pushes, and never changes or pushes the
   scanned repos.

Example automation prompt:

```text
/hbtl-multi-repo-security-review projects=Front-End include=Hubtel-Web-Checkout,Checkout-Web
max_parallel=5 inline_cap=10
```

To scan one app together with the services it calls:

```text
/hbtl-multi-repo-security-review projects=Front-End include=Hubtel-Authentication max_related=5
```

To check every repo for one kind of issue, add a `focus`. Results go to `security-review/focused/<name>/`, and the
full review's findings and state do not change:

```text
/hbtl-multi-repo-security-review projects=Front-End focus="only hardcoded credentials"
```

**Needs in the cloud environment:** network access to `eng-mcp.hbtlstaff.com`, credentials the run can use for
the Azure DevOps MCP, and a dedicated service identity with Read on the scanned repos and Contribute on the
results repository, limited by branch permissions to `users/cursor/findings`. Related services also need Read on the
projects that hold them. A read-only Datadog MCP is optional and is not installed by this plugin.

---

## Skill: `hbtl-frontend-security`

Moves Next.js and Nuxt frontends to a BFF session model. The browser holds only an `httpOnly` session cookie,
and a same-origin server layer owns sign-in, credential renewal, sign-out, and proxying to backend services.

- **C1 Sign-in & sessions:** Auth.js (NextAuth) / nuxt-auth-utils, server-side Turnstile validation,
  server-side credential renewal, session invalidation at sign-out, and BFFs that proxy requests to backends.
- **C2 Browser request integrity:** origin verification on sensitive requests (including sign-out),
  restricted cross-origin access, and CSP and framing limits.
- **Exposure:** every server entry point declares and enforces its access level (public, session, or role), the
  BFF forwards only the backend paths the app uses, and hardcoded credentials move to server-only env, with
  rotation listed for the secret's owner.

It's an opinionated remediation skill, not a general scanner. It audits the app, records the decisions its
backend dictates, plans staged fixes, applies each stage only after approval, and lists the user flows to test
after every stage.

```text
/hbtl-frontend-security --audit   # read-only: facts sheet + findings
/hbtl-frontend-security --plan    # read-only: decisions + staged plan
/hbtl-frontend-security           # full run; each stage waits for approval
/hbtl-frontend-security --resume  # continue an in-progress plan
/hbtl-frontend-security --verify  # re-run invariant tests
```

**Triggers (examples):** move tokens out of localStorage, audit frontend session handling, add a BFF,
secure sign-in / OTP / sign-out, NextAuth migration, nuxt-auth-utils migration, add Turnstile server
validation, add origin checks / CSRF protection, add CSP and anti-framing headers, find unauthenticated
endpoints, find hardcoded credentials.

**Output in the target app:**
- `.hbtl/frontend-security/audit.md`: facts sheet, invariant status, findings.
- `.hbtl/frontend-security/plan.md`: branch, decisions, component map, Mermaid diagrams (stage flow,
  target architecture, S2 checkpoints), and stages with evidence and commit SHAs.
- The changes themselves: on `users/<username>/feature/<short-desc>`, one commit per stage, not pushed.

---

## Adding a skill to this plugin

Put the skill in `skill-packs/application-security/skills/<skill>/` (name the folder after the skill, since
agents use the folder name as the command), add its name to this plugin's `skills.json`, add a
row to the Contents table and a section above, bump the plugin `version` in `hubtel-marketplace.json`, and run
`node marketplace/scripts/validate-marketplace.mjs`.
