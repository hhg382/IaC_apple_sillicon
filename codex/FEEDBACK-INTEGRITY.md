# Static Integrity Review - k8scert

Review date: 2026-06-15
Worker: Static Integrity
Worktree: `/srv/projects/Kube/IaC_apple_sillicon-worktrees/20260615-131127/integrity`
Branch: `codex/worker-integrity-20260615-131127`

## Scope And Methodology

This review performed repository-local static analysis only. I did not run or attempt `kubectl`, `tart`, SSH, cluster access, VM operations, GUI automation, or screenshot capture. I did not edit teaching files or fix violations.

Mandatory briefing files were read completely, in order:

1. `codex/README.md`
2. `codex/01-project-context.md`
3. `codex/02-authoring-standards.md`
4. `codex/03-review-checklist.md`
5. `codex/04-tasks.md`
6. `codex/05-environment-commands.md`
7. `k8scert/CLAUDE.md`
8. `k8scert/.review-loop-state.json`
9. `k8scert/README.md`

Checks performed:

- Markdown backtick fence balance.
- Broken local image references.
- Prohibited inline-start ` ```text` fences.
- Bare expected-output fences after "예상 출력/기대 출력/출력 예시" labels.
- Command output represented as inline comments inside shell-like fences.
- Missing local Markdown link targets where statically verifiable.
- Suspicious absolute or placeholder paths, especially `~/sideproejct/...` and `ssh admin@<...-ip>`.
- Source document count policy and whether feedback files are accidentally included.

## Source Document Count Policy

Primary source corpus follows the policy embedded in `codex/03-review-checklist.md`: include `k8scert/**/*.md`, excluding files whose basename contains `FEEDBACK` and excluding basenames `README.md` and `CLAUDE.md`.

Static count result:

| Corpus | Count | Notes |
|:--|--:|:--|
| All Markdown under `k8scert/` | 110 | Includes feedback and metadata |
| Feedback files | 10 | Excluded from source-document counts |
| README/CLAUDE metadata files | 7 | Excluded from source-document counts |
| Primary source policy corpus | 93 | `01-05` plus `daily/*.md` |
| Non-feedback supplemental scan corpus | 100 | Primary source plus README/CLAUDE metadata |

Source corpus by certificate:

| Certificate | Source docs |
|:--|--:|
| CKA | 25 |
| CKAD | 19 |
| CKS | 19 |
| KCNA | 15 |
| KCSA | 15 |

Assessment: feedback files were not included in the 93-document source count. The count matches the loop-state convention that reports 93 source files.

## Command Log

Commands were run from `/srv/projects/Kube/IaC_apple_sillicon-worktrees/20260615-131127/integrity` unless noted.

| # | Exact command | Exit | Result summary |
|--:|:--|--:|:--|
| 1 | `pwd && git status --short --branch` | 0 | Confirmed worktree path and branch `codex/worker-integrity-20260615-131127`; no initial working-tree changes shown. |
| 2 | `nl -ba codex/README.md` | 0 | Required file read completely, 51 lines. |
| 3 | `nl -ba codex/01-project-context.md` | 0 | Required file read completely, 73 lines. |
| 4 | `nl -ba codex/02-authoring-standards.md` | 0 | Required file read completely, 87 lines. |
| 5 | `nl -ba codex/03-review-checklist.md` | 0 | Required file read completely, 82 lines. |
| 6 | `nl -ba codex/04-tasks.md` | 0 | Required file read completely, 100 lines. |
| 7 | `nl -ba codex/05-environment-commands.md` | 0 | Required file read completely, 59 lines. |
| 8 | `nl -ba k8scert/CLAUDE.md` | 0 | Required file read completely, 230 lines. |
| 9 | `nl -ba k8scert/.review-loop-state.json` | 0 | Required file read completely, 24 lines. |
| 10 | `nl -ba k8scert/README.md` | 0 | Required file read completely, 491 lines. |
| 11 | `python3 - <<'PY' ... PY` using the `codex/03-review-checklist.md` §A Python snippet | 0 | `펜스 홀수: 0 ✓`; `깨진 링크: 0 ✓`; ` ```text 펜스: 0 ✓`; `빈펜스 출력블록: 1 {'k8scert/CKS/daily/day14.md': 1}`. |
| 12 | `set -o pipefail` then `grep -rnE '^\s*#\s*(출력|기대|예상|결과|CONDITION|yes$|no$|ca\.crt)' k8scert --include='*.md' \| grep -v FEEDBACK` | 0 | Raw required grep found inline-comment output candidates across many files, including `k8scert/CKA/05-supplement.md`, `k8scert/KCSA/05-supplement.md`, `k8scert/CKA/04-tart-infra-practice.md`, and others. |
| 13 | `python3 - <<'PY' ... PY` extended scanner for source counts, fences, links, images, inline-comment candidates, and suspicious paths | 0 | `all_md=110 feedback=10 meta_readme_claude=7 source_policy=93 nonfeedback=100`; `fence_odd_count=0`; `text_fence_count=2`; `bare_output_fence_count=1`; `inline_comment_candidate_count=493`; `broken_image_count=1`; `broken_link_count=5`; `suspicious_path_placeholder_count=1002` before filtering generic instructional placeholders. |
| 14 | `nl -ba k8scert/CKS/daily/day14.md \| sed -n '340,356p'` | 0 | Verified the bare output fence at lines 344-352. |
| 15 | `ls -ld certification certification/etcd certification/cilium` | 2 | `certification/etcd` missing; `certification` and `certification/cilium` exist. |
| 16 | `nl -ba k8scert/CKA/01-concepts.md \| sed -n '2874,2883p'` | 0 | Verified broken `../../certification/etcd/` link location. |
| 17 | `nl -ba k8scert/CKS/daily/day08.md \| sed -n '1,12p'` | 0 | Verified `../day07.md` link location. |
| 18 | `nl -ba k8scert/KCNA/daily/day05.md \| sed -n '318,328p'` | 0 | Verified broken `../../certification/cilium/` from a daily file. |
| 19 | `python3 - <<'PY' ... PY` targeted placeholder counter | 0 | `sideproejct_path_count=330 files=89`; `ssh_admin_ip_placeholder_count=37 files=8`; generic placeholders and container `/home/...` paths were separated from actionable findings. |
| 20 | `python3 - <<'PY' ... PY` source vs non-feedback local link/image scanner | 0 | Source corpus: `image_refs=825 local_links=40 broken_images=0 broken_links=5`; non-feedback corpus: `image_refs=827 local_links=127 broken_images=1 broken_links=5`. |
| 21 | `python3 - <<'PY' ... PY` inline-comment candidate counter by source policy | 0 | Source corpus: `inline_comment_candidates=492 files=50`; non-feedback: `inline_comment_candidates=493 files=51`. |
| 22 | `python3 - <<'PY' ... PY` Markdown-row generator for inline-comment candidate detail | 0 | Generated grouped file/count/location rows used below. |
| 23 | `nl -ba k8scert/README.md \| sed -n '228,242p'` | 0 | Verified first ` ```text` output block in README. |
| 24 | `nl -ba k8scert/README.md \| sed -n '358,370p'` | 0 | Verified second ` ```text` output block in README. |
| 25 | `nl -ba k8scert/CKA/daily/day05.md \| sed -n '1074,1082p'` | 0 | Verified broken daily `../../certification/` local link. |
| 26 | `nl -ba k8scert/CKAD/daily/day06.md \| sed -n '932,940p'` | 0 | Verified broken daily `../../certification/cilium/` local link. |
| 27 | `find certification -maxdepth 1 -mindepth 1 -type d -printf '%f\n' \| sort` | 0 | Listed certification directories; no `etcd` or `rbac` directory exists. |
| 28 | `rg -n '^```text' k8scert --glob '*.md' --glob '!**/FEEDBACK*.md'` | 0 | Found `k8scert/README.md:235` and `k8scert/README.md:364`. |
| 29 | `rg -n '~/sideproejct/IaC_apple_sillicon' k8scert --glob '*.md' --glob '!**/FEEDBACK*.md'` | 0 | Raw output contained 330 matches; console output was long. Count-only command below is authoritative for totals. |
| 30 | `rg -n 'ssh\s+admin@<[^>]+(?:ip|IP)[^>]*>' k8scert --glob '*.md' --glob '!**/FEEDBACK*.md'` | 0 | Found 37 matches across 8 files. |
| 31 | `set -o pipefail` then count-only `rg`/`wc -l` commands for `sideproejct` and `ssh admin@<...-ip>` | 0 | `sideproejct_count=330`; `sideproejct_files=89`; `ssh_admin_ip_placeholder_count=37`; `ssh_admin_ip_placeholder_files=8`. |
| 32 | `test -e codex/FEEDBACK-INTEGRITY.md; printf 'exists_status=%s\n' "$?"` | 0 | `exists_status=1`, confirming this file did not exist before this report write. |

