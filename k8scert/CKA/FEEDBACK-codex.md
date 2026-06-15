# CKA Codex 정적 검토 피드백

> 검토일: 2026-06-15 · 기준: `codex/02-authoring-standards.md`, `codex/03-review-checklist.md`, `k8scert/CLAUDE.md` · 검토자: Worker CKA/Codex

## 1. 범위와 방법론

정적 검토 기준으로 CKA 교재 Markdown 25개 파일을 읽고, 컴퓨터공학 3~4학년 학습자가 이 자료만으로 개념을 이해하고 실습을 재현하며 CKA 실기 시험을 통과할 수 있는지 평가했다. Codex 환경에서는 클러스터·tart·kubectl·SSH·GUI·스크린샷 캡처가 없어 실측 불가하므로, 명령이 실제로 성공하는지는 실행 검증 필요로 남겼다. 대신 문서상 확인 가능한 구조, 스토리라인, 용어 풀이, 재현 단계, 출력 제시 방식, 이미지 링크 무결성, 금지된 출력 표기 패턴을 확인했다.

검토 대상에서 `README.md`와 모든 `FEEDBACK*.md`는 제외했다. 단, CKA 교재 내부의 상호 모순을 확인하기 위해 대상 파일 안에 적힌 컨텍스트/실습 전제 문구는 함께 대조했다.

## 2. 요약 지표

