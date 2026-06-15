# KCSA Codex 정적 검토 피드백

> 검토일: 2026-06-15 · 검토자: Codex Worker KCSA · 기준: `codex/02-authoring-standards.md`, `codex/03-review-checklist.md`, `k8scert/CLAUDE.md`

## 범위 및 방법론

- 범위: `k8scert/KCSA/01-concepts.md` ~ `05-supplement.md`, `k8scert/KCSA/daily/day01.md` ~ `day10.md` 총 15개 추적 Markdown 파일이다. `README.md`, `FEEDBACK*.md`는 검토 대상에서 제외했다.
- 방법: 정적 검토 기준으로 전체 파일을 읽고, 학부 3~4학년 독자가 이 자료만으로 개념을 이해하고 실습을 재현하며 KCSA 합격권에 도달할 수 있는지 평가했다.
- 수행한 정적 점검: 펜스 균형, 깨진 이미지 링크, ` ```text ` 펜스, 예상/기대 출력 뒤 빈 펜스, 인라인 출력 주석 후보, 이미지/참조/미캡처 표기를 확인했다.
- 금지된 실행은 수행하지 않았다. `kubectl`, `tart`, SSH, VM/클러스터 접속, GUI/스크린샷 캡처는 시도하지 않았다.

## 요약 지표

| 항목 | 결과 |
|:--|:--|
| 검토 파일 | 15개 / 25,907라인 |
| 단독 합격 가능성 추정 | O 6개 / 조건부 7개 / 미달 2개 |
| 평균 가독성 | 3.8 / 5 |
| 평균 스토리라인 | 3.9 / 5 |
| 스크린샷 활용 | good 0 / partial 9 / mostly-reference 4 / none 2 |
| 잔여 부족분 | 25건 (HIGH 9 / MED 14 / LOW 2) |
| 정적 무결성 | 펜스 홀수 0, 깨진 이미지 링크 0, ` ```text ` 0, 빈펜스 출력블록 0 |
| 주요 남은 위험 | 인라인 출력 주석 후보 94건, 참조/미캡처 표기 다수, 일부 SSH/IP 자리표시자, Day 10 시험 조건 불일치 |

## 전체 파일 인벤토리

| 파일 | 라인 | 이미지 | 참조/미캡처 표기 | 인라인 출력 후보 | 정적 상태 |
|:--|--:|--:|--:|--:|:--|
| `01-concepts.md` | 1,639 | 2 | 16 | 1 | 링크/펜스 정상 |
| `02-examples.md` | 2,395 | 5 | 35 | 2 | 링크/펜스 정상 |
| `03-exam-questions.md` | 1,909 | 7 | 33 | 0 | 링크/펜스 정상 |
| `04-tart-infra-practice.md` | 5,493 | 74 | 80 | 3 | 링크/펜스 정상 |
| `05-supplement.md` | 3,492 | 0 | 25 | 74 | 링크/펜스 정상, 증거 부족 |
| `daily/day01.md` | 1,561 | 1 | 1 | 3 | 링크/펜스 정상 |
| `daily/day02.md` | 899 | 1 | 2 | 0 | 링크/펜스 정상 |
| `daily/day03.md` | 933 | 1 | 2 | 4 | 링크/펜스 정상 |
| `daily/day04.md` | 1,035 | 1 | 0 | 3 | 링크/펜스 정상 |
| `daily/day05.md` | 1,091 | 1 | 3 | 4 | 링크/펜스 정상 |
| `daily/day06.md` | 1,190 | 0 | 6 | 0 | 링크/펜스 정상, 증거 부족 |
| `daily/day07.md` | 1,118 | 0 | 3 | 0 | 링크/펜스 정상, 대부분 참조 |
| `daily/day08.md` | 1,172 | 2 | 1 | 0 | 링크/펜스 정상 |
| `daily/day09.md` | 858 | 1 | 2 | 0 | 링크/펜스 정상 |
| `daily/day10.md` | 1,122 | 1 | 0 | 0 | 링크/펜스 정상 |

## 파일별 검토표

