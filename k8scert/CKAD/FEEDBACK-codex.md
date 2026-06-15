# CKAD Codex 정적 검토 피드백

> 검토일: 2026-06-15 · 기준: `codex/02-authoring-standards.md`, `codex/03-review-checklist.md`, `k8scert/CLAUDE.md`
> 검토 관점: CS 학부 3~4학년 독자가 이 자료만으로 개념을 이해하고, 실습을 재현하고, CKAD 실기 합격권까지 도달할 수 있는가

## 1. 범위와 방법론

- 범위: tracked CKAD teaching Markdown 19개 파일만 검토했다. `k8scert/CKAD/README.md`, 기존 `FEEDBACK*.md`는 검토 대상에서 제외했다.
- 방법: 문서 전문을 대상으로 정적 검토 기준을 적용했다. 파일 길이, 헤딩 구조, 코드펜스 균형, 이미지 링크 존재, `예시(참조)`/`미캡처`, 인라인 출력 주석, daily 양식 포함 여부를 확인한 뒤 파일별로 통독 평가했다.
- 제한: Codex 환경에서는 클러스터, tart, kubeconfig, kubectl, SSH, GUI 캡처가 없으므로 실행 검증 필요 항목을 실측하지 않았다. 이미지가 실제 터미널 캡처인지 여부도 Codex 환경에서는 실측 불가이며, 문서상 이미지 참조 존재 여부까지만 확인했다.

## 2. 요약 지표

| 항목 | 결과 |
|:--|:--|
| 검토 파일 수 | 19개 (core 5 + daily 14) |
| 총 라인 수 | 30,809 lines |
| 단독 합격권 추정 | 엄격 O 기준 9/19, 부분 보완 필요 8/19, 미달 2/19 |
| 평균 가독성 | 3.7 / 5 |
| 평균 스토리라인 | 3.2 / 5 |
| 스크린샷 활용 | good 5 / partial 11 / mostly-reference 2 / none 1 |
| 상세 부족분 | 26건 (HIGH 8 / MED 14 / LOW 4) |
| 주요 HIGH 원인 | core 03/04/05 및 daily day11~14의 출력 캡처 부족 |

정적 무결성 관점에서는 펜스 균형과 이미지 링크가 대체로 안정적이다. 그러나 CKAD 실기 교재로는 "명령 실행 결과는 실제 터미널 스크린샷"이라는 기준을 아직 완전히 만족하지 못한다. 특히 `03-exam-questions.md`, `04-tart-infra-practice.md`, `05-supplement.md`는 분량과 실습 명령 수에 비해 실제 이미지 증거가 부족하거나 거의 없다.

## 3. 전체 파일 인벤토리

| # | 파일 | 라인 | 검토 상태 | 비고 |
|:--:|:--|--:|:--:|:--|
| 1 | `k8scert/CKAD/01-concepts.md` | 2,200 | 완료 | 개념 서술은 강하나 출력은 reference 중심 |
| 2 | `k8scert/CKAD/02-examples.md` | 2,555 | 완료 | 예제 풍부, 일부 출력 주석/참조 잔존 |
| 3 | `k8scert/CKAD/03-exam-questions.md` | 2,944 | 완료 | 40문제 구성, 검증 캡처 밀도 부족 |
| 4 | `k8scert/CKAD/04-tart-infra-practice.md` | 6,040 | 완료 | 실제 실습 가이드지만 reference 출력 과다 |
| 5 | `k8scert/CKAD/05-supplement.md` | 4,693 | 완료 | 보충 설명 풍부, 이미지 0개 |
| 6 | `k8scert/CKAD/daily/day01.md` | 602 | 완료 | 비교적 양호 |
| 7 | `k8scert/CKAD/daily/day02.md` | 838 | 완료 | 자가점검/더 읽을거리 누락 |
| 8 | `k8scert/CKAD/daily/day03.md` | 586 | 완료 | 비교적 양호 |
| 9 | `k8scert/CKAD/daily/day04.md` | 866 | 완료 | HTML 출력 텍스트 블록 잔존 |
| 10 | `k8scert/CKAD/daily/day05.md` | 595 | 완료 | rollout 전환 캡처 일부 미캡처 |
| 11 | `k8scert/CKAD/daily/day06.md` | 938 | 완료 | canary/Istio 검증 일부 미캡처 |
| 12 | `k8scert/CKAD/daily/day07.md` | 832 | 완료 | 비교적 양호 |
| 13 | `k8scert/CKAD/daily/day08.md` | 968 | 완료 | Helm/tart 실습 일부 미캡처, 자가점검 누락 |
| 14 | `k8scert/CKAD/daily/day09.md` | 773 | 완료 | 디버깅 실측 일부 미캡처 |
| 15 | `k8scert/CKAD/daily/day10.md` | 883 | 완료 | 비교적 양호 |
| 16 | `k8scert/CKAD/daily/day11.md` | 972 | 완료 | API 출력 주석 및 미캡처 다수 |
| 17 | `k8scert/CKAD/daily/day12.md` | 784 | 완료 | 출력 주석, observability 미캡처 |
| 18 | `k8scert/CKAD/daily/day13.md` | 1,304 | 완료 | ConfigMap/Secret 출력 주석 다수 |
| 19 | `k8scert/CKAD/daily/day14.md` | 1,436 | 완료 | Secret/immutable 출력 주석 및 자가점검 누락 |

