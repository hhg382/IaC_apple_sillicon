# KCSA Codex 검토 피드백

> 생성: 2026-06-15 · 기준: `codex/02-authoring-standards.md`, `codex/03-review-checklist.md` · 순수 문서 리뷰

## 요약

- 단독합격 추정 0/15 · 평균 가독성 3.9 · 스토리라인 3.9
- 스크린샷 활용: good 0 / partial 8 / mostly-reference 6 / none 1
- 잔여 부족분 합계 52 (HIGH 21 / MED 22 / LOW 9)
- HIGH 카테고리 분포: 스크린샷부족, 실습재현불가, 정확성오류
- 정적 신호: 인라인 출력 주석 후보 94건, `(미캡처)` 마커 34건

## 파일별 표

| 파일 | 합격 | 가독성 | 스토리 | 스샷 | H/M/L |
|:--|:--:|:--:|:--:|:--|:--:|
| 01-concepts.md | X | 4 | 4 | mostly-reference | 1/2/1 |
| 02-examples.md | X | 4 | 4 | mostly-reference | 1/2/1 |
| 03-exam-questions.md | X | 4 | 4 | mostly-reference | 2/1/1 |
| 04-tart-infra-practice.md | X | 4 | 4 | partial | 2/2/1 |
| 05-supplement.md | X | 3 | 3 | mostly-reference | 2/2/1 |
| daily/day01.md | X | 4 | 4 | partial | 1/1/1 |
| daily/day02.md | X | 4 | 4 | mostly-reference | 1/1/1 |
| daily/day03.md | X | 4 | 4 | partial | 1/1/1 |
| daily/day04.md | X | 4 | 4 | partial | 1/1/1 |
| daily/day05.md | X | 4 | 4 | partial | 1/2/0 |
| daily/day06.md | X | 4 | 4 | none | 2/1/0 |
| daily/day07.md | X | 4 | 4 | mostly-reference | 1/1/1 |
| daily/day08.md | X | 4 | 4 | partial | 2/2/0 |
| daily/day09.md | X | 4 | 4 | partial | 2/1/0 |
| daily/day10.md | X | 4 | 3 | partial | 1/2/0 |

## 부족분 상세