| 파일 | 합격 | 가독성 | 스토리 | 스샷 | H/M/L | 요약 |
|:--|:--:|:--:|:--:|:--|:--:|:--|
| `01-concepts.md` | O | 4 | 4 | partial | 0/1/1 | 핵심 개념과 배경은 좋으나 일부 검증이 참조/미캡처 문구로 남아 있다. |
| `02-examples.md` | △ | 4 | 4 | mostly-reference | 1/0/0 | 예제 폭은 넓지만 검증 출력 대부분이 참조 노트라 실습 증거성이 약하다. |
| `03-exam-questions.md` | △ | 4 | 4 | mostly-reference | 1/1/0 | 해설은 충실하나 40문항 구성과 참조 검증이 KCSA 실전 대비를 제한한다. |
| `04-tart-infra-practice.md` | O | 4 | 4 | partial | 1/1/0 | 대량 실측 이미지가 강점이나 일부 랩은 여전히 미캡처/인라인 출력이다. |
| `05-supplement.md` | X | 3 | 3 | none | 1/2/0 | 보충 내용은 많지만 이미지 0개와 출력 주석 74건 때문에 기준 미달이다. |
| `daily/day01.md` | O | 4 | 5 | partial | 0/1/0 | 개념 흐름은 좋으나 자가점검 답안에 출력 주석이 남아 있다. |
| `daily/day02.md` | △ | 4 | 4 | mostly-reference | 0/2/0 | 공급망 개념은 좋으나 마무리 구조와 실측 증거가 약하다. |
| `daily/day03.md` | O | 4 | 4 | partial | 1/1/0 | API Server/etcd/kubelet 설명은 좋으나 RBAC·PKI 검증 출력이 주석/참조다. |
| `daily/day04.md` | △ | 3 | 3 | partial | 0/2/0 | CIS/kube-bench 내용은 유용하나 실습 증거와 일별 마무리 구조가 부족하다. |
| `daily/day05.md` | △ | 4 | 4 | partial | 1/0/0 | RBAC/PSS 설명은 충분하나 PSA·SA 토큰 실습 출력이 미캡처다. |
| `daily/day06.md` | X | 3 | 4 | none | 1/1/0 | 중요한 NetworkPolicy/Kyverno 랩이 0개 이미지와 미캡처로 남아 있다. |
| `daily/day07.md` | △ | 4 | 4 | mostly-reference | 1/0/0 | 위협 모델 설명은 강하지만 런타임 보안 실습은 참조 출력 중심이다. |
| `daily/day08.md` | O | 4 | 4 | partial | 0/1/0 | 네트워크/노드 하드닝 설명은 좋으나 일부 점검 결과가 참조 노트다. |
| `daily/day09.md` | O | 4 | 4 | partial | 0/1/0 | Compliance 설명은 좋으나 audit 실습 출력이 참조 또는 단일 이미지에 의존한다. |
| `daily/day10.md` | △ | 4 | 3 | partial | 1/0/1 | 종합 문제는 유용하나 시험 조건이 상위 README와 불일치한다. |

## 부족분 상세

