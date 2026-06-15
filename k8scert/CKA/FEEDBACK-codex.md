# CKA Codex 검토 피드백

> 생성: 2026-06-15 · 기준: `codex/02-authoring-standards.md`, `codex/03-review-checklist.md` · 순수 문서 리뷰

## 요약

- 단독합격 추정 21/25 · 평균 가독성 3.8 · 스토리라인 3.4
- 스크린샷 활용: good 6 / partial 16 / mostly-reference 3 / none 0
- 잔여 부족분 합계 35 (HIGH 6 / MED 19 / LOW 10)
- 핵심 분포: 스크린샷부족, 실습재현불가, 구조, 정확성오류
- 정적 신호: 인라인 출력 주석 후보 308건, broken image 0, `text` fence 0

## 파일별 표

| 파일 | 합격 | 가독성 | 스토리 | 스샷 | H/M/L |
|:--|:--:|:--:|:--:|:--|:--:|
| 01-concepts.md | O | 4 | 4 | mostly-reference | 0/1/0 |
| 02-examples.md | O | 4 | 3 | partial | 0/0/1 |
| 03-exam-questions.md | O | 4 | 3 | partial | 0/1/1 |
| 04-tart-infra-practice.md | X | 3 | 3 | mostly-reference | 4/1/0 |
| 05-supplement.md | X | 3 | 3 | mostly-reference | 1/2/0 |
| daily/day01.md | O | 4 | 4 | partial | 0/1/0 |
| daily/day02.md | O | 4 | 3 | partial | 0/2/0 |
| daily/day03.md | O | 4 | 4 | partial | 0/0/1 |
| daily/day04.md | O | 3 | 2 | partial | 0/1/1 |
| daily/day05.md | O | 4 | 4 | partial | 0/0/1 |
| daily/day06.md | O | 4 | 3 | good | 0/1/1 |
| daily/day07.md | O | 4 | 4 | partial | 0/1/0 |
| daily/day08.md | O | 4 | 3 | good | 0/0/0 |
| daily/day09.md | O | 4 | 4 | partial | 0/1/0 |
| daily/day10.md | O | 4 | 3 | good | 0/0/0 |
| daily/day11.md | O | 4 | 4 | good | 0/0/0 |
| daily/day12.md | O | 4 | 3 | partial | 0/1/0 |
| daily/day13.md | O | 4 | 4 | partial | 0/1/0 |
| daily/day14.md | O | 4 | 4 | good | 0/0/1 |
| daily/day15.md | O | 4 | 4 | good | 0/0/0 |
| daily/day16.md | O | 4 | 3 | partial | 0/1/1 |
| daily/day17.md | O | 4 | 4 | partial | 0/1/0 |
| daily/day18.md | X | 4 | 3 | partial | 1/0/0 |
| daily/day19.md | O | 4 | 3 | partial | 0/1/1 |
| daily/day20.md | X | 3 | 2 | partial | 0/2/1 |

## 부족분 상세

