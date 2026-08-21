# Docker 04 - 컨테이너 자원 제한

> 메모리, CPU 자원 제한 및 모니터링

## 컨테이너 리소스 제한 개요

컨테이너는 기본적으로 CPU, RAM, 디스크 사용량에 제한이 없다. 하나의 컨테이너가 호스트 자원을 독점하면 같은 호스트의 다른 컨테이너 전체가 영향을 받는다. 서비스 운영 시에는 반드시 자원 제한 옵션을 사용해야 한다.

```
Docker Host
├── Web 컨테이너   ← 메모리/CPU 제한 적용
├── DB 컨테이너    ← 메모리/CPU 제한 적용
└── WAS 컨테이너   ← 메모리/CPU 제한 적용
```

---

## 메모리 모니터링 — free -m

```bash
free -m
```

```
              total  used  free  shared  buff/cache  available
Mem:           7756  1234  5012      20        1509       6300
Swap:          2047     0  2047
```

| 필드 | 설명 |
|------|------|
| total | 전체 물리 메모리 크기 |
| used | 현재 사용 중인 메모리 |
| free | 완전히 비어있는 메모리 |
| shared | 여러 프로세스가 공유하는 메모리 |
| buff/cache | 커널 버퍼/캐시 (필요 시 해제 가능) |
| available | 실제 사용 가능한 메모리 (free + 해제 가능한 캐시) |

---

## 메모리 제한

### 주요 옵션

| 옵션 | 설명 |
|------|------|
| `-m`, `--memory` | 최대 메모리 사용량 |
| `--memory-swap` | 메모리 + 스왑 합산 최대치 |
| `--memory-reservation` | 소프트 제한 (권장 최소값) |
| `--oom-kill-disable` | OOM Killer 비활성화 |

### 예시

```bash
# 최대 300MB 메모리 제한
docker run -d --name ex-memory -m 300m nginx:1.14

# 메모리 200m, 스왑 포함 300m (스왑 = 300m - 200m = 100m)
docker run -d --name ex-swap -m 200m --memory-swap 300m nginx:1.14

# 소프트 제한 (최대 1g, 권장 500m)
docker run -d --name ex-reservation -m 1g --memory-reservation 500m nginx:1.14

# OOM Killer 끄기 (메모리 초과해도 죽지 않음 - 주의)
docker run -d --name ex-oom -m 150m --oom-kill-disable nginx:1.14
```

### Swap 자동 2배 할당

`--memory-swap`을 설정하지 않으면 Docker가 **스왑을 메모리 제한의 2배로 자동 설정**한다.

```bash
# -m 100m → 스왑 자동 200m 설정
# 150m 사용 시도 → 성공 (스왑 영역 사용)
docker run --rm -m 100m stress_img:latest stress --vm 1 --vm-bytes 150m -t 5

# --memory-swap=100m 명시 → 스왑 포함 100m 제한
# 150m 사용 시도 → OOM (SIGKILL, exit 9)
docker run --rm -m 100m --memory-swap=100m stress_img:latest stress --vm 1 --vm-bytes 150m -t 5
```

| 설정 | 동작 |
|------|------|
| `-m 100m` (swap 미설정) | 스왑 = 200m 자동 할당 → 150m 사용 가능 |
| `-m 100m --memory-swap=100m` | 스왑 포함 100m → 150m 시도 시 OOM |

### OOM 테스트

```bash
# 100m 제한에서 150m 사용 시도 → SIGKILL (OOM)
docker run --rm -m 100m --memory-swap=100m stress_img:latest \
    stress --vm 1 --vm-bytes 150m -t 5
```

---

## CPU 제한

### 주요 옵션

| 옵션 | 설명 |
|------|------|
| `--cpus` | 사용 가능한 CPU 코어 수 (소수점 가능) |
| `--cpuset-cpus` | 사용할 CPU 코어 번호 지정 |
| `--cpu-shares` (`-c`) | 상대적 CPU 비중 (기본값 1024) |

### 예시

```bash
# 0.5 코어만 사용 가능
docker run -d --cpus=".5" rockylinux:9

# CPU 0~3번 코어만 사용
docker run -d --cpuset-cpus 0-3 rockylinux:9

# CPU 비중 2048 (기본 1024의 2배)
docker run -d --cpu-shares 2048 rockylinux:9
```