| 파일 | 심각도 | 카테고리 | 위치 | 문제 | 고칠 방법(fix) |
|:--|:--:|:--|:--|:--|:--|
| 01-concepts.md | HIGH | 스크린샷부족 | lines 189-207, 524-566, 681-799, 1509-1520 | 검증 출력 다수가 `예시(참조)` 텍스트로만 제시된다. | 명령별 실제 터미널 PNG를 삽입한다. |
| 01-concepts.md | MED | 구조 | lines 156-183, 1206-1210 | 처리 흐름/Zero Trust 흐름이 빈 코드펜스다. | mermaid 흑백 다이어그램과 `_그림 N._` 캡션으로 교체한다. |
| 01-concepts.md | MED | 정확성오류 | lines 1384-1392 | `kubectl logs job/kube-bench` 검증에 apiserver flag 이미지가 붙어 있다. | kube-bench 결과 캡처로 교체한다. |
| 02-examples.md | HIGH | 스크린샷부족 | lines 252-302, 655-698, 858-894, 1465-1498, 1631-1665, 1931-1979 | 실습 검증 출력이 대부분 참조문이다. | 각 검증 단계별 캡처를 추가한다. |
| 02-examples.md | MED | 스크린샷부족 | lines 2222-2254 | Falco 설치/로그/민감파일 테스트에 같은 이미지가 반복된다. | 단계별로 다른 실제 출력 이미지를 넣는다. |
| 03-exam-questions.md | HIGH | 스크린샷부족 | lines 401-410, 742-757, 937-965, 1412-1475 | 문제 풀이 검증이 참조문/공용 이미지에 의존한다. | 문제별 검증 캡처를 추가한다. |
| 03-exam-questions.md | HIGH | 실습재현불가 | lines 406-408 | `<node-ip>` placeholder가 남아 있다. | `ssh dev-master` 또는 `$MASTER_IP=$(tart ip dev-master)` 전제를 명시한다. |
| 04-tart-infra-practice.md | HIGH | 실습재현불가 | lines 5470-5472 | `ssh admin@<node-ip>` placeholder가 치트시트에 남아 있다. | `ssh dev-master`, `ssh dev-worker1` 별칭 기준으로 교체한다. |
| 04-tart-infra-practice.md | HIGH | 스크린샷부족 | lines 3130-3137, 3937-3950, 5282 | 출력이 bash 주석, YAML 출력 펜스, 인라인 `예상 출력`으로 남아 있다. | 실제 캡처 또는 명시적 “참조 예시”로 재라벨한다. |
| 04-tart-infra-practice.md | MED | 스크린샷부족 | lines 3834-3843 | Trivy CVE 표가 전부 `(미캡처)`다. | 스캔 결과 캡처를 넣거나 상대 비교용 참조 표로 분리한다. |
| 04-tart-infra-practice.md | MED | 정확성오류 | lines 3934-3970 | STRICT PeerAuthentication 예시와 “dev Istio 미설치” 실측 설명이 충돌한다. | 설치 환경 의존 예시와 현재 dev 실측을 별도 절로 분리한다. |
| 05-supplement.md | HIGH | 스크린샷부족 | 전반, 예: lines 271-287, 447-514, 616-637, 1444-1465, 1965-2126 | 이미지 0개인데 검증 출력/기대 출력 주석이 대량 존재한다. | 우선 핵심 보강 실습부터 실제 PNG 캡처를 추가한다. |
| 05-supplement.md | HIGH | 실습재현불가 | lines 1913, 3471, 3485 | `ssh admin@<node-ip>` / `<dev-master-ip>`가 남아 있다. | SSH 별칭 방식으로 통일한다. |
| 05-supplement.md | MED | 구조 | lines 11-27, 87-95, 378-389, 550-560 | ASCII/텍스트 흐름도가 빈 코드펜스로 작성되어 있다. | mermaid 흑백 다이어그램으로 전환한다. |
| daily/day01.md | HIGH | 스크린샷부족 | lines 1237-1240, 1339-1340, 1454-1458 | 미니랩/검증 출력이 인라인 주석 또는 참조문이다. | 해당 출력별 실제 캡처를 넣는다. |
| daily/day02.md | HIGH | 스크린샷부족 | lines 820-870 | 실습 1/3 검증이 참조문이고 캡처가 없다. | 공급망 이미지 목록, CNP 확인 결과 캡처를 추가한다. |
| daily/day03.md | HIGH | 스크린샷부족 | lines 276-291, 650-651, 814-815 | `# 기대 출력`과 참조 출력이 남아 있다. | RBAC/PKI/API Server 경로 캡처를 추가한다. |
| daily/day04.md | HIGH | 스크린샷부족 | lines 223-251, 970-976 | 권한/AIDE/kube-bench 결과가 주석 출력 또는 미캡처다. | 각 결과를 실제 터미널 이미지로 교체한다. |
| daily/day05.md | HIGH | 스크린샷부족 | lines 487-493, 864-865, 920-944 | SA 토큰/PSA enforce-warn 출력이 미캡처 또는 주석 출력이다. | JWT/PSA 결과 캡처를 추가한다. |
| daily/day06.md | HIGH | 스크린샷부족 | lines 557-612, 1149-1153 | Kyverno/PSA 실습이 `(미캡처)`와 인라인 기대 출력에 머문다. | 실제 거부/허용/라벨 dry-run 캡처를 추가한다. |
| daily/day06.md | HIGH | 실습재현불가 | lines 1011-1014 | 파이프 뒤 `kubectl apply -f -`에는 kubeconfig가 없다. | `kubectl --kubeconfig ... apply -f -` 또는 사전 `export KUBECONFIG`로 통일한다. |
| daily/day08.md | HIGH | 정확성오류 | lines 5, 1025-1026 | “istio-proxy sidecar 2/2 dev 실측” 이미지와 “Istio 미설정” 설명이 충돌한다. | 현재 dev 실측 이미지로 교체하거나 참조 이미지임을 명확히 표시한다. |
| daily/day09.md | HIGH | 실습재현불가 | lines 592, 615 | `kp`, `kd` alias가 파일 안에서 정의되기 전에 사용된다. | alias 정의를 먼저 두거나 전체 명령을 `--kubeconfig`로 작성한다. |
| daily/day10.md | HIGH | 정확성오류 | lines 3-4, 16 | 시험 조건이 `50문제/75분`으로 쓰였고 codex 기준 `60문제/90분`과 충돌한다. | canonical 시험 조건으로 정정하고 모의시험 50문제는 별도 표기한다. |
