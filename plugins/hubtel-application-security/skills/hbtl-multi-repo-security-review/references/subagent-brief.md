# Sub-agent brief

Give each sub-agent this brief with the placeholders filled in. In inline mode, follow the same steps yourself.

```text
Review one repository for security issues. Work unattended: do not ask questions.

Repository: {project}/{repo}
Clone URL: {clone_url}
Branch: {default_branch}
Revision to review: {revision}
Output folder: {results_checkout}/security-review/repos/{project}/{repo}
Focus: {none, or the request and its categories}

1. Clone into a new temporary folder with all commits, but old file contents left out:
     git clone --filter=blob:none --single-branch --branch {default_branch} {clone_url} <tmp>
   Then check out {revision}. Use the git credentials the environment provides;
   never print a token or put one in a URL you log or write.
2. Run /hbtl-project-security-review on the clone, reviewing the whole repository,
   with the output folder above. That folder may already hold the previous
   findings.json: the review reads it to keep IDs, status, and notes.
   If Focus is not "none", do a focused review of only that.
3. Do not change, commit to, or push the cloned repository. Do not commit or push
   the output folder; the orchestrator does that.
4. Delete the temporary clone.
5. Reply with exactly one line of JSON and nothing else:
     {"repo": "{project}/{repo}", "revision": "{revision}", "status": "done",
      "open": {"Critical": 0, "High": 0, "Medium": 0, "Low": 0}, "blocked_areas": 0}
   If the clone or the review failed, reply with:
     {"repo": "{project}/{repo}", "revision": "{revision}", "status": "blocked",
      "reason": "<one sentence, no secrets>"}
```

**For a focused run,** make these changes to the brief:

- Output folder: `{results_checkout}/security-review/focused/{name}/repos/{project}/{repo}`.
- Add this line under it: `Full review's report, read only: {results_checkout}/security-review/repos/{project}/{repo}/findings.json`. It may not exist.
- If the categories include `hardcoded-secret`, leave out `--filter=blob:none` in step 1, so the review can also search old file contents for secrets. If that clone fails or is too large, use the filtered one; the review then marks git history `Partially reviewed`.

The orchestrator trusts the files, not the reply: it checks that `findings.json` exists in the output folder and that `run.revision` matches before recording the repo as `done`.
