# KCNA Codex 검토 피드백

> 생성: 2026-06-15 · 기준: `codex/02-authoring-standards.md`, `codex/03-review-checklist.md` · 순수 문서 리뷰

## 요약

- 단독합격 추정 1/15 · 평균 가독성 4.1 · 스토리라인 3.9
- 스크린샷 활용: good 0 / partial 7 / mostly-reference 5 / none 3
- 잔여 부족분 합계 37 (HIGH 17 / MED 19 / LOW 1)
- HIGH 카테고리 분포: 스크린샷부족, 실습재현불가, 구조
- 정적 신호: 인라인 출력 주석 후보 13건, 미캡처/실측 필요 마커 17건

## 파일별 표

| 파일 | 합격 | 가독성 | 스토리 | 스샷 | H/M/L |
|:--|:--:|:--:|:--:|:--|:--:|
| 01-concepts.md | X | 4 | 4 | mostly-reference | 1/1/0 |
| 02-examples.md | X | 4 | 3 | mostly-reference | 1/1/0 |
| 03-exam-questions.md | X | 4 | 4 | mostly-reference | 1/1/0 |
| 04-tart-infra-practice.md | X | 4 | 4 | mostly-reference | 2/3/1 |
| 05-supplement.md | X | 4 | 4 | mostly-reference | 2/2/0 |
| daily/day01.md | X | 4 | 4 | partial | 1/1/0 |
| daily/day02.md | X | 4 | 4 | partial | 1/1/0 |
| daily/day03.md | X | 4 | 4 | partial | 1/1/0 |
| daily/day04.md | X | 4 | 4 | partial | 1/1/0 |
| daily/day05.md | X | 4 | 4 | partial | 1/2/0 |
| daily/day06.md | X | 4 | 4 | partial | 1/1/0 |
| daily/day07.md | X | 4 | 4 | partial | 1/2/0 |
| daily/day08.md | X | 4 | 4 | none | 2/1/0 |
| daily/day09.md | X | 4 | 3 | none | 1/0/0 |
| daily/day10.md | O | 5 | 4 | none | 0/1/0 |

## 부족분 상세

