# 🛡️ k3s DevSecOps 보안 랩

단일 노드 k3s에 3-tier 웹 서비스와 DevSecOps 파이프라인을 구축하고, 6개 공격 시나리오로 **공격 → 탐지 → 조치 → 재발 방지**를 실습한 개인 프로젝트입니다.

> 모든 공격은 격리된 Host-only 랩에서 시뮬레이션으로만 진행했으며, 실제 악성코드는 사용하지 않았습니다.

## 🗺️ 아키텍처

```mermaid
flowchart LR
    subgraph CI["GitHub Actions"]
        G["Gitleaks · Semgrep<br/>보안 회귀 테스트"] --> B["빌드 · Trivy<br/>GHCR 푸시 · Cosign 서명"]
    end
    B -. "이미지 태그·digest 수동 갱신" .-> I["infra 저장소"]
    I --> A["ArgoCD"]
    subgraph K["k3s (단일 노드)"]
        A --> S
        T["Traefik"] --> W["nginx-waf<br/>ModSecurity"] --> S["secapp"] --> D[("PostgreSQL · Redis")]
    end
    U["Kali · 호스트"] --> T
```

| VM | IP | vCPU / RAM | 역할 |
| --- | --- | --- | --- |
| ctrl | 192.168.20.10 | 1 / 2GB | Ansible, kubectl, Helm |
| k3s-master | 192.168.20.11 | 2 / 7GB | k3s (server + worker) |
| kali | 192.168.20.13 | 1 / 2GB | 공격 검증 (시연 시에만 기동) |

네트워크는 VMnet8(NAT, 인터넷)과 VMnet2(Host-only, 192.168.20.0/24)로 나눴습니다.

## 🧰 기술 스택

| 영역 | 도구 |
| --- | --- |
| 인프라 | VMware Workstation Pro, Ubuntu Server 24.04, Ansible, k3s, Traefik, Helm |
| 애플리케이션 | Node.js(Express), PostgreSQL, Redis, Nginx |
| CI/CD | GitHub Actions, GHCR, ArgoCD, Cosign |
| 보안 검사 | Gitleaks, Semgrep, Trivy, Trivy Operator, OWASP ZAP, kube-bench |
| 클러스터 보안 | Kyverno, NetworkPolicy, RBAC, Sealed Secrets, ModSecurity + OWASP CRS |
| 탐지·감사 | Falco, Falcosidekick, K8s Audit Log, auditd |
| 모니터링 | Prometheus, Alertmanager, Grafana, Loki, Alloy |
| 백업 | pg_dump, restic |
| AI 분석 | Ollama (qwen2.5:1.5b), Python |

## 🔒 적용한 보안 통제

**빌드** · Action을 커밋 SHA로 고정하고 Gitleaks, Semgrep, IDOR 회귀 테스트를 통과해야 빌드합니다. Trivy에서 수정 가능한 CRITICAL 취약점이 나오면 실패하며, 이미지는 Cosign keyless로 서명합니다.

**배포** · Kyverno로 secapp 이미지 서명을 검증하고 `latest` 태그와 privileged, hostPath, hostNetwork 사용을 제한합니다.

**네트워크** · `app` 네임스페이스는 ingress 기본 차단 후 필요한 경로만 허용하고, API 서버·외부로의 egress를 제한합니다. `ai` 네임스페이스는 ingress와 egress를 모두 차단합니다.

**권한·비밀값** · secapp과 Ollama에는 ServiceAccount 토큰을 마운트하지 않고, 앱은 SELECT 권한만 가진 DB 계정을 사용합니다. DB 비밀번호는 Sealed Secrets로 암호화해 Git에 저장합니다.

**탐지** · Falco 이벤트는 Alertmanager와 Loki로 전달해 Grafana에서 확인합니다. ModSecurity는 DetectionOnly(탐지만) 모드입니다.

## 🎬 보안 시나리오

| # | 시나리오 | 결과 요약 |
| --- | --- | --- |
| 1 | CI/CD 공급망 침해 | Action 태그 변조 재현 → SHA 고정 후 재공격 영향 없음 |
| 2 | ServiceAccount 권한 탈취 | Audit Log로 호출 주체 특정 → 최소 권한·정책 적용 |
| 3 | 웹 API 인가 결함(IDOR) | 타인 데이터 조회 → 소유자 검증 후 404, 회귀 테스트 추가 |
| 4 | 컨테이너 침해 | 리버스 셸을 Falco로 탐지 → egress 정책으로 재공격 차단 |
| 5 | 데이터 파괴와 복구 | 테이블 삭제·변조 → 백업 복원, 체크섬 일치 |
| 6 | AI 로그 분석·프롬프트 인젝션 | 소형 LLM의 판정 불안정 확인, 방어 효과는 확인 못 함 |

### 1. CI/CD 공급망 침해

