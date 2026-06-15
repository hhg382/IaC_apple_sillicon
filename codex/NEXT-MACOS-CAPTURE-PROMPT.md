# Next macOS Capture Prompt

Use this prompt on a macOS Apple Silicon host that has access to the real tart-based clusters.

```markdown
You are resuming the k8scert reconciled remediation workflow after a STATIC_ONLY Linux branch reconciliation pass.

Repository:
- Fork: https://github.com/hhg382/IaC_apple_sillicon
- Branch to continue from: codex/k8scert-reconciled-20260615-143719

Start with verification:

cd /srv/projects/Kube/IaC_apple_sillicon
git status --short
git branch --show-current
uname -s
uname -m
command -v tart
command -v kubectl
command -v screencapture
command -v osascript
test -x scripts/capture-shot.sh
find kubeconfig -maxdepth 2 -type f -print

Required behavior:

1. Do not fabricate or generate screenshots. Use only genuine macOS Terminal screenshots from `scripts/capture-shot.sh` or an equivalent real capture process.
2. Do not run destructive tasks on `platform` or `prod`.
3. Read the final reconciled `codex/NEXT-CAPTURE-TASKS.md` before running captures. It contains 27 pending tasks; run P0 read-only tasks before any mutation task.
4. Run dev/staging mutation tasks only when preconditions are satisfied and cleanup is explicit.
5. For every successful capture:
   - verify the PNG exists;
   - visually confirm it shows the requested command and output;
   - add the image reference to the corresponding source Markdown;
   - mark the task status in `codex/NEXT-CAPTURE-TASKS.md`.
6. If a precondition is missing, do not improvise a fake result. Leave the task pending and record the block reason.
7. Do not edit scripts, manifests, config, `CLAUDE.md`, `.review-loop-state.json`, or feedback files unless a human maintainer explicitly authorizes that change in the new session.
8. After capture edits, run the full allowlist, Markdown/link/image, conflict-marker, secret, and `git diff --check` validations.
9. Commit to a new unique branch on the authenticated user's fork only. Do not push upstream or any `main` branch. Do not force-push. Do not create or merge a pull request.

Primary files to read before capture:

- `codex/MASTER-REMEDIATION-PLAN.md`
- `codex/NEXT-CAPTURE-TASKS.md`
- `codex/LIVE-CAPTURE-REPORT.md`
- `codex/FINAL-RELEASE-REPORT.md`
- `k8scert/CLAUDE.md`
- `k8scert/README.md`
```