| 파일 | 심각도 | 카테고리 | 위치 | 문제 | 고칠 방법(fix) |
|:--|:--:|:--|:--|:--|:--|
| 01-concepts.md | HIGH | 스크린샷부족 | lines 100-113 등 | 실습 검증 출력이 실제 이미지 대신 `예시(참조)`로 처리된 곳이 다수 있다. | 각 검증 명령 뒤에 실제 터미널 PNG를 삽입하거나 검증 출력 섹션을 개념 참고로 재라벨한다. |
| 01-concepts.md | MED | 실습재현불가 | lines 100-109, 125-129 | 여러 kubectl 예제가 대상 context/kubeconfig 없이 제시된다. | 파일 앞 또는 각 실습 블록에 `--kubeconfig`/`--context` 기준을 명시한다. |
| 02-examples.md | HIGH | 스크린샷부족 | lines 121-132 등 | 예제 출력 다수가 실제 캡처가 아닌 `예시(참조)`다. | 핵심 예제별 실제 캡처를 추가하고 반복 출력은 대표 캡처+명시적 참조로 정리한다. |
| 02-examples.md | MED | 스토리라인누락 | multiple sections | 많은 예제가 배경은 있으나 직전 기술 한계·개선점·트레이드오프 4요소가 고르게 유지되지 않는다. | 섹션별로 2-3문장짜리 4요소 미니 스토리를 보강한다. |
| 03-exam-questions.md | HIGH | 스크린샷부족 | lines 32-50, 84-95 등 | 문제 풀이 검증 출력이 실제 스크린샷이 아닌 참조 노트다. | 검증이 필요한 문제를 선별해 실제 캡처를 넣고 나머지는 “개념 확인 명령”으로 낮춘다. |
| 03-exam-questions.md | MED | 구조 | file start/end | 40문항 연습용이라 “이 파일만으로 시험 대비” 기준에는 부족하다. | 60문항 풀세트로 확장하거나 `daily/day09.md` 50문항 모의고사와 필수 연계 안내를 상단에 둔다. |
| 04-tart-infra-practice.md | HIGH | 스크린샷부족 | lines 139-164, 703, 3717-3719 등 | 출력 라벨 다수가 참조 출력이고 `(미캡처)`도 남아 있다. | Lab별 핵심 성공 기준을 실제 PNG로 교체하고 미캡처 항목은 캡처 대기 목록으로 분리한다. |
| 04-tart-infra-practice.md | HIGH | 실습재현불가 | lines 44, 748-749, 3066-3092 | `ssh admin@<node-ip>` 또는 동적 IP SSH 패턴이 repo 표준 VM 별칭 방식과 충돌한다. | `ssh dev-master`, `ssh dev-worker1` 등 별칭 기반 명령으로 교체한다. |
| 04-tart-infra-practice.md | MED | 정확성오류 | line 6 | “기대 출력(`text` 블록)”을 포함한다고 설명해 codex/02의 스크린샷 규칙과 충돌한다. | 소개 문장을 “실제 터미널 캡처 PNG” 기준으로 수정한다. |
| 04-tart-infra-practice.md | MED | 구조 | lines 670-689 및 다수 도식 | 개념/흐름 그림이 bare ASCII fence로 남아 있다. | 개념·아키텍처 도식은 흑백 mermaid + 그림 캡션으로 변환한다. |
| 05-supplement.md | HIGH | 스크린샷부족 | line 842 등 | Part 2가 명시적으로 “미캡처” 상태이며 참조 출력이 남아 있다. | Part 2 검증 출력 전체를 실제 PNG로 교체한다. |
| 05-supplement.md | MED | 구조 | lines 21-37, 277-312 등 | PDB/CRD/etcd 등 주요 설명이 ASCII 다이어그램이다. | mermaid 흑백 도식과 `_그림 N._` 캡션으로 교체한다. |
| daily/day01.md | HIGH | 스크린샷부족 | lines 1104-1116, 1166-1238 | 예상 출력이 bash 주석 또는 bare fence 텍스트로 남아 있다. | 출력은 PNG로 교체하고 troubleshooting 텍스트 출력은 캡처 또는 명시적 증상 예시로 분리한다. |
| daily/day02.md | HIGH | 스크린샷부족 | lines 169-178 | Static Pod 예상 출력이 bash 주석으로 들어간다. | 실제 `ls /etc/kubernetes/manifests` 캡처를 넣는다. |
| daily/day03.md | HIGH | 스크린샷부족 | lines 925-938 | StatefulSet 예상 출력이 bash 주석으로 남아 있다. | 실제 `kubectl get pods` 캡처를 추가한다. |
| daily/day04.md | HIGH | 스크린샷부족 | lines 1070-1077 | RBAC `can-i` 결과가 `# 기대 출력` 주석으로 들어간다. | yes/no 결과를 실제 터미널 캡처로 교체한다. |
| daily/day05.md | MED | 실습재현불가 | line 324 | `../../certification/cilium/` 링크가 현재 파일 위치 기준으로 깨진다. | repo 루트 `certification/cilium/`로 가는 올바른 상대경로로 수정한다. |
| daily/day07.md | HIGH | 스크린샷부족 | lines 663-671 | Grafana/PromQL 캡처가 “예정 (미캡처)”로 남아 있다. | `images/day07-promql.png` 실제 캡처를 삽입한다. |
| daily/day08.md | HIGH | 스크린샷부족 | lines 759-827 | ArgoCD/Helm/Deployment strategy 실습 검증이 미캡처 또는 bash 주석 출력이다. | platform 실측 캡처와 `helm list`, jsonpath 결과 캡처를 추가한다. |
| daily/day08.md | MED | 정확성오류 | lines 807-813 | Jenkins/ArgoCD UI를 `localhost`로 안내하지만 port-forward 절차가 없다. | NodePort 방식이면 `<platform-ip>:30900/30800`, localhost 방식이면 port-forward 명령을 먼저 제시한다. |
| daily/day10.md | MED | 정확성오류 | lines 536-544 | 추천 경로가 `KCNA -> CKA -> CKAD -> CKS -> KCSA`로 되어 codex 기준 순서와 다르다. | KCSA를 CKS 앞에 배치한다. |