## Findings Table

| File | Location | Check type | Evidence | Severity | Recommended correction | Automatic or human judgment |
|:--|:--|:--|:--|:--:|:--|:--|
| `k8scert/CKS/daily/day14.md` | Lines 344-352 | Bare expected-output fence | A "기대 출력" label is followed by a bare fence containing tabular command output: `NAMESPACE   NAME ...` | HIGH | Replace the output table with a real terminal screenshot reference, or relabel as an explicit non-executed reference note outside an output fence. | Automatic |
| `k8scert/README.md` | Lines 235-240 and 364-369 | Prohibited `text` output fence | Two ` ```text` blocks contain expected command output for `kubectl get nodes` and SSH verification. | HIGH | Convert to actual screenshot references or non-output explanatory prose. README is metadata, but it is still learner-facing. | Automatic |
| `k8scert/CKA/01-concepts.md` | Line 2879 | Broken local Markdown link | `../../certification/etcd/` resolves outside the existing directory set; `certification/etcd` does not exist. | MED | Point to an existing local directory or external etcd reference; if a local etcd chapter is intended, create it separately. | Automatic |
| `k8scert/CKA/daily/day05.md` | Line 1079 | Broken local Markdown link | `../../certification/` from `k8scert/CKA/daily/` resolves to `k8scert/certification/`, which does not exist. | MED | Use `../../../certification/` or a specific existing target. The label mentions RBAC, but no `certification/rbac` directory exists. | Automatic |
| `k8scert/CKAD/daily/day06.md` | Line 937 | Broken local Markdown link | `../../certification/cilium/` from a `daily/` file resolves to `k8scert/CKAD/certification/cilium`, not repository-level `certification/cilium`. | MED | Use `../../../certification/cilium/`. | Automatic |
| `k8scert/CKS/daily/day08.md` | Line 7 | Broken local Markdown link | `[Day 7 참조: ../day07.md](../day07.md)` from `k8scert/CKS/daily/day08.md` resolves to `k8scert/CKS/day07.md`; actual sibling is `k8scert/CKS/daily/day07.md`. | MED | Use `day07.md` or `./day07.md`. | Automatic |
| `k8scert/KCNA/daily/day05.md` | Line 324 | Broken local Markdown link | `../../certification/cilium/` from a `daily/` file resolves under `k8scert/KCNA/`, not repository-level `certification/cilium`. | MED | Use `../../../certification/cilium/`. | Automatic |
| Multiple source files | 330 occurrences across 89 non-feedback files | Suspicious absolute/placeholder path | `~/sideproejct/IaC_apple_sillicon` appears as a kubeconfig/repo path. The path is absolute, user-specific, and misspells `sideproject`. | MED | Prefer repo-relative `kubeconfig/<cluster>.yaml`, `$(pwd)/kubeconfig/<cluster>.yaml`, or a clearly parameterized `$REPO_ROOT/kubeconfig/<cluster>.yaml`. | Automatic |
| Multiple source files | 37 occurrences across 8 non-feedback files | Suspicious SSH placeholder | `ssh admin@<...-ip>` appears despite the SSOT recommending VM aliases such as `ssh dev-master` and `ssh staging-master`. | MED | Replace runnable commands with VM alias forms. If the IP form is intentionally explained, keep it as prose and mark alias as the primary command. | Automatic candidate; human judgment for intentionally comparative prose |
| `k8scert/CLAUDE.md` | Line 81 | Broken local image reference in supplemental metadata scan | The extended scanner sees `images/파일.png` as a missing image. Context shows this is an instructional placeholder in the capture rule, not a source-document image. | LOW | No source-document correction required. If desired, escape or annotate the placeholder to avoid future automated false positives. | Human judgment |

## Inline Output Comment Candidate Detail

These are lines inside shell-like fences matching the required grep pattern. They are treated as HIGH candidates because output-as-comments violates §4① when the comment represents command result. Some matches such as `# 결과 확인` may be explanatory comments and need human judgment.