### cpu-shares 비율 계산

| 컨테이너 | cpu-shares | 비율 |
|----------|-----------|------|
| A | 1024 | 1024/3584 = 28% |
| B | 2048 | 2048/3584 = 57% |
| C | 512 | 512/3584 = 14% |
| **합계** | **3584** | **100%** |

> cpu-shares는 경쟁 상황(CPU 포화 시)에만 적용된다. 여유가 있으면 제한 없이 사용 가능.

---

## 모니터링

### docker stats

```bash
# 실시간 자원 사용량
docker stats

# 특정 컨테이너만
docker stats nginx_web mysql_db

# 1회만 출력 (스크립트용)
docker stats --no-stream
```

출력 필드: `CONTAINER ID`, `NAME`, `CPU %`, `MEM USAGE / LIMIT`, `NET I/O`, `BLOCK I/O`

### docker events

```bash
# 실시간 도커 이벤트 스트림
docker events

# 특정 컨테이너/이미지 필터링
docker events -f container=web        # 컨테이너 이름으로 필터
docker events -f image=nginx          # 이미지 이름으로 필터

# 시간 범위 지정
docker events --since "2026-08-10T10:00:00"
```

컨테이너 stop 이벤트 예시:

```
container kill  <ID>  (signal=3)
network disconnect ...
container stop  <ID>
container die   <ID>  (exitCode=0)
```

| 시그널 | 번호 | 설명 |
|--------|------|------|
| SIGTERM | 15 | 정상 종료 요청 (프로그램이 정리 작업 수행 가능) |
| SIGQUIT | 3 | 종료 + 코어 덤프 생성 |
| SIGKILL | 9 | 즉시 강제 종료 (거부 불가, OOM 시 커널이 전송) |

```bash
# CPU 코어 수 확인
nproc
```

---

## stress 도구 활용

### EPEL 설치 및 Dockerfile

```bash
# Rocky Linux에서 EPEL 저장소 활성화 후 stress 설치
sudo dnf install -y epel-release
sudo dnf install -y stress
```

**`dockerfile`** (확장자 없이 소문자로 작성):

```dockerfile
FROM rockylinux:9

RUN dnf update -y && \
    dnf install -y epel-release && \
    dnf install stress -y && \
    dnf clean all

CMD ["/bin/sh", "-c", "stress -c 2"]
```

```bash
docker build -t stress_img:latest .
```

### stress 주요 옵션

| 옵션 | 설명 | 예시 |
|------|------|------|
| `-c N` | CPU 부하 워커 N개 실행 | `-c 2` |
| `--vm N` | 메모리 워커 N개 실행 | `--vm 1` |
| `--vm-bytes SIZE` | 워커당 메모리 사용량 | `--vm-bytes 500m` |
| `-i N` | 디스크 I/O 워커 N개 | `-i 2` |
| `-d N` | 프로세스(fork) 워커 N개 | `-d 1` |
| `-t SEC` | 실행 시간 (초) | `-t 10` |

```bash
# CPU 1코어 부하
docker run --rm stress_img:latest stress -c 1

# 메모리 2GB 부하 (20초)
docker run --rm stress_img:latest stress --vm 2 --vm-bytes 1G -t 20

# 디스크 I/O 부하
docker run --rm stress_img:latest stress -i 2 -t 10

# 메모리 제한과 함께 테스트
docker run --rm -m 100m --memory-swap=100m stress_img:latest \
    stress --vm 1 --vm-bytes 150m -t 5
```

> `--rm` : 컨테이너 종료 후 자동 삭제 (테스트 후 정리 불필요)

### htop — CPU 코어별 시각적 모니터링

```bash
# Rocky Linux에 htop 설치 (EPEL 필요)
sudo dnf install -y htop

htop
```

- 상단 막대: CPU 코어별 사용률 시각화
- stress 실행 중 별도 터미널에서 htop 실행하여 실시간 확인

---

## 관련 페이지

- [Docker-03-Using-Containers.md](Docker-03-Using-Containers.md) — 컨테이너 생명주기
- [Docker-05-Storage.md](Docker-05-Storage.md) — 볼륨, 바인드 마운트
