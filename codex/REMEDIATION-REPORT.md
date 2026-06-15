# K8s 교재 정적 보완 1차 결과

## 1. Baseline

- Review branch: `codex/k8scert-review-20260615-131127`
- Review commit: `0d232334f84d1f0c7be7a5078b6ef4df382dddac`
- Upstream baseline reviewed: `eaff334527c13db9d763f4ae28f1adc744e4de49`
- Remediation branch: `codex/k8scert-static-remediation-20260615-134216`
- Date: `2026-06-15`
- Limitation: this was a static documentation pass. No `kubectl`, `tart`, SSH, VM operation, cluster access, GUI automation, screenshot capture, image generation, or live validation was performed.

## 2. Summary

| Area | Result |
|:--|:--|
| Files changed by certification | CKA 5, CKAD 5, CKS 5, KCNA 11, KCSA 8, root README 1 |
| Static findings accepted | 35 grouped static findings |
| False positives or narrowed findings | 8 grouped decisions |
| Partial fixes | 9 grouped areas remain capture-dependent or intentionally narrow |
| Live capture tasks created | 27 tasks in `codex/NEXT-CAPTURE-TASKS.md` |
| Before totals from Codex review | HIGH 47 / MED 56 / LOW 13 certification findings, plus integrity blockers |
| Estimated remaining after static pass | HIGH about 32 / MED about 41 / LOW about 9. This is a conservative estimate, not a regenerated full review. Most remaining HIGH items are screenshot/live-evidence gaps. |

The following static blockers are closed in source text: the CKS Day 14 bare expected-output fence, the two learner-facing README `text` output fences, and the five confirmed broken local Markdown links. Live screenshot and command-result authenticity remain unvalidated.

## 3. Implemented changes