| File | Location | Evidence | Severity | Recommended correction | Automatic or human judgment |
|:--|:--|:--|:--:|:--|:--|
| `k8scert/CKA/02-examples.md` | 2 candidates at lines 1341, 2797 | `# 출력: staticPodPath: /etc/kubernetes/manifests` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKA/03-exam-questions.md` | 13 candidates at lines 440, 443, 446, 501, 504, 577, 583, 640, 698, 702, 1249, 3009 ... | `# yes` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKA/04-tart-infra-practice.md` | 60 candidates at lines 175, 195, 260, 392, 408, 416, 533, 558, 579, 589, 682, 691 ... | `# 출력 예시:` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKA/05-supplement.md` | 212 candidates at lines 98, 104, 109, 137, 143, 185, 191, 196, 316, 320, 324, 330 ... | `# 예상 출력:` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKA/daily/day01.md` | 6 candidates at lines 441, 765, 828, 882, 925, 927 | `# 출력: staticPodPath: /etc/kubernetes/manifests` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKA/daily/day02.md` | 3 candidates at lines 178, 333, 405 | `# 기대:` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKA/daily/day03.md` | 2 candidates at lines 387, 822 | `# 출력 예:` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKA/daily/day04.md` | 1 candidate at line 341 | `# 출력의 EXPIRES 컬럼이 각 인증서 만료일이다.` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKA/daily/day06.md` | 1 candidate at line 190 | `# ca.crt  namespace  token` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKA/daily/day07.md` | 1 candidate at line 363 | `# 출력 예: deployment "nginx" successfully rolled out` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKA/daily/day12.md` | 2 candidates at lines 250, 580 | `# 결과 확인` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKA/daily/day13.md` | 2 candidates at lines 1161, 1167 | `# 기대: wget: download timed out (또는 connection refused)` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKAD/02-examples.md` | 1 candidate at line 996 | `# 출력 예: 0x0000000000000400=cap_net_bind_service` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKAD/04-tart-infra-practice.md` | 1 candidate at line 2371 | `# 결과 확인` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKAD/daily/day11.md` | 2 candidates at lines 188, 705 | `# 출력 예:` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKAD/daily/day12.md` | 1 candidate at line 128 | `# 결과:` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKAD/daily/day13.md` | 6 candidates at lines 99, 103, 128, 622, 944, 989 | `# 결과: data.nginx.conf = "worker_processes auto;..."` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKAD/daily/day14.md` | 4 candidates at lines 855, 1372, 1409, 1414 | `# 기대: kubernetes.io/dockerconfigjson` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKS/02-examples.md` | 1 candidate at line 1531 | `# 결과 확인` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKS/03-exam-questions.md` | 9 candidates at lines 405, 407, 409, 411, 1240, 1799, 2619, 2728, 3555 | `# no` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKS/05-supplement.md` | 1 candidate at line 807 | `# 결과를 파일로 저장 (시험에서 파일 저장을 요구할 수 있음)` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKS/daily/day01.md` | 7 candidates at lines 1021, 1022, 1100, 1126, 1130, 1149, 1155 | `# 출력 예: Kubernetes v1.31.0` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKS/daily/day03.md` | 4 candidates at lines 829, 841, 861, 893 | `# 예상 출력(기본 배포 상태 - 전용 SA 미설정):` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKS/daily/day04.md` | 1 candidate at line 1039 | `# 출력: ca.crt  namespace  token` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKS/daily/day05.md` | 7 candidates at lines 321, 935, 1154, 1163, 1182, 1186, 1190 | `# 출력:` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKS/daily/day07.md` | 9 candidates at lines 307, 313, 490, 589, 593, 1062, 1150, 1508, 1742 | `# 기대: Error from server (Forbidden): pods "bad-pod" is forbidden:` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKS/daily/day08.md` | 4 candidates at lines 378, 472, 554, 1233 | `# 출력에 "runsc" 항목이 없으면 gVisor가 미설치 상태다` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKS/daily/day09.md` | 4 candidates at lines 693, 1133, 1134, 1158 | `# 결과 예시:` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKS/daily/day10.md` | 3 candidates at lines 479, 894, 931 | `# 결과에서 CRITICAL, HIGH 문제 확인` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKS/daily/day12.md` | 9 candidates at lines 194, 230, 268, 345, 391, 401, 449, 454, 501 | `# 기대 출력: Sensitive file read (user=root file=/etc/shadow container=nginx ...)` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKS/daily/day13.md` | 7 candidates at lines 579, 584, 737, 739, 741, 743, 745 | `# 출력이 없으면 시험 환경과 달리 미설치 상태 - CKS 시험장에는 사전 설치되어 있다.` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/CKS/daily/day14.md` | 2 candidates at lines 260, 923 | `# 출력 형식` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/KCNA/04-tart-infra-practice.md` | 1 candidate at line 149 | `# 출력이 없으면 기본 경로 ~/.kube/config를 사용한다.` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/KCNA/05-supplement.md` | 1 candidate at line 483 | `# 기대 출력: True` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/KCNA/daily/day01.md` | 1 candidate at line 1114 | `# 예상 출력: nginx, httpbin 등의 Deployment/Service/Pod가 표시됨` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/KCNA/daily/day02.md` | 1 candidate at line 173 | `# 예상 출력:` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/KCNA/daily/day03.md` | 1 candidate at line 935 | `# 예상 출력:` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/KCNA/daily/day04.md` | 2 candidates at lines 1072, 1076 | `# 기대 출력: yes` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/KCNA/daily/day05.md` | 1 candidate at line 627 | `# 예상 출력:` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/KCNA/daily/day06.md` | 1 candidate at line 809 | `# 예상 출력 (sidecar 주입된 경우):` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/KCNA/daily/day08.md` | 2 candidates at lines 791, 819 | `# 예상 출력:` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/KCNA/daily/day09.md` | 1 candidate at line 1237 | `# 예상 출력:` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/KCSA/01-concepts.md` | 1 candidate at line 1388 | `# 결과 확인` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/KCSA/02-examples.md` | 1 candidate at line 2288 | `# 출력: cosign.key (개인키), cosign.pub (공개키)` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/KCSA/04-tart-infra-practice.md` | 3 candidates at lines 3133, 3136, 3539 | `# 출력: ZGVtbzEyMwo=` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/KCSA/05-supplement.md` | 74 candidates at lines 274, 278, 286, 450, 454, 506, 510, 514, 624, 635, 753, 759 ... | `# 기대 출력: true` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/KCSA/daily/day01.md` | 3 candidates at lines 1239, 1456, 1457 | `# 출력: true 이면 설정 완료. 빈 값이면 미설정(기본 false)` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/KCSA/daily/day03.md` | 3 candidates at lines 281, 286, 291 | `# 기대 출력: yes` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/KCSA/daily/day04.md` | 3 candidates at lines 227, 251, 974 | `# 기대값: drwx------ (700) 이어야 한다. 더 넓으면 수정이 필요하다.` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |
| `k8scert/KCSA/daily/day05.md` | 4 candidates at lines 493, 865, 922, 935 | `# 출력은 실제 클러스터에서 캡처한 이미지를 참조한다 (미캡처)` | HIGH | Replace command-output comments with real terminal screenshot references or explicit non-output explanatory comments. | Automatic candidate; human judgment for explanatory comments |