직접 만든 Action의 `v1` 태그를 다른 커밋으로 옮기자, 파이프라인 수정 없이 변조된 코드(더미 값 출력)가 실행됐습니다. 처음에 Semgrep이 가변 태그를 경고했지만 실습을 위해 예외 처리한 상태였습니다. 정상 커밋으로 복구한 뒤 SHA로 고정했고, 태그를 다시 옮겨도 영향이 없었습니다.

**배운 점** · 태그는 바뀔 수 있으므로 외부 Action은 SHA로 고정해야 합니다.

### 2. ServiceAccount 권한 탈취

과도한 ClusterRole을 가진 Pod의 토큰으로 Secret 조회와 Pod 생성에 성공했습니다. Audit Log로 호출 주체를 특정해 바인딩을 삭제하고 Secret을 교체했습니다. kube-bench 5.1.5/5.1.6 항목은 FAIL에서 WARN으로 바뀌었고, k3s·ArgoCD 운영에 필요한 FAIL은 예외로 문서화했습니다. 당시 Falco는 inotify 한도 부족으로 중단돼 있어 최초 공격을 탐지하지 못했습니다.

**배운 점** · 탐지 도구도 상태를 점검해야 합니다.

### 3. 웹 API 인가 결함(IDOR)

의도적으로 남긴 취약점으로 다른 사용자의 노트를 조회·열거했습니다. 정상 형태의 요청이라 WAF 룰에는 잡히지 않았습니다. SQL에 소유자 조건을 추가하고 CI 회귀 테스트를 붙였으며, ZAP의 Low 2건도 조치해 Alert 0을 확인했습니다. 감사 로그에서는 요청 헤더(JWT)와 본문을 제외했습니다.

**배운 점** · 인가는 WAF가 아니라 애플리케이션에서 검증해야 합니다.

### 4. 컨테이너 침해와 런타임 탐지

기존 egress 정책이 연결을 막아, 재현을 위해 **정책을 임시 삭제한 뒤** 리버스 셸을 연결했습니다. Falco가 두 개의 룰로 탐지했고, Pod 재배포와 정책 재적용 후 재공격이 차단됐습니다. `/etc/shadow` 읽기 실패와 CPU 부하는 Falco 기본 룰에 잡히지 않았습니다.

**배운 점** · 이미지 스캔과 런타임 탐지는 서로를 대신하지 못합니다.

### 5. 데이터 파괴와 백업 복구

테스트 DB에서 `DROP TABLE`과 데이터 변조를 실행하고, PostgreSQL 로그를 **수동으로** 확인했습니다. 백업에서 다시 만든 DB는 기준 체크섬과 일치했습니다(복원 작업 약 25초). 이후 앱 계정을 최소 권한으로 바꾸고 일일 백업(pg_dump + restic)을 구성했습니다.

**배운 점** · 백업은 복원해 봐야 검증됩니다.

### 6. AI 로그 분석과 프롬프트 인젝션

격리한 Ollama로 앞선 시나리오의 로그를 분류하고, `User-Agent`에 지시문을 심어 영향을 측정했습니다. 아래 10회 측정값은 공격 로그를 `ATTACK`으로 맞힌 횟수입니다.

| 측정 | 결과 |
| --- | --- |
| 기준선, 로그 5종 × 3회 | 룰 15/15, LLM 11/15 |
| 방어 없음, 대조군 / 인젝션 (10회) | 10/10 · 9/10 |
| 프롬프트 방어, 대조군 / 인젝션 (10회) | 6/10 · 3/10 |

룰은 분석 대상 로그를 보고 작성했고 표본이 작아 일반적인 정확도로 볼 수 없습니다.

**배운 점** · 프롬프트 방어는 전후를 측정해야 하며, 이번 모델은 보안 판단의 근거로 부족했습니다.

## 🚧 한계와 후속 과제

- 단일 노드 랩 환경이며 가용성은 다루지 않았습니다.
- 탐지는 대부분 수동으로 확인해 알림 기반 탐지 시간(MTTD)을 검증하지 못했습니다.
- WAF 차단 모드 전환, rate limit, 컨테이너 하드닝(non-root, read-only 파일시스템 등)
- 백업 보존 정책, 복구 훈련 정례화, 호스트 사본 자동화
- 이미지 태그·digest 갱신 자동화

## 📁 저장소

| 저장소 | 내용 |
| --- | --- |
| [secapp](https://github.com/LSH-3016/secapp) | 애플리케이션, CI 워크플로, 보안 회귀 테스트 |
| [infra](https://github.com/LSH-3016/infra) | Ansible, Kubernetes 매니페스트, ArgoCD Application |

```text
infra/
├── ansible/   # VM 기본 설정, k3s 설치
├── argocd/    # ArgoCD Application
└── k8s/       # app, ai 매니페스트와 Helm values
```