| 항목 | 결과 |
|:--|:--|
| 검토 파일 수 | 25개 |
| 단독 합격권 추정 | O 13 / △ 10 / X 2 |
| 평균 가독성 | 3.9 / 5 |
| 평균 스토리라인 | 3.9 / 5 |
| 스크린샷 활용 | good 3 / partial 19 / mostly-reference 3 / none 0 |
| Markdown 무결성 | 펜스 홀수 0, 깨진 이미지 링크 0, ```text 펜스 0, 빈펜스 출력블록 0 |
| 잔여 출력 주석 후보 | 404건(정적 패턴 기준, 실제 위반 여부는 문맥 판정) |
| 명시적 미캡처 | 12곳 |
| 상세 이슈 수 | HIGH 6 / MED 12 / LOW 4 |

HIGH 분포: 스크린샷부족 2, 실습재현불가 1, 정확성오류 3.

## 3. 전체 파일 인벤토리

검토한 tracked CKA teaching Markdown 파일:

`k8scert/CKA/01-concepts.md`, `k8scert/CKA/02-examples.md`, `k8scert/CKA/03-exam-questions.md`, `k8scert/CKA/04-tart-infra-practice.md`, `k8scert/CKA/05-supplement.md`, `k8scert/CKA/daily/day01.md`, `k8scert/CKA/daily/day02.md`, `k8scert/CKA/daily/day03.md`, `k8scert/CKA/daily/day04.md`, `k8scert/CKA/daily/day05.md`, `k8scert/CKA/daily/day06.md`, `k8scert/CKA/daily/day07.md`, `k8scert/CKA/daily/day08.md`, `k8scert/CKA/daily/day09.md`, `k8scert/CKA/daily/day10.md`, `k8scert/CKA/daily/day11.md`, `k8scert/CKA/daily/day12.md`, `k8scert/CKA/daily/day13.md`, `k8scert/CKA/daily/day14.md`, `k8scert/CKA/daily/day15.md`, `k8scert/CKA/daily/day16.md`, `k8scert/CKA/daily/day17.md`, `k8scert/CKA/daily/day18.md`, `k8scert/CKA/daily/day19.md`, `k8scert/CKA/daily/day20.md`.

## 4. 파일별 검토 표

| 파일 | 단독 합격 | 가독성 | 스토리 | 스샷 | 주요 판정 |
|:--|:--:|:--:|:--:|:--:|:--|
| `01-concepts.md` | △ | 4 | 4 | mostly-reference | 개념 깊이는 좋으나 `예시(참조)`와 미캡처가 많아 독립 실습 증거가 약하다. |
| `02-examples.md` | O | 4 | 4 | partial | 예제 폭이 넓고 실습 전제도 좋다. 일부 출력 주석만 정리 필요. |
| `03-exam-questions.md` | O | 4 | 4 | partial | 40문항 구성이 충실하다. RBAC/Ingress 등 일부 검증 출력은 이미지 전환 필요. |
| `04-tart-infra-practice.md` | X | 3 | 3 | mostly-reference | 종합 실습 가이드지만 출력 주석, context 전제, platform 파괴 실습이 큰 차단점이다. |
| `05-supplement.md` | X | 3 | 3 | mostly-reference | 보충 범위는 넓으나 대량의 `# 예상 출력` 때문에 §4① 기준 미달이다. |
| `daily/day01.md` | O | 4 | 5 | partial | 아키텍처 도입이 좋다. Static Pod/join 출력 일부는 이미지로 바꿔야 한다. |
| `daily/day02.md` | O | 4 | 4 | partial | Day 1 연결과 실전 문제가 좋다. 기대 출력 주석과 context 전제 보강 필요. |
| `daily/day03.md` | △ | 4 | 4 | partial | etcd/upgrade 설명은 좋으나 prod drain 실습은 로컬 정책과 충돌한다. |
| `daily/day04.md` | O | 4 | 4 | partial | 업그레이드 심화가 실전적이다. 소수 출력 주석 정리 필요. |
| `daily/day05.md` | O | 4 | 4 | partial | RBAC/CSR 흐름이 잘 이어진다. 일부 결과 주석은 캡처화 필요. |
| `daily/day06.md` | O | 4 | 4 | partial | RBAC 심화가 구조적이다. SA 토큰 목록 출력 주석만 남아 있다. |
| `daily/day07.md` | △ | 4 | 4 | partial | Deployment 스토리라인은 좋으나 핵심 실습 1이 `(미캡처)`다. |
| `daily/day08.md` | △ | 4 | 4 | good | 워크로드 실전성은 좋지만 prod 대상 생성/삭제 문제는 로컬 정책과 충돌한다. |
| `daily/day09.md` | O | 4 | 4 | good | 스케줄링/리소스 실습의 이미지 연결이 양호하다. |
| `daily/day10.md` | O | 4 | 4 | good | 고급 워크로드 실전 패턴이 안정적이다. |
| `daily/day11.md` | △ | 4 | 4 | partial | Service 설명은 좋으나 EndpointSlice 검증이 미캡처다. |
| `daily/day12.md` | O | 4 | 4 | partial | 네트워킹 실습 흐름은 좋다. 일부 ENDPOINTS 결과가 주석으로 남아 있다. |
| `daily/day13.md` | O | 4 | 4 | partial | NetworkPolicy 개념은 탄탄하다. 차단/허용 출력 주석은 캡처 필요. |
| `daily/day14.md` | △ | 4 | 4 | partial | Ingress/NetworkPolicy 실전 구성이 좋지만 미캡처 3곳이 남아 있다. |
| `daily/day15.md` | O | 4 | 4 | partial | PV/PVC 설명이 좋다. StatefulSet PVC 결과 주석 정리 필요. |
| `daily/day16.md` | △ | 4 | 4 | partial | Storage 실전 문제는 풍부하나 미캡처 2곳과 상태 주석이 남았다. |
| `daily/day17.md` | △ | 4 | 4 | partial | 트러블슈팅 방법론이 좋다. systemctl/crictl 결과 주석은 캡처 필요. |
| `daily/day18.md` | △ | 4 | 4 | partial | 진단 문제량은 충분하다. STATUS/READY/성공 주석이 다수 남아 있다. |
| `daily/day19.md` | O | 4 | 3 | partial | 모의시험 Part 1은 실전적이고 context 우회도 제시한다. 소수 출력 주석만 정리 필요. |
| `daily/day20.md` | △ | 3 | 3 | partial | Part 2 문제는 좋지만 일별 도입 구조와 자가점검 프레임이 약하다. |

