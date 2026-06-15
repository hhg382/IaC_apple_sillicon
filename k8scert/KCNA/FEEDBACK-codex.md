# KCNA Codex 정적 검토 피드백

> 검토일: 2026-06-15 · 검토자: Worker KCNA(Codex) · 기준: `codex/02-authoring-standards.md`, `codex/03-review-checklist.md`, `k8scert/CLAUDE.md`

## Scope / Methodology

- **검토 범위**: `k8scert/KCNA/01-concepts.md`부터 `05-supplement.md`, `k8scert/KCNA/daily/day01.md`부터 `day10.md`까지 총 15개 tracked teaching Markdown 파일이다. `README.md`, `FEEDBACK*.md`, 이미지 파일은 리뷰 대상에서 제외했다.
- **검토 관점**: 컴퓨터공학 3~4학년 학부생이 이 자료만 읽고 KCNA 개념을 이해하고, 문서의 실습을 재현하고, 객관식 시험에 합격할 수 있는지를 정적 검토 기준으로 평가했다.
- **검토 방법**: 필수 지시 문서를 지정 순서대로 읽은 뒤, `git ls-files`, `wc -l`, 정적 Markdown 파서, `rg`, 수동 line-range 확인으로 파일 구조·출력 형식·이미지 링크·CNCF 상태 서술·실습 리소스 이름을 점검했다.
- **실행 제한**: `kubectl`, `tart`, SSH, VM, 클러스터 접근, GUI 캡처는 수행하지 않았다. 명령 결과와 이미지 내용의 진위는 Codex 환경에서는 실측 불가이며, 이 리뷰는 문서상 확인된 내용만 근거로 한다.
- **외부 사실 확인**: KCNA 시험에 직접 영향을 주는 CNCF 프로젝트 성숙도 오류 판정에 한해 공식 CNCF 프로젝트 페이지를 확인했다. 확인 기준: Kyverno 공식 페이지(`https://www.cncf.io/projects/kyverno/`), OpenTelemetry 공식 페이지(`https://www.cncf.io/projects/opentelemetry/`), CRI-O 공식 페이지(`https://www.cncf.io/projects/cri-o/`).

## Summary Metrics

| 항목 | 결과 |
|:--|:--|
| 검토 대상 파일 | 15개 / 15개 |
| 검토 대상 총 라인 | 23,651 lines |
| 단독 학습 통과 추정 | O 8 / 조건부 6 / X 1 |
| 평균 가독성 | 3.8 / 5 |
| 평균 스토리라인 | 3.8 / 5 |
| 스크린샷 활용 | good 0 / partial 7 / mostly-reference 5 / none 3 |
| 이미지 링크 | 50개 참조, 깨진 링크 0 |
| Markdown 기계 점검 | 홀수 펜스 0, `text` 펜스 0, 깨진 이미지 0, 기대 출력 뒤 빈펜스 0 |
| 인라인 출력 후보 | 13건 문서상 확인됨 |
| 상세 부족분 행 | 18건: HIGH 10 / MED 6 / LOW 2 |

## Complete File Inventory

| # | 파일 | tracked | 라인 | 이미지 | 스크린샷 활용 | 리뷰 대상 |
|:--:|:--|:--:|--:|--:|:--|:--:|
| 1 | `k8scert/KCNA/01-concepts.md` | yes | 1,943 | 6 | mostly-reference | yes |
| 2 | `k8scert/KCNA/02-examples.md` | yes | 2,514 | 2 | mostly-reference | yes |
| 3 | `k8scert/KCNA/03-exam-questions.md` | yes | 2,061 | 3 | mostly-reference | yes |
| 4 | `k8scert/KCNA/04-tart-infra-practice.md` | yes | 4,738 | 15 | mostly-reference | yes |
| 5 | `k8scert/KCNA/05-supplement.md` | yes | 2,465 | 1 | mostly-reference | yes |
| 6 | `k8scert/KCNA/daily/day01.md` | yes | 1,314 | 3 | partial | yes |
| 7 | `k8scert/KCNA/daily/day02.md` | yes | 856 | 4 | partial | yes |
| 8 | `k8scert/KCNA/daily/day03.md` | yes | 1,150 | 4 | partial | yes |
| 9 | `k8scert/KCNA/daily/day04.md` | yes | 1,106 | 2 | partial | yes |
| 10 | `k8scert/KCNA/daily/day05.md` | yes | 702 | 4 | partial | yes |
| 11 | `k8scert/KCNA/daily/day06.md` | yes | 912 | 3 | partial | yes |
| 12 | `k8scert/KCNA/daily/day07.md` | yes | 939 | 3 | partial | yes |
| 13 | `k8scert/KCNA/daily/day08.md` | yes | 993 | 0 | none | yes |
| 14 | `k8scert/KCNA/daily/day09.md` | yes | 1,328 | 0 | none | yes |
| 15 | `k8scert/KCNA/daily/day10.md` | yes | 630 | 0 | none | yes |
| - | `k8scert/KCNA/README.md` | yes | - | - | - | no |
| - | `k8scert/KCNA/FEEDBACK-*.md` | yes | - | - | - | no |

