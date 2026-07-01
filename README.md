# Dragon University

> 수강신청 서비스의 데이터 정합성부터 컨테이너 배포, CI/CD, 모니터링까지 연결한 2인 DevOps 프로젝트

<p align="center">
  <img src="docs/images/main.png" alt="Dragon University 메인 화면" width="760" />
</p>

## 프로젝트 한눈에 보기

| 구분 | 내용 |
|---|---|
| 기간 | 2026.05 - 2026.06 |
| 인원 | 2명 |
| 나의 역할 | DB/API, Docker, CI/CD, 모니터링 인프라 |
| 핵심 목표 | 수강신청 서비스를 운영 가능한 형태로 패키징하고 k3s에 자동 배포 |
| 원본 프로젝트 | [jhnet00/DragonUniv](https://github.com/jhnet00/DragonUniv) |

## 서비스 화면

| 학생 로그인 | 수강신청 |
|---|---|
| ![학생 로그인](docs/images/login-student.png) | ![수강신청](docs/images/board.png) |

| 관리자 로그인 | 랜딩 페이지 |
|---|---|
| ![관리자 로그인](docs/images/login-admin.png) | ![랜딩 페이지](docs/images/landing.png) |

## 제가 맡은 일

- MariaDB 스키마·seed 데이터와 Express API를 설계했습니다.
- 수강신청 시 강의 행을 `FOR UPDATE`로 잠그고, 정원·중복·과목 수·최대 학점을 하나의 트랜잭션에서 검증했습니다.
- React/Vite 프론트엔드와 API를 연동하고, 환경변수로 배포 주소를 주입할 수 있게 구성했습니다.
- 프론트엔드와 백엔드를 각각 Docker 이미지로 만들고, GitHub Actions에서 빌드·Docker Hub 푸시가 이뤄지도록 구성했습니다.
- Jenkins가 변경을 감지해 k3s Deployment를 롤링 업데이트하는 CD 파이프라인을 구현했습니다.
- 별도 Ubuntu VM에 Prometheus와 Grafana를 구축하고 node-exporter로 애플리케이션 노드의 자원을 관찰했습니다.

## 아키텍처

```mermaid
flowchart LR
  Dev[Git push] --> GHA[GitHub Actions CI]
  GHA --> Hub[Docker Hub]
  Jenkins[Jenkins CD] --> K3S[k3s Cluster]
  Hub --> K3S
  K3S --> FE[React + Nginx]
  K3S --> API[Express API]
  API --> DB[(MariaDB)]
  Monitor[Prometheus + Grafana VM] -->|node-exporter| K3S
```

## 핵심 문제 해결

### 1. 동시 수강신청에서 데이터 정합성 지키기

신청 가능 여부를 조회한 뒤 저장하는 단순 구조는 동시에 요청이 들어오면 정원을 초과할 수 있습니다. 트랜잭션 안에서 대상 강의를 `FOR UPDATE`로 잠그고 정원, 중복 신청, 최대 3과목, 최대 18학점을 차례로 검증했습니다. 실패 시 전체 작업을 롤백하고 HTTP 409로 구체적인 사유를 반환하도록 설계했습니다.

### 2. 개발 환경과 배포 환경의 차이 줄이기

프론트엔드는 Vite 빌드 후 Nginx로 정적 서빙하고, 백엔드는 Express를 독립 이미지로 패키징했습니다. DB 접속 정보와 API 기준 경로를 환경변수로 분리해 로컬 MariaDB와 k3s 환경에서 같은 이미지를 사용할 수 있게 했습니다.

### 3. CI와 CD의 책임 분리

GitHub Actions는 `linux/amd64` 이미지를 빌드해 레지스트리에 게시하고, Jenkins는 k3s의 롤링 업데이트와 완료 확인을 담당하도록 나눴습니다. Jenkins VM과 k3s VM 사이의 Host-Only 네트워크, kubeconfig, TLS SAN 문제를 해결해 원격 배포 경로를 완성했습니다.

### 4. 서비스와 모니터링 장애 영역 분리

Prometheus의 시계열 데이터가 서비스 노드 자원을 잠식하지 않도록 별도 20GB Ubuntu VM에 Prometheus/Grafana를 설치했습니다. 두 VM의 node-exporter를 수집 대상으로 등록하고 `up` 지표로 연결 상태를 검증했습니다.

## 기술 스택

| 영역 | 기술 |
|---|---|
| Frontend | React, TypeScript, Vite, Tailwind CSS, Nginx |
| Backend / DB | Node.js, Express, MariaDB, mysql2 |
| Container / Orchestration | Docker, Docker Compose, k3s, Kubernetes, Traefik |
| CI/CD | GitHub Actions, Jenkins, Docker Hub |
| Observability | Prometheus, Grafana, node-exporter |
| Infrastructure | Ubuntu Server, VMware/VirtualBox |

## 배운 점

애플리케이션을 만드는 것과 운영 가능한 서비스를 만드는 것은 다른 문제였습니다. 이미지의 아키텍처, 네트워크 경로, 인증서, 환경변수, 배포 완료 확인, 관측 가능성까지 하나의 전달 흐름으로 연결하면서 DevOps의 핵심은 도구의 개수가 아니라 **재현 가능하고 확인 가능한 배포 과정**이라는 점을 배웠습니다.

## Repository 안내

이 저장소는 입사지원용 프로젝트 소개 페이지입니다. 전체 소스와 세부 작업 기록은 [원본 저장소](https://github.com/jhnet00/DragonUniv)에서 확인할 수 있습니다.