## 5. 상세 부족분

| 파일 | 심각도 | 카테고리 | 위치 | 문제 | 고칠 방법(fix) |
|:--|:--:|:--|:--|:--|:--|
| `04-tart-infra-practice.md` | HIGH | 스크린샷부족 | 전역, 예: L175, L195, L260, L392, L533, L1012, L1705, L2172, L5364, L6141 등 | 정적 패턴 기준 `# 출력 예시`, `# 출력:`, `# STATUS:` 등 출력 주석 후보가 90건이다. 문서 서두 L6도 기대 출력 `text` 블록을 전제로 해 CLAUDE.md §4①과 충돌한다. | 각 출력 주석을 `검증 - 기대 출력:` 설명 + 실제 터미널 PNG로 교체한다. Codex 환경에서는 실측 불가하므로 메인 환경에서 실행 검증 필요. 서두의 `text 블록` 문구도 스크린샷 원칙으로 수정한다. |
| `05-supplement.md` | HIGH | 스크린샷부족 | 전역, 예: L13, L21, L98, L104, L137, L316, L633, L1336, L2374, L3058, L5054, L5217 등 | 정적 패턴 기준 출력 주석 후보가 231건이다. 문서가 스스로 "기대 출력(`text` 블록)"과 "`# 예상 출력:` 블록"을 사용한다고 설명해 현재 작성 표준과 맞지 않는다. | 우선 Part 1 검증 절과 Part 2 실전 예제의 출력 주석을 실제 캡처 이미지로 치환한다. 대량 작업이므로 파일을 섹션별로 나누고, 재현 불가 항목은 정직하게 "참조"로 재라벨링한다. |
| `04-tart-infra-practice.md` | HIGH | 실습재현불가 | L173-L191, L377, L780-L849 및 다수 `--context=platform/dev/...` 명령 | 문서 전반은 `--context=platform`, `kubectl config use-context dev`가 동작한다고 전제한다. 그러나 CKA 대상 파일 안의 `daily/day19.md` L1111-L1129, `daily/day20.md` L965-L972는 이 저장소 kubeconfig 컨텍스트 이름이 모두 `kubernetes-admin@kubernetes`라 `platform/dev` context 방식이 그대로 동작하지 않는다고 설명한다. | 04 전체 실습 명령을 `kubectl --kubeconfig ~/sideproejct/IaC_apple_sillicon/kubeconfig/<cluster>.yaml ...` 형태로 표준화하거나, 파일 초입에 `kubectl config rename-context` 1회 설정 절을 넣고 이후 명령 전제를 통일한다. |
| `04-tart-infra-practice.md` | HIGH | 정확성오류 | L2088-L2344, L2611, L5591-L5593, L5820-L5829 | platform 클러스터에서 node label/taint/apply/delete/static pod delete/drain/uncordon을 수행한다. 프로젝트 기준상 platform/prod는 상주 서비스가 있어 파괴 실습 금지 또는 읽기 위주인데, 문서가 이를 실습 대상으로 사용한다. | 변경·파괴 실습은 dev/staging으로 옮긴다. platform/prod 예시는 `get/describe/logs` 같은 읽기 전용으로 제한하고, 시험형 context 이름이 필요하면 "시험장 가상 context"와 "로컬 재현 context"를 분리 표기한다. |
| `daily/day03.md` | HIGH | 정확성오류 | L761-L789, 문제 4 노드 drain | `prod-worker1`을 drain/uncordon하는 실습을 로컬 context처럼 제시한다. prod는 읽기 위주 클러스터이므로 학습자가 그대로 재현하면 정책 위반이 된다. | 문제 context를 staging/dev로 바꾸거나, "시험장 가상 context 예시이며 로컬에서는 staging-worker1로 치환" 안내와 대체 명령을 같은 블록에 넣는다. |
| `daily/day08.md` | HIGH | 정확성오류 | L678-L720, 문제 20 복합 Deployment 생성 | `prod` context에서 Deployment를 생성하고 삭제하는 풀이가 나온다. 로컬 tart 기준에서는 prod 변경을 자제해야 하므로 실습 재현 정책과 충돌한다. | 로컬 재현 명령은 dev/staging으로 치환한다. 시험형 문제는 `prod`를 유지하더라도 바로 아래에 `--kubeconfig kubeconfig/dev.yaml` 대체 실행 블록을 제공한다. |
| `01-concepts.md` | MED | 스크린샷부족 | 전역 `예시(참조)` 75건, 미캡처 L502, L1320, L2514, L2828 | 개념 설명은 깊지만 많은 검증 결과가 "일반 placeholder 클러스터 기준" 참조로 처리된다. 문서상 확인되지 않음 상태라 단독 실습 증거가 약하다. | CKA 핵심 빈출인 etcd 백업/복구, ResourceQuota 거부, kubelet NotReady, apiserver Static Pod 장애부터 실제 캡처를 추가한다. 참조로 유지할 항목은 "개념 예시"로 명확히 낮춰 표기한다. |
| `03-exam-questions.md` | MED | 스크린샷부족 | L440-L446, L501-L504, L577-L583, L640, L1249, L1524 | RBAC `auth can-i` 결과와 staticPodPath 등이 `# yes/no`, `# 출력:` 주석으로 남아 있고, Ingress 문제는 "실측 스크린샷 미캡처"라고 명시되어 있다. | 문제 풀이 검증마다 실제 캡처를 붙인다. Ingress는 controller 설치 전제/미설치 전제를 나눠 ADDRESS 비어 있음과 정상 라우팅 두 경우를 캡처한다. |
| `daily/day01.md` | MED | 스크린샷부족 | L441, L765, L828, L882, L925-L929 | Static Pod 경로, join command, apiserver 설정 결과가 출력 주석으로 남아 있다. Day 1은 이후 모든 실습의 기반이라 초반부터 §4① 예외가 보인다. | `staticPodPath`, `kubeadm join`, apiserver flag 조회를 각각 캡처로 교체하고, 토큰/해시는 마스킹하거나 환경별 상이 문구를 캡션에 둔다. |
| `daily/day02.md` | MED | 스크린샷부족 | L178-L181, L333, L405-L408 | Pod CIDR, etcd data-dir, control-plane 포트 확인 결과가 `# 기대:` 주석으로 남아 있다. | 세 검증 결과를 `images/day02-..png` 캡처로 교체한다. context 이름 문제도 함께 점검해 `--kubeconfig` 대체 명령을 병기한다. |
| `daily/day07.md` | MED | 스크린샷부족 | L363, L985 | rollout status 출력 예시가 주석으로 남아 있고, "Deployment 기본 전략" 실측이 `(미캡처)`이다. | `kubectl rollout status/history`, strategy jsonpath, ReplicaSet 목록을 한 묶음으로 캡처한다. fresh dev에 nginx가 없다면 준비 명령을 먼저 제공한다. |
| `daily/day11.md` | MED | 스크린샷부족 | L384-L391 | EndpointSlice 확인 실습이 `(미캡처 — 클러스터 기동 후 실측 예정)`으로 남아 있다. | cap 네임스페이스에서 Service를 만든 뒤 EndpointSlice 생성 결과를 캡처한다. 수동 Endpoints 예제와 EndpointSlice 차이를 한 화면에 비교하면 학습 효과가 좋다. |
| `daily/day14.md` | MED | 스크린샷부족 | L57, L106, L1385 | IngressClass/Ingress 조회, NetworkPolicy 목록, 차단/허용 검증이 모두 미캡처다. | Ingress controller 미설치/설치 환경을 구분해 캡처하고, NetworkPolicy는 `wget timeout`과 허용 성공을 별도 캡처로 넣는다. |
| `daily/day16.md` | MED | 스크린샷부족 | L263-L269, L770-L805, L1065-L1090, L1308, L1344 | PV/PVC 상태 전이가 `# STATUS:` 주석으로 남아 있고, ConfigMap 기반 앱 확인 캡처 2곳이 미캡처다. | Released→Available, Pending→Bound 전이와 ConfigMap 앱 확인을 실제 캡처로 바꾼다. storageClassName/claimRef 값도 캡션에 요약한다. |
| `daily/day17.md` | MED | 스크린샷부족 | L329-L354, L480-L507, L653-L655 | kubelet/systemctl, crictl, etcd health, ImagePullBackOff 증상 결과가 주석으로 남아 있다. 트러블슈팅 day는 증상 화면이 학습 핵심인데 문서상 증거가 부족하다. | 장애 생성 직후와 복구 후를 각각 캡처한다. `systemctl status kubelet`, `journalctl`, `crictl ps`, `etcdctl endpoint health`는 실제 실패/성공 화면을 쌍으로 제시한다. |
| `daily/day18.md` | MED | 스크린샷부족 | L165, L225, L249, L294-L324, L385, L511, L583, L639, L748-L786, L863-L895 | 12개 트러블슈팅 문제에 STATUS/READY/성공 결과가 주석으로 반복된다. 정적 검토 기준으로는 실행 결과가 문서상 확인되지 않음이다. | 각 문제의 "진단 명령 1개 + 복구 확인 1개"만 우선 캡처해도 충분하다. 모든 중간 출력 대신 핵심 증상/정상화 화면 중심으로 줄인다. |
| `daily/day20.md` | MED | 구조 | L1-L9, L713-L839 | Day 20은 바로 문제 15로 시작하고, `## 오늘의 학습 목표`, 시험 전 준비, 자가점검 `<details>` 구조가 약하다. 후반 자가 평가표는 있으나 일별 표준 양식과는 다르다. | Day 19와 같은 도입부를 추가한다: 목표 체크리스트, Part 1 연결, 시간 배분, 컨텍스트/kubeconfig 전제, 자가점검 `<details>` 요약. |
| `04-tart-infra-practice.md` | MED | 정확성오류 | L587, L616, L5774 | `etcdctl snapshot status ... --write-table` 옵션이 사용된다. 같은 CKA 자료의 다른 파일은 `--write-out=table`을 사용하므로 문서 내부 일관성 기준으로 오류 가능성이 높고 실행 검증 필요하다. | `--write-out=table` 또는 `-w table`로 통일하고 실제 `etcdctl snapshot status` 캡처로 검증한다. |
| `02-examples.md` | LOW | 스크린샷부족 | L1338-L1341 | Static Pod 매니페스트 경로 확인 결과가 `# 출력:` 주석으로 남아 있다. | 기존 static pod 캡처와 중복 가능하면 해당 이미지로 연결하거나, 짧은 실제 캡처를 추가한다. |
| `daily/day04.md`, `daily/day05.md`, `daily/day06.md` | LOW | 스크린샷부족 | day04 L341, day05 L225/L296, day06 L190 | 설명 성격의 주석과 출력 성격의 주석이 섞여 있다. 일부는 진짜 설명이지만 `ca.crt namespace token`, `결과:`는 출력으로 오해된다. | 설명 주석은 본문 문장으로 빼고, 실제 출력은 캡처로 분리한다. |
| `daily/day12.md`, `daily/day13.md`, `daily/day15.md`, `daily/day19.md` | LOW | 스크린샷부족 | day12 L305/L744, day13 L1161-L1167, day15 L1090-L1093, day19 L1055-L1077 | ENDPOINTS `<none>`, NetworkPolicy 차단/허용, StatefulSet PVC, ImagePullBackOff 복구 확인이 소규모 출력 주석으로 남아 있다. | 각 파일당 핵심 검증 1개씩만 캡처로 보강하면 충분하다. 이미 주변에 이미지가 있는 경우에는 해당 캡처와 연결해 중복을 줄인다. |
| `01-concepts.md` | LOW | 구조 | L1726 | Mermaid 그림 캡션이 `_그림. Ingress 트래픽 경로..._`로 번호가 빠져 있다. | `_그림 3. ..._` 이후 번호를 재정렬한다. 현재 L2361의 PV 라이프사이클 캡션 번호도 함께 조정한다. |

