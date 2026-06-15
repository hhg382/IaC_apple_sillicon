# CKAD Codex 검토 피드백

> 생성: 2026-06-15 · 기준: `codex/02-authoring-standards.md`, `codex/03-review-checklist.md` · 순수 문서 리뷰

## 요약

- 단독합격 추정 7/19 · 평균 가독성 3.7 · 스토리라인 3.6
- 스크린샷 활용: good 1 / partial 13 / mostly-reference 4 / none 1
- 잔여 부족분 합계 34 (HIGH 17 / MED 17 / LOW 0)
- HIGH 카테고리 분포: 스크린샷부족 중심, 실습재현불가·구조 동반
- 정적 신호: 인라인 출력 주석 후보 17건, 미캡처/실측 필요 마커 47건

## 파일별 표

| 파일 | 합격 | 가독성 | 스토리 | 스샷 | H/M/L |
|:--|:--:|:--:|:--:|:--|:--:|
| 01-concepts.md | X | 4 | 4 | mostly-reference | 1/2/0 |
| 02-examples.md | X | 4 | 3 | mostly-reference | 1/1/0 |
| 03-exam-questions.md | X | 4 | 3 | mostly-reference | 1/1/0 |
| 04-tart-infra-practice.md | X | 3 | 3 | mostly-reference | 1/1/0 |
| 05-supplement.md | X | 3 | 3 | none | 1/2/0 |
| daily/day01.md | O | 4 | 4 | good | 0/0/0 |
| daily/day02.md | O | 4 | 4 | partial | 0/1/0 |
| daily/day03.md | O | 4 | 4 | partial | 0/0/0 |
| daily/day04.md | O | 4 | 3 | partial | 0/1/0 |
| daily/day05.md | O | 4 | 4 | partial | 0/2/0 |
| daily/day06.md | X | 4 | 4 | partial | 1/0/0 |
| daily/day07.md | O | 4 | 4 | partial | 0/1/0 |
| daily/day08.md | X | 3 | 4 | partial | 1/2/0 |
| daily/day09.md | X | 4 | 4 | partial | 2/0/0 |
| daily/day10.md | O | 4 | 4 | partial | 0/1/0 |
| daily/day11.md | X | 3 | 4 | partial | 2/0/0 |
| daily/day12.md | X | 3 | 3 | partial | 2/1/0 |
| daily/day13.md | X | 4 | 3 | partial | 2/0/0 |
| daily/day14.md | X | 4 | 3 | partial | 2/1/0 |

## 부족분 상세

