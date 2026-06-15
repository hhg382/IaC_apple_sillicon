# CKS Codex 정적 검토 피드백

> 검토일: 2026-06-15 · 검토자: Codex Worker CKS · 기준: `codex/02-authoring-standards.md`, `codex/03-review-checklist.md`, `k8scert/CLAUDE.md`

## 범위와 방법론

- 검토 범위는 tracked CKS teaching Markdown 19개 파일이다. `k8scert/CKS/README.md`와 모든 `FEEDBACK*.md`는 review target에서 제외했다.
- 관점은 컴퓨터공학 학부 3~4학년이 이 자료만 읽고 CKS 개념을 이해하고, 실습을 재현하고, 실기 시험을 통과할 수 있는지이다.
- 검토 방식은 정적 검토 기준이다. `kubectl`, `tart`, SSH, VM, 클러스터 접속, 스크린샷 캡처는 수행하지 않았다. 출력·이미지의 실제 내용은 Codex 환경에서는 실측 불가하므로, 문서상 확인 가능한 링크 존재·캡션·출력 표기 방식·선행 조건·흐름만 평가했다.
- 정확성 이슈 중 시험 버전과 admission webhook 순서처럼 시간에 따라 바뀌거나 공식 문서 확인이 필요한 항목은 공식 문서만 확인했다. 참고: Linux Foundation CKS 페이지(현재 exam based on Kubernetes v1.34, <https://training.linuxfoundation.org/certification/certified-kubernetes-security-specialist/>), Kubernetes Dynamic Admission Control(<https://kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/>), Kubernetes Admission Webhook Good Practices(<https://kubernetes.io/docs/concepts/cluster-administration/admission-webhooks-good-practices/#dont-rely-on-mutating-webhook-invocation-order>).

## 요약 지표

| 항목 | 결과 |
|:--|:--|
| 검토 파일 수 | 19개 |
| 총 라인 수 | 38,331라인 |
| 이미지 참조 | 237개, 깨진 이미지 링크 0개 |
| mermaid 블록 | 29개, 흑백 init 29개 |
| fenced code 무결성 | 홀수 fence 0개 |
| 금지 `text` fence | 0개 |
| 예상/기대 출력 뒤 빈 fence | 1개 (`daily/day14.md:349`) |
| 단독 학습 가능 추정 | O 7 / △ 9 / X 3 |
| 평균 가독성 | 3.7 / 5 |
| 평균 스토리라인 | 3.6 / 5 |
| 스크린샷 활용 | good 2 / partial 12 / mostly-reference 5 / none 0 |
| 상세 부족분 | 25건 (HIGH 14 / MED 10 / LOW 1) |

## 전체 파일 인벤토리

| 번호 | 파일 | 라인 | 이미지 | 검토 메모 |
|:--:|:--|--:|--:|:--|
| 1 | `01-concepts.md` | 2,223 | 18 | 전 도메인 개념 폭은 충분하나 거대한 참조서형 구조라 학습 경로 연결이 약하다. |
| 2 | `02-examples.md` | 2,772 | 21 | 실전 YAML·명령이 풍부하나 도구 설치/선행 리소스 전제가 흩어져 있다. |
| 3 | `03-exam-questions.md` | 3,824 | 32 | 40문제 구성은 유용하나 많은 검증이 `예시(참조)`라 시험형 재현성은 부분적이다. |
| 4 | `04-tart-infra-practice.md` | 4,323 | 34 | tart 기반 실습 폭은 넓지만 핵심 출력 상당수가 참조 라벨이다. |
| 5 | `05-supplement.md` | 5,813 | 47 | 심화 자료량은 충분하나 일부 이미지가 검증 대상과 맞지 않고 webhook 순서 설명에 정확성 위험이 있다. |
| 6 | `daily/day01.md` | 1,238 | 6 | Day 연결·스토리라인은 좋으나 후반 실습 출력이 주석 기대값으로 남아 있다. |
| 7 | `daily/day02.md` | 1,310 | 4 | 시험 패턴과 mermaid 구조는 좋으나 demo CNP 실측이 참조 상태다. |
| 8 | `daily/day03.md` | 956 | 6 | RBAC/SA 개념은 따라가기 쉽지만 실습 출력이 bash 주석으로 남아 있다. |
| 9 | `daily/day04.md` | 1,257 | 3 | Audit/upgrade 흐름은 설명되지만 복붙 가능한 버전 명령과 실측 증거가 약하다. |
| 10 | `daily/day05.md` | 1,308 | 9 | AppArmor/seccomp 실측은 강하나 일부 관리 명령 출력은 주석 텍스트다. |
| 11 | `daily/day06.md` | 1,296 | 4 | capabilities/syscall 설명은 좋으나 시험 버전 표기가 최신 공식 정보와 어긋난다. |
| 12 | `daily/day07.md` | 1,780 | 8 | PSA/Secret/gVisor/mTLS 범위는 적절하나 gVisor·mTLS 검증이 미캡처다. |
| 13 | `daily/day08.md` | 1,309 | 8 | 문제 풀이 양은 많지만 끊긴 링크와 미캡처가 많아 독립 재현성이 낮다. |
| 14 | `daily/day09.md` | 1,259 | 5 | supply chain 도입과 Trivy 실측은 좋으나 cosign 검증 출력이 주석형이다. |
| 15 | `daily/day10.md` | 1,186 | 3 | ImagePolicy/Dockerfile 정리는 유용하나 핵심 검증이 미캡처로 남았다. |
| 16 | `daily/day11.md` | 1,547 | 11 | Falco/Audit/Sysdig 폭은 좋으나 dry-run·Sysdig 검증 이미지가 대상과 불일치한다. |
| 17 | `daily/day12.md` | 1,094 | 2 | Runtime Security 후속 실습인데 platform/dev 전제가 충돌하고 출력 증거가 부족하다. |
| 18 | `daily/day13.md` | 1,986 | 4 | 모의시험 1과 치트시트는 유용하나 다수 문제 검증이 미실행/참조 상태다. |
| 19 | `daily/day14.md` | 1,850 | 12 | 모의시험 2 구성은 좋지만 빈 출력 fence, 미캡처, 잘못된 대체 이미지가 남아 있다. |

## 파일별 검토 표

| 파일 | 합격성 | 가독성 | 스토리 | 스샷 | H/M/L |
|:--|:--:|:--:|:--:|:--:|:--:|
| `01-concepts.md` | O | 4 | 4 | partial | 0/1/0 |
| `02-examples.md` | O | 4 | 4 | partial | 0/1/0 |
| `03-exam-questions.md` | △ | 4 | 4 | mostly-reference | 1/0/0 |
| `04-tart-infra-practice.md` | △ | 4 | 4 | mostly-reference | 1/0/1 |
| `05-supplement.md` | △ | 4 | 3 | partial | 2/0/0 |
| `daily/day01.md` | △ | 4 | 4 | partial | 0/1/0 |
| `daily/day02.md` | O | 4 | 4 | partial | 0/1/0 |
| `daily/day03.md` | △ | 3 | 4 | partial | 1/0/0 |
| `daily/day04.md` | O | 4 | 3 | partial | 0/1/0 |
| `daily/day05.md` | O | 4 | 4 | good | 1/0/0 |
| `daily/day06.md` | △ | 4 | 3 | partial | 0/1/0 |
| `daily/day07.md` | △ | 4 | 4 | partial | 1/0/0 |
| `daily/day08.md` | X | 3 | 3 | partial | 1/2/0 |
| `daily/day09.md` | O | 4 | 4 | good | 0/1/0 |
| `daily/day10.md` | △ | 3 | 3 | mostly-reference | 1/1/0 |
| `daily/day11.md` | △ | 4 | 4 | partial | 1/0/0 |
| `daily/day12.md` | X | 3 | 3 | mostly-reference | 2/1/0 |
| `daily/day13.md` | O | 4 | 3 | partial | 0/1/0 |
| `daily/day14.md` | X | 3 | 3 | mostly-reference | 2/1/0 |

합격성 표기: O = 해당 파일 목적 기준으로 대체로 단독 학습 가능, △ = 이해는 가능하나 실습 재현/증거 보강 필요, X = 현재 파일만으로는 핵심 실습 재현 또는 시험형 확인이 어렵다.

## 부족분 상세

| 파일 | 심각도 | 카테고리 | 위치 | 문제 | 고칠 방법(fix) |
|:--|:--:|:--|:--|:--|:--|
| `01-concepts.md` | MED | 맥락점프 | 전역, 특히 `## 1`~`## 6` 도메인 전환부 | 큰 개념 백과 형태라 각 도메인이 어떤 daily/day 실습과 연결되는지 문서상 확인되지 않음. 학부생은 "이 개념을 읽은 뒤 무엇을 실행해야 하는가"가 중간중간 끊긴다. | 각 대단원 끝에 "다음 실습 경로: daily/dayNN, 04 실습 N, 03 문제 N" 링크 2~3개를 붙여 개념→예제→실습→문제 흐름을 명시한다. |
| `02-examples.md` | MED | 실습재현불가 | `## 7`~`## 13` 도구 예제(Trivy, Falco, RuntimeClass, kube-bench, ImagePolicyWebhook) | 도구 설치 여부, 실행 노드, 선행 CRD/RuntimeClass/DaemonSet 전제가 절별로 흩어져 있다. 없는 환경에서 바로 복붙하면 실패할 가능성이 높다. | 파일 앞에 도구별 preflight 표(`which trivy`, `kubectl get ns gatekeeper-system`, `sudo crictl info | grep runsc`, `systemctl status falco`)와 실패 시 대체 경로를 둔다. 각 절 첫 명령 전에 해당 preflight를 다시 링크한다. |
| `03-exam-questions.md` | HIGH | 스크린샷부족 | 문제 1~40 검증 블록, 예: `:68`, `:517`, `:2452`, `:3781` | 시험 문제 풀이의 다수 검증이 실제 캡처가 아니라 `예시(참조)`로 대체되어 있다. 정적 검토 기준상 문제 해결 여부가 문서상 확인되지 않으며, 학습자는 채점 가능한 최종 상태를 눈으로 확인하기 어렵다. | 문제별 검증 명령을 dev/staging에서 실행해 실제 터미널 캡처를 삽입한다. 환경 의존성이 큰 문제는 "재현 가능 캡처"와 "환경별 차이 해석"을 분리하고, 참조 예시는 보조 설명으로 내린다. |
| `04-tart-infra-practice.md` | HIGH | 스크린샷부족 | 환경 검증 `:57`~`:68`, Cilium/hostNetwork 등 다수 검증 예: `:90`~`:170`, `:1757` | tart 실습 가이드인데 핵심 상태 확인 출력 상당수가 `예시(참조)`다. 실제 클러스터 상태가 문서상 확인되지 않아 실습재현 가능성을 보장하기 어렵다. | 환경 접근 확인, demo Pod, CNP 목록, hostNetwork/hostPID, kube-bench, PSA, Gatekeeper, Falco 등 반복 실습의 첫 검증마다 실제 캡처를 추가한다. 동일 출력 재사용 시 "동일 캡처 재사용"이라고 명시한다. |
| `04-tart-infra-practice.md` | LOW | 구조 | `:110`~`:115` eBPF 흐름 등 코드블록 흐름도 | 개념 흐름을 빈 code block/ASCII 흐름으로 표현한다. CLAUDE.md 기준은 개념·아키텍처 그림을 흑백 mermaid로 작성하는 것이다. | 패킷 처리 흐름, Secret 암호화 흐름 등 반복 설명되는 흐름도를 mermaid + 흑백 init + 캡션 형식으로 바꾼다. |
| `05-supplement.md` | HIGH | 스크린샷부족 | `:499`~`:505` ValidatingWebhookConfiguration 검증 | `kubectl get validatingwebhookconfigurations` 목록 검증 위치에 Gatekeeper 거부 화면을 사용한다고 문서가 직접 경고한다. 이미지 링크는 깨지지 않았지만 검증 대상과 증거가 다르다. | `kubectl get validatingwebhookconfigurations`와 `kubectl describe validatingwebhookconfiguration ...` 실제 캡처를 별도 파일로 추가하고, Gatekeeper deny 이미지는 webhook 동작 예시 절로 이동한다. |
| `05-supplement.md` | HIGH | 정확성오류 | `:431`~`:434` admission webhook 실행 순서 설명 | "webhooks 배열 선언 순서 → 이름 알파벳순 보조 정렬"을 사실처럼 설명한다. Kubernetes 공식 문서는 mutating webhook 호출 순서에 의존하지 말라고 하며, re-invocation 시 재정렬될 수 있다고 설명한다. 시험/운영 판단을 잘못 유도할 수 있다. | "Mutating이 Validating보다 먼저 실행된다"만 확정으로 남기고, 같은 종류의 mutating webhook 간 순서는 보장하지 않는다고 수정한다. idempotent 설계, validating webhook으로 최종 상태 검증, reinvocationPolicy 주의사항을 보강한다. |
| `daily/day01.md` | MED | 스크린샷부족 | `:1021`~`:1053`, `:1100`~`:1155` | 바이너리 버전·CiliumNetworkPolicy·mTLS 확인 출력이 bash 주석의 `# 출력 예`, `# 예상 출력`으로 남아 있다. 일부 checksum 이미지는 있으나 후반 실습은 실제 결과 확인이 부족하다. | `kubelet --version`, `kubectl get ciliumnetworkpolicy`, PeerAuthentication/sidecar 확인을 각각 실제 캡처로 전환한다. Istio 미설치 시에는 별도 "미설치 확인 캡처"를 넣어 조건을 분명히 한다. |
| `daily/day02.md` | MED | 스크린샷부족 | `:1236`~`:1272` tart-infra 실습 1~2 | `kubectl get ciliumnetworkpolicies -n demo`와 L7 200/BLOCKED 검증이 "현재 dev에는 데모 스택이 없어 미실측"으로 남아 있다. Day 2의 핵심 NetworkPolicy 실습 결과가 문서상 확인되지 않음. | demo stack 선행 적용 명령과 정리 명령을 바로 앞에 배치하고, CNP 목록과 허용/차단 HTTP 결과를 dev 실측 캡처로 교체한다. 데모 스택이 없을 때는 "apply 후 캡처" 경로를 기본으로 둔다. |
| `daily/day03.md` | HIGH | 스크린샷부족 | `:829`~`:865` ServiceAccount/RBAC 실습 | `# 예상 출력`, `# 기본 배포 예상 출력`, `ca.crt namespace token`, `ls: ... No such file`이 bash 주석으로 남아 있다. CLAUDE.md §4①의 출력 표기 금지에 해당한다. | 기본 SA 토큰 마운트 상태, `automountServiceAccountToken:false` 적용 후 상태, cluster-admin 바인딩 조회, `auth can-i --list`를 각각 실제 터미널 캡처로 전환한다. |
| `daily/day04.md` | MED | 실습재현불가 | `:397`~`:436`, `:1046`~`:1066` kubeadm upgrade 명령 | 본문이 placeholder라고 설명하긴 하나, 실행용 bash block 안에 `apt-get install -y kubeadm=1.31.x-*`, `kubeadm upgrade apply v1.31.x`가 그대로 있다. 초심자는 복사 실행 시 패키지를 찾지 못한다. | 먼저 `apt-cache madison kubeadm | head`로 실제 버전을 선택하는 명령을 필수 단계로 만들고, bash block에는 실제 예시(`1.31.14-1.1` 등)와 `<TARGET_VERSION>` 템플릿을 분리해 표기한다. |
| `daily/day05.md` | HIGH | 스크린샷부족 | `:321`~`:329`, `:1187`~`:1199` | `aa-status` 출력과 SecurityContext 검증 결과가 `# 출력`, `# 예상 출력` 주석으로 남아 있다. 파일 앞쪽의 AppArmor/seccomp 캡처 품질은 좋지만 후반 반복 실습은 같은 기준을 충족하지 못한다. | `aa-status`, `/etc` 쓰기 거부, `id`, `ping` 실패 결과를 캡처로 바꾸고, 이미 존재하는 day05 이미지와 중복되면 기존 캡처를 정확한 위치에 재사용한다. |
| `daily/day06.md` | MED | 정확성오류 | `:172` | "현재(2025~2026 기준) CKS 시험은 K8s 1.31 이상"이라고 쓰여 있다. 검토일 기준 Linux Foundation 공식 CKS 페이지는 exam based on Kubernetes v1.34라고 안내한다. | 문장을 "검토일 기준 공식 페이지는 v1.34이며, 시험 환경은 릴리스 후 4~8주 내 최신 minor에 맞춰진다. 시험 시작 시 `kubectl version`으로 실제 minor를 확인한다"로 갱신한다. |
| `daily/day07.md` | HIGH | 스크린샷부족 | `:493`, `:1308`, `:1491`~`:1516` | fsGroup, runsc handler, Istio PeerAuthentication/STRICT mTLS 검증이 `(미캡처)` 또는 placeholder 이미지로 남아 있다. 특히 `cks-istio-sidecar.png`가 세 개의 서로 다른 mTLS 결과를 대신한다. | fsGroup stat, `crictl info | grep -A 5 runsc`, `kubectl get peerauthentication -A`, sidecar 없는 접근 실패, sidecar 있는 접근 성공을 각각 분리 캡처한다. Istio 미설치 환경이면 설치/미설치 판정 캡처와 대체 실습을 제공한다. |
| `daily/day08.md` | HIGH | 스크린샷부족 | `:392`, `:480`, `:561`, `:625`, `:676`, `:772`, `:898` | RuntimeClass, Gatekeeper, PSA warn, Encryption at Rest, debug Pod, Istio 검증이 반복적으로 `(미캡처)`이다. Day 8은 실전 문제 풀이 문서라 검증 누락이 곧 시험형 재현성 저하로 이어진다. | 문제별로 "선행 조건 캡처 → 적용 명령 → 거부/성공 캡처 → 정리" 형식의 최소 캡처 세트를 넣는다. 미설치 도구는 `kubectl get ns`/`crictl info` 등 미설치 증거를 먼저 캡처한다. |
| `daily/day08.md` | MED | 구조 | `:7` | Day 7 링크가 `[Day 7 참조: ../day07.md](../day07.md)`로 되어 있어 실제 경로 `daily/day07.md`를 벗어난다. 내부 링크가 깨져 흐름 연결이 끊긴다. | 링크를 `[Day 7 참조: day07.md](day07.md)`로 수정한다. 다른 daily 간 상대 링크도 같은 방식으로 정적 점검한다. |
| `daily/day09.md` | MED | 스크린샷부족 | `:1133`~`:1158` Cosign 검증 | `# 출력: Verified OK`, `# 출력: Verification Failure`, 서명 저장 태그 등 핵심 검증 결과가 주석 텍스트로 남아 있다. 공급망 보안 도메인에서 서명 검증 결과는 시험 핵심 증거다. | key 생성, sign, verify 성공, verify 실패를 실제 캡처로 분리한다. 레지스트리/키리스 환경 차이는 "환경별 값 상이" 해석으로 처리한다. |
| `daily/day10.md` | HIGH | 스크린샷부족 | `:641`, `:685`, `:719` | kubesec 수정 후 점수, demo 이미지 태그/취약점 조회, apiserver admission plugin 확인이 `(미캡처)`로 남아 있다. 문제 풀이 후 "정상 상태" 증거가 문서상 확인되지 않는다. | 수정 전/후 kubesec 점수 비교, `kubectl get pods -n demo` 이미지 조회, `kube-apiserver ... -o yaml | grep -- --enable-admission-plugins` 결과를 실제 캡처로 추가한다. |
| `daily/day11.md` | HIGH | 스크린샷부족 | `:634`~`:653`, `:965`~`:974` | Falco `--dry-run` 정상/오류 출력과 Sysdig 프로세스/파일 접근 검증 위치에 동일한 Falco 런타임 경보 이미지가 들어가 있다. 문서가 스스로 "재캡처 전 예시"라고 밝히므로 실측 증거로 볼 수 없다. | `falco --dry-run` 성공, 문법 오류 실패, `sysdig -r /tmp/capture.scap ...` 두 검증을 각각 실제 터미널 캡처로 교체한다. Falco alert 이미지는 런타임 경보 절에만 남긴다. |
| `daily/day12.md` | HIGH | 실습재현불가 | `:27` 실습 전제 | platform에는 Falco/Audit Log가 있어 관찰 가능하다고 하면서 platform/prod는 읽기 위주라고 적고, 이후 문제는 `sudo systemctl restart falco`, 룰 추가, 인시던트 격리/삭제를 요구한다. 어느 클러스터에서 안전하게 재현해야 하는지 충돌한다. | "platform은 읽기 전용 관찰 캡처만, 룰 수정/Pod 격리/삭제는 dev 또는 staging에 Falco를 설치한 뒤 수행"으로 흐름을 분리한다. dev/staging Falco 설치 선행 절과 platform 관찰 절을 별도 섹션으로 나눈다. |
| `daily/day12.md` | HIGH | 스크린샷부족 | `:153`~`:232`, `:345`~`:455` | Falco 경보, audit jq 결과, 패키지 매니저/바이너리 쓰기 탐지 등이 `# 기대 출력` 주석이나 `(미캡처)`로 남아 있다. 런타임 보안 일차인데 실제 탐지 증거가 거의 없다. | 각 문제에 트리거 명령과 `journalctl`/audit 결과 캡처를 붙인다. Falco 미설치 노드는 미설치 확인 캡처를 넣고, 설치된 dev/staging 노드에서 별도 재현 캡처를 기본 증거로 삼는다. |
| `daily/day13.md` | MED | 스크린샷부족 | `:335`, `:1293`~`:1700` | 모의시험 검증 일부가 `(미캡처/미실행)` 또는 환경 의존 예시로 남아 있다. 모의시험 문서에서는 시간 내 최종 확인 방법이 핵심인데 증거가 부족하다. | 문제별 최종 검증 캡처를 최소 1개씩 추가한다. 노드 파괴 작업은 "실행 검증 필요"로 분리하되, 안전한 dev/staging 재현 캡처 또는 실패/미설치 캡처를 제공한다. |
| `daily/day14.md` | HIGH | 스크린샷부족 | `:349`, `:248`, `:559`, `:927` | ImagePolicyWebhook 서비스 조회 결과가 빈 fence 출력블록으로 남아 있고, Trivy/다이제스트/audit jq 결과가 `(미캡처)`다. 정적 점검상 예상 출력 뒤 빈 fence 1건도 이 파일에서 확인된다. | `kubectl get svc -A | grep -i image-policy` 결과를 실제 캡처로 교체하거나 미구성 캡처(`No resources found`)를 넣는다. Trivy exit code, digest 조회, jq 필터 결과도 문제별 캡처로 바꾼다. |
| `daily/day14.md` | HIGH | 스크린샷부족 | `:1648`~`:1655` | Falco dry-run 정상/오류 검증에 런타임 경보 이미지(`cks-falco-alert.png`)를 재사용하고, 본문이 "교체 필요"라고 명시한다. | `sudo falco --dry-run ...` 성공 출력과 문법 오류 출력 두 캡처를 별도로 추가한다. 이미지 alt/caption도 dry-run 결과로 바꾼다. |
| `daily/day08.md`, `daily/day10.md`, `daily/day12.md`, `daily/day14.md` | MED | 구조 | daily 후반부 공통 | required daily 양식의 `직접 해보기`, `자가점검`, `시험 팁`, `더 읽을거리`가 일부 파일에서 없거나 다른 이름으로 흩어져 있다. 문서상 확인되지 않는 항목이 있어 학부생이 하루 학습 완료 기준을 잡기 어렵다. | 각 파일 끝에 동일한 closing block을 둔다: `직접 해보기(시간 제한)`, `자가점검(<details>)`, `시험 팁`, `더 읽을거리`, `내일/이전 연결`. 기존 실전 문제/복습 맵은 이 구조 아래로 재배치한다. |

## 우선순위 보완 목록

1. **HIGH 스크린샷 갭 먼저 처리**: `daily/day14.md`, `daily/day12.md`, `daily/day11.md`, `daily/day07.md`, `03-exam-questions.md`, `04-tart-infra-practice.md` 순서로 실제 캡처를 교체한다. 특히 "이미지는 있지만 다른 검증 화면"인 경우는 학습자를 오도하므로 우선순위가 높다.
2. **안전한 클러스터 전제 분리**: Day 12의 platform 관찰 vs dev/staging 파괴 실습을 분리한다. Falco/Audit 실습은 설치된 dev/staging 재현 경로를 기본으로 두고 platform은 읽기 전용 캡처만 허용한다.
3. **정확성 수정**: `05-supplement.md` admission webhook 순서 설명과 `daily/day06.md` CKS 시험 버전 문구를 공식 문서 기준으로 갱신한다.
4. **모의시험 검증 강화**: `03-exam-questions.md`, `daily/day13.md`, `daily/day14.md`는 문제별 최종 상태 확인 캡처를 최소 1개씩 붙인다. 시험형 파일은 정답 YAML보다 "검증으로 채점 가능함"이 더 중요하다.
5. **daily 구조 통일**: 후반 daily의 closing block을 통일해 학습 목표→실전→검증→자가점검→시험 팁 흐름을 고정한다.
6. **정적 링크 점검 자동화**: 이미지 링크뿐 아니라 일반 Markdown 상대 링크도 점검한다. 이번 검토에서는 `daily/day08.md:7`의 `../day07.md`가 깨져 있었다.

## 제한 사항

- Codex 환경에서는 클러스터, kubeconfig, tart VM, SSH, GUI 캡처가 없어 실행 검증 필요 항목을 실측할 수 없다.
- 이미지 파일의 픽셀 내용이 실제 터미널 캡처인지 여부는 Codex 환경에서는 실측 불가다. 이번 평가는 캡션·주변 문맥·파일 존재 여부 기준이다.
- 문서의 명령이 실제 클러스터에서 성공하는지, 도구 버전별 출력이 맞는지는 검증하지 않았다.
- 외부 확인은 정확성오류 후보 2건에 한정했다. 그 외 항목은 저장소 문서 자체의 정적 검토 기준으로 판단했다.

## 최종 평가

CKS 자료는 범위와 설명량이 충분하고, 주요 도메인(NetworkPolicy, RBAC, AppArmor/seccomp, PSA, Secret 암호화, supply chain, Falco/Audit)을 대부분 다룬다. 학부 3~4학년 독자가 개념을 이해하는 데 필요한 직관·정의·메커니즘도 상당히 보강되어 있다.

다만 현 상태는 "개념 학습서"로는 강하지만 "이 자료만 보고 실습을 재현하고 CKS를 통과하는 교재"로는 아직 부분 통과다. 가장 큰 차단 요인은 실제 검증 스크린샷 부족, 잘못된 대체 이미지, `(미캡처)` 잔존, 그리고 일부 실습 클러스터 전제 충돌이다. 위 HIGH 항목을 우선 보완하면 CKS daily 후반부와 모의시험 파일의 신뢰도가 크게 올라갈 것이다.