## File-by-file Review Table

| 파일 | 합격 | 가독성 | 스토리 | 스샷 | H/M/L | 핵심 판단 |
|:--|:--:|:--:|:--:|:--|:--:|:--|
| `01-concepts.md` | O | 4 | 4 | mostly-reference | 1/1/0 | 개념 폭과 설명 깊이는 좋지만 출력 근거가 대부분 참조문이다. |
| `02-examples.md` | O | 4 | 3 | mostly-reference | 1/1/0 | 예제 양은 충분하나 `검증` 결과가 실제 캡처보다 참조 텍스트에 치우친다. |
| `03-exam-questions.md` | O | 4 | 4 | mostly-reference | 2/0/1 | 40문항 구성은 유용하나 CNCF 상태 연도와 검증 캡처가 약점이다. |
| `04-tart-infra-practice.md` | X | 3 | 4 | mostly-reference | 2/1/1 | 핵심 실습 spine이지만 kube-proxy/Cilium 불일치와 대량 캡처 부족이 재현성을 막는다. |
| `05-supplement.md` | O | 4 | 4 | mostly-reference | 2/1/1 | 보충 개념과 문제는 풍부하나 성숙도 상태·캡처·ASCII 도식 보강이 필요하다. |
| `daily/day01.md` | O | 5 | 5 | partial | 0/1/0 | Day 흐름과 학부생 가독성이 좋다. 일부 인라인 출력 후보만 남았다. |
| `daily/day02.md` | O | 4 | 4 | partial | 0/1/0 | Pod 생성 흐름·Static Pod 설명은 좋으나 초반 출력 주석과 daily 양식 일부가 약하다. |
| `daily/day03.md` | 조건부 | 4 | 4 | partial | 1/1/0 | 워크로드 설명은 좋지만 demo 리소스 이름이 `nginx-web`과 섞여 실습 실패 가능성이 있다. |
| `daily/day04.md` | 조건부 | 4 | 4 | partial | 1/0/0 | RBAC 생성·검증 구간이 캡처 대신 인라인 기대 출력으로 남아 있다. |
| `daily/day05.md` | 조건부 | 4 | 3 | partial | 1/2/0 | 컨테이너 개념은 좋으나 demo 네임스페이스 생성·라벨 셀렉터가 재현성을 해친다. |
| `daily/day06.md` | 조건부 | 3 | 4 | partial | 1/2/0 | CNCF/아키텍처 흐름은 좋지만 OpenTelemetry 상태와 실습 출력 형식이 낡았다. |
| `daily/day07.md` | 조건부 | 3 | 4 | partial | 1/2/0 | 관측성 설명은 넓지만 OpenTelemetry 상태 오류와 미캡처가 시험 대비를 흔든다. |
| `daily/day08.md` | 조건부 | 3 | 4 | none | 2/2/0 | Delivery 도메인 설명은 있으나 이미지 0개, 미캡처 다수, 리소스 이름 불일치가 크다. |
| `daily/day09.md` | O | 4 | 3 | none | 1/1/0 | 50문항 모의시험은 강점이나 종합 실습 캡처와 OTel 상태가 남았다. |
| `daily/day10.md` | 조건부 | 4 | 3 | none | 1/2/0 | 최종 암기 카드로 좋지만 CNCF 마스터 리스트가 최신 공식 상태와 어긋난다. |

## Detailed Deficiencies

