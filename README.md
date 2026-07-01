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
| 소스 코드 | [rubyjeenkim/DragonUniv — develop](https://github.com/rubyjeenkim/DragonUniv/tree/develop) |
| 팀 원본 | [jhnet00/DragonUniv](https://github.com/jhnet00/DragonUniv) |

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

## 🧪 부하 테스트

### 1. k3s 로드밸런싱 검증

Frontend와 Backend를 각각 1개에서 3개 Pod로 확장한 뒤 Traefik Ingress를 통해 요청 분산을 확인했습니다.

| 요청 | 동시 요청 | 성공 | 평균 응답 | Pod별 처리량 |
|---:|---:|---:|---:|---:|
| 100 | 10 | 100% | 5ms | `34 / 33 / 33` |

- Frontend·Backend Pod 3개 모두 `Running`
- 요청 실패 `0건`
- Traefik이 세 Frontend Pod에 요청을 균등 분산
- 테스트 후 replica를 1개로 원복

📎 [k3s 로드밸런싱 테스트 기록](https://github.com/rubyjeenkim/DragonUniv/blob/develop/docs/archive/6월/2026-06-17_로드밸런싱-부하테스트.md)

### 2. Docker 로컬 API·DB 안정성 확인

`GET /api/health`는 요청마다 MariaDB에 `SELECT 1`을 실행합니다. k3s 분산 테스트와 별도로 동시 요청을 높이며 Backend와 DB 연결의 기본 안정성을 확인했습니다.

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

이 결과는 로컬 환경의 기본 안정성 확인으로 한정했습니다. 다음 단계는 k6 또는 Locust로 쓰기 요청과 p95/p99를 측정하고 Grafana 지표를 함께 기록하는 것입니다.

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

### 1. 빌드 성공과 배포 성공은 달랐다

- **실패:** Apple Silicon에서 만든 `arm64` 이미지가 팀원의 `amd64` VM에서 `exec format error` 발생
- **깨달음:** Dockerfile뿐 아니라 빌드·실행 환경과 manifest 아키텍처까지 확인해야 함
- **이후:** `uname -m`, `docker inspect`, multi-architecture build를 배포 전 점검 항목으로 사용

### 2. Pod가 `Running`이어도 서비스는 실패할 수 있었다

- **실패:** nginx용 Ingress 설정을 Traefik에 적용해 `/api` 요청이 Backend 대신 HTML을 반환
- **깨달음:** Pod 상태는 요청 경로의 정상 동작을 보장하지 않음
- **이후:** Container → Service/Endpoint → Ingress → 실제 응답 순서로 확인

### 3. CI/CD의 핵심은 실행 조건이었다

- **실패:** NAT 통신, 유동 IP, TLS SAN, Jenkins 컨테이너 권한 문제로 배포 자동화 중단
- **깨달음:** pipeline 명령보다 네트워크·권한·인증서·실행 위치가 먼저 준비돼야 함
- **이후:** “어디서, 어떤 사용자와 권한으로, 어느 경로를 통해 실행되는가”부터 점검

### 4. 모니터링 화면이 열린다고 지표를 신뢰할 수는 없었다

- **실패:** PromQL 입력 오해와 Grafana 변수 불일치로 parse error와 `No data` 발생
- **깨달음:** 수집 실패와 시각화 실패를 분리해야 원인을 빨리 찾을 수 있음
- **이후:** node-exporter → Prometheus Target → PromQL → Grafana 변수 순서로 검증

### 5. 운영 화면도 사용자의 다음 행동을 알려줘야 했다

- **실패:** Grafana iframe과 raw PromQL을 그대로 노출해 화면이 불안정하고 읽기 어려웠음
- **개선:** 필요한 지표만 API로 가져와 `정상 / 주의 / 위험` 카드로 재구성
- **깨달음:** 데이터가 많기보다 Root Disk 94.5%, Target DOWN처럼 먼저 볼 항목이 명확해야 함

### 6. 테스트 목적과 측정 범위를 구분했다

- k3s 테스트는 3개 Pod의 요청 분산 검증, 로컬 Docker 테스트는 API·DB 기본 안정성 확인으로 구분
- 실행 환경, 실패 수, 응답 시간, 재시작 수와 제한 사항을 함께 기록
- 날짜별 작업 로그에 실패한 방법과 재시작 지점을 남겨 팀원이 같은 문제를 반복하지 않도록 함

이 프로젝트에서 가장 크게 배운 것은 도구의 사용법보다 **확인한 사실과 추측을 구분하고, 문제를 계층별로 좁혀가며, 그 과정을 다시 재현할 수 있게 남기는 방식**이었습니다.

---

💻 [소스 코드 (`develop`)](https://github.com/rubyjeenkim/DragonUniv/tree/develop) · 👥 [팀 원본 저장소](https://github.com/jhnet00/DragonUniv)
