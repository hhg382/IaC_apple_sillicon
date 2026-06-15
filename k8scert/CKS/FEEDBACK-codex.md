# CKS Codex 검토 피드백

> 생성: 2026-06-15 · 기준: `codex/02-authoring-standards.md`, `codex/03-review-checklist.md` · 순수 문서 리뷰

## 요약

- 단독합격 추정 13/19 · 평균 가독성 3.5 · 스토리라인 3.6
- 스크린샷 활용: good 1 / partial 13 / mostly-reference 5 / none 0
- 잔여 부족분 합계 33 (HIGH 20 / MED 10 / LOW 3)
- HIGH 카테고리 분포: 스크린샷부족, 실습재현불가, 정확성오류
- 정적 신호: bare expected-output fence 1건, 인라인 출력 주석 후보 70건

## 파일별 표

| 파일 | 합격 | 가독성 | 스토리 | 스샷 | H/M/L |
|:--|:--:|:--:|:--:|:--|:--:|
| 01-concepts.md | O | 4 | 4 | partial | 1/0/0 |
| 02-examples.md | X | 3 | 3 | mostly-reference | 1/1/0 |
| 03-exam-questions.md | X | 3 | 3 | mostly-reference | 1/1/0 |
| 04-tart-infra-practice.md | X | 3 | 4 | mostly-reference | 1/0/0 |
| 05-supplement.md | X | 3 | 4 | mostly-reference | 2/0/0 |
| daily/day01.md | O | 4 | 4 | partial | 1/0/0 |
| daily/day02.md | O | 4 | 3 | partial | 0/1/1 |
| daily/day03.md | O | 4 | 4 | partial | 1/0/0 |
| daily/day04.md | O | 4 | 4 | partial | 1/1/0 |
| daily/day05.md | O | 4 | 4 | partial | 1/0/1 |
| daily/day06.md | O | 3 | 4 | partial | 1/1/0 |
| daily/day07.md | O | 4 | 4 | partial | 2/0/0 |
| daily/day08.md | O | 3 | 3 | partial | 1/1/0 |
| daily/day09.md | O | 4 | 4 | partial | 1/0/0 |
| daily/day10.md | O | 3 | 3 | partial | 1/1/0 |
| daily/day11.md | O | 4 | 4 | good | 0/0/1 |
| daily/day12.md | X | 3 | 3 | mostly-reference | 1/1/0 |
| daily/day13.md | O | 4 | 4 | partial | 1/1/0 |
| daily/day14.md | X | 3 | 3 | partial | 2/1/0 |

## 부족분 상세

