# 🐉 Dragon University — 명룡대학교 수강신청 플랫폼

> 대학 수강신청 서비스를 직접 만들고, k3s 배포와 모니터링까지 연결한 2인 프로젝트입니다.

<p align="center">
  <img src="docs/images/service-landing.png" alt="명룡대학교 메인 페이지" width="100%" />
</p>

## 먼저 보는 핵심 3가지

### 1. 🎨 실제로 사용할 수 있는 수강신청 서비스 개발

- React·TypeScript 기반 학생/관리자 화면 개발
- 메인, 로그인, 강의 검색, 수강신청, 내 강의, 공지, 프로필 구현
- 관리자 강의 CRUD와 인프라 모니터링 화면 구현
- 초기 UI 시안부터 최종 다크 테마까지 직접 설계·개선

### 2. 🔒 동시 요청에도 안전한 수강신청 API

- Express와 MariaDB 기반 REST API 개발
- `FOR UPDATE`와 트랜잭션으로 동시 신청 제어
- 정원, 중복 신청, 최대 과목 수, 최대 학점 검증
- 신청 결과를 MariaDB에 반영하고 학생 화면에서 즉시 조회

### 3. 🚀 배포 후 상태까지 확인하는 운영 환경 구축

- Frontend/Backend Docker 이미지 분리
- GitHub Actions → Docker Hub → Jenkins → k3s 배포 흐름 구성
- Prometheus·Grafana·node-exporter 모니터링 구축
- 관리자 화면에서 CPU, 메모리, 디스크, Target 상태 확인

## 프로젝트 정보

