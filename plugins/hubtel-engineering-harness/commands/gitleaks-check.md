---
name: gitleaks-check
description: Verify Aqua CLI and Gitleaks pre-push hook setup, scan unpushed commits for secrets, and remediate any findings.
---

# Gitleaks & Aqua Secret Check

Load and follow the `hbtl-gitleaks-guard` skill, then run these steps in order:

1. **Verify setup:**
   - Check `aqua --version`, `gitleaks version`, `git config --show-origin --get core.hooksPath`, and `ls -la ~/.hubtel-aqua/git-hooks/pre-push`.
   - If Aqua, Gitleaks, or the `~/.hubtel-aqua/git-hooks` pre-push hook is missing or misconfigured, report what is missing and instruct the engineer to run:
     ```bash
     npm install -g @hubtel/aqua-cli@latest && aqua setup
     ```
2. **Scan unpushed commits:**
   - Run `gitleaks git --no-banner --verbose --redact --log-opts="HEAD --not --remotes=origin"` (first confirming `git rev-list --count HEAD --not --remotes=origin` succeeds).
3. **Remediate any findings:**
   - If Gitleaks flags any secret, follow `hbtl-gitleaks-guard` Section 3: replace the hardcoded value with config/secret storage, warn the engineer to rotate any real credential, ask before rewriting the offending commit(s) or force-pushing, and re-run the scan until clean.
   - Never use `git push --no-verify` to bypass a finding.