| 파일 | 심각도 | 카테고리 | 위치 | 문제 | 고칠 방법(fix) |
|:--|:--:|:--|:--|:--|:--|
| `04-tart-infra-practice.md` | HIGH | 정확성오류 | lines 646-666, Lab 1.2 kube-proxy 확인 | dev 클러스터에서 kube-proxy DaemonSet/ConfigMap을 조회하도록 안내한다. 그러나 같은 KCNA 자료의 `01-concepts.md` lines 230-233 및 repository 맥락은 Cilium kube-proxy replacement를 전제로 하므로, 문서상 확인된 실습 대상과 맞지 않는다. 학생은 `No resources found`를 정상/비정상 중 무엇으로 해석해야 하는지 막힌다. | tart-infra 경로는 `kubectl --context=dev get pods -n kube-system -l k8s-app=cilium`, `cilium status`, Cilium ConfigMap/DaemonSet 확인으로 바꾼다. kube-proxy는 "일반 kubeadm 클러스터 참고" 절로 분리하고 실제 dev 캡처는 Cilium 기준으로 재촬영한다. |
| `03-exam-questions.md`, `05-supplement.md`, `daily/day06.md`, `daily/day07.md`, `daily/day09.md`, `daily/day10.md` | HIGH | 정확성오류 | `03` lines 1740, 1809, 1827; `05` lines 1776, 2362-2366, 2400-2402; `day06` lines 93-100; `day07` lines 460-462, 827, 839; `day09` line 1275; `day10` lines 158, 175-186 | CNCF 성숙도 상태가 서로 충돌하고 일부 연도가 틀렸다. 문서 일부는 OpenTelemetry를 인큐베이팅이라고 하고, 일부는 2023/2024년에 졸업했다고 한다. 공식 CNCF 기준으로 OpenTelemetry는 2026-05-11 Graduated, Kyverno는 2026-03-16 Graduated이다. KCNA는 CNCF 생태계 암기가 직접 출제되므로 시험 오답으로 이어질 수 있다. | `k8scert/KCNA` 전체에 "CNCF 상태 기준일: 2026-06-15"를 명시하고 OpenTelemetry/Kyverno/CRI-O 등 상태·연도 표를 한 번에 갱신한다. 응시 직전 `cncf.io/projects` 확인 안내는 유지하되, 문제 정답과 암기 카드가 같은 기준일을 사용하게 한다. |
| `01-concepts.md` | HIGH | 스크린샷부족 | lines 100-132, 221-231, 326-378, 547-607, 1897-1905 등 | `기대 출력:` 라벨이 46건이지만 이미지 참조는 6개뿐이다. 다수 검증 결과가 `예시(참조)` 한 줄로 대체되어 있으며, Kustomize 검증 명령(lines 1897-1905)은 기대 출력/캡처가 문서상 확인되지 않음. | 핵심 명령 묶음별로 실제 터미널 캡처를 추가한다. 캡처가 불가능한 개념성 항목은 `기대 출력` 대신 "참고 해석, 실행 검증 필요"로 재라벨링하고, §4① 출력 증거로 오해되지 않게 한다. |
| `02-examples.md` | HIGH | 스크린샷부족 | lines 117-132, 340-368, 1323-1352, 1952-1958, 2431-2441 등 | 예제 파일 전체에 `예시(참조)` 출력 62건이 있고 이미지 참조는 2개뿐이다. 학생은 YAML을 적용했을 때 정상 결과가 어떤 화면인지 대부분 문서상 확인할 수 없다. | Pod/Deployment/Service/ConfigMap/Secret/RBAC/Helm/디버깅 같은 대표 섹션부터 `검증 - 기대 출력:` + 실제 캡처를 붙인다. 나머지는 실측 전까지 "(참조 예시, 실행 검증 필요)"로 명확히 낮춘다. |
| `03-exam-questions.md` | HIGH | 스크린샷부족 | 문제 1-40의 `**검증:**` 블록 전반, 예: lines 32-50, 84-95, 640-654, 1961-1978, 2012-2029 | 40개 문제 대부분에 검증 명령이 있지만 실제 캡처는 3개뿐이고 나머지는 참조 문구다. 문제 풀이가 "실제 클러스터에서 이렇게 확인한다"는 증거를 주지 못한다. | 시험 문제는 객관식이므로 모든 문제에 캡처가 필요하지는 않다. 다만 실습형 검증이 붙은 문제는 도메인별 대표 1-2개씩 실제 캡처를 넣고, 미설치 도구(Harbor 등)는 "개념 확인 전용, 이 환경에서는 실행 검증 필요"로 분리한다. |
| `04-tart-infra-practice.md` | HIGH | 스크린샷부족 | 파일 전반, 특히 lines 640-721, 826-910, 1361-1431, 1700-1996, 3673-3753, 4210-4723 | KCNA 실습 spine인데 `검증 - 기대 출력` 후보가 282건, 이미지 참조는 15건이다. `(미캡처)`도 lines 703, 3719에 남아 있어 핵심 실습을 보고 따라 하기 어렵다. | Lab별 우선순위를 정해 아키텍처/워크로드/네트워킹/Delivery의 첫 검증 명령부터 실제 캡처를 추가한다. 캡처가 과도하게 많으면 한 Lab당 대표 캡처 1개와 후속 명령 해석 표로 줄이되, "실측"과 "참조"를 엄격히 분리한다. |
| `05-supplement.md` | HIGH | 스크린샷부족 | lines 133-203, 346-458, 618-660, 889-963, 1050-1124 | 보충 실습과 YAML 예제가 많지만 이미지 참조는 1개뿐이다. line 842는 "실제 터미널 스크린샷으로 교체 예정"이라고 직접 밝히고 있어 현재 상태가 문서상 미완성이다. | PDB, CRD, Admission, labels, Deployment 섹션의 대표 검증을 실제 캡처로 교체한다. CRD/Admission처럼 환경 의존도가 큰 항목은 `실행 검증 필요`와 선행 리소스 생성 절차를 함께 둔다. |
| `daily/day08.md` | HIGH | 스크린샷부족 | lines 755-778, 782-827 | Day 8은 이미지가 0개이고 ArgoCD/Helm/Jenkins/Deployment 전략 확인이 모두 `(미캡처)` 또는 `# 예상 출력` 주석으로 남아 있다. Application Delivery 8% 도메인의 실제 확인 경로가 약하다. | platform ArgoCD Pods, Application CRD, dev Helm release, Jenkins Pod, Deployment strategy 각각 최소 1장씩 실제 캡처를 추가한다. 빈 Application 목록도 정상 상태라면 실제 캡처로 남긴다. |
| `daily/day04.md` | HIGH | 스크린샷부족 | lines 1055-1081 | RBAC 실습에서 `kubectl auth can-i` 결과를 `# 기대 출력: yes/no` 인라인 주석으로 제공하고, line 1081에 미캡처 예정이라고 둔다. 권한 검증은 RBAC 이해의 핵심이라 이미지 증거가 필요하다. | Role/RoleBinding 생성 후 `kubectl auth can-i get pods --as=dev-user`와 `create deployments` 결과를 하나의 실제 터미널 캡처로 교체한다. |
| `daily/day03.md`, `daily/day05.md`, `daily/day08.md` | HIGH | 실습재현불가 | `day03` lines 882-917, 1028-1044; `day05` lines 582-604; `day08` lines 815-817, 851-868 | demo manifest와 `04-tart-infra-practice.md`는 `nginx-web`/`app=nginx-web`을 기준으로 한다. 그러나 daily 일부 실습은 `deployment nginx`, `app=nginx`, `kubectl create deployment nginx`를 섞어 사용한다. 또한 `day05`는 `kubectl run nginx` 후 `app=nginx` 셀렉터를 사용해 라벨이 맞지 않을 수 있다. | 기존 demo 스택을 전제로 하는 실습은 모두 `nginx-web`/`app=nginx-web`으로 통일한다. 별도 `nginx`를 만들려면 실습 시작에 `kubectl create deployment nginx ...`와 라벨 확인을 먼저 넣고, 정리 명령까지 제공한다. `kubectl create namespace demo`는 `kubectl get ns demo || kubectl create ns demo`로 멱등화한다. |
| `daily/day01.md`, `daily/day02.md`, `daily/day03.md`, `daily/day05.md`, `daily/day06.md`, `daily/day09.md` | MED | 스크린샷부족 | `day01` line 1114; `day02` lines 173-177; `day03` lines 764-767, 935-937; `day05` lines 627-630; `day06` lines 809-811; `day09` lines 1237-1243 | 인라인 `# 예상 출력`, `# 결과` 주석이 남아 있다. 일부는 YAML 설명이지만, 명령 실행 결과처럼 보이는 부분은 §4① 기준상 실제 캡처 또는 정직한 참조 노트가 필요하다. | 실행 결과인 경우 실제 캡처로 바꾸고, 단순 설명 예시는 `예시 구조:` 또는 표로 바꾼다. 정적 검토 기준으로는 어떤 항목이 실측인지 문서상 구분되게 해야 한다. |
| `daily/day07.md` | MED | 스크린샷부족 | lines 506, 523, 671, 700, 872, 910 | Jaeger/OTel/PromQL/AlertManager 관련 실습에 `(미설치, 미캡처)`와 참조 문구가 남아 있다. 일부는 platform 미설치 상태를 정직하게 밝히지만, Day 7의 관측성 검증 흐름이 중간에 끊긴다. | 미설치 항목은 "미설치 확인 캡처" 또는 `No resources found` 캡처를 넣고, 설치형 참고 실습은 dev에서만 수행한다는 안전선을 명확히 둔다. |
| `daily/day10.md` | MED | 스크린샷부족 | lines 467-513 | "실측 검증"이라는 표현이 있으나 실제 캡처 없이 시나리오 목록 안에 명령만 제시된다. 최종 복습 파일이라도 실측 검증이라고 명명한 항목은 증거 형식과 맞아야 한다. | 이 절을 "검증 명령 후보"로 재라벨링하거나, Pending/CrashLoopBackOff/RBAC/HPA 중 대표 2-3개를 실제 캡처로 추가한다. |
| `04-tart-infra-practice.md`, `05-supplement.md`, `daily/day07.md`, `daily/day08.md`, `daily/day10.md` | MED | 구조 | `04` lines 670-689, 952-978, 1334-1359, 3531-3551, 3890-3908, 4222-4237; `05` lines 21-62, 277-324, 527-560, 695-736, 995-1008; `day07` lines 431-486, 606-661; `day08` lines 37-62, 930-971; `day10` lines 475-513 | 개념·흐름 설명에 ASCII 박스/흐름 도식이 다수 남아 있다. 작성 표준은 개념·아키텍처·흐름 그림을 mermaid 흑백으로 요구한다. 디렉터리 트리는 예외지만, API 흐름·스케줄러·GitOps·관측성 도식은 예외로 보기 어렵다. | 디렉터리 트리만 유지하고 나머지 개념 도식은 `%%{init...}%%` 포함 mermaid로 변환한다. 도식 아래에는 `_그림 N. ..._` 캡션을 추가한다. |
| `daily/day02.md`, `daily/day05.md`, `daily/day06.md`, `daily/day08.md`, `daily/day10.md` | MED | 구조 | daily 말미 구조 전반 | daily 표준은 자가점검(`<details>`), 시험 팁, 더 읽을거리, 직접 해보기, 트러블슈팅을 기대한다. Day 5/6/8/10은 일부 항목을 복습 체크리스트나 문제로 대체하지만, 표준 섹션명이 없어 학습자가 하루 학습 완료 조건을 빠르게 확인하기 어렵다. | 각 파일 끝에 `## 자가점검`, `## 시험 팁`, `## 더 읽을거리`를 짧게라도 통일하고, 이미 존재하는 모의문제/체크리스트를 그 섹션으로 재배치한다. |
| `01-concepts.md`, `02-examples.md` | MED | 스토리라인누락 | `01` major subsections 전반, `02` lines 46-1775 예제 섹션 전반 | 배경 설명은 많지만 모든 주요 기술 주제가 "등장 배경 → 이전 기술과 차이 → 개선점 → 트레이드오프" 4요소를 일관되게 갖추지는 않는다. 예제 파일은 특히 YAML 적용 방법 중심이라 직전 기술 한계와 트레이드오프가 생략되는 곳이 많다. | Pod/Deployment/Service/RBAC/Helm/Kustomize 같은 시험 핵심 단원마다 3-5문장짜리 4요소 카드 또는 표를 추가한다. 이미 긴 YAML은 유지하되, 각 장 첫머리에 왜 이 예제가 필요한지 연결한다. |
| `04-tart-infra-practice.md`, `05-supplement.md`, `daily/day02.md` | LOW | 구조 | `04` line 6; `05` line 6; `day02` line 756 | 파일 서두나 전제 조건에 "기대 출력(`text` 블록)" 또는 "아래 텍스트 블록" 표현이 남아 있다. 실제 파일에는 `text` 펜스는 없지만, 현재 SSOT 규칙과 반대되는 안내라 혼란을 준다. | 서두를 "명령 출력은 실제 터미널 스크린샷 또는 미캡처/참조 노트로 제공한다"로 수정한다. |
| `03-exam-questions.md` | LOW | 구조 | lines 1-7, 2048-2061 | 파일은 40문항 연습용이라고 정직하게 밝히지만, 독자가 KCNA 실제 60문항 대비로 어느 자료(day09 50문항, day10 최종 20문)까지 이어야 하는지 상단 동선이 약하다. | 상단에 "이 파일 후 `daily/day09.md` 50문항 모의시험과 `daily/day10.md` 최종 20문을 풀어 총 110문 이상으로 마무리한다"는 연결 문장을 추가한다. |

