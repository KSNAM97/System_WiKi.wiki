# Docker 06 - 컨테이너 네트워크

> docker0 브리지, 포트 포워딩, 사용자 정의 네트워크

## Docker 기본 네트워크 구조

```
[Container 1]  [Container 2]
  eth0           eth0
    │               │
  veth pair     veth pair
    │               │
  ─────────────────────── docker0 (172.17.0.0/16)
                │
           ─────────────── ens160 (호스트 NIC)
                │
           외부 네트워크
```

- **docker0**: Docker 설치 시 자동 생성되는 가상 브리지 인터페이스 (기본 서브넷 172.17.0.0/16). L2 기반 통신(MAC 주소 기반)으로 스위치처럼 동작한다.
- **veth pair**: 컨테이너와 docker0를 연결하는 가상 이더넷 쌍. 컨테이너 생성 시 도커가 자동으로 생성한다.
- 컨테이너는 각자 `eth0`을 가지며, 이것이 veth를 통해 docker0에 연결됨

#### veth pair 동작 원리

컨테이너 내부 네트워크는 호스트 OS와 격리되어 있으므로, 내부 eth0와 호스트를 연결할 가상 케이블이 필요하다.

```
컨테이너1 eth0 ── veth ──┐
컨테이너2 eth0 ── veth ──┤── docker0 ── ens160 ── 외부 네트워크
컨테이너3 eth0 ── veth ──┘
```

1. docker가 veth pair 두 개 생성
2. 한쪽은 컨테이너 내부 eth0에 연결
3. 반대쪽은 호스트의 docker0 브리지에 연결

```bash
# docker0 확인
ip addr show docker0
brctl show        # bridge-utils 패키지 필요
```

### brctl show 출력 설명

```
bridge name        bridge id           STP enabled    interfaces
br-f9f4654680bf    8000.163887ebfce9   no             veth0bd3034
docker0            8000.cec08f0f2899   no             veth258c9b6
```

| 컬럼 | 설명 |
|------|------|
| bridge name | 브리지 이름 (`docker0` = 기본, `br-랜덤ID` = 사용자 정의) |
| bridge id | 브리지를 식별하는 고유 ID (MAC 주소 기반) |
| STP enabled | Spanning Tree Protocol 활성화 여부. 도커는 루프 구조가 없으므로 `no` |
| interfaces | 브리지에 연결된 veth 인터페이스 목록 |

---

## 포트 포워딩

컨테이너 내부 포트를 호스트 포트와 연결(bind)하여 외부 PC, 브라우저 등에서 컨테이너 서비스에 접근할 수 있게 하는 기능이다. 도커는 내부적으로 **iptables NAT 규칙**을 자동으로 생성하여 호스트 포트 → 컨테이너 포트로 트래픽을 전달한다.

### 포트 바인딩하지 않으면

컨테이너 내부에서는 서비스가 정상 동작하지만, 호스트 외부에서는 접근할 수 없다. docker0는 컨테이너 내부 네트워크(172.17.x.x)이며 외부 PC에서는 이 네트워크로 직접 접근이 불가하다.

```bash
# 외부 접근 불가 (포트 미지정)
docker run -d nginx

# 외부 접근 가능
docker run -d -p 8080:80 nginx
```

### 포트 포워딩 동작 흐름

```
1) 컨테이너 Nginx가 내부 포트 80에서 대기
2) docker run -p 8080:80 으로 실행
3) 도커가 iptables NAT 규칙 자동 생성 (DNAT)
4) 외부 요청이 호스트 8080으로 들어옴
5) 도커가 NAT 변환하여 컨테이너 80 포트로 전달
6) 컨테이너가 응답 → 도커 NAT → 외부로 반환
```

### 옵션 종류

| 옵션 | 설명 |
|------|------|
| `-p 호스트:컨테이너` | 지정 포트 포워딩 |
| `-p 컨테이너` | 호스트 포트 랜덤 할당 |
| `-P` | EXPOSE된 모든 포트를 랜덤 호스트 포트로 |

### 예시

```bash
# 명시적 포트 지정
docker run -d --name web_port1 -p 80:80 nginx:latest

# 랜덤 호스트 포트 (32768 등 자동 할당)
docker run -d --name web_port2 -p 80 nginx:latest

# EXPOSE 기반 자동 할당
docker run -d --name web_port3 -P nginx:latest

# 포트 매핑 확인
docker port web_port2
```

---

## 네트워크 유형

```bash
# 네트워크 목록
docker network ls
```

| 네트워크 | 드라이버 | 설명 |
|---------|---------|------|
| bridge | bridge | 기본. 컨테이너 독립 IP |
| host | host | 호스트 네트워크 공유 |
| none | null | 네트워크 없음 |

---

## 사용자 정의 네트워크 (User-defined Bridge)

기본 docker0와 달리 **DNS 기반 컨테이너 이름 조회** 지원.

```bash
# 기본 사용자 정의 브리지 생성
docker network create webnet

# 서브넷/게이트웨이 지정
docker network create \
    --driver bridge \
    --subnet 192.168.100.0/24 \
    --gateway 192.168.100.254 \
    mynet

# 네트워크 상세 정보
docker network inspect webnet

# 컨테이너를 특정 네트워크에 연결해서 실행
docker run -d --name db --network webnet mysql:latest

# 실행 중인 컨테이너에 네트워크 추가 연결
docker network connect webnet web1

# 네트워크 연결 해제
docker network disconnect webnet web1

# 네트워크 삭제
docker network rm webnet
```

### 고급형 컨테이너 실행 (IP 고정)

```bash
# --ip로 컨테이너 IP 고정 지정
docker run -d --name appjs \
    --net mynet \
    --ip 192.168.100.100 \
    -p 8080:8080 \
    node-app
```

### 사용자 정의 네트워크 장점

```bash
# 기본 docker0 에서는 IP로만 통신 가능
ping -c 3 172.17.0.2

# 사용자 정의 네트워크에서는 이름으로 통신 가능
ping -c 3 db        # 컨테이너 이름으로 DNS 조회
ping -c 3 web1
```

### 네트워크를 추가해서 사용하는 이유

**서비스 분리**
- web 서버는 webnet, db 서버는 dbnet 등 목적별로 분리
- 필요한 경우에만 서로 연결

**보안 및 트래픽 분리**
- 특정 네트워크끼리만 통신하도록 구성 가능
- DB가 외부에 직접 노출되지 않도록 격리

---

## 실습: MySQL + PHP 웹앱

```bash
# 사용자 정의 네트워크 생성
docker network create webnet

# MySQL (네트워크 내부, 포트 미공개)
docker run -d \
    --name mysql_db \
    --network webnet \
    -e MYSQL_ROOT_PASSWORD=admin1234 \
    -e MYSQL_DATABASE=appdb \
    mysql:latest

# PHP 웹 서버 (포트 공개)
docker run -d \
    --name web \
    --network webnet \
    -p 8080:80 \
    php:8.2-apache

# PHP에서 MySQL 접속 시
# $host = "mysql_db";  ← 컨테이너 이름이 곧 hostname
```

---

## 관련 페이지

- [Docker-05-Storage.md](Docker-05-Storage.md) — 볼륨, 바인드 마운트
- [Docker-07-YAML-Compose.md](Docker-07-YAML-Compose.md) — Docker Compose 네트워크 설정
