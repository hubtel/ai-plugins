# Results repository

One Azure DevOps repository stores the results of every run. Its git history is the record of past runs.

## Layout

```text
security-review/
  state.json                    # one entry per repository; see below
  findings.csv                  # combined findings from every repo
  summary.md                    # combined summary of the latest run
  repos/
    <project>/<repo>/
      findings.json             # written by hbtl-project-security-review
      findings.csv
      summary.md
      owner.json                # who to contact; see owner.md
      related-services.json     # services it calls and linked findings; see related-services.md
      related-services.md       # the same, for people
  focused/
    <name>/                     # one per focus, such as hardcoded-credentials
      findings.csv              # combined, this focus only
      summary.md
      repos/<project>/<repo>/   # findings.json, findings.csv and summary.md
```

A full review never writes to `focused/`, and a focused run never writes outside its own folder there.

## state.json

Must validate against [`assets/state.schema.json`](../assets/state.schema.json).

```json
{
  "schema_version": "1.0",
  "last_run": {
    "started_at": "2026-12-21T02:00:00Z",
    "finished_at": "2026-12-21T03:10:00Z",
    "mode": "subagent",
    "reviewed": 6,
    "blocked": 1,
    "still_queued": 0
  },
  "repos": [
    {
      "project": "Payments",
      "repo": "orders-api",
      "default_branch": "main",
      "status": "done",
      "last_scanned_revision": "9fdca0a1b2c3",
      "last_scanned_at": "2026-12-21T02:14:00Z",
      "last_attempt_at": "2026-12-21T02:14:00Z",
      "reason": ""
    }
  ]
}
```

| Field | Rule |
|-------|------|
| `status` | `done` after a successful review, `blocked` after a failed one, `removed` when Azure DevOps no longer lists the repo or lists it as disabled. Never `removed` because the run's inputs left it out. |
| `last_scanned_revision`, `last_scanned_at` | Change only when a review succeeds. A blocked review leaves them as they were, so the repo is queued again. |
| `last_attempt_at` | Set on every attempt. |
| `reason` | One sentence for `blocked` or `removed`; empty for `done`. No secrets. |

Keep `repos` sorted by `project`, then `repo`, so diffs stay small.

## Combined findings.csv

Concatenate the rows of every repo's `findings.json`, skipping repos with `status: removed`. Use the same eleven columns and CSV rules as `hbtl-project-security-review`; `repo_or_service` already identifies the repo. Order rows by severity, then confidence, then `repo_or_service`, then `id`.

## Combined summary.md

```markdown
# Security review — all repositories

Run: {started_at} to {finished_at} · Mode: {subagent | inline} · Skill: hbtl-multi-repo-security-review {version}

## Revoke now
- {kind of secret} in `{repo}`, `{file}` line {line}, starts with `{first 4 characters}` ({id})

## This run
Reviewed {n} ({n} as related services) · Blocked {n} · Still queued {n} · Unchanged since last scan {n}

## Problems that span services
- {highest severity}: {title} ({ids}). See [{project}/{repo}](repos/{project}/{repo}/related-services.md).

Services called but not reviewed: {service, called by project/repo; or none}
Calls not looked up yet:
- {project}/{repo}, which calls {internal service names, or "unknown"}

### Serious questions still open
- {severity}: {id} {title}. Scan next: {project/repo, or service name}. Question: {what its code must show}. Not scanned because {reason}.

## Open findings
| Severity | Count |
|----------|-------|

## Repositories
| Repository | Revision | Last scanned | Status | Critical | High | Medium | Low |
|------------|----------|--------------|--------|----------|------|--------|-----|

## Blocked
- {project}/{repo}: {reason}

## Assumptions
- {assumption made instead of asking, including any input that used its default}
```

"Revoke now" lists every `open` finding with the category `hardcoded-secret`, from all repos including ones not scanned in this run. Never write the secret itself. List every place here, because the reply gives only one line per finding. Leave the section out when there are none.

"Problems that span services" lists each group in `linked_findings` once, highest severity first, with a link to the start repo's file. If there are none, write "None found." Always keep the parts about gaps, and write "None." when one is empty. "Calls not looked up yet" lists every repo that has no `related-services.json` or has `services_checked: false`. Take the service names from `calls` in its `findings.json`, leave out external and infrastructure services and the ones already compared, and write "unknown" if the report has no `calls`. "Serious questions still open" follows section 5 of [related services](related-services.md), for every repo in the results, including ones not scanned in this run. Leave the whole section out if no repo has the file.

Counts are open findings only. If inline mode left repos queued, say how many and that the next run continues with them.

## Focused summary.md

Use the same template, built only from the reports in that focus folder, with these changes:

- Title: `# Focused security check — {name}`.
- Add this line under the run line: `Focus: {request} ({categories}). Nothing else was reviewed.`
- Leave out "Problems that span services".
- "Repositories" lists every repo in the inventory. Use the status `Not checked yet` for repos still queued, so that a missing repo is not mistaken for a clean one.