| 파일 | 심각도 | 카테고리 | 위치 | 문제 | 고칠 방법(fix) |
|:--|:--:|:--|:--|:--|:--|
| `01-concepts.md` | MED | 스크린샷부족 | 189~207, 263~293 | Admission Webhook과 etcd Secret 암호화 검증이 `예시(참조)` 또는 미캡처 안내에 의존한다. 정적 검토 기준으로 실제 전/후 출력이 문서상 확인되지 않음. | 정책 거부/허용 2개 결과와 etcd hexdump 암호화 전/후를 실제 터미널 캡처 2~3장으로 추가하고, 참조 노트는 보조 설명으로 낮춘다. |
| `01-concepts.md` | LOW | 구조 | 269 | "아래 ```text 블록"이라고 설명하지만 실제로는 이후 이미지가 배치되어 있어 안내 문구가 현재 문서 구조와 맞지 않는다. | 해당 문장을 "아래 캡처와 04 실습 절을 참고한다"로 갱신하고 미캡처 상태라면 명시적으로 남긴다. |
| `02-examples.md` | HIGH | 스크린샷부족 | 252~302, 667~698, 1931~1979 | RBAC, NetworkPolicy, Gatekeeper 핵심 예제의 검증 결과가 대부분 `예시(참조)` 한 줄로 대체되어 재현 증거가 없다. | 각 주제별로 최소 하나의 통합 캡처를 추가한다. RBAC can-i 매트릭스, default-deny/allow curl 결과, Gatekeeper 거부/허용 결과를 실제 캡처로 묶는다. |
| `03-exam-questions.md` | HIGH | 스크린샷부족 | 33~38, 70~77, 109~116 및 40문항 전반 | 문제 풀이의 `검증` 절이 대부분 참조 노트라 학생이 "정답의 근거가 실제 클러스터에서 어떻게 보이는지" 확인하기 어렵다. | 객관식 해설은 유지하되 도메인별 대표 검증 1~2개를 실제 이미지로 추가한다. 검증이 불가능한 문제는 `참조`가 아니라 "개념 문제라 실행 검증 없음"으로 명확히 구분한다. |
| `03-exam-questions.md` | MED | 구조 | 1887~1900 | 파일은 KCSA 모의시험처럼 보이지만 총 40문항이다. 상위 README의 KCSA 기준(60문항/90분)과 직접 대응되지 않아 실전 시간 감각이 부족하다. | 60문항 풀세트로 확장하거나 제목과 채점표에 "40문항 축약 모의고사"라고 명시하고 Day 10의 종합 세트로 이어지는 안내를 추가한다. |
| `04-tart-infra-practice.md` | HIGH | 스크린샷부족 | 3128~3137, 3531~3540, 3834~3843, 4611~4638 | base64 디코딩, STRIDE 이미지 태그 확인, Trivy 비교표, Audit 검색 결과가 출력 주석/미캡처/참조로 남아 있다. `04`는 실습 핵심 파일이므로 영향이 크다. | base64 encode/decode, STRIDE 점검 결과, Trivy 스캔 요약, audit grep 결과를 실제 캡처로 교체한다. CVE 수치는 날짜 의존성을 캡션에 적고 실측 시점을 표기한다. |
| `04-tart-infra-practice.md` | MED | 실습재현불가 | 5469~5472 | 마무리 치트시트가 `ssh admin@<node-ip>` 자리표시자를 사용한다. SSOT는 `ssh dev-master`, `ssh staging-master` 같은 VM 별칭 사용을 기준으로 한다. | 치트시트를 `ssh dev-master '...'`, `ssh staging-master '...'` 형태로 바꾸고, IP가 필요한 curl 테스트만 `MASTER_IP=$(tart ip dev-master)` 전제와 함께 둔다. |
| `05-supplement.md` | HIGH | 스크린샷부족 | 39~61, 269~287, 445~515, 748~808, 852~964, 1078~1120, 1568~1603, 1719~1746, 1898~1918, 3469~3488 | 파일 전체에 이미지가 0개이고 인라인 기대 출력 후보가 74건이다. 보충 실습의 핵심 검증이 `# 기대 출력:` 주석으로만 존재한다. Codex 환경에서는 실측 불가이므로 문서상 기준 미충족으로 판단한다. | Part별 대표 검증을 실제 터미널 캡처로 전환한다. 우선 Kyverno/Gatekeeper, Falco, RBAC audit, NetworkPolicy, seccomp, 인증서 만료 점검을 캡처하고 나머지는 명령만 남기거나 "참고 명령"으로 재라벨한다. |
| `05-supplement.md` | MED | 구조 | 11~27 | 보안 메커니즘 흐름이 ASCII 박스/화살표 다이어그램으로 작성되어 CLAUDE.md의 mermaid 흑백 다이어그램 표준과 맞지 않는다. | 동일 흐름을 mermaid `flowchart LR`로 변환하고 흑백 init 지시자와 `_그림 N. ..._` 캡션을 붙인다. |
| `05-supplement.md` | MED | 실습재현불가 | 1913, 3471, 3485 | `ssh admin@<node-ip>`, `ssh admin@<dev-master-ip>` 자리표시자가 남아 있어 저장소 표준 SSH 별칭과 충돌한다. | `ssh dev-master` 또는 `ssh staging-master`로 교체하고, 노드별 차이가 있으면 "dev-master에서 실행"처럼 역할을 명시한다. |
| `daily/day01.md` | MED | 스크린샷부족 | 1237~1239, 1454~1466 | 자가점검 답안에서 `# 출력: true`, `# 출력 없음/있음`을 bash 주석으로 적었다. §4① 기준에서 출력 대체로 읽힐 수 있다. | 정답 명령은 bash 블록에 남기고, 결과는 실제 캡처나 "판정 기준: true면 ..." 문장으로 분리한다. |
| `daily/day02.md` | MED | 구조 | 879~899 | 파일 말미가 트러블슈팅에서 끝나며 `자가점검`, `시험 팁`, `더 읽을거리` 앵커가 없다. 반복 학습 양식이 끊긴다. | Day 2 전용 5문항 자가점검, KCSA 공급망 시험 팁, CNCF/Sigstore/SLSA 더 읽을거리를 추가한다. |
| `daily/day02.md` | MED | 스크린샷부족 | 820~821, 869~870 | 이미지 태그 점검과 Zero Trust 네트워크 확인이 `예시(참조)`로 남아 있다. | dev 네임스페이스에서 이미지 태그 점검 결과와 CiliumNetworkPolicy 목록을 실제 캡처로 추가한다. |
| `daily/day03.md` | HIGH | 스크린샷부족 | 276~292, 787~815 | `kubectl auth can-i` 결과가 `# 기대 출력: yes/no` 주석이며, PKI 확인은 `예시(참조)`다. Cluster Component Security 핵심 도메인이라 영향이 크다. | can-i 3개 결과를 한 화면 캡처로 묶고, `/etc/kubernetes/pki` 경로가 보이는 API Server Pod 스펙 grep 결과를 실제 이미지로 추가한다. |
| `daily/day03.md` | MED | 실습재현불가 | 792~795 | kubelet 설정 확인 명령이 `# tart ssh dev-master` 주석으로만 제시되어 실제 실행 단계가 애매하다. | `ssh dev-master 'sudo cat /var/lib/kubelet/config.yaml | grep -E ...'`처럼 한 줄 실행형으로 바꾸고 출력 캡처를 붙인다. |
| `daily/day04.md` | MED | 스크린샷부족 | 223~252, 960~977 | Static Pod 권한/AIDE 점검과 kube-bench end-to-end 검증이 출력 주석 또는 명령만 있고 캡처가 없다. | `ls -la`, `aide --check`, `kubectl logs job/kube-bench ...` 결과를 캡처한다. AIDE는 설치 여부에 따라 "설치된 경우"와 "미설치 시 대체 점검"을 분리한다. |
| `daily/day04.md` | MED | 구조 | 981~1035 | 트러블슈팅과 미니랩 후 파일이 끝나며 공식 `자가점검`, `시험 팁`, `더 읽을거리` 절이 없다. | CIS/kube-bench 빈출 5문항 자가점검, FAIL/WARN 해석 시험 팁, CIS/kube-bench 공식 링크를 추가한다. |
| `daily/day05.md` | HIGH | 스크린샷부족 | 487~493, 858~865, 920~944 | SA 토큰 디코딩, automount 우선순위, PSA enforce/warn 비교가 미캡처 또는 인라인 기대 출력으로 남아 있다. | JWT 디코딩 구조, `automountServiceAccountToken=false`, PSA Forbidden/Warning 결과를 각각 실제 캡처로 추가한다. |
| `daily/day06.md` | HIGH | 스크린샷부족 | 557~617, 1021~1149 | Kyverno 설치/정책 적용 절이 명시적으로 `(미캡처)`이고, 후반 NetworkPolicy/Secret/RBAC/PSA 실습도 이미지가 없다. | Day 6은 이미지 0개이므로 핵심 4개 캡처를 우선 추가한다: Kyverno Pod Running, latest 태그 거부, default-deny 전후 통신, PSA dry-run 결과. |
| `daily/day06.md` | MED | 구조 | 1162~1190 | 파일 말미가 트러블슈팅 코드블록에서 끝나며 `자가점검`, `시험 팁`, `더 읽을거리`가 없다. | NetworkPolicy AND/OR, Secret 3중 방어, Gatekeeper/Kyverno 차이를 묻는 자가점검과 시험 팁을 추가한다. |
| `daily/day07.md` | HIGH | 스크린샷부족 | 903~911, 955~974 | SecurityContext 확인과 MITRE ATT&CK 방어 매핑 검증이 `예시(참조)`로만 제시되고 이미지가 0개다. | Pod SecurityContext jsonpath 결과와 MITRE 방어 현황 출력 캡처를 추가한다. Falco/런타임 도구가 미설치라면 "설치 없음 확인" 캡처를 별도 증거로 둔다. |
| `daily/day08.md` | MED | 스크린샷부족 | 1033~1086 | 노드 보안 점검과 위험 설정 탐지 결과가 명령/참조 설명 중심이다. 이미지 2개 중 하나는 mTLS 쪽에 치우쳐 노드 하드닝 근거가 약하다. | kubelet/Static Pod 점검 결과와 privileged/hostNetwork 탐지 결과를 실제 캡처로 추가한다. |
| `daily/day09.md` | MED | 스크린샷부족 | 591~602, 637~638 | Audit Logging 확인은 참조 노트이고, Compliance 종합 점검은 여러 명령을 실행하지만 단일 apiserver 플래그 이미지 하나만 붙어 있다. | audit 미설정 grep 결과와 compliance 종합 스크립트 전체 출력 캡처를 분리해 추가한다. Audit이 미설정이면 그 상태를 실제 캡처로 증명한다. |
| `daily/day10.md` | HIGH | 정확성오류 | 3~4, 18~20 | Day 10은 "50문제, 75분, 34문제 이상"이라고 하나 상위 KCSA 기준은 60문항/90분/67%이다. 실전 대비 시간·문항 수가 문서 내부 기준과 불일치한다. | 공식 기준에 맞춰 60문제/90분 모의시험으로 확장하거나, 제목과 조건을 "50문항 축약 모의시험"으로 바꾸고 별도 60문항 풀세트 링크를 둔다. |
| `daily/day10.md` | LOW | 스크린샷부족 | 1059~1097 | 전 범위 보안 점검 스크립트는 RBAC/NetworkPolicy/PSA/Secret/Audit을 모두 출력하지만 캡처는 apiserver 플래그 이미지 1개뿐이다. | 종합 스크립트 전체 출력 캡처 1장을 추가하거나 각 도메인별 기존 캡처 링크를 명시적으로 연결한다. |

