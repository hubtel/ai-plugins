---
name: hbtl-multi-repo-security-review
description: >-
  Full security scan of one or more Azure DevOps repositories, including the
  services they call. Use it even for a single repo. Runs unattended, such as in
  a scheduled Cursor Automation, with hbtl-project-security-review for each repo. Lists repos through the
  Azure DevOps MCP, queues the ones with new commits since their last scan,
  reviews each in its own sub-agent (or inline up to a cap when sub-agents are
  unavailable), then finds the services those repos call, using code and
  Datadog, reviews them, and links findings that span services. Stores per-repo
  and combined findings in a results repository. Use for scheduled security
  scans, security sweeps across repos, scanning a repo together with its related
  services, one-off checks for a single kind of issue such as hardcoded credentials,
  or refreshing the security findings portal.
metadata:
  author: "Hubtel Enablement Team"
  version: "1.8.1"
  date_added: 21-12-2026
  last_updated: 29-12-2026
---

# Multi-repo Security Review (`/hbtl-multi-repo-security-review`)

Orchestrate security reviews across repositories. Each repository is reviewed by [`hbtl-project-security-review`](../hbtl-project-security-review/SKILL.md), which defines the report format, stable IDs, status carry-over, safe reproduction steps, and redaction. This skill decides which repos to review, runs the reviews, and stores the results. It does not read application code itself, except in inline mode.

## Rules

- **Unattended.** Do not stop to ask questions. Record assumptions in the combined `summary.md`.
- **Scanned repos are read-only.** Clone them to a temporary folder, never change, commit to, or push to them, and delete each clone when its review ends.
- **The results repository is the only place you write and push.** Push only to `results_branch`. Never push to the results repo's default branch (`master` or `main`) or any other branch, and never force-push.
- **No live targets.** Use the Azure DevOps, Datadog, and CCI MCPs only for read-only lookups. Do not call deployed services.
- **Credentials.** Use the git and MCP credentials the environment provides. Never print tokens, and never write a URL that contains a token to any file, log, or commit.
- **Keep going.** A repo that fails is recorded as `blocked` with the reason and retried on the next run. Only stop the whole run for the preflight failures listed below.

## Inputs

Read these from the request. Use the default when one is missing and record it as an assumption.

| Input | Meaning | Default |
|-------|---------|---------|
| `results_repo` | Azure DevOps project and repository that store findings | `Front-End/Vulnerability-Findings` |
| `results_branch` | Branch of the results repo to read and push. Must not be the default branch. | `users/cursor/findings` |
| `projects` | Azure DevOps projects to scan | every project the credentials can read |
| `include` / `exclude` | Repo name patterns to include or skip | include all, exclude none |
| `related_services` | `on` or `off`. When on, also review the services that the reviewed repos call, and compare the results. | `on` |
| `max_related` | Related repos reviewed per run, in addition to the queue | `5` |
| `focus` | Limit the run to one kind of issue, in plain words, such as `only hardcoded credentials` | none: full review |
| `max_parallel` | Sub-agents running at the same time | `5` |
| `inline_cap` | Repos reviewed per run in fallback mode | `10` |

## Focused runs

