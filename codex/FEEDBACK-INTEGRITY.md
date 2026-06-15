# Codex 정적 무결성 피드백

> 생성: 2026-06-15 · 기준: `codex/03-review-checklist.md` §A · 범위: `k8scert/**/*.md` 중 `README.md`, `CLAUDE.md`, `FEEDBACK*.md` 제외

## 요약

| 항목 | 결과 | 비고 |
|:--|:--:|:--|
| 검토 대상 교재 문서 | 93 | CKA 25, CKAD 19, CKS 19, KCNA 15, KCSA 15 |
| 펜스 홀수 | 0 | PASS |
| 깨진 로컬 이미지 링크 | 0 | PASS |
| 줄 시작 `text` 출력 펜스 | 0 | PASS |
| 기대/예상 출력 뒤 빈 펜스 | 1 | FAIL |
| 인라인 출력 주석 후보 | 502 | 사람 판단 필요. 명령 출력이면 CLAUDE.md §4① 위반 |

## 자동 점검 결과

| 검사 | 결과 | 파일/위치 |
|:--|:--:|:--|
| 펜스 균형 | PASS | 없음 |
| 이미지 링크 존재 | PASS | 없음 |
| `text` 출력 펜스 | PASS | 없음 |
| 빈펜스 출력블록 | FAIL | `k8scert/CKS/daily/day14.md` 1건 |
| 인라인 주석 출력 후보 | WARN | 아래 표 참조 |

## 인라인 출력 주석 후보

아래 항목은 `grep -rnE '^\s*#\s*(출력|기대|예상|결과|CONDITION|yes$|no$|ca\.crt)' k8scert --include='*.md' | grep -v FEEDBACK` 기준이다. 실제 설명 주석은 제외할 수 있지만, 명령 실행 결과를 주석으로 적은 경우 실제 터미널 PNG로 교체해야 한다.

| 자격증 | 후보 수 | 주요 파일 |
|:--|--:|:--|
| CKA | 308 | `CKA/05-supplement.md` 212, `CKA/04-tart-infra-practice.md` 60, `CKA/03-exam-questions.md` 13 |
| CKAD | 17 | `CKAD/daily/day13.md` 7, `CKAD/daily/day14.md` 4, `CKAD/daily/day11.md` 2 |
| CKS | 70 | `CKS/03-exam-questions.md` 9, `CKS/daily/day12.md` 9, `CKS/daily/day07.md` 9 |
| KCNA | 13 | `KCNA/daily/day03.md` 2, `KCNA/daily/day04.md` 2, `KCNA/daily/day08.md` 2 |
| KCSA | 94 | `KCSA/05-supplement.md` 74, `KCSA/daily/day03.md` 4, `KCSA/daily/day05.md` 4 |

## 미캡처/실측 필요 마커

| 자격증 | 마커 수 | 주요 파일 |
|:--|--:|:--|
| CKA | 12 | `CKA/01-concepts.md`, `CKA/daily/day14.md`, `CKA/daily/day16.md` |
| CKAD | 47 | `CKAD/01-concepts.md`, `CKAD/daily/day11.md`, `CKAD/04-tart-infra-practice.md` |
| CKS | 38 | `CKS/daily/day07.md`, `CKS/daily/day14.md`, `CKS/daily/day08.md` |
| KCNA | 17 | `KCNA/daily/day07.md`, `KCNA/daily/day08.md` |
| KCSA | 34 | `KCSA/04-tart-infra-practice.md`, `KCSA/daily/day06.md` |

## 우선 조치

| 우선순위 | 대상 | 이유 | 권고 |
|:--:|:--|:--|:--|
| P0 | `k8scert/CKS/daily/day14.md` 빈펜스 출력블록 | 자동 무결성 FAIL | 실제 캡처 또는 명시적 참조 노트로 교체 |
| P0 | `k8scert/CKA/05-supplement.md` | 인라인 출력 주석 212건 | 실측 가능한 대표 출력부터 PNG로 교체 |
| P0 | `k8scert/KCSA/05-supplement.md` | 이미지 0개, 출력 주석 74건 | 보충 실습을 개념 부록/실측 실습으로 분리 |
| P1 | `미캡처` 마커가 남은 daily 문서 | 학습자가 성공 여부를 대조할 수 없음 | macOS/tart 환경에서 실제 캡처 backlog로 전환 |

## 제한

- 이 리포트는 저장소 텍스트 파일만 읽은 정적 분석 결과이다.
- `kubectl`, `tart`, SSH, VM, GUI, 스크린샷 캡처는 실행하지 않았다.
- PNG가 실제 터미널 캡처인지 여부는 이 환경에서 검증하지 않았다.