## 4. 파일별 평가표

| 파일 | 합격권 | 가독성 | 스토리 | 스샷 | H/M/L |
|:--|:--:|:--:|:--:|:--:|:--:|
| `01-concepts.md` | O | 4 | 4 | partial | 0/1/0 |
| `02-examples.md` | 부분 | 4 | 3 | partial | 0/1/1 |
| `03-exam-questions.md` | O | 4 | 3 | mostly-reference | 1/0/0 |
| `04-tart-infra-practice.md` | X | 3 | 3 | mostly-reference | 1/1/1 |
| `05-supplement.md` | X | 3 | 3 | none | 1/0/1 |
| `daily/day01.md` | O | 4 | 3 | good | 0/0/0 |
| `daily/day02.md` | 부분 | 4 | 3 | partial | 0/1/0 |
| `daily/day03.md` | O | 4 | 3 | good | 0/0/0 |
| `daily/day04.md` | 부분 | 4 | 3 | partial | 1/1/0 |
| `daily/day05.md` | O | 4 | 3 | good | 0/1/0 |
| `daily/day06.md` | O | 4 | 3 | partial | 0/1/0 |
| `daily/day07.md` | O | 4 | 3 | good | 0/0/0 |
| `daily/day08.md` | 부분 | 4 | 3 | partial | 0/1/1 |
| `daily/day09.md` | O | 4 | 3 | partial | 0/1/0 |
| `daily/day10.md` | O | 4 | 3 | good | 0/0/0 |
| `daily/day11.md` | 부분 | 3 | 3 | partial | 1/1/0 |
| `daily/day12.md` | 부분 | 3 | 2 | partial | 1/2/0 |
| `daily/day13.md` | 부분 | 3 | 3 | partial | 1/1/0 |
| `daily/day14.md` | 부분 | 3 | 3 | partial | 1/1/0 |

## 5. 부족분 상세

