# Related services

Some problems only show when two services are read together. For example, a login page passes requests on without a captcha, and the API behind it has a code limit that can be avoided. Neither report alone shows that login codes can be guessed. These steps find the services a repo calls, review them, and compare the results before the final report is written.

A **start repo** is one reviewed in this run because it was in the queue, or one that `include` names exactly, even if it has not changed. A repo added by these steps is never a start repo, so the search goes one call out and stops. If `inline_cap` left a start repo unreviewed, skip it here.

## 1. List the calls

For each start repo, collect the services it calls directly:

- **Code:** `calls` in its `findings.json`. If the file has no `calls` because it is older, start a sub-agent (or do it inline) to add only that field, following "Calls to other services" in `hbtl-project-security-review`, at the revision the report names. It must change nothing else except `schema_version`.
- **Datadog, when its MCP is connected:** find the service under the names of the repo's deployable projects, then list its `downstream_services`. Search by exact name first. Accept a name that only looks similar when the calls it makes match the code. A repo can run as more than one Datadog service.

Leave out calls the app makes to itself. The same app can run under more than one domain, and Datadog then shows the other domain as a separate service. It is the same app when the calls to that address are its own routes and pages.

Keep both sources, because each misses things. Datadog shows only services that send it data and calls made recently. Code can hide the target behind a setting.

If Datadog shows a call that the current code does not make, search the caller's git history for it when the clone has full contents. If a commit removed it, the deployed version may be older than the reviewed one, and fixes in the code may not be live yet. Record that under Assumptions in the caller's `summary.md` with the commit and its date, and say what would confirm it. Do not change any finding because of it.

Use Datadog only to read. Read service names and call counts, not logs or request contents. If it is not connected or does not respond, continue with the code alone and say so under Assumptions in the combined `summary.md`.

Set each service's `kind`:

- `internal`: Hubtel runs it.
- `external`: another company runs it, such as Google or Cloudflare. It is listed but never reviewed.
- `infrastructure`: a database, cache, or message broker. List it only when another service also reads or writes the same data, because that is a link between the two services.

## 2. Match each internal service to its repo

Try these in order, and stop at the first clear match:

1. A match already saved for that service in any repo's `related-services.json`, if the matched repo is still in Azure DevOps. A `person` match always wins, so a correction made in one folder applies to every repo that calls the service.
2. A repo that has a deployable project file with the service's name, such as `<Service.Name>.csproj`. Use the Azure DevOps code search.
3. The service record in the Hubtel CCI MCP, if it is connected.
4. A repo that defines the routes the start repo calls.

A match by name alone is not enough when more than one repo fits. Set `match` to `none` and list the candidates in `reason`, so that a person can choose. **Never guess:** reviewing the wrong repo hides the gap. Only a person sets `match` to `person`.

Match only to repos that Azure DevOps lists. Never clone an address found in code or in Datadog. The repo may be in a project or have a name that `projects` and `include` do not cover, but it must not be on the `exclude` list.

## 3. Choose which to review

A matched repo needs a review if the normal queue rules in [SKILL.md](../SKILL.md) would queue it. If its report is up to date, use that report and do not review it again.

Rank the rest, highest first:

1. handles sign-in, one-time codes, tokens, or permissions;
2. moves money or changes balances;
3. holds personal, identity, or credit data;
4. everything else, most calls first.

Take the first `max_related` repos across the whole run. Review them as in step 4 of the skill, with the same brief, results folder, and `state.json` entry. In inline mode they count towards `inline_cap`. For each repo that is left out, record why.

## 4. Compare the services

