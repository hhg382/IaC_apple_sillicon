# Master Remediation Plan

Generated: 2026-06-15

## Baseline

- Required base commit: `0d232334f84d1f0c7be7a5078b6ef4df382dddac`
- Authoritative reconciliation branch: `codex/k8scert-reconciled-20260615-143719`
- Compared static branch: `codex/k8scert-static-remediation-20260615-134216`
- Compared complete branch: `codex/k8scert-complete-remediation-20260615-141648`
- Fork target: `https://github.com/hhg382/IaC_apple_sillicon`
- Review mode on this host: `STATIC_ONLY`

This plan reconciles the independently diverged static and complete remediation branches without restarting blindly. The Linux host cannot perform macOS Terminal captures, tart VM operations, SSH-to-VM checks, or Kubernetes command validation, so the branch separates static source remediation from live capture continuation.

## Goals

| Goal | Status | Evidence |
|:--|:--|:--|
| Preserve the reviewed baseline and create a unique integration branch | DONE | Branch created from `0d232334f84d1f0c7be7a5078b6ef4df382dddac`. |
| Apply certification-specific static remediation in isolated worktrees | DONE | Six worker commits were created under `/srv/projects/Kube/IaC_apple_sillicon-worktrees/20260615-141648/`. |
| Reconcile static vs complete branch semantics | DONE | Direct two-tip comparison found 11 differing files; all 27 capture tasks from the static branch were restored and the seven-file complete report suite was preserved. |
| Fix source-integrity blockers that do not require live capture | DONE | Broken Markdown links, unsafe local mutation wording, root README output fences, and the CKS Day 14 bare output fence were remediated. |
| Correct high-risk factual claims with official sources | DONE | CKS exam version, admission webhook order, KCNA CNCF status, Cilium kube-proxy replacement, KCSA exam framing, and missing etcd local reference were updated. |
| Capture real terminal evidence | BLOCKED_ON_ENVIRONMENT | This host is Linux x86_64 and lacks `tart`, `kubectl`, `screencapture`, `osascript`, and kubeconfig files. |
| Provide a macOS continuation prompt | DONE | `codex/NEXT-MACOS-CAPTURE-PROMPT.md` documents the next safe live-capture pass. |

## Parallel Worktree Architecture

| Worker | Worktree | Integrated commit | Scope |
|:--|:--|:--|:--|
| CKA | `.../20260615-141648/cka` | `316cc79` | CKA safety, path, link, and local reproduction fixes. |
| CKS | `.../20260615-141648/cks` | `ae3f6b5` | CKS official version, webhook, Day 12 safety, and Day 14 integrity fixes. |
| CKAD | `.../20260615-141648/ckad` | `316124a` | CKAD repo-root setup, daily structure, and pending capture notes. |
| KCNA | `.../20260615-141648/kcna` | `ff0cc97` | CNCF status, Cilium/kube-proxy framing, and demo resource normalization. |
| KCSA | `.../20260615-141648/kcsa` | `1715854` | KCSA exam framing, SSH normalization, Mermaid conversion, and daily structure. |
| static-integrity/root | `.../20260615-141648/root` | `b2d9800` | Root README output-fence blockers and capture notes. |

All workers were static-only. None ran `kubectl`, `tart`, SSH, cluster access, VM operations, GUI automation, or screenshot capture.

## Work Order

1. Apply validated static remediation commits from isolated workers.
2. Generate the new release reports required by this prompt.
3. Classify live capability and create capture backlog in the required table schema.
4. Run allowlist, Markdown, conflict-marker, secret, and `git diff --check` validations.
5. Commit and push only the reconciled branch to the authenticated fork.

## State File Decision

`k8scert/.review-loop-state.json` was inspected but not updated. Its current values describe a separate screenshot-heavy review loop and include live state that this Linux host cannot verify. Updating it from this branch would risk overwriting real macOS capture progress with static-only assumptions.

## Readiness Decision

Decision: `READY_FOR_MACOS_CAPTURE`

Static blockers in scope were remediated, but live capture and command authenticity remain intentionally incomplete until a macOS Apple Silicon/tart environment performs the next pass.
