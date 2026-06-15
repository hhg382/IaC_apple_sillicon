# Codex 전체 검토 요약

## 1. 검토 범위와 제약

- Repository revision reviewed: `eaff334527c13db9d763f4ae28f1adc744e4de49` (`2026-06-15T00:52:46+09:00`)
- Review date: `2026-06-15`
- 검토 방식: repository-local static review only. `kubectl`, `tart`, SSH, cluster access, VM operations, GUI automation, screenshot capture는 수행하지 않았다.
- 권한 충돌: `codex/`와 `k8scert/CLAUDE.md`는 기본적으로 Codex의 commit/push를 금지하지만, 이번 사용자 지시가 인증된 fork의 새 branch에 한해 commit/push를 명시 승인했다. 교육 원문 수정 금지는 그대로 유지했다.
- 검토 파일 수: 총 93개 teaching Markdown source documents. `README.md`, `CLAUDE.md`, 모든 `FEEDBACK*.md`는 source review count에서 제외했다.
- 자격증별 파일 수: CKA 25, CKAD 19, CKS 19, KCNA 15, KCSA 15.
- 전체 certification issue totals: HIGH 47 / MED 56 / LOW 13.

## 2. Certification comparison table

| 자격증 | 검토 파일 | 단독합격 추정 | 평균 가독성 | 평균 스토리 | HIGH | MED | LOW | 주요 위험 |
|:--|--:|:--|:--:|:--:|--:|--:|--:|:--|
| CKA | 25 | O 13 / 조건부 10 / X 2 | 3.9 | 3.9 | 6 | 12 | 4 | `04/05`의 대량 출력 주석, context/kubeconfig 전제 충돌, platform/prod 변경 실습 |
| CKAD | 19 | O 9 / 조건부 8 / X 2 | 3.7 | 3.2 | 8 | 14 | 4 | core `03/04/05`와 day11~14의 캡처 부족, daily 자가점검 구조 누락 |
| CKS | 19 | O 7 / 조건부 9 / X 3 | 3.7 | 3.6 | 14 | 10 | 1 | 미캡처와 잘못된 대체 이미지, Day 12 실습 클러스터 전제 충돌, webhook/시험버전 정확성 |
| KCNA | 15 | O 8 / 조건부 6 / X 1 | 3.8 | 3.8 | 10 | 6 | 2 | CNCF 성숙도 상태 불일치, Cilium/kube-proxy 실습 충돌, demo 리소스 이름 혼용 |
| KCSA | 15 | O 6 / 조건부 7 / X 2 | 3.8 | 3.9 | 9 | 14 | 2 | `05-supplement.md` 이미지 0개, 출력 주석 74건, Day 10 시험 조건 불일치 |

## 3. Integrity summary

- Fence problems: unbalanced Markdown fences 0. Bare expected-output fence 1건: `k8scert/CKS/daily/day14.md`.
- Broken references: source-corpus local image refs 0 broken. Local Markdown links 5 broken.
- Prohibited output blocks: source corpus ` ```text` fence 0, learner-facing `k8scert/README.md`에는 ` ```text` output fence 2건.
- Inline-output candidates: 492 candidates across 50 source files. 일부는 설명 주석일 수 있어 human judgment가 필요하다.
- Placeholder/path findings: `~/sideproejct/IaC_apple_sillicon` 330건, `ssh admin@<...-ip>` 37건.
- Feedback count policy: feedback files were excluded from the 93-document source count.

## 4. Highest-priority remediation