## Summary Totals

Totals by check:

| Check | Source-corpus result | Supplemental/non-feedback result | Severity used |
|:--|--:|--:|:--|
| Unbalanced Markdown fences | 0 | 0 | N/A |
| Broken local image references | 0 | 1 illustrative metadata placeholder | LOW/manual |
| Prohibited `text` output fences | 0 | 2 in `k8scert/README.md` | HIGH |
| Bare expected-output fences | 1 | 1 | HIGH |
| Inline output-comment candidates | 492 across 50 files | 493 across 51 files | HIGH candidates |
| Broken local Markdown links | 5 | 5 | MED |
| `~/sideproejct/IaC_apple_sillicon` path occurrences | 330 across 89 files | 330 across 89 files | MED |
| `ssh admin@<...-ip>` placeholder occurrences | 37 across 8 files | 37 across 8 files | MED |
| Feedback files included in source count | 0 | N/A | Pass |

Totals by severity, counting candidate occurrences:

| Severity | Count | Composition |
|:--|--:|:--|
| HIGH | 495 | 492 inline output-comment candidates + 2 README `text` fences + 1 bare expected-output fence |
| MED | 372 | 5 broken local links + 330 suspicious `sideproejct` paths + 37 SSH IP placeholders |
| LOW | 1 | Non-source illustrative image placeholder in `k8scert/CLAUDE.md` |

Totals by grouped finding rows:

| Severity | Grouped rows |
|:--|--:|
| HIGH | 52 |
| MED | 7 |
| LOW | 1 |

## Limitations

- This was a static review only. I did not validate whether screenshots are genuine terminal captures, whether command outputs are semantically correct, or whether cluster-dependent procedures work.
- I did not validate external URLs.
- Link scanning covered inline Markdown links/images. Reference-style links, if present, were not deeply parsed.
- Inline output-comment matches are candidates. A human should decide whether each line is actual command output or merely an explanatory shell comment.
- Generic placeholders such as `<pod-name>`, `<namespace>`, and `<node>` were not treated as findings unless they matched the repository-specific suspicious patterns requested for review.

## Final Assessment

Static integrity does not pass cleanly. The primary blockers are §4① output-format issues: one remaining bare expected-output fence in a source document, two `text` output fences in the learner-facing README, and 492 inline output-comment candidates across 50 source files. Local image references in the 93-document source corpus are clean, Markdown fences are balanced, and feedback files are correctly excluded from source-document counts. Broken local links and systemic path/SSH placeholder patterns remain and should be corrected in teaching files by the main authoring process.