## 6. 우선순위 보완 목록

1. `04-tart-infra-practice.md`와 `05-supplement.md`의 출력 주석을 실제 터미널 스크린샷 또는 명확한 참조 노트로 전환한다. 이 두 파일이 §4① 위반의 대부분이다.
2. CKA 전체에서 컨텍스트 전제를 통일한다. 로컬 tart 재현은 `--kubeconfig kubeconfig/<cluster>.yaml`, 시험형 문제는 `kubectl config use-context <exam-ctx>`로 분리해야 한다.
3. platform/prod 변경 실습을 dev/staging으로 이동한다. 특히 `04-tart-infra-practice.md`의 platform label/taint/drain/delete 예제는 즉시 조정해야 한다.
4. 명시적 `(미캡처)` 12곳을 우선 캡처한다. Day 7, 11, 14, 16과 `03-exam-questions.md` Ingress가 학습 흐름상 효과가 크다.
5. 트러블슈팅 day(17~18)는 증상 화면과 복구 후 화면을 쌍으로 넣는다. 학부생은 정상/비정상 차이를 눈으로 보는 편이 가장 빠르다.
6. `04-tart-infra-practice.md`의 `--write-table` 같은 문서 내부 불일치 명령을 `--write-out=table`로 통일하고 실행 검증 필요 항목으로 재캡처한다.
7. 마지막으로 구조성 LOW를 정리한다. Day 20 도입부와 자가점검, `01-concepts.md` 그림 번호는 학습 흐름을 다듬는 작업이다.