## Prioritized Remediation List

1. **CNCF 성숙도 상태 일괄 정리(HIGH)**: OpenTelemetry, Kyverno, CRI-O, Argo/Flux, Istio, Falco 등 KCNA 암기 표 전체를 기준일 하나로 맞춘다. 시험 직전 재확인 안내와 현재 정답을 분리한다.
2. **`04-tart-infra-practice.md` kube-proxy Lab 수정(HIGH)**: tart dev/staging은 Cilium 기준 실습으로 바꾸고, kube-proxy는 일반 클러스터 참고로 분리한다.
3. **KCNA 핵심 실습 캡처 우선순위 지정(HIGH)**: `04`의 Lab 1/2/3/8, `daily/day04` RBAC, `daily/day08` Delivery 실습부터 실제 터미널 캡처를 넣는다.
4. **demo 리소스 이름 통일(HIGH)**: `nginx`/`app=nginx`와 `nginx-web`/`app=nginx-web` 혼용을 제거한다. 기존 demo manifest 기준이면 `nginx-web`으로 통일한다.
5. **참조 출력 정책 정리(MED)**: 실제 캡처가 아닌 것은 `기대 출력`이 아니라 "참조 예시"로 낮추고, 실행 검증 필요 여부를 명시한다.
6. **ASCII 도식 변환(MED)**: 개념 흐름 도식은 mermaid 흑백으로 바꾸고 캡션을 붙인다. 디렉터리 트리만 bare fence로 유지한다.
7. **daily 끝 구조 통일(MED)**: 자가점검·시험 팁·더 읽을거리 섹션을 모든 Day에 맞추어 검색 가능한 학습 루프를 만든다.
8. **core docs 스토리라인 보강(MED)**: `01`/`02`의 핵심 섹션에 이전 기술 한계와 트레이드오프를 짧게 추가한다.