| 파일 | 심각도 | 카테고리 | 위치 | 문제 | 고칠 방법(fix) |
|:--|:--:|:--|:--|:--|:--|
| 01-concepts.md | HIGH | 스크린샷부족 | lines 85-107 및 다수 `예시(참조)` | 2200줄 개념 파일에 이미지가 2개뿐이고 미캡처 참조 출력이 많다. | 각 명령 결과를 실제 PNG로 교체하거나 비검증 예시는 명시적 참고로 낮춘다. |
| 01-concepts.md | MED | 실습재현불가 | lines 401, 568, 954, 1403 | 가독성을 이유로 `--kubeconfig`/`-n`을 생략한다고 해 표준과 충돌한다. | 실습 블록마다 명시적 kubeconfig/namespace를 둔다. |
| 02-examples.md | HIGH | 스크린샷부족 | 전체, 특히 line 996 | 대부분의 검증 출력이 `예시(참조)`이고 일부는 인라인 주석 출력이다. | 출력 캡처를 추가하고 결과 주석은 bash 블록 밖으로 분리한다. |
| 02-examples.md | MED | 실습재현불가 | 반복 labs | mutating `kubectl` 명령이 많은데 전역 dev/namespace 전제가 없다. | 파일 앞에 setup block과 namespace 가정을 명시한다. |
| 03-exam-questions.md | HIGH | 스크린샷부족 | 40문제 전반 | 40개 풀이 대비 이미지 15개뿐이며 다수 검증이 generic reference placeholder다. | 문제별 검증 스크린샷을 추가하거나 미검증 문제를 명확히 표시한다. |
| 03-exam-questions.md | MED | 구조 | 반복 placeholder | unrelated Dockerfile/kubectl task에도 generic “istio sidecar/version/tart placeholder” 문구가 보인다. | task-specific validation caption으로 교체한다. |
| 04-tart-infra-practice.md | HIGH | 스크린샷부족 | 전체 | 6040줄 파일에 이미지 5개, reference-output note 180개 이상이다. | 핵심 lab output부터 batch capture하거나 매 단계 검증 claim을 줄인다. |
| 04-tart-infra-practice.md | MED | 실습재현불가 | lines 31-90 이후 | `export KUBECONFIG` 셸 상태에 의존하고 이후 명령 context가 약하다. | lab boundary마다 context/namespace를 재명시하거나 explicit flag를 사용한다. |
| 05-supplement.md | HIGH | 스크린샷부족 | 전체 | 이미지가 없는데 검증 명령과 expected-output reference가 많다. | supplement lab마다 캡처를 추가하거나 개념 부록으로 downgrade한다. |
| 05-supplement.md | MED | 구조 | 전체 | 큰 supplement인데 learner-oriented final self-check flow가 약하다. | section-level checkpoint와 exam-drill index를 추가한다. |
| 05-supplement.md | MED | 스토리라인누락 | 여러 소절 | 배경은 있으나 직전 기술 한계와 tradeoff가 얇다. | 주요 주제마다 이전 접근과 tradeoff 1-2문장을 보강한다. |
| daily/day02.md | MED | 구조 | file end | daily template의 `자가점검(<details>)`와 `더 읽을거리`가 없다. | final self-check answers와 reference를 추가한다. |
| daily/day05.md | MED | 맥락점프 | line 5 | day04/day06 연결 설명이 실제 파일 주제와 다르다. | previous/next-day storyline reference를 교정한다. |
| daily/day06.md | HIGH | 스크린샷부족 | lines 806-862 | canary 검증 출력 4개가 명시적으로 미캡처다. | deploy, VirtualService, traffic loop, endpoints 출력 캡처를 추가한다. |
| daily/day08.md | HIGH | 스크린샷부족 | lines 207-220, 896-938 | 출력 표가 inline comment이고 tart lab 3개가 미캡처다. | comments와 missing lab outputs를 screenshot으로 교체한다. |
| daily/day08.md | MED | 구조 | lines 26-42, 169-203 | plain fenced conceptual diagram이 mermaid가 아니다. | conceptual flow를 mermaid 또는 일반 bullet로 변환한다. |
| daily/day09.md | HIGH | 스크린샷부족 | lines 670-680 | `kubectl get pod -w` 기대 출력이 bare output fence에 있다. | 실제 watch screenshot으로 교체한다. |
| daily/day11.md | HIGH | 스크린샷부족 | lines 185-221, 826-913 | API discovery 출력과 미캡처 validation point가 많다. | discovery output과 validation point를 캡처로 전환한다. |
| daily/day12.md | HIGH | 스크린샷부족 | lines 124-134, 459-574 | API resource/metrics troubleshooting 출력이 inline comment 또는 미캡처다. | `api-resources`, `kubectl top`, `lastState` 결과 캡처를 추가한다. |
| daily/day13.md | HIGH | 스크린샷부족 | lines 72-128, 608-629, 941-989 | ConfigMap/Secret mini-lab 결과가 YAML/output comment다. | `get secret`, decode, lab log 결과를 캡처한다. |
| daily/day14.md | HIGH | 스크린샷부족 | lines 432-433, 826-862, 1369-1414 | 문서가 expected-output text가 남았음을 인정하고 일부 값/오류가 inline comment다. | 모든 문제 출력 캡처를 완료하고 댓글 기대값을 제거한다. |