| 파일 | 심각도 | 카테고리 | 위치 | 문제 | 고칠 방법(fix) |
|:--|:--:|:--|:--|:--|:--|
| `01-concepts.md` | MED | 스크린샷부족 | lines 176-208, 문서 전반의 `예시(참조)` 출력 | 개념 설명은 충분하지만 init container 로그, Service 생성 후 상태, exec 결과 등이 reference 문장으로 대체되어 있다. 문서상 확인되지 않음 기준으로는 실습 재현 증거가 약하다. | 핵심 개념별 최소 1개씩 실제 터미널 캡처를 추가한다. 예: init 대기/통과, ConfigMap subPath, Probe 실패, NetworkPolicy AND/OR 검증. reference 문장은 "캡처 보조 해석"으로 낮춘다. |
| `02-examples.md` | MED | 스크린샷부족 | lines 51-64, 1001-1029, 2535-2555 | Docker build/run, SecurityContext, LimitRange/ResourceQuota 검증이 reference 출력 위주다. 예제 파일이 복붙 실습 자료인데 결과 증거가 부족하다. | 각 도메인 대표 예제마다 `검증 - 기대 출력:` 뒤 실제 캡처를 붙인다. Docker 로컬 빌드처럼 환경 의존이 큰 항목은 "(미캡처)" 또는 "참조"로 정직하게 분리한다. |
| `02-examples.md` | LOW | 스크린샷부족 | lines 993-997 | `capsh --decode` 결과가 `# 출력 예:` 인라인 주석으로 남아 있다. 작은 항목이지만 §4① 형식과 충돌한다. | 로컬 또는 컨테이너 내 실제 실행 캡처를 넣거나, 실행 결과가 아니라 개념 설명 문장으로 바꾼다. |
| `03-exam-questions.md` | HIGH | 스크린샷부족 | 문제 1~40의 검증 절, 예: lines 86-95, 2920-2929 | 40문제 모의시험의 검증 결과가 다수 `예시(참조)`로 끝난다. 실기 시험 대비 자료에서 풀이 성공 여부를 눈으로 확인할 증거가 부족하다. | 문제별 검증 명령 뒤 실제 터미널 캡처를 추가한다. 우선순위는 문제 2/3/8/12/17/23/28/33~40처럼 CKAD 빈출 워크로드·관측·구성·네트워킹 문제다. |
| `04-tart-infra-practice.md` | HIGH | 스크린샷부족 | lines 66-194, 332 이후 다수 `예시(참조)` | tart-infra 기반 "실습 가이드"임에도 이미지 5개만 있고, 대부분의 실습 검증이 generic reference 문구다. 학생이 실제 dev/demo 상태와 자신의 결과를 대조하기 어렵다. | 각 Lab의 성공 기준 화면을 캡처한다. 최소 `get pods`, sidecar READY, rollout, probe, ConfigMap/Secret, Service/Endpoint, NetworkPolicy 차단/허용 흐름은 실제 PNG로 교체한다. |
| `04-tart-infra-practice.md` | MED | 실습재현불가 | lines 26-35, 206-227, 6026-6040 | `export KUBECONFIG=kubeconfig/dev.yaml`처럼 repo root 실행을 전제하지만 파일 위치 기준으로는 경로가 불명확하다. 처음 보는 학생은 `k8scert/CKAD`에서 실행해 실패할 수 있다. | 사전 준비 맨 앞에 "저장소 루트에서 실행한다"를 명시하고, 예시는 `$(pwd)/kubeconfig/dev.yaml` 또는 절대 경로 기준으로 통일한다. |
| `04-tart-infra-practice.md` | LOW | 구조 | lines 5901-5939 | 마지막 체크리스트의 `[ ]`가 학습자용 진행 체크인지 문서 제작 미완료 상태인지 모호하다. | "학습자 체크리스트"라고 제목을 바꾸거나, 문서 제작 상태가 아니도록 설명을 추가한다. 이미 완료된 실습 예제가 아니면 "추가 실습 과제"로 분리한다. |
| `05-supplement.md` | HIGH | 스크린샷부족 | lines 127-155, 4580-4599, 문서 전반 | 보충 문서 전체에 이미지가 0개다. `kubectl get statefulset`, DNS 확인, expose/ingress 테스트 등 실행 결과가 모두 reference 문장이다. | 보충 자료라도 실습 가능한 명령에는 실제 캡처를 붙인다. 우선 StatefulSet, DaemonSet, HPA, PDB, Ingress, NetworkPolicy, troubleshooting 대표 흐름부터 캡처한다. |
| `05-supplement.md` | LOW | 구조 | lines 4672-4681 | "Pod 문제 진단 순서"가 일반 코드펜스로 되어 있다. 흐름도 성격이므로 작성 표준의 mermaid 흑백 다이어그램 기준과 어긋난다. | mermaid `flowchart`로 변환하고 init 테마 지시자와 `_그림 N. ..._` 캡션을 붙인다. |
| `daily/day02.md` | MED | 구조 | 문서 끝, lines 754-838 이후 | daily 필수 양식의 `자가점검(<details>)`과 `더 읽을거리`가 없다. Day 2는 Init/Multi-container 핵심 주제라 학습자가 스스로 오답을 확인할 장치가 필요하다. | 5문항 이상 자가점검을 추가한다. Init Container 재시작 정책, sidecar 볼륨 공유, ambassador/adapter 구분, 네트워크 namespace 공유를 묻고 `<details>` 정답을 제공한다. |
| `daily/day04.md` | HIGH | 스크린샷부족 | lines 818-826 | `kubectl exec ... curl -s localhost` 결과가 ` ```html ` 출력 블록으로 남아 있고, `dev 실측`이라고 주석 처리되어 있다. §4①의 실제 터미널 스크린샷 기준과 충돌한다. | 해당 curl 결과를 실제 터미널 캡처 PNG로 교체한다. HTML은 캡션 또는 해석 문장에 짧게 요약한다. |
| `daily/day04.md` | MED | 구조 | 문서 끝, lines 843-866 | 실전 문제 12개 후 `자가점검(<details>)`이 없다. 실전형 day일수록 오답 확인 루프가 필요하다. | Job/CronJob/emptyDir/Ambassador/Adapter 함정 중심 자가점검을 추가한다. 각 문항은 1분 내 대답 가능한 형태로 작성한다. |
| `daily/day05.md` | MED | 스크린샷부족 | lines 179, 229 | RollingUpdate와 Recreate의 핵심 상태 전이가 `(미캡처)`로 남아 있다. 배포 전략의 차이를 이해시키는 가장 중요한 증거 화면이다. | `kubectl get pod -w`를 실제 캡처해 RollingUpdate의 점진 교체와 Recreate의 일괄 종료/재생성을 나란히 보여준다. |
| `daily/day06.md` | MED | 스크린샷부족 | lines 806-824, 862 | canary/VirtualService/Endpoint 검증 4곳이 `(미캡처)`다. Blue/Green과 Canary의 트래픽 전환은 CKAD 배포 전략 이해의 핵심이다. | `kubectl get deploy`, `kubectl get virtualservice`, 반복 요청 결과, Endpoints 확인을 각각 캡처한다. Istio가 선택 사항이면 Kubernetes Service selector 기반 canary 캡처도 병기한다. |
| `daily/day08.md` | MED | 스크린샷부족 | lines 877-938 | tart-infra 실습의 Helm Release, rollout history, Cilium values 분석이 모두 `(미캡처)`다. 앞 문제 풀이와 실제 환경 관찰이 연결되지 않는다. | `helm list -A`, `kubectl rollout history`, `helm get values cilium` 결과를 실제 캡처로 추가한다. 환경 의존 값은 캡션에서 "값은 환경별 상이"라고 설명한다. |
| `daily/day08.md` | LOW | 구조 | lines 94-118 | Helm install 내부 과정이 일반 코드펜스 목록으로 표현되어 있다. 개념 흐름도는 mermaid 흑백 다이어그램 표준을 따르는 편이 좋다. | Chart 로딩 -> values 병합 -> template 렌더링 -> API Server 전송 -> Release Secret 저장 흐름을 mermaid로 바꾸고 캡션을 붙인다. |
| `daily/day09.md` | MED | 스크린샷부족 | lines 621, 672, 701 | Probe/로그/디버깅 실습의 실패 상태, previous logs, describe Events가 `(미캡처)`다. 디버깅 day에서 실패 증거 화면이 빠져 학습 효과가 줄어든다. | CrashLoopBackOff, readiness 실패, `kubectl logs --previous`, Events 섹션을 실제 캡처한다. 실패 재현 명령과 복구 명령을 한 쌍으로 둔다. |
| `daily/day11.md` | HIGH | 스크린샷부족 | lines 183-199 | `kubectl api-versions`와 grep 결과가 bash 블록 안 `# 출력 예:` 주석으로 남아 있다. | 출력 주석을 제거하고 `api-versions`, `api-resources` 결과를 실제 터미널 캡처로 삽입한다. |
| `daily/day11.md` | MED | 스크린샷부족 | lines 695-713, 900-913 | `kubectl convert` 실습의 변환/검증 단계가 `(미캡처)`다. API deprecation day의 핵심 실습인데 성공/실패 화면이 없다. | `kubectl convert --help`, 변환 전후 `grep apiVersion`, `--dry-run=server` 결과를 캡처한다. 플러그인이 없을 때의 오류도 별도 캡처하면 재현성이 좋아진다. |
| `daily/day12.md` | HIGH | 스크린샷부족 | lines 124-134 | `kubectl api-resources` 결과가 `# 결과:` 인라인 주석으로 제공된다. | 실제 `api-resources` 결과 캡처를 붙이고, 표 형태 비교는 캡처 아래 해석으로 이동한다. |
| `daily/day12.md` | MED | 맥락점프 | lines 42-376 | Day 12가 API deprecation 실전에서 Observability 심화로 넘어가지만, day11과의 연결 및 CKAD 도메인 내 위치가 충분히 정리되어 있지 않다. | 도입부에 "Day 11의 API 버전 관리에서 이어져 실제 리소스 변환을 수행하고, 이후 운영 중 검증 도구(top/logs/events)로 확장한다"는 bridge를 추가한다. |
| `daily/day12.md` | MED | 스크린샷부족 | lines 459, 490, 556 | Observability 심화 명령들이 `(미캡처)`로 남아 있다. `kubectl top`, `lastState`, Events 등은 숫자와 상태를 봐야 이해된다. | metrics-server 준비 확인, `kubectl top`, `describe events`, `jsonpath lastState`를 실제 캡처로 교체한다. |
| `daily/day13.md` | HIGH | 스크린샷부족 | lines 60-82, 97-128, 620-629, 941-990 | ConfigMap/Secret 생성 결과가 YAML 출력 블록 또는 `# 기대 출력:` 주석으로 제시된다. 특히 Secret 디코딩 결과는 실제 터미널 캡처가 필요하다. | `kubectl get configmap -o yaml`, `kubectl get secret ... | base64 -d`, Pod logs 결과를 실제 캡처로 교체한다. 민감 값은 학습용 더미 값만 사용한다. |
| `daily/day13.md` | MED | 실습재현불가 | lines 60-128, 537-629 | 초반 ConfigMap/Secret 명령에 네임스페이스가 없는 예제가 섞여 있고, 뒤의 `lab13` 네임스페이스 실습과 경계가 불명확하다. 학생이 default에 만든 리소스를 lab13에서 찾으려 할 수 있다. | 이론 예제는 `-n demo` 또는 `-n lab13`로 통일하고, 문서 앞에서 `kubectl create namespace lab13` 및 정리 명령을 제시한다. |
| `daily/day14.md` | HIGH | 스크린샷부족 | lines 77-80, 852-858, 954-962, 1369-1414 | immutable 오류, dockerconfigjson 타입, 미니랩 로그/오류가 인라인 주석 또는 `(미캡처)`로 남아 있다. | 각 오류/로그를 실제 캡처로 교체한다. 오류 메시지는 스크린샷 캡션에서 "immutable 수정 실패", "Secret type 확인"처럼 요약한다. |
| `daily/day14.md` | MED | 구조 | 문서 끝, lines 1421-1436 | 실전 문제와 미니랩 뒤에 `자가점검(<details>)`이 없다. Secret/immutable/Projected Volume은 오답 확인이 중요한 주제다. | Secret `data` vs `stringData`, `subPath` 갱신, immutable 재생성, projected volume 권한을 묻는 자가점검을 추가한다. |

