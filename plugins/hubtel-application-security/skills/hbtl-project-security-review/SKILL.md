---
name: hbtl-project-security-review
description: >-
  Conduct a defensive source and configuration security review of one project,
  service, or pull request, on its own. Does not review the services it calls:
  for a full scan that includes them, even of a single repo, use
  hbtl-multi-repo-security-review. Identify bugs, broken security assumptions, and
  combinations of control gaps that could enable abuse. Use for vulnerability audits, release
  reviews, login and session security, MFA and passkeys, authorization and
  tenant isolation, and software that handles payments, payouts, refunds,
  wallet balances, billing, settlement, or other financial state. Runs
  unattended, so it also suits scheduled or automated scans in the cloud, and
  writes findings to JSON, CSV, and Markdown files in a fixed report format.
  Can be limited to a focus, such as only hardcoded credentials.
metadata:
  author: "Hubtel Enablement Team"
  version: "1.8.0"
  date_added: 20-11-2026
  last_updated: 29-12-2026
---

# Project Security Review (`/hbtl-project-security-review`)

Review in read-only mode by default. Use source, configuration, migrations, existing tests, and supplied scanner results. Keep verification defensive through code inspection and existing safe local checks with mocks or synthetic data. Avoid exploit development, vulnerability reproduction against running systems, offensive automation, live target probing, and real transactions. Redact credentials, personal data, and payment details.

## Running unattended

The review runs end to end without a person present, so it works the same in a conversation and in a scheduled cloud run such as a Cursor Automation.

- **Do not stop to ask questions.** Choose the conservative option, then record the assumption in `summary.md` under Assumptions and in the `notes` of every affected finding.
- **Read-only.** Do not change source, configuration, or dependencies. Do not commit, push, open pull requests, or post messages unless the request explicitly asks. Write only the files in the output folder.
- **No live targets.** Do not call deployed services, provider APIs, or production data. MCP servers may be used for read-only lookups of repositories, services, and dependencies.
- **Finish the run.** If part of the scope cannot be reviewed (a missing submodule, an unreachable MCP server, a missing secret), mark that coverage row `Blocked` with the reason and continue. Write the output files even when there are no findings.

## Focused review

A request can limit the review to a focus, such as "only check for hardcoded credentials" or "only missing login checks on payment routes". Without a focus, review everything and skip this section.

1. **Turn the focus into categories.** Pick every name from [finding categories](references/finding-categories.md) that the request covers, and keep any limit on area, such as payment routes. Do not add categories the request does not cover. If nothing in the list fits, use `other`.

   | Request | Categories |
   |---------|------------|
   | Hardcoded credentials | `hardcoded-secret`, `secret-in-client-bundle` |
   | Broken access control | `missing-authentication`, `missing-ownership-check`, `missing-role-check`, `client-side-enforcement` |
   | Personal data leaks | `personal-data-exposure`, `sensitive-data-in-logs`, `verbose-error` |

2. **Review only that, but thoroughly.** Search every file in scope, including configuration, tests, scripts, documentation, and pipelines. Skip workflow steps that cannot produce a finding in the focus. All other rules still apply: verifying findings, severity, stable IDs, redaction, and leaked secrets.
3. **Write to a separate folder:** `focused/<name>/` inside the normal output folder, unless the request names another. `<name>` is a short lowercase name with hyphens, such as `hardcoded-credentials`. If a folder there already has the same focus, reuse its name. Never change the full review's files.
4. **Record the focus** in `run.focus`: the request in plain words, and the categories. Add a `Focus:` line under the revision line in `summary.md`. Coverage lists only the areas the focus needs.
5. **Use both earlier reports.** Previous findings are the ones in this focus folder, plus the ones in the full review's `findings.json` that fall within the focus. If an ID is in both, a status set by a person (`accepted` or `false-positive`) wins; otherwise use the more recent run. Leave findings outside the focus out of the report, and never mark them `fixed`.
6. **Something serious outside the focus:** do not investigate it. Add one line under Assumptions in `summary.md` saying what was noticed and where.

No findings means only that nothing was found within the focus. Say that in `summary.md`, and never describe the project as reviewed or secure.