## 7. 제한 사항

- Codex 환경에서는 클러스터, kubeconfig, tart VM, SSH, kubectl 실행, GUI 캡처가 불가능하다. 따라서 모든 명령 성공 여부와 스크린샷 실제 내용은 Codex 환경에서는 실측 불가이며 실행 검증 필요다.
- 이미지 파일의 존재 여부는 확인했지만, 각 PNG가 실제 터미널 캡처인지 합성/참조 이미지인지는 정적 검토만으로 판정하지 않았다.
- 공식 CKA 블루프린트 최신성은 외부 사이트로 대조하지 않았다. 본 검토는 저장소가 지정한 문서 기준과 교재 내부 일관성 기준이다.
- 출력 주석 후보 404건은 정적 패턴 기준이다. 그중 일부는 설명 주석일 수 있어, 상세 표에는 학습 재현에 영향을 주는 대표 root cause만 기록했다.

## 8. 최종 평가

CKA 자료는 개념 깊이, 문제 수, day 간 학습 흐름 면에서 이미 상당히 강하다. 특히 daily 후반부와 모의시험은 학부 3~4학년이 손으로 연습하기에 충분한 문제량과 해설을 제공한다.

다만 현재 상태 그대로는 "이 책만 읽고 재현한다"는 기준에서 조건부다. 가장 큰 이유는 `04-tart-infra-practice.md`와 `05-supplement.md`에 남은 대량 출력 주석, 로컬 kubeconfig context 전제의 불일치, platform/prod 변경 실습이다. 이 세 축을 먼저 정리하면 CKA 교재는 단독 합격권으로 올라갈 가능성이 높다.