| 구분 | 내용 |
|---|---|
| 기간 | 2026.05 - 2026.06 |
| 인원 | 2명 |
| 나의 역할 | **프론트엔드 개발**, UI/UX 기획, DB/API, Docker, CI/CD, 모니터링 |
| 배포 환경 | Ubuntu VM, k3s, Traefik Ingress |
| 원본 저장소 | [jhnet00/DragonUniv](https://github.com/jhnet00/DragonUniv) |

## 🙋‍♀️ 담당 업무

### Frontend

- React, TypeScript, Vite로 학생·관리자 페이지 개발
- API 연결과 로딩·실패·마감·신청 완료 상태 처리
- 강의 검색, 분류, 잔여 좌석, 신청 현황 UI 구현
- 관리자 대시보드와 실시간 모니터링 화면 개발

### Backend / Database

- MariaDB 스키마와 seed 데이터 설계
- 강의 조회, 신청, 취소, 관리자 강의 CRUD API 구현
- 트랜잭션과 행 잠금으로 수강신청 데이터 정합성 확보
- 환경변수 기반 DB 연결과 로컬/배포 환경 분리

### DevOps / Observability

- Frontend·Backend Dockerfile 작성 및 이미지 검증
- GitHub Actions CI와 Jenkins CD 파이프라인 구성
- k3s Deployment, Service, Ingress, MariaDB PVC 구성
- Prometheus, Grafana, node-exporter 설치 및 연동
- 장애 원인과 복구 과정을 작업 로그·런북으로 문서화

## 🎨 UI/UX: 시안에서 실제 서비스까지

처음부터 화면을 바로 개발하지 않고, 학생과 관리자의 사용 목적을 먼저 나눴습니다.

- 학생: 강의 탐색과 신청 결과 확인에 집중
- 관리자: 강의 운영과 시스템 상태 확인에 집중
- 공통: 명룡대학교 브랜드 컬러와 동일한 내비게이션 적용

### 초기 시안

| 랜딩 페이지 | 학생 로그인 |
|---|---|
| ![초기 랜딩 시안](docs/images/main.png) | ![초기 학생 로그인 시안](docs/images/login-student.png) |

| 수강신청 | 관리자 로그인 |
|---|---|
| ![초기 수강신청 시안](docs/images/board.png) | ![초기 관리자 로그인 시안](docs/images/login-admin.png) |

### 최종 화면

| 로그인 | 강의 조회·신청 |
|---|---|
| ![학생 로그인](docs/images/service-login.png) | ![강의 조회 및 수강신청](docs/images/service-register.png) |

| 나의 강의 | 프로필 |
|---|---|
| ![신청 강의 조회](docs/images/service-my-courses.png) | ![학생 프로필](docs/images/service-profile.png) |

<details>
<summary><strong>📢 학생 공지사항 화면</strong></summary>

![학생 공지사항](docs/images/service-notices.png)

</details>

## 🏗️ Architecture

```mermaid
flowchart LR
  Developer[Git push] --> Actions[GitHub Actions CI]
  Actions --> Registry[Docker Hub]
  Registry --> K3S[k3s Cluster]
  Jenkins[Jenkins CD] --> K3S

  User[Student / Admin] --> Traefik[Traefik Ingress]
  Traefik --> Frontend[React + Nginx]
  Traefik --> Backend[Express API]
  Backend --> MariaDB[(MariaDB + PVC)]

  K3S --> Exporter[node-exporter]
  Exporter --> Prometheus[Prometheus]
  Prometheus --> Grafana[Grafana]
  Prometheus --> Admin[Admin Monitoring UI]
```

| VM | 역할 |
|---|---|
| `dragon-k3s` | Frontend, Backend, MariaDB, Traefik 실행 |
| `dragon-monitoring` | Prometheus, Grafana, node-exporter 실행 |
| `dragon-jenkins` | k3s 롤링 배포 실행 |

## 🛠️ 구현 포인트

### 1. 동시 수강신청 제어

**문제**

- 여러 사용자가 마지막 좌석을 동시에 신청하면 정원을 초과할 수 있음

**적용**

1. DB 트랜잭션 시작
2. 신청 대상 강의를 `SELECT ... FOR UPDATE`로 잠금
3. 정원 → 중복 → 최대 과목 수 → 최대 학점 순서로 검증
4. 성공 시 저장, 실패 시 전체 롤백

**결과**

- 데이터베이스를 최종 기준으로 사용해 동시 요청에서도 신청 규칙 유지
- 실패 사유는 HTTP 409와 사용자 메시지로 반환

### 2. Docker 이미지 아키텍처 문제

| 개발 환경 | k3s 환경 |
|---|---|
| ![amd64 이미지 확인](docs/images/docker-amd64.png) | ![arm64 이미지 확인](docs/images/docker-arm64.png) |

- `docker inspect`로 개발 이미지가 `amd64`, 초기 k3s 환경이 `arm64`임을 확인
- 애플리케이션 오류가 아니라 실행 플랫폼 불일치로 원인 분리
- CI 빌드 플랫폼과 배포 대상 아키텍처를 맞춰 해결

### 3. k3s와 데이터 영속성

![k3s 노드, MariaDB StatefulSet, PVC 확인](docs/images/k3s-resources.png)

- k3s 노드 `Ready`
- MariaDB StatefulSet `1/1 Running`
- 5Gi PVC `Bound`
- Pod 재시작 후에도 수강 데이터 유지

## 📊 Monitoring

### 수집 경로

1. node-exporter가 VM 지표 노출
2. Prometheus가 15초 간격으로 지표 수집
3. PromQL로 수집 결과 확인
4. Grafana와 관리자 화면에서 시각화

### Prometheus

![Prometheus PromQL 메모리 지표 조회](docs/images/prometheus-query.png)

- `node_memory_MemAvailable_bytes` 직접 조회
- Target 연결과 실제 metric 수집 여부를 함께 검증

### Grafana

![Grafana Node Exporter Full 대시보드](docs/images/grafana-dashboard.png)

- CPU, 메모리, 디스크, 네트워크, Uptime 시각화
- 서비스 VM과 모니터링 VM 상태를 분리해 확인

### 서비스 내부 관리자 모니터링

| 인프라 요약 | 실시간 지표 |
|---|---|
| ![관리자 인프라 대시보드](docs/images/admin-dashboard.png) | ![관리자 실시간 지표](docs/images/admin-monitoring-metrics.png) |

- k3s, Monitoring VM, Jenkins, Traefik 상태 요약
- Prometheus API 결과를 관리자 UI에 표시
- 임계치에 따라 `정상 / 주의 / 위험`으로 분류

#### 실제로 잡아낸 위험 신호

![디스크 위험과 Prometheus Target 장애](docs/images/admin-monitoring-status.png)

- Root Disk 사용률 `94.5%` → **위험**
- Prometheus Target `0/3` → **DOWN**
- 성공 화면만 보여주는 대시보드가 아니라, 점검 우선순위를 알려주는 운영 화면으로 구성

<details>
<summary><strong>🔍 Prometheus Target 상세 상태</strong></summary>

![Prometheus Target 상세 상태](docs/images/admin-prometheus-targets.png)

</details>

## ⚙️ 관리자 기능

| 강의 관리 | 공지 관리 |
|---|---|
| ![관리자 강의 관리](docs/images/admin-course-management.png) | ![관리자 공지 관리](docs/images/admin-notices.png) |

- 강의 조회·추가·수정·삭제
- 좌석과 신청 상태 확인
- 학생용 공지 관리
- 애플리케이션 운영과 인프라 점검을 하나의 관리자 동선으로 통합

## 🔄 CI/CD

```text
develop push
  → GitHub Actions: Frontend/Backend 이미지 빌드
  → Docker Hub: 이미지 저장
  → Jenkins: 변경 감지
  → k3s: rollout restart
  → rollout status 확인
```

- CI는 이미지 생성과 게시 담당
- CD는 배포와 완료 확인 담당
- 실패 지점이 분리되어 재실행 범위와 원인 확인이 쉬움

## 🧪 간이 부하 테스트

> k3s 최대 성능 측정이 아닌, **Docker 로컬 재현 환경의 API·DB 기본 안정성 테스트**입니다.

`GET /api/health`는 요청마다 MariaDB에 `SELECT 1`을 실행합니다. 동시 요청을 단계적으로 높여 HTTP 응답과 DB 연결을 함께 확인했습니다.

| 총 요청 | 동시 요청 | 성공 | 실패 | 평균 응답 | 최대 응답 | 전체 시간 |
|---:|---:|---:|---:|---:|---:|---:|
| 100 | 10 | 100 | 0 | 6.4ms | 33.4ms | 0.25s |
| 1,000 | 50 | 1,000 | 0 | 4.2ms | 15.0ms | 1.70s |
| 5,000 | 100 | 5,000 | 0 | 3.3ms | 42.4ms | 8.32s |

**확인 결과**

- 총 6,100건 모두 HTTP 200
- 테스트 후 API·MariaDB 연결 정상
- Backend container 재시작 `0회`
- 마지막 단계 근사 처리량 약 `601 req/s`

정확한 운영 성능을 주장하기보다 로컬 기본 안정성을 확인한 결과로 한정했습니다. 다음 단계는 k3s에서 같은 테스트를 재실행하고 Grafana 지표와 p95/p99를 함께 기록하는 것입니다.

📎 [실행 환경·재현 명령·단계별 원본 결과 보기](docs/evidence/load-test-2026-07-01.md)

## 🧰 Tech Stack

| 영역 | 기술 |
|---|---|
| Frontend | React, TypeScript, Vite, Tailwind CSS, Nginx |
| Backend | Node.js, Express, mysql2 |
| Database | MariaDB |
| Container / Orchestration | Docker, Docker Compose, k3s, Kubernetes, Traefik, PVC |
| CI/CD | GitHub Actions, Jenkins, Docker Hub |
| Monitoring | Prometheus, Grafana, node-exporter, PromQL |
| Infrastructure | Ubuntu Server, VMware/VirtualBox, SSH |

## 💡 프로젝트를 통해 배운 점

### 1. `내 컴퓨터에서 된다`는 배포 완료가 아니었다

처음에는 Apple Silicon Mac에서 평소처럼 이미지를 빌드해 Docker Hub에 올렸습니다. 제 환경에서는 문제가 없었지만 팀원의 `amd64` VM에서는 `exec format error`가 발생했습니다. 원인을 확인한 뒤 `linux/amd64`로 다시 빌드했는데, 이번에는 제 `arm64` VM에서 `no matching manifest for linux/arm64/v8`가 발생했습니다.

한쪽 환경만 보고 문제를 해결했다고 생각한 것이 가장 큰 실수였습니다. 그 뒤부터는 아래 세 가지를 배포 전 확인 항목으로 두었습니다.

- `uname -m`으로 실행 환경 확인
- `docker inspect`로 이미지 아키텍처 확인
- 여러 환경에서 사용할 이미지는 buildx로 multi-architecture manifest 생성

Dockerfile이 같다고 같은 컨테이너가 만들어지는 것은 아니었습니다. **빌드한 환경, 실행할 환경, 레지스트리에 올라간 manifest까지 함께 봐야 배포 조건이 완성된다**는 점을 확실히 배웠습니다.

### 2. Kubernetes 문제처럼 보여도 실제 원인은 라우팅 규칙일 수 있었다

k3s에 Pod를 올리고 모두 `Running`인 것을 확인했을 때는 배포가 끝났다고 생각했습니다. 하지만 `/api/courses` 요청에 JSON 대신 프론트엔드 HTML이 반환됐습니다.

처음에는 Backend나 Service 연결을 의심했지만 원인은 Ingress였습니다. manifest에는 `ingressClassName: nginx`와 nginx 전용 `rewrite-target` annotation이 들어 있었고, 실제 k3s 기본 컨트롤러는 Traefik이었습니다. `ingressClassName`을 Traefik으로 바꾸고 경로를 `Prefix` 기준으로 단순화한 뒤에야 `/api`가 Backend로 전달됐습니다.

이 경험 이후에는 Pod 상태만 보지 않고 아래 순서로 요청 경로를 확인하게 됐습니다.

1. 컨테이너 내부 애플리케이션 응답
2. Service와 Endpoint 연결
3. Ingress Controller 종류와 규칙
4. 브라우저에서 받은 실제 응답 본문

`Running`은 프로세스가 실행 중이라는 뜻일 뿐, 사용자의 요청이 올바른 곳에 도착한다는 뜻은 아니었습니다.

### 3. 자동화는 명령어를 이어 붙이는 일보다 실행 조건을 맞추는 일이었다

Jenkins에서 `kubectl rollout restart` 한 줄을 실행하는 것 자체는 어렵지 않았습니다. 실제로 시간을 많이 쓴 부분은 Jenkins VM이 k3s API에 안전하게 도달하도록 만드는 과정이었습니다.

- NAT 주소로는 VM 간 k3s API 접근이 되지 않아 Host-Only network 추가
- DHCP 주소가 만료되며 인터페이스가 내려가 정적 IP로 변경
- 새 IP가 k3s 인증서에 없어 발생한 x509 오류를 TLS SAN 추가로 해결
- Jenkins 컨테이너 안에 `kubectl`과 kubeconfig가 없어 volume mount로 주입
- SSH와 sudo 비밀번호 입력 때문에 자동화가 멈추지 않도록 인증 방식 정리

처음에는 CI/CD를 파이프라인 파일의 문제로만 봤습니다. 진행하면서 **자동화는 네트워크, 권한, 인증서, 실행 위치가 모두 준비됐을 때 비로소 동작한다**는 것을 알게 됐습니다. 이제는 pipeline을 작성하기 전에 “어디에서, 어떤 사용자로, 어느 네트워크를 통해, 어떤 권한으로 실행되는가”부터 확인합니다.

### 4. 모니터링 도구를 설치하는 것과 지표를 신뢰하는 것은 달랐다

Prometheus와 Grafana를 설치한 뒤 화면이 열리는 것만 보고 처음에는 거의 끝났다고 생각했습니다. 하지만 실제 지표를 확인하는 과정에서 작은 오해가 계속 나왔습니다.

- SSH `Connection refused`: 네트워크가 아니라 VM에 OpenSSH Server가 없었던 문제
- `curl ... | head`의 error 23: 지표 수집 실패가 아니라 `head`가 먼저 종료된 정상적인 pipe 동작
- Prometheus query 창에 IP를 입력해 parse error 발생: 주소 입력란이 아니라 PromQL 실행 화면이었음
- Grafana `No data`: Prometheus 장애가 아니라 dashboard의 `job`, `instance`, `nodename` 변수 불일치

이 과정을 거치며 화면의 에러 문구만 보고 원인을 단정하지 않게 됐습니다. `node-exporter → Prometheus target → PromQL 결과 → Grafana 변수` 순서로 한 단계씩 확인하면 수집 문제와 시각화 문제를 분리할 수 있었습니다.

### 5. 운영 화면도 결국 사용자를 위한 화면이어야 했다

관리자 화면에 Grafana iframe을 바로 넣으면 빠르게 완성될 것이라 생각했습니다. 실제로는 public dashboard 권한, dashboard 변수, iframe 허용 설정 때문에 발표 직전까지 화면이 비거나 `No data`가 표시됐습니다. raw PromQL과 내부 오류 문구를 그대로 노출한 화면도 운영자 입장에서는 읽기 어려웠습니다.

그래서 Grafana를 억지로 복제하기보다 Prometheus API에서 필요한 지표만 가져와 관리자용 카드와 gauge로 다시 구성했습니다.

- 수치는 `정상 / 주의 / 위험 / 확인 중` 상태와 함께 표시
- 상세 PromQL과 내부 오류는 기본 화면에서 제거
- 깊은 분석이 필요할 때만 Grafana·Prometheus로 이동
- Root Disk 94.5%, Target DOWN처럼 먼저 볼 항목을 위로 배치

여기서 프론트엔드와 인프라가 따로 떨어진 일이 아니라는 점을 배웠습니다. **관측 데이터가 많아도 사용자가 다음 행동을 결정할 수 없다면 좋은 운영 화면이 아니었습니다.**

### 6. 측정하지 않은 성능을 성과처럼 쓰지 않기로 했다

프로젝트 당시 부하 테스트 계획과 스크립트는 만들었지만 k3s 실행 결과까지 남기지는 못했습니다. 포트폴리오를 정리하면서 이 부분을 뒤늦게 발견했고, 현재 재현 가능한 Docker 환경에서 100/10 → 1,000/50 → 5,000/100 순서로 간이 테스트를 진행했습니다.

총 6,100건이 모두 성공한 것은 확인했지만 이를 k3s 성능이나 운영 환경 처리량으로 표현하지 않았습니다. 테스트 환경, 대상 API, 전체 시간, 재시작 수와 제한 사항을 함께 남겼습니다. 숫자 하나를 크게 보여주는 것보다 **어떤 조건에서 얻은 숫자인지 설명하는 태도**가 더 중요하다고 느꼈습니다.

### 7. 문서는 작업이 끝난 뒤 쓰는 보고서가 아니었다

이번 프로젝트에서는 아키텍처 불일치, k3s 배포, CI/CD, 모니터링 문제를 날짜별 작업 로그로 남겼습니다. 당시에는 기록에 시간이 더 든다고 느낀 적도 있었지만, 시간이 지난 뒤 환경을 다시 실행하고 포트폴리오를 정리할 때 가장 도움이 된 것은 기억이 아니라 그 문서들이었습니다.

특히 팀 프로젝트에서는 아래 내용이 남아 있어야 다른 사람이 작업을 이어갈 수 있었습니다.

- 실행한 명령과 확인한 결과
- 실패한 방법과 실제 원인
- 환경별 IP·포트·아키텍처 조건
- 완료된 것과 아직 계획으로 남은 것의 구분
- 장애가 났을 때 다시 시작할 지점

최종적으로 배운 것은 특정 도구의 사용법만이 아닙니다. 문제가 생겼을 때 계층을 나눠 확인하고, 확인한 사실과 추측을 구분하며, 다음 사람이 같은 실수를 반복하지 않도록 기록하는 방식 자체를 배웠습니다.

---

전체 소스와 작업 기록은 [원본 저장소](https://github.com/jhnet00/DragonUniv)에서 확인할 수 있습니다.
