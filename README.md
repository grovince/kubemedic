# KubeMedic

**Kubernetes 장애 감지, 근거 기반 진단 및 정책 기반 자동 복구 시스템**

KubeMedic은 Kubernetes 워크로드의 장애를 감지하고, 관측 가능한 정보를 바탕으로 장애 원인을 진단하며, 사용자 정의 정책에 따라 안전하게 자동 복구하는 Go 기반 Kubernetes Operator 프로젝트입니다.

> **개발 상태: 초기 개발 단계** — 아래 아키텍처와 기능은 목표 설계이며, 구현 및 검증이 완료된 기능을 의미하지 않습니다. 현재 운영 환경에 사용할 수 있는 단계가 아닙니다.

## 1. 프로젝트 배경

Kubernetes는 실패한 컨테이너를 재시작하고 비정상 Pod를 대체하는 자체 복구(Self-healing) 기능을 제공합니다. 그러나 잘못된 컨테이너 이미지, 애플리케이션 배포 오류, 반복적인 메모리 부족 등의 문제는 단순 재시작만으로 해결되지 않을 수 있습니다.

이러한 상황에서는 운영자가 컨테이너 상태, 이벤트, 배포 이력 등을 확인하고 복구 여부를 판단해야 합니다. KubeMedic은 이러한 의사결정 과정을 자동화하면서 위험하거나 반복적인 복구를 제한하는 것을 목표로 합니다.

또한 Kubernetes API, Controller, Reconciliation Loop의 내부 동작을 학습하고 실제 인프라 제어 소프트웨어를 직접 구현하는 데 목적이 있습니다.

## 2. 프로젝트 목표

- Kubernetes API를 활용한 워크로드 장애 감지
- 관측된 증상과 추정 원인을 구분하는 근거 기반 장애 진단
- `RecoveryPolicy` 사용자 정의 리소스를 활용한 복구 정책 관리
- 복구 조건을 충족하는 Deployment를 검증된 정상 리비전으로 롤백
- 안전장치를 통한 중복 복구 및 무한 복구 방지
- 복구 결과 검증 및 운영 지표 측정

## 3. 시스템 아키텍처 (설계안)

![KubeMedic Architecture](./docs/images/architecture.png)

Controller는 이벤트가 발생할 때마다 복구를 실행하는 대신, Reconciliation Loop를 통해 현재 리소스 상태를 확인하고 필요한 조치를 결정하도록 설계합니다. 롤아웃 완료를 기다리는 동안 Controller를 차단하지 않고 후속 Reconciliation에서 진행 상태를 확인합니다.

## 4. 장애 시나리오 및 대응 전략

| 장애 유형 | 진단 근거 | 대응 전략 (예정) |
| --- | --- | --- |
| `CrashLoopBackOff` | 컨테이너 상태, 재시작 횟수, 종료 정보, 이벤트 | 배포 장애로 판단되고 조건 충족 시 롤백, 그 외 보고 |
| `OOMKilled` | 이전 종료 상태, 메모리 설정, 확보 가능한 메트릭 | 보고 또는 배포 변경과의 관련성이 확인될 경우 롤백 |
| `ImagePullBackOff` / `ErrImagePull` | 대기 사유, 이미지 참조, 이미지 Pull 이벤트 | 잘못된 이미지 배포로 판단되고 조건 충족 시 롤백, 그 외 보고 |
| Readiness Probe 실패 | Pod 준비 상태, 이벤트, 롤아웃 상태 | 추후 확장 |
| `Pending` | 스케줄링 조건 및 이벤트 | 추후 확장 |

장애 상태 자체가 근본 원인을 의미하지는 않습니다. 진단 근거가 부족하거나 안전한 복구 대상을 확인할 수 없는 경우 자동 롤백을 수행하지 않도록 설계합니다.

## 5. RecoveryPolicy CRD (설계안)

사용자가 복구 동작을 선언적으로 정의할 수 있도록 `RecoveryPolicy` Custom Resource를 구현할 예정입니다. 원하는 복구 정책은 `spec`, 실제 관측 상태와 복구 결과는 `status`로 분리합니다.

