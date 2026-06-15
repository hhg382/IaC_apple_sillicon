# Codex 전체 검토 요약

> 생성: 2026-06-15 · 기준: `codex/02-authoring-standards.md`, `codex/03-review-checklist.md` · 범위: 93개 교재 문서 정적 리뷰

## 종합 결과

| 자격증 | 파일 수 | 단독합격 추정 | 평균 가독성 | 평균 스토리 | 스크린샷 활용 | 부족분 H/M/L | 핵심 리스크 |
|:--|--:|:--:|:--:|:--:|:--|:--:|:--|
| CKA | 25 | 21/25 | 3.8 | 3.4 | good 6 / partial 16 / mostly-reference 3 / none 0 | 6/19/10 | `04`, `05`의 출력 주석·platform 변경 실습·context 혼선 |
| CKAD | 19 | 7/19 | 3.7 | 3.6 | good 1 / partial 13 / mostly-reference 4 / none 1 | 17/17/0 | daily 후반의 미캡처, `05-supplement.md` 이미지 0개 |
| CKS | 19 | 13/19 | 3.5 | 3.6 | good 1 / partial 13 / mostly-reference 5 / none 0 | 20/10/3 | 보안 실습 출력 참조 과다, bare output fence 1건 |
| KCNA | 15 | 1/15 | 4.1 | 3.9 | good 0 / partial 7 / mostly-reference 5 / none 3 | 17/19/1 | ASCII 도식, 미캡처, platform UI/IP 자리표시자 |
| KCSA | 15 | 0/15 | 3.9 | 3.9 | good 0 / partial 8 / mostly-reference 6 / none 1 | 21/22/9 | `05-supplement.md` 출력 주석 대량, day10 시험조건 충돌 |
| 전체 | 93 | 42/93 | 3.8 | 3.7 | good 8 / partial 57 / mostly-reference 23 / none 5 | 81/87/23 | §4① 실제 캡처 규칙 미충족이 최상위 병목 |

## 우선순위 권고

| 우선순위 | 작업 | 대상 | 기대 효과 |
|:--:|:--|:--|:--|
| P0 | 자동 무결성 FAIL 제거 | `CKS/daily/day14.md` bare output fence | 무결성 0/✓ 기준 회복 |
| P0 | 인라인 출력 주석 대량 제거 | `CKA/05-supplement.md`, `KCSA/05-supplement.md`, `CKA/04-tart-infra-practice.md` | CLAUDE.md §4① 위반 대폭 감소 |
| P0 | 실제 캡처 backlog화 | CKAD/CKS/KCNA/KCSA daily의 `(미캡처)` 마커 | 학습자 검증 가능성 회복 |
| P1 | SSH/context 표준화 | `ssh admin@<ip>`, `ssh node01`, `--context` 혼용 파일 | 로컬 tart 실습 재현성 향상 |
| P1 | platform/prod 안전성 재점검 | CKA `04-tart-infra-practice.md` 등 | platform/prod 파괴 실습 위험 제거 |
| P1 | ASCII 도식 mermaid 전환 | KCNA/KCSA daily와 supplement | CLAUDE.md §4② 준수 및 가독성 향상 |
| P2 | daily 표준 섹션 보강 | 자가점검/더 읽을거리 누락 파일 | 독립 학습 흐름 개선 |

## 반영 담당자용 작업 큐

| 순서 | 구체 작업 | 파일 |
|:--:|:--|:--|
| 1 | 빈펜스 출력블록을 실제 캡처 또는 참조 노트로 교체 | `k8scert/CKS/daily/day14.md` |
| 2 | `# 예상 출력`, `# 출력`, `# yes/no` 주석 출력 제거 | `k8scert/CKA/05-supplement.md`, `k8scert/KCSA/05-supplement.md` |
| 3 | platform/prod mutation 가능 문구를 dev/staging으로 재배치 | `k8scert/CKA/04-tart-infra-practice.md` |
| 4 | CKAD daily 06/08/09/11/12/13/14의 미캡처 검증을 캡처 backlog로 전환 | `k8scert/CKAD/daily/*.md` |
| 5 | CKS day07 이미지-캡션 정합성과 day14 bare fence를 검증 | `k8scert/CKS/daily/day07.md`, `day14.md` |
| 6 | KCNA ASCII 도식을 mermaid로 변환하고 platform UI 접속 절차를 명시 | `k8scert/KCNA/**/*.md` |
| 7 | KCSA day10 시험 조건을 canonical 기준과 맞추고 Kyverno/Falco/Trivy 캡처를 보강 | `k8scert/KCSA/daily/day10.md`, `05-supplement.md` |

## 제한

- 본 검토는 순수 문서 리뷰이다.
- 클러스터 명령, tart, SSH, GUI, 스크린샷 캡처는 실행하지 않았다.
- 교재 본문, 이미지, 상태 파일은 수정하지 않았다.