| Cert | File | Feedback issue | Change applied | Verification | Status |
|:--|:--|:--|:--|:--|:--|
| CKA | `CKA/01-concepts.md` | Broken local etcd link | Replaced missing local `certification/etcd/` link with official etcd docs; kept existing containerd local link. | Static link target review. | `FIXED_STATIC` |
| CKA | `CKA/daily/day05.md` | Broken daily `certification/` relative path | Corrected to repository-level `../../../certification/` and clarified RBAC uses official docs. | Static path resolution. | `FIXED_STATIC` |
| CKA | `CKA/04-tart-infra-practice.md` | User-specific path, context ambiguity, platform mutation | Added repo-root/kubeconfig setup, switched local destructive labs to staging/dev, and kept platform observations read-only. | Manual diff review and `git diff --check`. | `PARTIAL_CAPTURE_REQUIRED` |
| CKA | `CKA/daily/day03.md`, `CKA/daily/day08.md` | Actual prod mutations in local labs | Reframed `prod` as fictional exam context and added safe dev local reproduction. | Manual second review. | `PARTIAL_CAPTURE_REQUIRED` |
| CKAD | `CKAD/daily/day06.md` | Broken Cilium link | Corrected to `../../../certification/cilium/`. | Static path resolution. | `FIXED_STATIC` |
| CKAD | `CKAD/04-tart-infra-practice.md` | Repo-root preflight ambiguity | Added `REPO_ROOT` and explicit dev kubeconfig setup. | Manual diff review. | `PARTIAL_CAPTURE_REQUIRED` |
| CKAD | `CKAD/daily/day02.md`, `day04.md`, `day14.md` | Daily closing structure gaps | Added concise self-check/details, exam tips, navigation, and further reading where missing. | Manual second review. | `FIXED_STATIC` |
| CKAD | `CKAD/daily/day04.md`, `day14.md` | Output-as-text/comment candidates | Converted representative output examples to pending capture notes with IDs. | No fabricated output added. | `PARTIAL_CAPTURE_REQUIRED` |
| CKS | `CKS/daily/day14.md` | Bare expected-output fence | Removed the environment-specific output table; retained verification command and added `CAP-CKS-001`. | Bare-fence scan. | `PARTIAL_CAPTURE_REQUIRED` |
| CKS | `CKS/daily/day08.md` | Broken Day 7 link | Corrected `../day07.md` to `day07.md`. | Static path resolution. | `FIXED_STATIC` |
| CKS | `CKS/05-supplement.md` | Incorrect admission webhook order guarantee | Replaced stable-order claim with official Kubernetes behavior: mutating before validating, no reliance on mutating order, idempotence, reinvocation, final validation. | Official docs checked 2026-06-15. | `FIXED_STATIC` |
| CKS | `CKS/daily/day06.md` | CKS Kubernetes version outdated | Updated to Linux Foundation CKS v1.34 wording with verification date and exam-day verification advice. | Official LF page checked 2026-06-15. | `FIXED_STATIC` |
| CKS | `CKS/daily/day12.md` | platform/dev safety conflict | Split platform/prod read-only observation from dev/staging mutation and cleanup instructions. | Manual second review. | `PARTIAL_CAPTURE_REQUIRED` |
| KCNA | `KCNA/03-exam-questions.md`, `05-supplement.md`, `daily/day06.md`-`day10.md` | CNCF maturity/status drift | Updated OpenTelemetry, Kyverno, CRI-O, Argo, Flux, Istio, Falco facts with 2026-06-15 verification notes. | Official CNCF pages checked. | `FIXED_STATIC` |
| KCNA | `KCNA/04-tart-infra-practice.md` | Cilium/kube-proxy mismatch | Distinguished replacement mode, coexistence, and live-state inspection; did not claim current cluster state. | Official Cilium docs checked. | `PARTIAL_CAPTURE_REQUIRED` |
| KCNA | `KCNA/daily/day05.md` | Broken Cilium link | Corrected to `../../../certification/cilium/`. | Static path resolution. | `FIXED_STATIC` |
| KCNA | `KCNA/daily/day03.md`, `day05.md`, `day08.md` | `nginx` vs `nginx-web` confusion | Corrected confirmed demo-stack references; kept standalone labs only where creation/cleanup is explicit. | Manual second review. | `PARTIAL_CAPTURE_REQUIRED` |
| KCSA | `KCSA/daily/day10.md` | Contradictory KCSA exam condition | Reframed as 50-question shortened practice; official KCSA duration 90 minutes and LF multiple-choice pass threshold 75%; practice target `38/50`. | Official LF sources checked 2026-06-15. | `FIXED_STATIC` |
| KCSA | `KCSA/04-tart-infra-practice.md`, `05-supplement.md`, `daily/day03.md` | SSH/IP placeholder ambiguity | Replaced runnable `ssh admin@<...>` forms with VM aliases or explicit IP templates. | Static search on changed files. | `FIXED_STATIC` |
| KCSA | `KCSA/05-supplement.md` | Non-directory ASCII concept diagram | Converted opening security-mechanism diagram to monochrome Mermaid with caption. | Mermaid init included. | `FIXED_STATIC` |
| KCSA | `KCSA/daily/day02.md`, `day04.md`, `day06.md` | Daily closing structure gaps | Added self-check/details, exam tips, further reading, and navigation. | Manual second review. | `FIXED_STATIC` |
| KCSA | `KCSA/05-supplement.md` | Output-as-comment concentration | Cleaned representative high-signal comments and added capture markers; did not sweep all 71 remaining candidates. | Scope-bound manual review. | `PARTIAL_CAPTURE_REQUIRED` |
| ROOT | `k8scert/README.md` | Learner-facing `text` output fences | Replaced two text output fences with commands plus `CAP-ROOT-001/002` capture notes. | `^```text` scan. | `PARTIAL_CAPTURE_REQUIRED` |
| ROOT | `k8scert/CLAUDE.md` | Placeholder image false positive | Not edited; prior integrity finding was an instructional placeholder, not a source image link. | Manual review. | `REJECTED_FALSE_POSITIVE` |

## 4. Official fact checks

| Claim | Previous wording | Corrected wording | Official source | Verification date | Affected files |
|:--|:--|:--|:--|:--|:--|
| CKS exam Kubernetes version | K8s 1.31+ / old CKS URL | CKS official page currently says exam is based on Kubernetes v1.34; verify current page and run `kubectl version` during exam. | <https://training.linuxfoundation.org/certification/certified-kubernetes-security-specialist/> | 2026-06-15 | `CKS/daily/day06.md` |
| Admission webhook ordering | Same-kind webhooks run by declared/alphabetical order | Mutating webhooks run before validating webhooks, but mutating webhook order is not a stable contract; write idempotent webhooks and use validating webhooks for final-state guarantees. | <https://kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/>; <https://kubernetes.io/docs/concepts/cluster-administration/admission-webhooks-good-practices/> | 2026-06-15 | `CKS/05-supplement.md` |
| KCNA CNCF maturity states | OpenTelemetry/Kyverno/CRI-O/Falco and others were inconsistent or stale | Updated status/date notes: Kyverno Graduated 2026-03-16; OpenTelemetry Graduated 2026-05-11; CRI-O Graduated 2023-07-19; Argo Graduated 2022-12-06; Flux Graduated 2022-11-30; Istio Graduated 2023-07-12; Falco Graduated 2024-02-29. | Official CNCF project pages for Kyverno, OpenTelemetry, CRI-O, Argo, Flux, Istio, Falco | 2026-06-15 | KCNA status tables and daily files |
| KCNA Cilium/kube-proxy environment | dev lab assumed kube-proxy resources despite Cilium replacement context | Documents now distinguish kube-proxy replacement, coexistence, and live inspection before following the lab. | <https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/> | 2026-06-15 | `KCNA/04-tart-infra-practice.md` |
| KCSA exam conditions | 50 questions, 75 minutes, 34/50 pass treated as exam-like | Official KCSA page lists a 90-minute multiple-choice exam; LF MC FAQ uses 75% passing threshold. Day 10 is now a shortened 50-question practice with `38/50` target. | <https://training.linuxfoundation.org/certification/kubernetes-and-cloud-native-security-associate-kcsa/>; <https://docs.linuxfoundation.org/tc-docs/certification/faq-mc> | 2026-06-15 | `KCSA/daily/day10.md` |
| etcd reference | Local `certification/etcd/` chapter implied | Local chapter is absent; link now uses official etcd docs. | <https://etcd.io/docs/> | 2026-06-15 | `CKA/01-concepts.md` |

## 5. Capture backlog summary

| Cert | Count | Highest-priority tasks | Safety classes |
|:--|--:|:--|:--|
| CKA | 7 | kubeconfig preflight, staging etcd, dev drain/uncordon | READ_ONLY, DEV_MUTATION, STAGING_MUTATION |
| CKAD | 6 | dev preflight, output replacements for day04/day14 | READ_ONLY, DEV_MUTATION |
| CKS | 4 | ImagePolicyWebhook lookup, Falco, Audit, incident cleanup | READ_ONLY, STAGING_MUTATION |
| KCNA | 4 | Cilium/kube-proxy mode, demo `nginx-web`, delivery stack | READ_ONLY, DEV_MUTATION |
| KCSA | 4 | Kyverno policy, seccomp/audit, cert expiry | READ_ONLY, DEV_MUTATION |
| ROOT | 2 | quick-start nodes and SSH verification | READ_ONLY |

Highest priority order for the capture pass is: P0 integrity blockers and environment claims first (`CAP-ROOT-001`, `CAP-ROOT-002`, `CAP-CKS-001`, `CAP-CKA-001`, `CAP-KCNA-001`), then security deny/allow evidence (`CAP-CKS-002`, `CAP-CKS-003`, `CAP-KCSA-001`), then representative core-lab success screens.

## 6. Residual risks

- Live Kubernetes behavior was not validated.
- Screenshot authenticity and image contents were not checked.
- Tool/version-dependent commands such as Trivy, Falco, Sysdig, Kyverno, Gatekeeper, Istio, gVisor, metrics-server, kubeadm, and Cilium remain environment-dependent.
- Broad `~/sideproejct/IaC_apple_sillicon` occurrences and many inline output-comment candidates remain outside this narrow static pass.
- KCSA `05-supplement.md` intentionally still has many output-comment candidates; only representative high-signal cases were remediated.
- Some official facts are time-sensitive. Documents now include verification dates, but candidates must re-check official pages near exam day.

## 7. Recommended next phase

1. Boot the tart environment from macOS with the normal repository scripts and regenerate kubeconfigs.
2. Capture P0 read-only checks first: root quick start, CKA/CKAD kubeconfig preflights, KCNA Cilium mode, CKS ImagePolicyWebhook presence.
3. Capture dev/staging mutation tasks next, one certification at a time, cleaning resources after each task.
4. Replace only the marked `실측 필요` notes with real terminal PNG references and concise captions.
5. Run the full Markdown/link/fence/secret/allowlist validation again.
6. Perform a second static review of every newly edited file and keep capture notes for anything still unverified.