| 파일 | 심각도 | 카테고리 | 위치 | 문제 | 고칠 방법(fix) |
|:--|:--:|:--|:--|:--|:--|
| 01-concepts.md | MED | 스크린샷부족 | 여러 `예시(참조)` 블록 | 개념 명령 출력 다수가 실제 캡처 없이 참조 문구로 대체되어 있다. | 핵심 검증 명령은 실제 PNG로 교체하고 순수 개념 예시는 출력 기대를 제거한다. |
| 02-examples.md | LOW | 스크린샷부족 | line 1341 | `# 출력: staticPodPath...`가 bash 주석 출력으로 남아 있다. | 캡처 이미지로 교체하거나 설명 문장으로 분리한다. |
| 03-exam-questions.md | MED | 스크린샷부족 | lines 440-507, 640, 1249 | `# yes/no`, `# 출력:` 등 시험 풀이 검증이 주석 출력으로 남아 있다. | 각 `auth can-i`/jsonpath 결과에 캡처를 삽입한다. |
| 03-exam-questions.md | LOW | 실습재현불가 | line 1440 | `curl http://<Node-IP>:30080`가 자리표시자 주석으로만 제시된다. | Node IP 산출 명령 결과를 변수로 받아 실행하는 형태로 정리한다. |
| 04-tart-infra-practice.md | HIGH | 스크린샷부족 | lines 175-3262 등 | 출력 예시가 대량으로 bash 주석에 남아 있다. | 반복 Lab별 검증 출력 PNG를 삽입하고 표본만 남길 경우 “참조”로 명확히 낮춘다. |
| 04-tart-infra-practice.md | HIGH | 실습재현불가 | lines 206, 403, 545, 1393 등 | `ssh admin@<platform-master-ip>` 형태가 반복된다. | `ssh platform-master`, `ssh dev-worker1` 같은 VM 별칭으로 교체한다. |
| 04-tart-infra-practice.md | HIGH | 실습재현불가 | lines 814-879 등 | repo kubeconfig context 이름 전제가 다른 파일과 충돌한다. | 파일 앞에 context rename 절차를 두거나 전부 `--kubeconfig kubeconfig/<cluster>.yaml`로 통일한다. |
| 04-tart-infra-practice.md | HIGH | 정확성오류 | lines 5535-5593, 5817-5832 | platform에서 drain/cordon 등 변경 실습을 지시한다. | 파괴/변경 실습은 dev/staging으로 이전하고 platform은 관측 전용으로 제한한다. |
| 04-tart-infra-practice.md | MED | 구조 | line 6 | “기대 출력(`text` 블록)” 포함 원칙이 현재 SSOT와 충돌한다. | 문서 원칙을 “실측 PNG 캡처”로 수정한다. |
| 05-supplement.md | HIGH | 스크린샷부족 | lines 98-5570 | `# 예상 출력:` 주석 출력이 매우 많고 이미지는 6개뿐이다. | 보충 예제의 검증 결과를 캡처로 교체하고 재현 불가 예시는 참조로 명시한다. |
| 05-supplement.md | MED | 정확성오류 | line 13 | `text` 블록 기대 출력 포함 원칙이 SSOT와 충돌한다. | 작성 원칙을 실제 터미널 PNG 기준으로 수정한다. |
| 05-supplement.md | MED | 실습재현불가 | lines 2310, 3771-5151 | `k8s-etcd`, `k8s-rbac` 등 시험식 컨텍스트가 repo 환경과 연결되지 않는다. | repo 실습용 `--kubeconfig` 매핑 또는 “시험 환경 가상명” 라벨을 추가한다. |
| daily/day01.md | MED | 스크린샷부족 | lines 441, 765, 828, 882, 927 | Static Pod 관련 출력이 주석으로 남아 있다. | 기존 day01 이미지와 연결하거나 추가 캡처를 삽입한다. |
| daily/day02.md | MED | 스크린샷부족 | lines 178, 333, 405 | `# 기대:` 출력 주석이 남아 있다. | 검증 캡처 또는 설명 문장으로 전환한다. |
| daily/day02.md | MED | 실습재현불가 | lines 900-915 | context 없음 원인을 KUBECONFIG 누락으로만 설명해 context 이름 충돌 케이스가 빠졌다. | context rename과 `--kubeconfig` 대안을 함께 제시한다. |
| daily/day04.md | MED | 구조 | file end | `자가점검`/`더 읽을거리`가 없다. | daily 표준 섹션을 추가한다. |
| daily/day07.md | MED | 스크린샷부족 | line 985 | “미캡처”가 남아 Deployment 전략 검증이 빠져 있다. | 실제 `jsonpath`/`rollout` 캡처를 추가한다. |
| daily/day12.md | MED | 스크린샷부족 | Service 진단 절 | Endpoints/selector 진단 결과가 주석 출력으로 남아 있다. | Service 장애 진단 결과를 캡처로 교체한다. |
| daily/day18.md | HIGH | 스크린샷부족 | lines 165-583 | 트러블슈팅 문제 풀이에 `# STATUS`, `# Active`, 오류 문자열 등 출력 주석이 많다. | 문제별 핵심 진단 결과를 PNG로 교체한다. |
| daily/day20.md | MED | 구조 | file start/end | `오늘의 학습 목표`, `자가점검`, `더 읽을거리` 없이 문제로 바로 시작한다. | final day용 목표·채점 자가점검·복습 링크를 추가한다. |
