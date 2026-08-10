# Docker 01 - 도커 개요

> 컨테이너 기반 가상화 플랫폼 Docker의 핵심 개념 정리

## Docker란

- **2013년** Solomon Hykes가 Go 언어로 개발
- **컨테이너(Container)** 기술을 사용해 애플리케이션을 패키징하고 실행하는 플랫폼
- 운송 컨테이너처럼 **어디서든 동일한 환경**으로 애플리케이션 실행 가능

### Docker가 해결하는 문제

| 상황 | 기존 문제 |
|------|----------|
| 개발→운영 이관 | "내 컴퓨터에서는 됐는데..." |
| 라이브러리 버전 충돌 | A앱은 Python 3.8, B앱은 Python 3.11 필요 |
| 서버 환경 재현 | 동일한 설정을 여러 서버에 반복 구성 |

Docker는 이 모든 문제를 **이미지(Image)** 하나로 해결한다.

---

## Bare Metal / VM / Container 비교

```
[Bare Metal]          [VM]                   [Container]
━━━━━━━━━━━━         ━━━━━━━━━━━━           ━━━━━━━━━━━━
  App A B C            App  App              App  App
                       Libs Libs             Libs Libs
                       Guest Guest           Container Container
                       OS    OS              Engine(Docker)
  OS                   Hypervisor            Host OS
  Hardware             Hardware              Hardware
```

| 항목 | Bare Metal | VM | Container |
|------|-----------|-----|-----------|
| 격리 수준 | 없음 | 강함 (OS 수준) | 중간 (프로세스 수준) |
| 부팅 시간 | 분 | 분 | 초 |
| 이미지 크기 | - | GB | MB |
| 자원 효율 | 높음 | 낮음 | 높음 |
| 커널 공유 | - | 아니오 | 예 (Host OS 커널) |

---

## Docker Image & Container

| 개념 | 설명 |
|------|------|
| **Image** | 읽기 전용(Read-Only) 레이어 묶음. 실행 파일, 라이브러리, 설정 포함 |
| **Container** | Image에 쓰기 가능한 레이어를 추가해 실행 중인 인스턴스 |

### 이미지 레이어 구조

```
┌──────────────────────────┐  ← [COPY index.html]  (이미지 레이어 4)
├──────────────────────────┤  ← [RUN install nginx] (이미지 레이어 3)
├──────────────────────────┤  ← [RUN apt update]   (이미지 레이어 2)
├──────────────────────────┤  ← [Ubuntu Base Image] (이미지 레이어 1)
└──────────────────────────┘
```

- 각 레이어는 **캐시** 됨 → 이미 빌드된 레이어는 재사용
- 이미지는 **불변(Immutable)** — 컨테이너 실행 시 Writable Layer가 추가됨

### Dockerfile → Image → Container 흐름

```
Dockerfile
    ↓  docker build
  Image
    ↓  docker push         docker pull
  Registry ─────────────────────────
    ↓  docker run
 Container
```

---

## Linux 커널 격리 기술

Docker는 Linux 커널 기능을 사용해 격리를 구현한다.

### Namespace (프로세스 격리)

| Namespace | 격리 대상 |
|-----------|----------|
| PID | 프로세스 ID |
| Network | 네트워크 인터페이스, IP |
| UTS | 호스트명(hostname) |
| Mount | 파일시스템 마운트 포인트 |
| User | 사용자/그룹 ID |
| IPC | 프로세스 간 통신 |

### cgroups (자원 제한)

- CPU, Memory, I/O 사용량 제한 및 모니터링

### UnionFS / overlay2

- 여러 이미지 레이어를 **하나의 파일시스템**처럼 보이게 함
- 읽기 전용 레이어(lowerdir) + 쓰기 레이어(upperdir) → merged 뷰

---

## MSA (Micro Services Architecture)

- 기존 모놀리식: 하나의 큰 서버에 모든 기능
- MSA: 기능별로 독립된 서비스 컨테이너로 분리
- **Polyglot 아키텍처**: 서비스마다 다른 언어/DB 사용 가능

```
[웹 프론트]  [백엔드 API]  [인증 서비스]  [알림 서비스]
 nginx        Node.js        Python          Go
    ↕              ↕               ↕              ↕
 MySQL          Redis        PostgreSQL      RabbitMQ
```

---

## 관련 페이지

- [Docker-02-Container.md](Docker-02-Container.md) — Dockerfile, 이미지 빌드/실행
- [Docker-03-Using-Containers.md](Docker-03-Using-Containers.md) — 컨테이너 사용/관리
- [Docker-04-Resource-Limits.md](Docker-04-Resource-Limits.md) — 메모리/CPU 자원 제한
- [Docker-05-Storage.md](Docker-05-Storage.md) — 볼륨, 바인드 마운트
- [Docker-06-Network.md](Docker-06-Network.md) — 컨테이너 네트워크
- [Docker-07-YAML-Compose.md](Docker-07-YAML-Compose.md) — YAML 문법, Docker Compose