## 6. 우선순위 보완 목록

1. HIGH 스크린샷부터 처리한다. `03-exam-questions.md`, `04-tart-infra-practice.md`, `05-supplement.md`, `daily/day11.md`~`day14.md`의 출력 주석/미캡처를 실제 터미널 캡처로 바꾸는 것이 합격권 영향이 가장 크다.
2. `daily/day04.md`, `daily/day11.md`, `daily/day12.md`, `daily/day13.md`, `daily/day14.md`의 인라인 출력 주석과 텍스트 출력 블록을 먼저 제거한다. 이는 정적 검토 기준상 명확한 §4① 위반 후보이다.
3. `daily/day02.md`, `daily/day04.md`, `daily/day14.md`에 자가점검을 보강한다. Day 8도 복습 체크리스트는 있으나 `<details>` 정답형 자가점검이 없어 시험 대비 루프가 약하다.
4. core 04/05는 캡처를 전부 한 번에 채우기보다 도메인별 대표 성공 화면을 먼저 추가한다. 모든 reference를 캡처로 바꾸는 작업은 비용이 크므로, CKAD 빈출 주제부터 단계적으로 처리한다.
5. 네임스페이스와 실행 위치를 통일한다. 실습 파일은 저장소 루트 기준 명령인지, 문서 위치 기준인지 명시하고, daily 실습 네임스페이스는 `exam`, `demo`, `lab13`처럼 목적별로 일관되게 정리한다.

