---
name: hbtl-gitleaks-guard
description: >-
  Verify Aqua CLI and the Gitleaks pre-push hook are installed and active, scan
  local commits for secrets before pushing, and remediate Gitleaks findings when
  a push or PR build is blocked. Use whenever pushing code, setting up a repo,
  or resolving a Gitleaks secret-scan failure.
---

# Hubtel Gitleaks & Aqua Secret Guard

Keeps credentials out of Hubtel repositories by enforcing local pre-push secret scanning via **Aqua CLI** (`aqua setup`) and **Gitleaks**, and providing a safe remediation workflow when a secret is flagged.

## 1. Verify Aqua + Gitleaks Setup

Run these checks before pushing or when troubleshooting a missing scan:

```bash
aqua --version
gitleaks version
git config --show-origin --get core.hooksPath
ls -la ~/.hubtel-aqua/git-hooks/pre-push
```

Expected state:
- `aqua` is installed on `PATH`.
- `gitleaks` is installed on `PATH`.
- `core.hooksPath`, run inside the repository, is `~/.hubtel-aqua/git-hooks` (expanded). Do not check with `--global` only: a repository value, such as the one Husky sets, overrides it and the Aqua hook never runs. In that case leave the repository's hooks alone, run the scan in Section 2 before every push, and tell the engineer.
- `~/.hubtel-aqua/git-hooks/pre-push` exists and is executable (`0700`).

### If anything is missing or outdated

Do **not** hand-edit `~/.hubtel-aqua/git-hooks/pre-push` (Aqua verifies exact file content). Instead, instruct the engineer to run:

```bash
npm install -g @hubtel/aqua-cli@latest && aqua setup
```

If `git config --global core.hooksPath` points to a different custom directory, unset it (`git config --global --unset core.hooksPath`) or chain Gitleaks into the existing `pre-push` hook, then re-run `aqua setup`.

## 2. Scan Local Commits Before Pushing

To check unpushed commits on the current branch without pushing:

```bash
git rev-list --count HEAD --not --remotes=origin && gitleaks git --no-banner --verbose --redact --log-opts="HEAD --not --remotes=origin"
```

- Exit `0`, `no leaks found`, and commits scanned → safe to push. Gitleaks also exits `0` when it scans nothing, so `0 commits scanned` is only fine when the first command printed `0`.
- Non-zero exit → remediate before pushing (Section 3).

## 3. Remediate a Gitleaks Finding (Push or PR Blocked)

When Gitleaks blocks a `git push` or a PR build:

1. **Read the redacted finding** — note `RuleID`, `File`, `Line`, and `Commit`. Never print or echo the raw secret value into chat, logs, or commit messages.
2. **Confirm real secret vs. false positive:**
   - **Real credential / API key / private key / connection string:**
     1. **If the commit was ever pushed, tell the engineer to rotate the credential first.** Rewriting history does not make it safe again.
     2. Replace the hardcoded value with an environment variable, user-secrets, or Hubtel Secrets / Key Vault reference.
     3. **Remove the secret from git history on the feature branch, after the engineer agrees to the rewrite** — simply deleting it in a new commit is **not** enough because Gitleaks scans every commit in the PR range:
        - If it is in the latest commit: `git add <file> && git commit --amend --no-edit`.
        - If it is in an earlier unmerged commit on your branch: rewrite that commit with `git rebase -i <base>` (or `git filter-repo` for deeper history), then re-scan.
        - Never rewrite `main`, `master`, `development` or a branch others use. If the branch was already pushed, ask before force-pushing and use `--force-with-lease`.
   - **Verified false positive** (e.g., synthetic test fixture or non-secret hash):
     - Prefer replacing it with an obviously synthetic placeholder or generating it at test runtime.
     - Only if unavoidable, add the finding's `Fingerprint` to `.gitleaksignore` with a brief comment explaining why it is not a secret.
3. **Re-verify** — run the local scan (Section 2) and confirm `no leaks found`, then push normally (no `--no-verify`).

## 4. Non-Negotiable Rules

- **Never** run `git push --no-verify` to bypass Gitleaks unless the engineer explicitly requests it for a verified exception — and warn them that not every repository has a PR secret scan, so nothing may catch it later.
- **Never** paste raw secret values into responses, issues, or PR descriptions.
- **Never** weaken or delete `~/.hubtel-aqua/git-hooks/pre-push` to make a push succeed.
