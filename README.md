# Dragon University — 명룡대학교 수강신청 플랫폼

> 수강신청 서비스의 기획·UI/UX부터 데이터 정합성, 컨테이너 배포, CI/CD, 모니터링까지 직접 연결한 2인 DevOps 프로젝트

<p align="center">
  <img src="docs/images/service-landing.png" alt="명룡대학교 메인 페이지" width="100%" />
</p>

## 프로젝트 요약

| 구분 | 내용 |
|---|---|
| 기간 | 2026.05 - 2026.06 |
| 인원 | 2명 |
| 나의 역할 | UI/UX 기획, MariaDB·API, Docker, CI/CD, 모니터링 인프라 |
| 목표 | 수강신청 서비스를 구현하고 k3s에 배포한 뒤 운영 상태까지 관찰할 수 있는 환경 구축 |
| 원본 프로젝트 | [jhnet00/DragonUniv](https://github.com/jhnet00/DragonUniv) |

단순한 CRUD 데모에서 끝내지 않고, 사용자가 수강을 신청하는 순간부터 데이터가 저장되고 컨테이너가 배포되며 운영자가 장애 징후를 발견하는 순간까지 하나의 서비스 흐름으로 만들었습니다.

## 1. 기획과 UI/UX 설계

실제 대학 포털처럼 학생과 관리자의 목적이 분리되도록 정보 구조를 먼저 설계했습니다. 초기 시안에서는 로그인·강의 목록·관리자 화면의 레이아웃과 색상 체계를 정리했고, 이후 명룡대학교 브랜드와 다크 테마를 일관되게 적용해 완성 화면으로 발전시켰습니다.

### 초기 UI/UX 시안

| 메인/랜딩 시안 | 학생 로그인 시안 |
|---|---|
| ![초기 랜딩 시안](docs/images/main.png) | ![초기 학생 로그인 시안](docs/images/login-student.png) |

| 수강신청 시안 | 관리자 로그인 시안 |
|---|---|
| ![초기 수강신청 시안](docs/images/board.png) | ![초기 관리자 로그인 시안](docs/images/login-admin.png) |

### 실제 서비스 화면

| 로그인 | 수강신청 |
|---|---|
| ![학생 로그인](docs/images/service-login.png) | ![강의 조회 및 수강신청](docs/images/service-register.png) |

| 나의 강의 | 프로필 |
|---|---|
| ![신청 강의 조회](docs/images/service-my-courses.png) | ![학생 프로필](docs/images/service-profile.png) |

수강신청 화면은 강의 검색·분류·잔여 좌석·신청 상태를 한 화면에서 확인하도록 구성했습니다. 신청 결과는 MariaDB에서 다시 조회해 ‘나의 강의’에 반영되며, 공지와 프로필까지 동일한 내비게이션 구조로 연결했습니다.

<details>
<summary><strong>학생 공지사항 화면 보기</strong></summary>

![학생 공지사항](docs/images/service-notices.png)

</details>

## 2. 제가 맡은 일

- MariaDB 스키마와 seed 데이터를 설계하고 Express API를 구현했습니다.
- 수강신청을 트랜잭션으로 처리해 정원 초과, 중복 신청, 최대 과목 수와 최대 학점 초과를 방지했습니다.
- React/Vite 프론트엔드와 API를 연결하고 환경변수로 로컬·배포 환경을 분리했습니다.
- 프론트엔드와 백엔드를 각각 Docker 이미지로 패키징하고 k3s 배포 규격을 정리했습니다.
- GitHub Actions의 이미지 빌드·푸시와 Jenkins의 k3s 롤링 업데이트 흐름을 구성·검증했습니다.
- 별도 Ubuntu VM에 Prometheus·Grafana·node-exporter를 구축하고 운영 지표를 관리자 화면까지 연결했습니다.
- 실행 과정과 장애 원인, 복구 명령, 인수인계 기준을 작업 로그와 런북으로 문서화했습니다.

## 3. 시스템 아키텍처

```mermaid
flowchart LR
  Developer[Git push] --> Actions[GitHub Actions CI]
  Actions --> Registry[Docker Hub]
  Jenkins[Jenkins CD] --> K3S
  Registry --> K3S[k3s Cluster]

  User[Student / Admin] --> Traefik[Traefik Ingress]
  Traefik --> Frontend[React + Nginx]
  Traefik --> Backend[Express API]
  Backend --> MariaDB[(MariaDB + PVC)]

  K3S --> Exporter[node-exporter :9100]
  Exporter --> Prometheus[Prometheus :9090]
  Prometheus --> Grafana[Grafana :3000]
  Prometheus --> Admin[Admin Monitoring UI]
```

애플리케이션은 k3s VM에서 실행하고, 시계열 데이터가 서비스 자원을 잠식하지 않도록 Prometheus와 Grafana는 별도 모니터링 VM에 분리했습니다.

## 4. 배포와 운영 증거

### k3s 리소스와 영속 스토리지

![kubectl로 확인한 k3s 노드, MariaDB StatefulSet, PVC](docs/images/k3s-resources.png)

`kubectl get nodes`, `get all`, `get pvc`로 단일 노드의 Ready 상태와 MariaDB StatefulSet, 5Gi PVC의 Bound 상태를 확인했습니다. 데이터베이스를 단순 Pod가 아닌 영속 볼륨과 연결해 재시작 이후에도 데이터가 보존되도록 구성했습니다.

### Docker 이미지 아키텍처 불일치 해결

| 개발 환경에서 확인한 이미지 | k3s 노드에서 확인한 이미지 |
|---|---|
| ![amd64 이미지 확인](docs/images/docker-amd64.png) | ![arm64 이미지 확인](docs/images/docker-arm64.png) |

개발 PC에서 만든 이미지는 `amd64`, 초기 k3s 노드는 `arm64`로 확인되어 이미지 실행 조건이 맞지 않았습니다. `docker inspect` 결과를 근거로 원인을 분리하고, CI에서 배포 대상 플랫폼에 맞는 이미지를 빌드하도록 정리했습니다.

## 5. Observability — 수집에서 운영 판단까지

### Prometheus로 원시 지표 검증

![Prometheus PromQL 메모리 지표 조회](docs/images/prometheus-query.png)

Prometheus에 node-exporter target을 등록하고 `node_memory_MemAvailable_bytes` 같은 PromQL을 직접 실행해 수집 경로가 살아 있는지 먼저 검증했습니다.

### Grafana 대시보드 구성

![Grafana Node Exporter Full 대시보드](docs/images/grafana-dashboard.png)

Grafana에서는 CPU, 메모리, 디스크, 네트워크, uptime을 한 화면에 시각화했습니다. 지표가 ‘수집된다’에서 끝나지 않고 운영자가 변화 추이를 읽을 수 있도록 대시보드를 구성했습니다.

### 관리자 서비스 안으로 운영 정보 통합

| 인프라 요약 | 실시간 지표 |
|---|---|
| ![관리자 인프라 대시보드](docs/images/admin-dashboard.png) | ![관리자 실시간 지표](docs/images/admin-monitoring-metrics.png) |

관리자가 별도 도구의 주소를 외우지 않아도 k3s runtime, 모니터링 VM, node-exporter, Prometheus, Grafana, Jenkins, Traefik 상태를 서비스 안에서 확인하도록 구성했습니다. 원본 도구가 필요할 때는 Grafana·Prometheus·Targets 화면으로 바로 이동할 수 있습니다.

#### 장애 징후를 화면에서 드러내기

![디스크 위험과 Prometheus target 장애를 감지한 관리자 화면](docs/images/admin-monitoring-status.png)

이 화면은 성공 화면만 보여주지 않습니다. 루트 디스크 사용률 `94.5%`를 위험으로 분류하고 Prometheus target `0/3` 상태를 표시해, 운영자가 ‘무엇을 먼저 확인해야 하는지’ 판단할 수 있도록 했습니다.

<details>
<summary><strong>Prometheus target 상세 화면 보기</strong></summary>

![Prometheus target 상세 상태](docs/images/admin-prometheus-targets.png)

</details>

## 6. 관리자 기능

| 강의 CRUD | 공지 관리 |
|---|---|
| ![관리자 강의 관리](docs/images/admin-course-management.png) | ![관리자 공지 관리](docs/images/admin-notices.png) |

관리자 영역에서는 MariaDB의 강의를 조회·추가·수정·삭제하고 학생에게 노출되는 공지를 관리합니다. 애플리케이션 관리 기능과 인프라 모니터링을 같은 운영자 동선 안에 배치했습니다.

## 7. 핵심 문제 해결

### 동시 수강신청의 데이터 정합성

동시에 여러 요청이 들어오면 조회 시점과 저장 시점 사이에 정원이 초과될 수 있습니다. 트랜잭션 안에서 대상 강의를 `FOR UPDATE`로 잠그고 정원, 중복, 최대 3과목, 최대 18학점을 순서대로 검증했습니다. 조건을 통과하지 못하면 전체 작업을 롤백하고 HTTP 409와 구체적인 사유를 반환했습니다.

### 개발 환경과 배포 환경의 차이

프론트엔드는 Vite 빌드 후 Nginx로 정적 서빙하고 백엔드는 Express 독립 이미지로 패키징했습니다. DB 접속 정보와 API 경로를 환경변수로 분리했으며, 이미지 아키텍처를 명시해 로컬에서 성공한 이미지가 k3s에서 실행되지 않는 문제를 해결했습니다.

### CI와 CD의 책임 분리

GitHub Actions는 변경된 코드를 검증하고 이미지를 레지스트리에 게시하며, Jenkins는 k3s Deployment의 롤링 업데이트와 완료 확인을 담당합니다. 빌드와 배포 실패 지점을 분리해 원인 추적과 재실행 범위를 줄였습니다.

### 모니터링 장애 영역 분리

Prometheus의 시계열 저장 부하가 서비스 노드에 영향을 주지 않도록 별도 Ubuntu VM을 사용했습니다. node-exporter → Prometheus → Grafana/Admin UI로 이어지는 각 구간을 독립적으로 확인할 수 있어 수집 실패와 화면 오류를 구분할 수 있습니다.

## 8. 기술 스택

| 영역 | 기술 |
|---|---|
| Frontend | React, TypeScript, Vite, Tailwind CSS, Nginx |
| Backend / DB | Node.js, Express, MariaDB, mysql2 |
| Container / Orchestration | Docker, Docker Compose, k3s, Kubernetes, Traefik, PVC |
| CI/CD | GitHub Actions, Jenkins, Docker Hub |
| Observability | Prometheus, Grafana, node-exporter, PromQL |
| Infrastructure | Ubuntu Server, VMware/VirtualBox, SSH |

## 9. 배운 점

애플리케이션을 만드는 것과 운영 가능한 서비스를 만드는 것은 다른 문제였습니다. 코드뿐 아니라 이미지 아키텍처, 네트워크, 영속 스토리지, 환경변수, 배포 완료 확인과 관측 가능성을 하나의 흐름으로 연결하면서 DevOps의 핵심은 도구의 개수가 아니라 **재현 가능하고 확인 가능한 운영 과정**이라는 점을 배웠습니다.

---

이 저장소는 입사지원용 프로젝트 소개 페이지입니다. 전체 소스와 세부 작업 기록은 [원본 저장소](https://github.com/jhnet00/DragonUniv)에서 확인할 수 있습니다.