| 항목 | 설계 내용 |
| --- | --- |
| 감시 대상 | Deployment 참조 또는 리소스 선택 조건 |
| 장애 유형 | 감지할 장애 유형 |
| 복구 방식 | 롤백 또는 보고 |
| 안전장치 | 자동 복구 활성화 여부, Dry-run, Cooldown, 최대 복구 횟수 |
| 상태 | Conditions, 관측된 generation, 복구 시도 횟수 및 결과 |

API Group, 필드 스키마 및 유효성 검증 규칙은 구현 단계에서 확정합니다.

## 6. 복구 안전장치

자동 복구는 사용자가 명시적으로 활성화한 경우에만 정책에 따라 수행하도록 설계합니다.

- **정상 리비전 검증:** 이전 리비전이라는 이유만으로 정상 상태였다고 가정하지 않습니다.
- **멱등성(Idempotency):** 동일한 장애에 대한 반복 Reconciliation이 중복 복구로 이어지지 않도록 합니다.
- **Cooldown 및 최대 복구 횟수:** 무제한 복구 반복을 방지합니다.
- **Dry-run:** 워크로드를 변경하지 않고 복구 정책 평가 결과를 확인합니다.
- **복구 상태 영속화:** Controller 재시작 이후에도 필요한 복구 시도 정보를 유지합니다.
- **최소 권한 RBAC:** 지원하는 작업에 필요한 권한만 부여합니다.
- **복구 결과 검증:** 롤아웃 완료 및 워크로드 준비 상태를 확인한 후 복구 성공을 기록합니다.

자동 변경 기능을 활성화하기 전에 GitOps 동기화 충돌 및 동시 워크로드 변경 가능성도 고려해야 합니다.

## 7. 기술 스택

| 구분 | 기술 | 사용 목적 |
| --- | --- | --- |
| 언어 | Go | Operator 구현 |
| Operator 프레임워크 | Kubebuilder, controller-runtime | Controller 기본 구조 및 Reconciliation |
| 오케스트레이션 | Kubernetes | 리소스 관리 및 API 활용 |
| 로컬 개발 환경 | Docker, kind | 재현 가능한 개발 및 E2E 테스트 환경 |
| 테스트 | Go test, envtest, kind | 단위 테스트, API 통합 테스트, 워크로드 테스트 |
| 모니터링 | Prometheus, Grafana | 운영 지표 수집 및 시각화 (예정) |
| CI | GitHub Actions | 테스트 자동화 (예정) |
| 패키징 | Helm | 배포 패키지 구성 (예정) |
| 알림 | Slack Webhook | 장애 및 복구 결과 알림 (예정) |

로컬 개발 환경으로 kind를 선택한 이유는 실제 Kubernetes 컴포넌트를 컨테이너 기반 노드에서 실행하면서 클러스터 재생성 및 CI 테스트를 쉽게 수행할 수 있기 때문입니다. 개발 클러스터는 컨트롤 플레인 1개와 워커 2개로 구성합니다. 단, 실제 운영 인프라 검증을 대체하지는 않습니다.

## 8. 개발 환경 구성

현재 Operator의 설치 가능 여부는 검증되지 않았습니다. 아래 명령은 로컬 클러스터만 생성하며 KubeMedic을 설치하지 않습니다.

### 사전 요구사항

- macOS (초기 개발 환경: Apple Silicon) 또는 적절한 Linux 환경
- Go, Docker 실행 환경, kubectl, kind
- Controller 개발용 Kubebuilder

정확한 의존성 버전은 프로젝트 기본 구조 생성 및 검증 후 기록합니다.

### 로컬 Kubernetes 클러스터 생성

macOS에서 Homebrew가 설치되어 있고 Docker가 실행 중인 상태에서 다음 명령을 실행합니다.

```bash
brew install kind kubectl
kubectl config current-context
kind create cluster --name kubemedic --config kind-config.yaml
kubectl --context kind-kubemedic get nodes
kubectl --context kind-kubemedic get pods -n kube-system
```

장애 주입은 삭제 가능한 전용 개발 클러스터에서만 수행합니다. 테스트 종료 후 클러스터를 제거하려면 다음 명령을 사용합니다. 이 명령은 해당 클러스터의 워크로드와 데이터를 삭제합니다.

```bash
kind delete cluster --name kubemedic
```

Operator 빌드, 설치, 정책 예제 및 테스트 실행 방법은 구현과 검증이 완료된 후 추가합니다.

## 9. 개발 로드맵