## Limitations

- 이 검토는 정적 문서 검토이다. Codex 환경에서는 tart VM, kubeconfig, kubectl, SSH, GUI 캡처 접근이 없으므로 명령 실행 결과와 스크린샷 내용의 진위는 실측 불가이다.
- 이미지 파일 존재 여부는 확인했지만, 각 PNG가 실제 터미널 캡처인지 합성/참조 이미지인지는 판정하지 않았다.
- 라인 번호는 현재 worktree의 파일 상태 기준이다. 이후 본문 편집이 발생하면 위치가 이동할 수 있다.
- CNCF 프로젝트 상태는 정확성오류 판정에 필요한 범위만 공식 페이지로 확인했다. 전체 도구 목록 전수 검증은 실행하지 않았다.

## Final Assessment

KCNA 자료는 양과 개념 설명 면에서 이미 학부 3~4학년 독자가 공부할 수 있는 수준에 가깝다. 특히 `daily/day01`부터 `day07`까지는 큰 흐름, 모의 문제, 트러블슈팅이 상당히 잘 연결되어 있다.

다만 현재 상태를 **"이 책만 읽고 실습 재현까지 안정적으로 가능"**이라고 보기는 어렵다. 가장 큰 이유는 `04-tart-infra-practice.md`의 kube-proxy/Cilium 불일치, `nginx`/`nginx-web` 혼용, 대량의 참조 출력, 그리고 KCNA 시험에 직접 영향을 주는 CNCF 성숙도 상태 불일치이다. 이 네 가지를 먼저 고치면 KCNA 트랙은 조건부 합격권 자료에서 실제 재현 가능한 완성 자료로 올라갈 가능성이 높다.
