# Related services

Some problems only show when two services are read together. For example, a login page passes requests on without a captcha, and the API behind it has a code limit that can be avoided. Neither report alone shows that login codes can be guessed. These steps find the services a repo calls, review them, and compare the results before the final report is written.

A **start repo** is one of these:

- a repo reviewed in this run because it was in the queue;
- a repo that `include` names exactly, without a wildcard, even if it has not changed;
- a pending lookup, described next.

A repo added by these steps is never a start repo in the same run, so the search goes one call out and stops. The only exception is a serious question that the next service can answer (section 5). If `inline_cap` left a start repo unreviewed, skip it here.

### Pending lookups

A repo that was reviewed only as a related service is up to date in `state.json`, so the queue skips it and nobody follows its calls. To close that gap, a repo in the inventory with `status: done` is a pending lookup when either is true:

- it has no `related-services.json`, or `services_checked` is `false`;
- it calls a matched internal service that has no entry in its `compared` list, for example because an earlier run reached `max_related`. Do not count repos on the `exclude` list.

Use its saved report. Do not review it again. Take at most `max_related` pending lookups per run, oldest `last_scanned_at` first, after all the other start repos. Only repos in the inventory count, so `projects` and `include` still decide how far the scans spread.

### What the orchestrator reads

In sub-agent mode, sub-agents do all the reading of code, in this step too. From a `findings.json`, the orchestrator reads only:

- `calls`, and `run.revision`;
- the ID, severity, classification, title, and `notes` of findings that are `open`, `Critical` or `High`, and `potential-vulnerability`, to find the questions in section 5.

It gives every comparison, including those in section 5, to a sub-agent with the [comparison brief](subagent-brief.md#comparison-brief), one at a time. It does not search code itself, except with the Azure DevOps code search to match a service to its repo. In inline mode, do the same steps yourself.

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

Take the first `max_related` repos across the whole run. When `max_related` is 3 or more, keep 2 of those places free for section 5. After section 5, give any unused place to the next repo on this list, and compare it as in section 4. Review them as in step 4 of the skill, with the same brief, results folder, and `state.json` entry. In inline mode they count towards `inline_cap`. For each repo that is left out, record why in `reason`. A later run picks it up as a pending lookup.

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

## 5. Go further for a serious question

One call out can stop just before the answer. For example, a booking API lets the caller set a discount and passes it to a billing service. Only the billing service shows whether it checks the discount.

After the comparisons, look at the findings of every start repo and of every repo it has been compared with, in this run or an earlier one. A finding raises a question when **all** of these are true:

- it is `open`, `Critical` or `High`, and classified `potential-vulnerability`;
- what is still unknown can be read in the code of an internal service that its repo calls. Take the service from `calls`. Settings, gateway rules, and other things outside code do not count;
- that service has not been compared with this repo yet at the revisions in the reports.

If section 3 already chose the service, give its comparison the question there, and use the places kept free for other questions.

List all the questions before starting any review. Put `Critical` first. When the severity is the same, use the ranking in section 3 for the service that holds the answer. Then work in rounds:

1. **Match** only the services that hold the answers to their repos, as in section 2.
2. **Review the matched repos at the same time**, as in step 4 of the skill: one sub-agent per repo, at most `max_parallel` at a time. In inline mode, review them one by one. Review only repos that the normal queue rules would queue, in the order of the list. Each one uses one of the `max_related` places, even when it answers several questions. If a report is up to date, use that and no place is used.
3. **Compare one pair at a time**, after the reviews of this round have finished, because comparisons can change the same reports. Compare the two repos as in section 4, with the finding's repo as the start repo, and give the comparison the question. The answer must come from the code. Update the finding: raise it to `vulnerability` when the code confirms it, or lower the severity when the code shows a control. State in `notes` what was read, with the repo and short revision. If a finding in another repo is linked to this one and depends on the same answer, update it too, by the same rules.
4. **Start another round** if a service just reviewed has a question of its own that passes the same test.

Stop when no questions are left, or when no places are left. A question also ends when its service is external or has no matched repo. Look up only the services that answer a question, not everything the repo calls. `services_checked` stays `false`, so a later run still follows the rest.

If a finding passes the first test but the service cannot be named, for example because the report has no `calls`, still list it as an open question and write "unknown service".

Every question without an answer goes under "Serious questions still open" in the combined `summary.md`, with the service to scan next and the reason it was not scanned.

## 6. Save the result

Write two files in the results folder of the start repo **and** of each related repo that was compared, so that both teams see the shared problems next to their own findings:

- `related-services.json`, which must validate against [`assets/related-services.schema.json`](../assets/related-services.schema.json);
- `related-services.md`, written from the JSON.

| Part of the JSON | Content |
|------------------|---------|
| `repo` | `<project>/<repo>` of the folder the file is in. |
| `services` | The services this repo calls: `name`, `kind`, matched `repo`, how it was matched, Datadog names, where the call was seen (`sources`), and `purpose`. `reason` says why it has no match or was not reviewed. |
| `services_checked` | `true` when the repo was a start repo, so its calls were looked up. `false` when it is only here as a related repo. `services` then lists only the services looked up to answer a question (section 5), or is empty. It does not mean that the repo calls nothing else. |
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

Order the problems by their highest severity, and write "None found." if there are none. In the table, write `Not matched` or `Not reviewed` where that applies, and `Outside Hubtel` for external services. When `services_checked` is `false`, write "Not looked up yet." in place of the table and leave out "Not reviewed". If `services` lists any, write "Only the services needed to answer a serious question were looked up." and keep the table and "Not reviewed". Otherwise always keep "Not reviewed", which lists only internal services, and write "None." if it is empty, so a gap is never mistaken for a clean result.

The redaction rules apply to both files. Name a service by its service name, not its address. An internal host that has no other name is written as `unnamed service ({what it is used for})`. The name of an external company or its public domain is fine.