Do this for each start repo and the related repos that have a report, when at least one of them was reviewed in this run or the pair was never compared. Run one comparison at a time, because each may change the same reports. Use the comparison brief in [sub-agent brief](subagent-brief.md#comparison-brief).

Focused runs keep their own reports, so a full report can miss a finding that a focused one has. First, for both sides, look for findings that are only in `security-review/focused/*/repos/<project>/<repo>/findings.json`. Add each one that still holds to the full report, with the same ID, `status`, and `notes`.

Then check each of these questions in the code of both sides, not only in the reports:

| Question | Example |
|----------|---------|
| Does one side rely on a check that the other does not make? | The web app leaves phone number checks to the API, and the API does not make them. |
| Can the start repo pass on something the related service trusts? | Browser headers sent on unchanged, then used as the caller's IP address. |
| Do findings on both sides combine into something worse? | No captcha on one side, and a limit that can be avoided on the other. |
| Do both sides hold the same secret? | Compare hashes of the values in memory. Never print or save a value or its hash. |
| Does one side answer what the other listed as evidence needed? | "High if the API has no lockout", and the API's code shows it has none. |
| Is a finding marked `fixed` still reachable? | The web app's new check can be skipped, and the API behind it has no check of its own. |
| What can the credential used between them do? | A web app's credential that can also read every customer. |

Finally, update the reports:

- **Severity, classification, and confidence** follow the rules in `hbtl-project-security-review`. Code in the other service counts as evidence. A control seen there can lower a finding, but only if every path to the finding goes through it.
- **Notes:** add what changed and why, with the other service's repo, short revision, and finding ID.
- **New finding:** add one only when the problem was missed in the single reviews. Put it in the repo that should have the control, with an ID built by the normal rules.
- **Reopen a finding closed too early.** Set `status` from `fixed` to `open` when the code of both sides shows that the same problem can still happen, for example because its control can be bypassed or the replacement still accepts the old input. Say why in `notes`, with the evidence from both sides. Never reopen a leaked secret this way, because a person confirmed that one.
- **Do not change** any other `status`, existing IDs, or findings a person marked `accepted` or `false-positive`. Never set a finding to `fixed` here.
- **`related_findings`:** list the linked IDs on every finding in the group, in both reports.

After any change, rebuild that repo's `findings.csv` and `summary.md`, and commit with the message `security-review: compare <project>/<repo> with <project>/<repo>`.

## 5. Save the result

Write two files in the results folder of the start repo **and** of each related repo that was compared, so that both teams see the shared problems next to their own findings:

- `related-services.json`, which must validate against [`assets/related-services.schema.json`](../assets/related-services.schema.json);
- `related-services.md`, written from the JSON.

| Part of the JSON | Content |
|------------------|---------|
| `repo` | `<project>/<repo>` of the folder the file is in. |
| `services` | The services this repo calls: `name`, `kind`, matched `repo`, how it was matched, Datadog names, where the call was seen (`sources`), and `purpose`. `reason` says why it has no match or was not reviewed. |
| `services_checked` | `true` when the repo was a start repo, so its calls were looked up. `false` when it is only here as a related repo; `services` is then empty, which does not mean that it calls nothing. |
| `called_by` | Repos known to call this one. Others may exist. |
| `linked_findings` | Groups of two or more findings to read together, with the repo of each. A group appears in the file of every repo it has a finding in. |
| `compared` | The repos it was compared with, the revision of each side, and when. |

`linked_findings` entries have a `kind`:

- `combined`: together they allow something worse than either alone. `explanation` says what.
- `same-cause`: one secret or one mistake is behind both, so one fix covers both.
- `answers`: one finding settles what the other left open.

Keep the copies of a group identical. Write all the affected files together, and before committing check that each group is the same in every file that should have it. Update only what this comparison changed, and keep links to other repos. Rebuild a group when either side is compared again. Remove it when fewer than two of its findings are `open`, and remove it from `related_findings` too.

```markdown
# Related services — {repo}

Updated: {ISO 8601 UTC}

## Problems shared with other services
### {title}
{explanation}

- {severity}: {id} {finding title} (this repo)
- {severity}: {id} {finding title} ([{project}/{repo}]({relative path to that repo's related-services.md}))

## Services this repo calls
| Service | Seen in | Purpose | Repository | Reviewed |
|---------|---------|---------|------------|----------|
| {name} | code, Datadog | {purpose} | {project}/{repo} | {short revision} |

## Called by
- {project}/{repo}

## Not reviewed
- {service}: {reason}
```

Order the problems by their highest severity, and write "None found." if there are none. In the table, write `Not matched` or `Not reviewed` where that applies, and `Outside Hubtel` for external services. When `services_checked` is `false`, replace the table with "Not looked up yet." and leave out "Not reviewed". Otherwise always keep "Not reviewed", which lists only internal services, and write "None." if it is empty, so a gap is never mistaken for a clean result.

The redaction rules apply to both files. Name a service by its service name, not its address. An internal host that has no other name is written as `unnamed service ({what it is used for})`. The name of an external company or its public domain is fine.
