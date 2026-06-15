# Static Remediation Report

Generated: 2026-06-15

## Scope

This branch applies static documentation remediation only. No `kubectl`, `tart`, SSH, cluster access, VM operations, GUI automation, screenshot capture, or generated screenshots were performed.

## Reconciled Static Report Inputs

The earlier static branch included `codex/REMEDIATION-REPORT.md`; the complete branch replaced it with the seven-file report suite. Unique accurate information from the static report was preserved here instead of retaining the duplicate report file:

- Static branch: `codex/k8scert-static-remediation-20260615-134216` at `6cbd34f3d5991d0e153451234246b3f4694c5e46`.
- Complete branch: `codex/k8scert-complete-remediation-20260615-141648` at `af1261ea53a17d3d6cfa886601a8840193cf579b`.
- Common review baseline: `0d232334f84d1f0c7be7a5078b6ef4df382dddac`.
- Files changed by certification: CKA 5, CKAD 5, CKS 5, KCNA 11, KCSA 8, root README 1.
- Static findings accepted: 35 grouped findings.
- False positives or narrowed findings: 8 grouped decisions.
- Partial fixes remaining capture-dependent or intentionally narrow: 9 grouped areas.
- Live capture tasks restored after reconciliation: 27 pending tasks in `codex/NEXT-CAPTURE-TASKS.md`.

## Integrated Worker Commits

| Worker | Commit | Files | Result |
|:--|:--|--:|:--|
| CKA | `316cc79` | 5 | Fixed missing etcd/RBAC links, repo-root kubeconfig setup, and platform/prod mutation wording. |
| CKS | `ae3f6b5` | 5 | Fixed CKS version wording, webhook ordering, broken Day 7 link, Day 12 cluster safety split, and Day 14 output blocker. |
| CKAD | `316124a` | 5 | Added repo-root preflight, daily closing structure, and capture-required notes for output gaps. |
| KCNA | `ff0cc97` | 11 | Corrected CNCF status facts, Cilium/kube-proxy framing, and demo resource name drift. |
| KCSA | `1715854` | 8 | Reframed KCSA shortened practice exam, normalized SSH commands, added Mermaid diagram, and restored daily closing blocks. |
| static-integrity/root | `b2d9800` | 1 | Removed learner-facing root README `text` output fences and replaced them with capture tasks. |

## Findings Closed

| Finding group | Before | Static result |
|:--|:--|:--|
| CKS Day 14 bare expected-output fence | 1 source blocker | Replaced with honest capture-required note. |
| Root README learner-facing `text` output fences | 2 blockers | Replaced with commands plus `CAP-ROOT-*` capture notes. |
| Broken local Markdown links | 5 confirmed links | Corrected to existing repository paths or official docs. |
| Platform/prod destructive examples | Multiple high-risk examples | Reframed platform/prod as read-only and moved local mutation to dev/staging. |
| User-specific paths | Representative blocker paths | Added repo-root/kubeconfig setup in high-impact files. |
| SSH placeholder commands | Representative runnable placeholders | Replaced with VM aliases or explicitly non-runnable templates. |
| KCNA maturity/status drift | Conflicting OpenTelemetry/Kyverno/CRI-O/etc. states | Updated to official CNCF project-page facts with a 2026-06-15 verification basis. |
| CKS webhook order claim | Stable same-kind ordering implied | Updated to Kubernetes guidance not to depend on mutating webhook invocation order. |
| KCSA Day 10 exam framing | 50 questions/75 minutes treated as exam-equivalent | Reframed as shortened practice and aligned with LF multiple-choice timing/pass guidance. |

## Official Fact Sources Used

- Linux Foundation CKS page: CKS is Kubernetes v1.34 and aligns with the newest minor approximately 4-8 weeks after release: <https://training.linuxfoundation.org/certification/certified-kubernetes-security-specialist/>
- Linux Foundation KCSA page and multiple-choice FAQ: KCSA is a 90-minute multiple-choice exam, and LF multiple-choice exams require 75% or higher: <https://training.linuxfoundation.org/certification/kubernetes-and-cloud-native-security-associate-kcsa/> and <https://docs.linuxfoundation.org/tc-docs/certification/faq-mc>
- Kubernetes admission webhooks: <https://kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/> and <https://kubernetes.io/docs/concepts/cluster-administration/admission-webhooks-good-practices/>
- Kubernetes deprecated API migration guide: <https://kubernetes.io/docs/reference/using-api/deprecation-guide/>
- CNCF project pages for OpenTelemetry, Kyverno, CRI-O, Argo, Flux, Istio, and Falco.
- Cilium kube-proxy replacement docs: <https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/>
- etcd docs: <https://etcd.io/docs/>

## Remaining Static Risk

| Risk | Status |
|:--|:--|
| Many broad inline-output comment candidates remain in long supplemental files | Documented as residual; high-signal blockers were corrected, but exhaustive conversion requires live captures or a larger text-only policy decision. |
| Existing image authenticity | Not validated on this host. |
| `.review-loop-state.json` | Not edited because it records a separate live review loop that this static branch cannot verify. |
| Time-sensitive official facts | Updated with 2026-06-15 sources, but candidates should re-check official pages near exam day. |

## Review Totals

Baseline review totals from `codex/FEEDBACK-SUMMARY.md`: HIGH 47 / MED 56 / LOW 13 certification findings across 93 teaching source files.

Static remediation accepted 35 grouped findings. Conservative remaining estimate: HIGH about 32 / MED about 41 / LOW about 9, with most remaining HIGH items capture/live-evidence dependent.

## Rejected During Reconciliation

- `codex/REMEDIATION-REPORT.md` itself was not retained because its unique content is now integrated into this report and the final release report.
- The complete branch's reduced 15-task capture backlog was rejected as incomplete; the reconciled branch restores all 27 valid pending tasks from the static branch in the final schema.
- The static branch's unescaped table pipes and base64-looking example encryption key were rejected because they caused Markdown/secret-scan noise; the complete branch's validation-safe forms were retained.