| 파일 | 심각도 | 카테고리 | 위치 | 문제 | 고칠 방법(fix) |
|:--|:--:|:--|:--|:--|:--|
| 01-concepts.md | HIGH | 스크린샷부족 | lines 162-171, 496-501, 1507-1520, 2189-2206 | 기대 출력이 실제 캡처보다 `예시(참조)` 중심이다. | 핵심 검증 출력은 실제 터미널 PNG로 교체하고 재현 불가 항목만 명시적 참조로 남긴다. |
| 02-examples.md | HIGH | 스크린샷부족 | 전반, 예: lines 105, 479-557, 1535, 2660-2667 | 예제 검증 출력 다수가 `예시(참조)`로 남아 실습 증거성이 약하다. | 주요 도메인별 대표 검증을 실제 캡처로 전환한다. |
| 02-examples.md | MED | 실습재현불가 | line 1021 | `ssh node01`가 repo 별칭 규칙과 맞지 않는다. | `ssh staging-worker1` 등 실제 별칭으로 바꾸거나 시험장 표기/로컬 표기를 병기한다. |
| 03-exam-questions.md | HIGH | 스크린샷부족 | lines 405-411, 1240, 1799, 2619-2728 | 풀이 안에 `# no`, `# 출력 예:` 같은 인라인 출력이 남아 있다. | 각 검증 명령 뒤에 실제 캡처 또는 정직한 미캡처 노트로 교체한다. |
| 03-exam-questions.md | MED | 실습재현불가 | lines 303, 799, 875, 1218, 1304 | `ssh node01`가 반복된다. 머리말 설명은 있으나 복붙 실습에는 실패 지점이다. | 명령 블록 안에 `# 시험: ssh node01 / 로컬: ssh staging-worker1` 형태로 병기한다. |
| 04-tart-infra-practice.md | HIGH | 스크린샷부족 | 전반 | tart-infra 실습 파일인데 검증 출력 상당수가 참조 노트다. | 재현 가능한 dev/staging 조회는 우선순위대로 캡처화한다. |
| 05-supplement.md | HIGH | 스크린샷부족 | 전반 | 보충 실전 예제 출력 대부분이 실제 터미널 캡처가 아니다. | 자주 출제되는 Part 3-5 검증부터 실제 캡처로 교체한다. |
| 05-supplement.md | HIGH | 실습재현불가 | lines 4501-4538, 4820-4833, 4925-5014, 5587 | `node01/master01/worker01` 같은 시험장 노드명이 로컬 별칭 매핑 없이 사용된다. | `dev-master`, `dev-worker1`, `staging-master`, `staging-worker1` 기준으로 로컬 실행 버전을 병기한다. |
| daily/day01.md | HIGH | 스크린샷부족 | lines 1021-1022, 1100-1155 | 바이너리 버전, CiliumNetworkPolicy, mTLS 확인 결과가 주석 출력이다. | 각 과제 검증에 실제 캡처를 붙인다. |
| daily/day02.md | MED | 실습재현불가 | lines 351, 555 | `ssh node01`가 로컬 별칭 없이 나온다. | `ssh staging-master` 또는 `ssh staging-worker1`로 치환/병기한다. |
| daily/day03.md | HIGH | 스크린샷부족 | lines 408, 829-893 | RBAC/SA 검증 출력이 인라인 주석이다. | 권한 검증과 토큰 마운트 확인을 캡처로 교체한다. |
| daily/day04.md | HIGH | 스크린샷부족 | lines 1033-1039, 1227 | projected token 검증 출력이 주석이고 일부 예상 출력만 텍스트다. | 토큰 파일 목록/앞자리 검증을 실제 캡처로 바꾼다. |
| daily/day05.md | HIGH | 스크린샷부족 | lines 321, 1154-1190 | AppArmor/SecurityContext 결과가 `# 출력`, `# 예상 출력`으로 남아 있다. | `aa-status`, `touch`, `id`, `ping` 결과 캡처를 추가한다. |
| daily/day06.md | HIGH | 실습재현불가 | lines 22, 399, 516, 530, 887, 1057 | `dev-worker`/`node01`가 반복되고 실제 별칭은 `dev-worker1` 계열이다. | 전체 파일의 노드 접속 표기를 repo 별칭으로 정규화한다. |
| daily/day07.md | HIGH | 정확성오류 | lines 1070-1078 | “암호화 성공”과 “암호화 미적용” 설명 아래 이미지가 서로 뒤바뀐 것으로 보인다. | 캡션/이미지 순서를 정정해 plain vs encrypted 판정이 반대로 읽히지 않게 한다. |
| daily/day07.md | HIGH | 스크린샷부족 | lines 307-313, 489-493, 1150, 1508, 1742 | PSA, fsGroup, etcd, mTLS, RuntimeClass 검증이 기대 주석 또는 미캡처다. | 대표 결과를 실제 캡처화한다. |
| daily/day08.md | HIGH | 스크린샷부족 | lines 378, 472, 554, 1233 | RuntimeClass/Gatekeeper/PSA 결과가 주석 출력 또는 미캡처다. | 문제 4-7 검증 출력 캡처를 추가한다. |
| daily/day09.md | HIGH | 스크린샷부족 | lines 693-698, 1133-1158 | kubesec/cosign 결과가 인라인 출력이다. | 스캔 점수와 서명 검증 결과를 실제 캡처로 교체한다. |
| daily/day10.md | HIGH | 스크린샷부족 | lines 479-482, 894-931 | Trivy/kubesec/cosign 결과가 주석 출력이다. | 주요 공급망 도구 결과를 캡처로 교체한다. |
| daily/day12.md | HIGH | 스크린샷부족 | lines 194-230, 268, 345, 391-501 | Falco/Audit/Sysdig 실전 문제 출력이 대부분 주석 또는 미캡처다. | runtime-security 핵심 문제별 캡처를 추가한다. |
| daily/day14.md | HIGH | 스크린샷부족 | lines 349-352 | 기대 출력 뒤 언어 없는 bare fence가 남아 있다. | 실제 캡처 또는 `예시(참조)` 노트로 교체하고 bare fence를 제거한다. |
| daily/day14.md | MED | 실습재현불가 | lines 788, 1122, 1813 | `dev-worker`, `prod-worker`, `tart ssh dev-master`가 repo SSH 규칙과 충돌한다. | `ssh dev-worker1` 등 별칭으로 통일하고 `tart ssh` 주석은 제거한다. |