When `focus` is set, follow the steps under [Run](#run) with these changes. The full review's record must not change, because a narrow check does not show that a repo has been fully reviewed.

- **Settle the focus once.** Before the queue, choose the categories and the short name as described under "Focused review" in `hbtl-project-security-review`. Give every repo the same ones.
- **Separate results.** Write only under `security-review/focused/<name>/`: each repo's report in `repos/<project>/<repo>/`, and the combined `findings.csv` and `summary.md` next to `repos/`. Do not change `state.json`, `security-review/repos/`, or the main combined files.
- **Queue.** Queue every repo in the inventory, except those whose `findings.json` in this focus folder already has the same `run.focus` and the latest commit as `run.revision`. This also continues a run that stopped at `inline_cap`. Order: repos with no report in this folder first, then the oldest `run.started_at`.
- **Blocked repos.** List them with the reason in the focused `summary.md`. They have no report for the latest commit, so the next focused run queues them again.
- **Owner.** Do not write or change `owner.json`.
- **Related services.** Skip step 5. A focused run reviews only the repos in the inventory.
- **Final reply.** Start with the focus, and say that nothing else was reviewed.

## Run

### 1. Preflight

1. Clone the results repo and check out `results_branch`. If the branch does not exist yet (the first run), create it from the repo's default branch; it is pushed at the end of the run. If `results_branch` is the repo's default branch, stop: the run may not push there. Read `security-review/state.json` if it exists; otherwise start with an empty state.
2. Call the Azure DevOps MCP once to confirm it responds.
3. Choose the mode. Use **sub-agent mode** if you have a way to start sub-agents or background tasks. Otherwise use **inline mode**. State the mode in one line.

If the results repo cannot be cloned or the Azure DevOps MCP does not respond, stop: report the reason in one line and write nothing.

### 2. Inventory

1. With the Azure DevOps MCP, list the repositories in each project in `projects`. Skip disabled, empty, and fork repositories, then apply `include` and `exclude`.
2. For each remaining repo, get its default branch and the latest commit on that branch. Use only the entry whose name is exactly `refs/heads/<default branch>`: a lookup for `master` can also return branches such as `master-fix`.
3. Set `status: removed` only for a repo in `state.json` that Azure DevOps no longer lists or lists as disabled. Check this in the full list of a project you could read, before `include` and `exclude` are applied. A repo that this run's `projects`, `include`, or `exclude` leaves out keeps its status and its findings, and stays in the combined files. Never mark a repo `removed` because a lookup failed. Keep the findings folder of a removed repo.

### 3. Queue

Queue a repo when any of these is true:

- it has no entry in `state.json`;
- its latest commit differs from `last_scanned_revision`;
- its last `status` is `blocked`, or `removed` and it is back in the inventory.

Order the queue: never-scanned repos first, then by oldest `last_scanned_at`. Repos not queued keep their state and findings as they are.

When `related_services` is on, also list the **pending lookups**: repos in the inventory that are not queued, but whose calls were never followed. They do not need a new review, only step 5. See "Pending lookups" in [related services](references/related-services.md#pending-lookups).

### 4. Review each queued repo

Each repo's results go to `security-review/repos/<project>/<repo>/` in the results checkout. That folder holds the previous `findings.json`, which the review reads to keep IDs and carry status forward. If `state.json` has a `last_scanned_revision` for a repo but that file is missing or does not parse, do not review it: mark it `blocked` with that reason, because a review without it can give known issues new IDs.

**Sub-agent mode.** Start one sub-agent per repo, at most `max_parallel` at a time, with the brief in [sub-agent brief](references/subagent-brief.md). Do not read the repo's code or findings into your own context; keep only the one-line result each sub-agent returns. Step 5 needs a little more, and [related services](references/related-services.md#what-the-orchestrator-reads) says exactly what.

After each sub-agent finishes, check that `findings.json` exists in that repo's folder and has `run.revision` equal to the revision you queued. If a sub-agent could not start, or its files are not visible in your results checkout, switch to inline mode for the rest of the queue and record why.

**Inline mode.** Review repos one at a time by following the same brief yourself, up to `inline_cap` repos. After each repo, keep only its one-line result before starting the next. Leave the rest of the queue for the next run.

**After each repo, in both modes:** update its entry in `state.json` (see [results repository](references/results-repo.md)) and commit the results checkout locally with the message `security-review: <project>/<repo> at <short revision>`. A failed or timed-out review gets `status: blocked` with the reason.

### 5. Related services

Skip this step when `related_services` is `off`. Otherwise follow [related services](references/related-services.md):

1. List the services that each start repo calls, from its report and from Datadog.
2. Match each service to its repo. Record a service that has no clear match; never guess.
3. Review up to `max_related` matched repos that are new or have changed, as in step 4. For the others, use their saved reports.
4. Compare each repo with the services it calls, and update the findings that this changes. This can reopen a finding that a review closed too early.
5. Go one call further only when a Critical or High finding cannot be settled without the next service.
6. Write `related-services.json` and `related-services.md` in the results folders of all the repos compared.

Otherwise look one call out only: do not look up the services that a related repo calls. If this step fails, keep the reviews from step 4, record the reason under Assumptions, and continue.

### 6. Combine and push

1. Rebuild the combined `security-review/findings.csv` and `security-review/summary.md` from every repo's `findings.json`, as described in [results repository](references/results-repo.md).
2. Write `owner.json` for any repo in `state.json` whose folder has none, following [owner](references/owner.md). For a repo that was not reviewed in this run, clone only its history with `git clone --bare --filter=tree:0 --single-branch` to a temporary folder, and delete it afterwards.
3. Scan the combined files for anything the redaction rules of `hbtl-project-security-review` forbid, and fix it.
4. Commit, then push to `results_branch`. If the push is rejected because the branch moved, pull with rebase and push again once. If it still fails, report it; the local commits are the run's record.
5. Reply with one line: the mode, repos reviewed, repos blocked, repos still queued, related repos reviewed, services not matched, serious questions still open, and open findings by severity. If the combined summary has a "Revoke now" section, put its items first, even if the push failed: one line per finding, not per location, with the kind of secret, the repo, the number of places, the first 4 characters of each value, and the ID. Then point to `security-review/summary.md`, which lists every place. If the push failed, say that the list is not saved and give the places in the reply instead.