## 우선순위별 개선 권고

1. `05-supplement.md`의 출력 주석 74건을 정리한다. 이 파일은 현재 스크린샷 0개라 §4① 기준의 가장 큰 미달 지점이다.
2. `03-exam-questions.md`, `02-examples.md`의 `예시(참조)` 검증을 도메인별 실제 캡처로 보강한다. 학생이 정답과 실습 결과를 연결하는 근거가 필요하다.
3. `daily/day06.md`, `daily/day07.md`, `daily/day05.md`, `daily/day03.md` 순서로 핵심 실습 캡처를 추가한다. KCSA Security Fundamentals와 Platform Security 도메인 이해에 직접 연결된다.
4. `daily/day10.md`의 시험 조건을 상위 README 기준과 맞춘다. 50문항 축약 모의시험으로 유지하려면 명시하고, 별도 60문항/90분 풀세트를 제공한다.
5. `ssh admin@<node-ip>` 자리표시자를 `ssh dev-master`/`ssh staging-master` 표준 별칭으로 교체한다.
6. 일별 문서 말미 구조가 빠진 Day 2, Day 4, Day 6에 `자가점검`, `시험 팁`, `더 읽을거리`를 추가한다.

## 제한 사항

- Codex 환경에서는 클러스터, tart, kubeconfig, kubectl, SSH, GUI 캡처에 접근할 수 없어 실행 검증 필요 항목을 실측하지 못했다.
- 이미지 파일의 존재 여부는 확인했지만 이미지가 실제 터미널 캡처인지, 캡처 내용이 명령과 일치하는지는 Codex 환경에서는 실측 불가이다.
- 외부 공식 시험 페이지와 버전별 도구 동작은 별도 웹 검증 없이 저장소 내부 기준과 문서상 확인된 내용만 기준으로 평가했다.
- `예시(참조)`가 의도적으로 "환경 의존 출력"을 낮춘 표기일 수 있으나, CLAUDE.md §4①의 절대 기준에서는 실제 출력 캡처 또는 명확한 미캡처 표기가 필요하다고 판단했다.

## 최종 평가

KCSA 자료는 개념 설명, 스토리라인, 도메인 배치가 전반적으로 좋다. 학부 3~4학년 독자가 보안 모델, RBAC, NetworkPolicy, PSA, 공급망, Audit/Compliance를 이해하는 데 필요한 설명량은 대부분 갖췄다.

다만 "이 책만 읽고 재현하고 합격한다"는 기준에서는 아직 조건부이다. 핵심 병목은 내용 부족보다 증거 부족이다. `04-tart-infra-practice.md`는 많은 실측 이미지를 갖췄지만, `05-supplement.md`, `03-exam-questions.md`, `02-examples.md`, Day 5~7의 실습은 참조 노트와 출력 주석이 남아 있다. 위 HIGH 9건을 먼저 해소하면 KCSA 세트는 단독 학습 교재로 훨씬 안정적으로 올라갈 수 있다.