| 우선 | 자격증 | 파일 | 위치 | issue | why it matters | recommended action | expected effect |
|--:|:--|:--|:--|:--|:--|:--|:--|
| 1 | CKS | `daily/day14.md` | lines 344-352 | expected-output bare fence와 미캡처 검증 | 정적 무결성의 명확한 source blocker이며 모의시험 채점 증거가 비어 있다. | bare fence를 실제 터미널 캡처 또는 명확한 reference note로 교체한다. | integrity HIGH 1건 제거, CKS 모의시험 신뢰도 상승 |
| 2 | CKA | `04-tart-infra-practice.md`, `05-supplement.md` | 전역 출력 주석 | `# 출력`, `# 예상 출력` 후보가 가장 많이 몰려 있다. | CKA 실기 교재의 핵심 실습 결과가 문서상 확인되지 않는다. | core lab별 대표 결과부터 실제 PNG로 전환하고 나머지는 `참조/실행 검증 필요`로 재라벨한다. | CKA 재현성, §4① 준수, 단독 합격 추정 개선 |
| 3 | CKS | `daily/day12.md` | 실습 전제 및 Falco/Audit 검증 | platform 읽기 정책과 룰 수정/격리 실습이 충돌한다. | 학습자가 상주 클러스터를 변경하거나 실습을 중단할 위험이 있다. | platform 관찰과 dev/staging 파괴 실습을 분리하고 캡처를 재취득한다. | 안전 정책 준수와 런타임 보안 실습 재현성 개선 |
| 4 | KCNA | `03-exam-questions.md`, `05-supplement.md`, `daily/day06~10.md` | CNCF maturity/status 표기 | OpenTelemetry/Kyverno 등 상태와 연도가 문서끼리 충돌한다. | KCNA는 CNCF 생태계 암기가 직접 출제되어 오답 위험이 크다. | 기준일을 명시하고 공식 CNCF 상태 기준으로 전체 표와 정답을 일괄 정리한다. | factual risk 감소, 객관식 대비 품질 상승 |
| 5 | CKAD | `03-exam-questions.md`, `04-tart-infra-practice.md`, `05-supplement.md`, `daily/day11~14.md` | 검증 절과 미니랩 | 실기 풀이 성공 화면이 reference/미캡처로 남아 있다. | 학생이 최종 상태를 눈으로 확인하지 못해 시험형 피드백 루프가 약하다. | 워크로드, probe, config, secret, service/networking 대표 문제에 실제 캡처를 추가한다. | CKAD hands-on 학습 완성도 개선 |
| 6 | KCSA | `05-supplement.md` | 전역 | 이미지 0개와 출력 주석 74건 | 보충 실습의 핵심 검증이 모두 텍스트 후보로 남아 있다. | Kyverno/Gatekeeper, Falco, RBAC audit, NetworkPolicy, seccomp 검증부터 캡처화한다. | KCSA 최대 미달 파일 해소 |
| 7 | CKA/KCSA | 여러 파일 | `ssh admin@<...-ip>`, `~/sideproejct/...` | 저장소 표준과 다른 SSH/IP/path 전제가 반복된다. | 복사 실행 시 실패하거나 사용자별 환경에 묶인다. | `ssh dev-master`, `ssh staging-master`, `$REPO_ROOT` 또는 `$(pwd)` 기준으로 통일한다. | 실습 재현성 및 onboarding 개선 |

## 5. Cross-cutting patterns

- Screenshot gaps: 모든 자격증에서 실제 출력 캡처보다 `예시(참조)`, `(미캡처)`, shell comment output이 많이 남아 있다.
- Prerequisite omissions: demo stack, Kyverno/Gatekeeper/Falco/Istio/gVisor, metrics-server, kubeconfig context 전제가 절마다 흩어져 있다.
- Terminology jumps: core concept files는 깊지만, 일부 daily는 앞 day와의 bridge 또는 도메인 위치 설명이 약하다.
- Weak historical storyline: KCNA/CKAD의 example-heavy 파일은 YAML 사용법 중심이라 직전 기술 한계와 trade-off 카드가 부족하다.
- Inconsistent daily structure: `자가점검(<details>)`, 시험 팁, 더 읽을거리, 직접 해보기 block이 일부 day에서 누락되거나 다른 이름으로 흩어져 있다.
- Non-reproducible placeholders: user-specific path, misspelled `sideproejct`, `ssh admin@<node-ip>` placeholder가 반복된다.
- Factual uncertainty: CNCF maturity status, CKS Kubernetes version, admission webhook ordering, kube-proxy vs Cilium replacement 전제가 시간 또는 환경에 따라 어긋난다.

## 6. Recommended execution order

1. Fix source-integrity blockers first: `CKS/daily/day14.md` bare fence, `k8scert/README.md` learner-facing `text` output fences, broken Markdown links.
2. Sweep inline output comments by highest concentration: `CKA/05-supplement.md`, `KCSA/05-supplement.md`, `CKA/04-tart-infra-practice.md`, then CKS/CKAD daily 후반부.
3. Correct high-risk factual issues: KCNA CNCF status 기준일, CKS exam version, admission webhook ordering, KCSA Day 10 exam condition, KCNA Cilium/kube-proxy lab.
4. Normalize reproducibility prerequisites: repo root, kubeconfig/context, namespaces, demo resource names, SSH aliases, tool preflight tables.
5. Capture highest-ROI screenshots: exam-question final checks, `04-tart-infra-practice` lab success screens, runtime/security denial screens, troubleshooting before/after screens.
6. Restore daily closing structure: self-check with `<details>`, timed hands-on lab, troubleshooting, exam tips, and next/previous-day bridge.
7. Convert non-directory ASCII flow diagrams to black-and-white mermaid with figure captions.
8. Re-run static integrity and a second Codex review pass after source edits.

## 7. Limitations

- No live Kubernetes validation was performed.
- No `kubectl`, `tart`, SSH, VM operation, cluster access, GUI automation, or screenshot capture was performed.
- Image existence was checked statically, but screenshot authenticity and pixel content were not verified.
- External fact checks were limited to selected high-risk, time-sensitive claims identified by workers; this summary primarily synthesizes repository-local review findings.
- The generated feedback files intentionally do not modify teaching materials. All remediation must be applied separately by the maintainer or authorized authoring agent.