초기 개발은 6개 Phase를 목표로 하며, 실제 구현 및 테스트 결과에 따라 범위와 일정이 조정될 수 있습니다.

| Phase | 주요 작업 | 상태 |
| --- | --- | --- |
| 1 | Go 기초, Kubernetes 내부 구조 학습, 개발 환경 구성, 첫 Reconciliation | 예정 |
| 2 | Pod 및 Deployment 감시, 장애 감지, 장애 재현용 워크로드 | 예정 |
| 3 | 근거 기반 장애 진단 및 RecoveryPolicy CRD | 예정 |
| 4 | 안전한 Deployment 롤백, 복구 제한 및 결과 검증 | 예정 |
| 5 | 메트릭, 모니터링, 알림, CI 및 패키징 | 예정 |
| 6 | E2E 테스트, 복구 성능 측정 및 문서화 | 예정 |

### MVP 이후 확장 계획

- Chaos Mesh 등을 활용한 Chaos Engineering 및 장애 주입 테스트
- 멀티 노드 장애 시나리오 및 k3s 환경 호환성 검증
- 멀티 네임스페이스 정책, 정책 충돌 관리 및 고가용성 구성
- GitOps 연동 및 AWS EKS 환경 검증

## 10. 테스트 및 성능 평가 (예정)

| 테스트 구분 | 목적 |
| --- | --- |
| 단위 테스트 | 장애 진단, 정책 판단, Cooldown, 최대 복구 횟수 검증 |
| envtest | CRD 유효성 검증 및 API 기반 Controller 동작 검증 |
| kind E2E 테스트 | 실제 워크로드 장애 재현, 복구 동작 및 롤아웃 검증 |

통제된 장애 시나리오에서 수동 복구와 자동 복구를 비교할 예정입니다. 주요 측정 지표는 다음과 같습니다.

- 장애 감지 소요 시간
- 자동 복구 소요 시간
- 자동 복구 성공률
- 평균 복구 시간(MTTR, Mean Time to Recovery)
- Reconciliation 오류율

측정 시작 및 종료 기준, 표본 수, 실패 사례, 테스트 환경을 결과와 함께 기록합니다. 현재 검증된 벤치마크 결과나 복구 성공률은 없습니다.

## 11. 프로젝트 디렉터리 구조 (예정)

```text
kubemedic/
├── api/                 # 사용자 정의 리소스 API 타입
├── cmd/                 # Operator 진입점
├── internal/
│   ├── controller/      # Reconciliation 로직
│   ├── detector/        # 장애 감지
│   ├── diagnosis/       # 근거 기반 장애 진단
│   ├── recovery/        # 복구 및 안전장치 로직
│   └── metrics/         # 운영 메트릭
├── config/              # 생성된 설정 및 배포 매니페스트
├── test/                # 통합 및 E2E 테스트
├── charts/              # Helm 패키징
├── docs/                # 아키텍처, 로드맵, ADR, 테스트 결과
├── .github/workflows/   # CI 워크플로
├── AGENTS.md            # AI 코딩 Agent 프로젝트 지침
└── README.md
```

최종 구조는 Kubebuilder가 생성하는 기본 구조를 따르며 기능 개발에 따라 확장합니다. 위 디렉터리는 모두 현재 존재하는 것으로 가정하지 않습니다.

## 12. 프로젝트 문서

| 문서 | 내용 |
| --- | --- |
| `docs/architecture.md` | 시스템 아키텍처 및 상세 설계 |
| `docs/roadmap.md` | 개발 로드맵 및 작업 계획 |
| `docs/progress.md` | 작업 진행 현황 |
| `docs/troubleshooting.md` | 장애 및 해결 기록 |
| `docs/test-scenarios.md` | 장애 재현 및 테스트 시나리오 |
| `docs/benchmark.md` | 성능 측정 방법 및 결과 |
| `docs/adr/` | 기술적 의사결정 기록 |

각 문서는 프로젝트 진행에 따라 생성하고 링크를 추가할 예정입니다.

## 13. 참고 자료

- [Kubernetes 공식 문서](https://kubernetes.io/docs/)
- [Kubebuilder 공식 문서](https://book.kubebuilder.io/)
- [controller-runtime](https://github.com/kubernetes-sigs/controller-runtime)
- [kind 공식 문서](https://kind.sigs.k8s.io/)