## 7. 한계

- 이 리뷰는 문서상 확인되는 구조와 표기만 평가했다. `kubectl apply`, `helm install`, `kubectl convert`, `kubectl top` 등은 실행하지 않았다.
- 이미지 파일의 존재는 정적으로 확인했지만, 해당 이미지가 실제 터미널 스크린샷인지, 캡처 내용이 명령과 일치하는지는 Codex 환경에서는 실측 불가이다.
- 경로와 클러스터 상태는 작성자의 macOS/tart 환경에 의존한다. 따라서 실습재현불가 항목은 "문서만 읽는 학생이 막힐 가능성" 기준이며, 실제 환경에서는 실행 검증 필요하다.
- README와 기존 FEEDBACK 파일은 사용자 지정 범위에 따라 검토 대상에서 제외했다.

## 8. 최종 평가

CKAD 자료는 전체 커리큘럼, daily 흐름, 명령형 풀이, 시험 팁이 상당히 잘 갖춰져 있다. 학부 3~4학년 독자가 개념을 따라가는 데 필요한 정의와 내부 동작 설명도 다수 보강되어 있다.

다만 현재 상태는 "텍스트로 잘 설명된 교재"에 가깝고, 저장소 표준이 요구하는 "실제 tart 클러스터에서 실행·검증한 CKAD 실기 교재"로는 아직 스크린샷 증거가 부족하다. 특히 core 03/04/05와 daily 후반부(day11~day14)의 출력 캡처를 보강하면 단독 합격권 추정은 크게 올라갈 것으로 판단한다.