## Review workflow

1. Establish scope from the request and accessible code. Record the revision or PR, services, stack, and environment evidence. For a PR, follow changed logic into shared middleware, persistence, and downstream consumers. For repos with multiple services, inventory them before prioritizing.
2. Map entry points and trust boundaries. Include browser and SSR/BFF code, public and internal APIs, identity providers, workers, schedulers, queues, webhooks, admin tools, data stores, provider integrations, and deployment configuration. Find bypass paths such as direct upstream access, alternate clients, service accounts, manual operations, and background retries.
3. Trace identity and permissions end to end using [application controls](references/application-controls.md). Follow representative paths from session creation and renewal through resource access, sensitive state changes, and revocation. Check each boundary independently.
4. Inventory every path that can change monetary value, destination, entitlement, or financial state. Use [financial controls](references/financial-controls.md). For each path, record the actor, tenant, entry point, server-side authority, persistence, external side effects, retry behavior, and reconciliation. Trace money flows before declaring broad coverage.
5. Review misuse cases using [abuse and logic bugs](references/abuse-and-logic-bugs.md). Compare intended behavior with actual code for unauthorized actors, unusual state, and failure paths. Look for security consequences in routine correctness bugs and for control gaps that compound across services.
6. Verify findings against the real entry point, middleware order, defaults, caller constraints, data model, and runtime dependencies visible in scope. Search for existing controls that could invalidate the finding. For every guard, middleware, or filter that several routes rely on, complete the [bypass check](references/application-controls.md#shared-guards) before you rely on it, lower a severity because of it, or mark a finding `fixed`. Distinguish code-supported findings from hypotheses and gaps that require deployment or provider evidence. Treat scanner output as leads and confirm affected versions and context.
7. Write the report files described below. Group them as described in [Grouping findings](#grouping-findings). Make code changes only if requested.
8. Check the output (see [Finishing the run](#finishing-the-run)), then reply with one line: the output folder, the number of findings by severity, and the number of coverage rows that are `Blocked`. In a full review of a repo that calls internal services, add these two lines, unless `hbtl-multi-repo-security-review` started this review:

   ```text
   Not reviewed: {internal services from `calls`}. This review covers only this repo.
   Full scan with these services: /hbtl-multi-repo-security-review projects={project} include={repo}
   ```

### Secrets in git history

Check whether the clone holds full history: `git rev-parse --is-shallow-repository` and `git config --get remote.origin.partialclonefilter`.

- **Shallow or partial clone:** old file contents are missing. Check only file names, with `git log --no-renames --name-only`. Do not run `git log -p`, `-S`, or `-G`, which download the missing contents one by one. Mark the "Secrets in git history" coverage row `Partially reviewed` and recommend a dedicated secret scanner. Never report the history as free of secrets.
- **Full clone:** search the contents too. Do this in every full review, and in a focused review for secrets, even when the current files are clean: a removed secret often still works.
  1. Go through every line that any commit on the branch added, with `git log -p --no-renames --no-ext-diff --unified=0`, leaving out lock files and binary files. Read settings files closely in every version, such as `appsettings*.json`, `.env*`, `*.config`, YAML, and pipeline files. List every key whose name suggests a credential (`key`, `secret`, `password`, `token`, `auth`, `connection`) and that ever had a real-looking value.
  2. Send the output to a script that prints only the commit, file, line, key name, and first 4 characters. Never let a command print a full line that may hold a secret, not even in an error message or a failed mask. Test the script on a made-up secret first.
  3. Mark the row `Reviewed` only when every commit was searched. In its notes, give the number of commits searched and what was left out.

### Leaked secrets

A committed value that looks real, not a placeholder or test value, is a `hardcoded-secret` finding that people must act on quickly. Treat it as working, and never test it.

- **Location:** give the exact file and line of every place it appears, and its fingerprint (see [Redaction](#redaction)). Say so if it is also published, such as in a package.
- **Only in git history:** it is still a finding, because everyone with access to the repo can read it. In `locations`, use the path and line from the last commit that contains it. In `detail`, give that commit, the date it was added, and the date it was removed.
- **Fix order:** in `recommended_fix`, say to revoke or replace the secret first, then check its use since the date it was committed, then remove it from the code.
- **Status:** removing the value does not make it safe, because it still works and stays in git history. Set the finding to `fixed` only when the value is gone from the code and `notes` record that a person confirmed it was revoked. Until then keep it `open`, and note when the value was removed. Never write that confirmation yourself.
- **Summary:** list every open one under "Revoke now" at the top of `summary.md`.

## Report files

Write to `.hbtl/security-review/` at the repository root, unless the request names another folder. Replace the files from the previous run in place.

| File | Contents |
|------|----------|
| `findings.json` | Run metadata, findings, and coverage. Must validate against [`assets/findings.schema.json`](assets/findings.schema.json). |
| `findings.csv` | One row per finding with the eleven report fields, for Excel and other tools. |
| `summary.md` | Scope and revision, counts by severity, coverage, remediation order, and assumptions. |

`findings.json` is the source of truth. Generate `findings.csv` from it, so the two always agree.

### Finding fields

Every finding has exactly these report fields, in this order. Do not add risk, residual risk, prerequisites, violated invariant, or business impact fields.

| Field | Content |
|-------|---------|
| `id` | Stable ID. See [Stable IDs](#stable-ids). |
| `severity` | `Critical`, `High`, `Medium`, or `Low`. See [Severity](#severity). |
| `classification` | `vulnerability` (supported by code), `potential-vulnerability` (needs deployment or provider evidence), or `correctness-bug`. |
| `confidence` | `High`, `Medium`, or `Low`. Track it separately from severity. |
| `title` | One line, under 100 characters, naming the control failure and where it happens. Example: "Refund endpoint does not check merchant ownership". |
| `detail` | What is wrong, the entry point, why existing controls do not prevent it, and the file and line evidence. Plain text, at most about 150 words. Describe related control gaps together when the code supports their interaction. |
| `repo_or_service` | `<repo>` when the repo holds one service, otherwise `<repo>/<service>`. Use the repo name from the git remote and the service name from the project or deployment file. |
| `reproduction_steps` | Safe verification steps, one array item per step, in order. See [Reproduction steps](#reproduction-steps). |
| `recommended_fix` | The specific corrective control and how to confirm it works. |
| `status` | `open`, `fixed`, `accepted`, or `false-positive`. See [Carrying status between runs](#carrying-status-between-runs). |
| `notes` | Assumptions, evidence still needed, related finding IDs, and status history. Empty string when there is nothing to note. |

Each finding in `findings.json` also has fields that are not CSV columns. `category` is one name from [finding categories](references/finding-categories.md) and is part of the stable ID. `locations` lists the files and lines the finding rests on, primary location first, each with `path` (relative to the repo root), `line`, and `symbol` (the enclosing function, method, route, or class). Owner lookup uses `locations`. The CSV leaves them out because `detail` already cites them. `related_findings` is optional: it lists the IDs of findings, in this or another repo, that should be read together with this one. `hbtl-multi-repo-security-review` fills it in for other repos. Keep the IDs that are already there.

Order findings by severity, then by confidence, then by `id`.

### Calls to other services

In a full review of a repo, list in `calls` every other service the code calls directly, including through queues and callbacks. This lets `hbtl-multi-repo-security-review` find and compare related services. Write an empty list if there are none. Leave `calls` out of a focused review.

- `service`: the name the code or configuration gives it. Never write an internal address. If the address comes only from a setting, name the service by what it is used for and give the setting in `setting`.
- `kind`: `http`, `queue`, `database`, or `other`. List a database, cache, or broker only when other services also use the same data.
- `purpose`: a few words, such as "sends and checks one-time codes".
- `auth`: how the call proves who is calling, such as "one shared Basic credential", or "none". Never the value.
- `locations`: where the call is made, in the same form as in a finding. For a shared helper, give the helper.

### Severity

Rate the impact as if the finding is real. Do not lower it because evidence is missing: `classification` and `confidence` already say how sure you are. Do lower it for controls you can see in the code. Use the highest row that fits.

| Severity | Use when |
|----------|----------|
| `Critical` | Someone without authorization can move or create material value, take over accounts at scale, or gain broad control of a system or its data. |
| `High` | Someone can take over an account, start a payment or loan without a required approval such as OTP, or read or change another person's or merchant's sensitive records. This includes returning national ID, financial, or credit data to a caller who is not verified as its owner. |
| `Medium` | The impact is limited or needs meaningful prerequisites, such as a victim's click, a compromised third party, or guessing a code. This includes creating records without authentication when no money moves and no sensitive data is returned, and exposing contact details such as names or phone numbers. |
| `Low` | A defense-in-depth gap or correctness bug with no direct path to harm shown in the code. |

### Grouping findings

- **One finding:** the same category, fixed by the same change, even if it affects many files. List every affected location.
- **Separate findings:** different categories, even in the same function, or the same category needing unrelated fixes in different places. Link them by ID in `notes`.

### Stable IDs

The same issue keeps the same ID across runs, so its status can be tracked. Line numbers move, so do not use them in the ID.

**1. Reuse first.** Read the previous `findings.json` in the output folder. In a full review, also read any `focused/*/findings.json` inside it and any focused reports the request names, and treat findings that only appear there as previous findings. If a previous finding describes the same control failure in the same place, reuse its `id`, `category`, and primary location, even if the rules below would now give something else or the code was renamed or moved. Note a rename or move in `notes`. Do not merge or split findings that already have IDs.

**2. Otherwise build the key** `<repo_or_service>|<category>|<path>|<symbol>`.

`category` is one name from [finding categories](references/finding-categories.md), chosen with the rules there.

`path` comes from the primary location, which is the first item in `locations`. It is always a file in this repo, even when an upstream service should also have the control:

1. If existing code is wrong, use the place where the wrong code is written, such as the shared helper, not its callers.
2. If a check is missing, use the entry point that should have it, such as the route handler, not a helper it calls.
3. If that still leaves several places, use the first path in byte order, as `LC_ALL=C sort` gives. Count every affected place, not only the one with the strongest evidence. In byte order, uppercase letters come before `[`, and `[` comes before lowercase letters.

`symbol` is the first of these that fits the primary location:

| Primary location | `symbol` |
|------------------|----------|
| Unnamed default export, such as a Nuxt or Next.js route handler | `default` |
| Secret, key, or other constant | The name it is declared with; the first one in the file if there are several |
| Existing configuration setting | Its key path, such as `app.head.script` |
| Setting that is missing from a configuration file | `default` |
| Lifecycle hook or watcher callback | The hook name, such as `onMounted` |
| Anything else | The nearest enclosing named function, method, computed value, or class |

**3. Compute the ID** as `SEC-` followed by the first 10 hex characters of the SHA-256 of that key, uppercase. Use a command such as `printf '%s' "$KEY" | sha256sum | cut -c1-10 | tr a-f A-F`, not by hand.

If two new findings produce the same key, combine them into one finding and describe both problems. If a new finding produces the ID of a different previous finding, add it to that finding.

### Carrying status between runs

Before writing, read the previous findings, if there are any. [Reuse first](#stable-ids) and [Focused review](#focused-review) say which files hold them.

- **Same ID found again:** keep the previous `status`. Keep the previous `notes` and add new information after them. Update `title`, `detail`, `locations`, `reproduction_steps`, and `recommended_fix` when the code or evidence has changed.
- **Severity:** keep the previous `severity`. Change it only when the code, the affected scope, or the evidence has changed, or when it clearly contradicts the [severity table](#severity). Record the change in `notes`, as in `Severity changed from Low to Medium at <revision>: <reason>`.
- **`fixed`, but the issue is in the code:** set it to `open` and note that it was found again at this revision.
- **`accepted` or `false-positive`:** these are decisions people made. Keep them, and keep the finding in the output so the decision stays visible. Never set either status yourself.
- **Previously `open` and not found now:** for a leaked secret, follow [Leaked secrets](#leaked-secrets). Otherwise check every previous location, and set `status` to `fixed` only in one of these cases. Note the revision and which case applies.
  - The control is now in place, and you know of no way around it that still reaches the same problem. If this review found a bypass, keep the finding `open`, and give the bypass's finding ID in `notes`. A setting that could switch the control off in a deployment is a finding of its own, and does not keep this one open unless there is evidence that it is off.
  - The vulnerable code was deleted, and a search of the repo shows that it was not moved, renamed, or replaced by code with the same problem. Search for the route, the function name, and the upstream call or data it used. Judge a replacement by what its server code accepts from any caller, not by what the current page sends: a route that passes the whole request body on still accepts the old fields. Note the commit that deleted it, when the history shows it.

  Keep it `open` and say why in `notes` when the code is still there but was outside this review, when it moved and still has the problem, or when you cannot tell. If the code moved to another repo, keep it `open` and name that repo. A problem that remains in another service is that service's own finding, and does not keep this one open.
- **New finding:** `status` is `open`.

### Reproduction steps

The steps let an engineer confirm the finding safely. They are verification steps, not an exploit.

- Point to the code path in order: entry point, then each function the request passes through, then the missing or broken check.
- Where a safe local check exists, describe it: an existing test to run, or a unit or integration test to write with mocks and synthetic data, and the result that shows the issue.
- Never include working exploit payloads, steps against deployed or shared environments, real credentials, or real accounts, cards, or money movements.
- For `potential-vulnerability`, state the evidence that would confirm or rule it out, such as a gateway setting or a provider dashboard option.

### Redaction

Findings may be published to a portal, so redact before writing any file.

- Never write secret values: tokens, keys, passwords, connection strings, signing secrets. Refer to a secret by `file:line`, kind, and fingerprint (the first 4 characters and the length), as in `sk_l… (32 chars)`.
- Never write personal data or payment data: names, phone numbers, emails, card numbers, account or wallet numbers, national IDs. Replace them with a placeholder such as `<phone>`.
- Do not include internal IP addresses, private hostnames, or full internal URLs. Use the service name instead.
- Keep code excerpts to the few lines that show the issue, with literal values redacted.

### findings.csv

- UTF-8 with a header row, comma-separated, quoted per RFC 4180 (quote any field that contains a comma, quote, or line break, and double embedded quotes).
- Columns, in order: `id`, `severity`, `classification`, `confidence`, `title`, `detail`, `repo_or_service`, `reproduction_steps`, `recommended_fix`, `status`, `notes`.
- Put all reproduction steps in one cell, numbered `1.`, `2.`, … and separated by line breaks.

### summary.md

```markdown
# Security review — {repo}

Revision: {commit SHA} · Branch: {branch} · Run: {ISO 8601 UTC} · Skill: hbtl-project-security-review {version}
Focus: {request} ({categories}). Nothing else was reviewed.

## Revoke now
- {kind of secret} in `{file}` line {line}, starts with `{first 4 characters}` ({id})
- {kind of secret} in `{file}` line {line} of commit `{short commit}` (removed from the current code), starts with `{first 4 characters}` ({id})

## Counts
| Severity | Open | Fixed | Accepted | False positive |
|----------|------|-------|----------|----------------|

## Coverage
| Area | Status | Notes |
|------|--------|-------|
| {flow or control} | Reviewed / Partially reviewed / Blocked / Not applicable | {what was or was not available} |

## Remediation order
1. {id} {title} (release blocker)

## Assumptions
- {assumption made instead of asking}
```

Leave out "Focus" in a full review, and "Revoke now" when there are no open leaked secrets. List coverage by flow or control. In a full review, always include the rows "Secrets in git history" and "Ways around shared guards"; for the second, name each guard and the cases tried, or write `Not applicable` if there is none. Also state which remote settings, services, or provider controls were unavailable. In the remediation order, list only `open` findings, in the same order as the report. Mark `Critical` and `High` ones as release blockers. The run time is when the review started, as in `started_at`. If there are no findings, say so and tie that result to the coverage table.

### Finishing the run

1. Check that `findings.json` parses, has every required field for each finding, and has unique IDs. In a full review, check that `calls` is there.
2. Check that `findings.csv` has one row per finding and the columns above.
3. Scan the output folder for anything the redaction rules forbid, and fix it.
4. In a focused review, check that every finding's category is in `run.focus.categories` and that the full review's files have not changed.
