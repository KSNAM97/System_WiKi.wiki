# 네트워크 서비스 (DHCP, DNS)

> DHCP 서버 구성, DNS(named) zone 파일 설정, 클라이언트 테스트

## DHCP (Dynamic Host Configuration Protocol)

클라이언트에게 IP 주소, 서브넷 마스크, 게이트웨이, DNS 등을 자동으로 할당하는 프로토콜

### DHCP가 제공하는 주요 정보

- IP 주소
- Subnet Mask
- Default Gateway
- DNS Server 주소
- 임대 시간(Lease Time)

### DHCP 포트

| 포트 | 역할 |
|------|------|
| UDP 67 | DHCP 서버가 요청을 수신 |
| UDP 68 | DHCP 클라이언트가 응답을 수신 |

### DORA 과정

```
Client           DHCP Server
  │── Discover ─────>│   (IP 주소 요청 브로드캐스트)
  │<── Offer ────────│   (사용 가능한 IP 제안)
  │── Request ──────>│   (제안된 IP 수락 요청)
  │<── Ack ──────────│   (IP 주소 최종 할당)
```

### DHCP 서버 설치 및 설정

```bash
# 설치
dnf install -y dhcp-server

# 설정 파일
vi /etc/dhcp/dhcpd.conf
```

#### dhcpd.conf 예시

실습 환경 전체 설정 예시:

```
authoritative;                          # 이 서버가 해당 네트워크의 공식 DHCP 서버임을 선언
ddns-update-style none;                 # DNS 동적 업데이트 비활성화

subnet 192.168.10.0 netmask 255.255.255.0 {
    range 192.168.10.150 192.168.10.200;        # IP 할당 범위
    option routers 192.168.10.2;                # 게이트웨이
    option subnet-mask 255.255.255.0;           # 서브넷 마스크
    option domain-name-servers 192.168.10.2;    # DNS 서버
    option broadcast-address 192.168.10.255;    # 브로드캐스트 주소
    default-lease-time 86400;                   # 기본 임대 시간 (1일, 초 단위)
    max-lease-time 864000;                      # 최대 임대 시간 (10일)
}

# 특정 클라이언트에 고정 IP 할당
host client-pc {
    hardware ethernet 00:0C:29:xx:xx:xx;   # MAC 주소
    fixed-address 192.168.10.110;           # 고정 IP
}
```

> `authoritative` : 해당 서브넷에서 이 서버가 유일한 DHCP 서버임을 선언. 없으면 다른 DHCP 서버와 충돌 가능.

#### VMware 환경 주의사항

VMware는 자체 DHCP 서버를 내장하고 있다. 실습 시 VMware DHCP와 충돌이 발생할 수 있으므로:
- VMware의 가상 네트워크 편집기(Virtual Network Editor)에서 해당 네트워크의 DHCP 기능을 비활성화해야 한다.

#### Windows 클라이언트 명령

```cmd
ipconfig /all               # IP 정보 전체 확인 (MAC 주소, DHCP 서버 주소 포함)
ipconfig /release           # 현재 IP 반납 (DHCP 서버에 Release 전송)
ipconfig /renew             # 새 IP 요청 (DORA 과정 재실행)
```

#### Rocky Linux 클라이언트

Rocky 9에는 `dhcp-client`가 기본 내장되어 있다. NetworkManager가 자동으로 DHCP를 처리한다.

```bash
# nmconnection 파일에서 DHCP 방식 확인
cat /etc/NetworkManager/system-connections/eth0.nmconnection
# method=auto  → DHCP 자동 할당
```

```bash
# 서비스 시작
systemctl start dhcpd
systemctl enable dhcpd

# 방화벽 설정
firewall-cmd --permanent --add-port=67/udp    # DHCP 서버 포트
firewall-cmd --permanent --add-port=68/udp    # DHCP 클라이언트 포트
firewall-cmd --permanent --add-service=dhcp
firewall-cmd --reload

# 로그 확인
journalctl -u dhcpd --since "30 min ago"
cat /var/lib/dhcpd/dhcpd.leases
```

`dhcpd.leases` 파일 예시:

```
lease 192.168.10.150 {
    starts 3 2026/08/13 06:23:17;
    ends   4 2026/08/14 06:23:17;
    binding state active;
    hardware ethernet 00:0c:29:aa:bb:cc;
    client-hostname "client-win";
}
```

---

## DNS (Domain Name System)

도메인 이름을 IP 주소로 변환하는 시스템

```
사용자 → www.example.com → DNS 서버 → 192.168.10.100
```

### DNS 서버 종류

| 종류 | 설명 |
|------|------|
| 마스터(Primary) DNS | 도메인 정보를 직접 관리하는 원본 서버 |
| 슬레이브(Secondary) DNS | 마스터에서 데이터를 복제하는 백업 서버 |
| 캐싱(Caching) DNS | 다른 DNS 서버에 쿼리하고 결과를 캐시 |
| 포워딩(Forwarding) DNS | 쿼리를 다른 DNS 서버에 전달 |

### Master vs Secondary vs Caching 서버 비교

| 구분 | Master Name Server | Secondary Name Server | Caching Name Server |
|------|-------------------|----------------------|---------------------|
| 역할 | 원본 DNS 데이터 관리 | Master에서 데이터 복제 | 외부 질의 결과를 캐시 |
| zone 파일 보유 | 있음 (직접 수정 가능) | 있음 (복제본) | 없음 |
| 데이터 변경 | 수동 또는 자동으로 수정 | Master로부터만 복사 | 없음 |
| 용도 | 내부 도메인 운영 | 부하 분산, 백업 | 클라이언트 성능 향상 |

### DNS Caching Server 전용 설정

캐싱 전용 서버는 zone 파일 없이 forwarders만 설정한다. 클라이언트의 반복 질의 결과를 캐시에 저장하여 응답 속도를 향상시킨다.

```
# /etc/named.conf — 캐싱 전용 구성
options {
    listen-on port 53 { any; };
    allow-query     { any; };
    forwarders { 8.8.8.8; 8.8.4.4; };  # 상위 DNS로 전달
    recursion yes;
    dnssec-validation no;
};

# zone 파일 없이 hint zone만 존재
zone "." IN {
    type hint;
    file "named.ca";
};

include "/etc/named.rfc1912.zones";
include "/etc/named.root.key";
```

### BIND 설치 및 설정

DNS 테스트를 위해 HTTP/FTP 서버를 먼저 구성하는 경우가 많다:

```bash
# HTTP 서버 (nslookup 테스트용)
dnf install -y httpd
echo "Web Server" > /var/www/html/index.html
systemctl start httpd
curl http://localhost      # 동작 확인

# FTP 서버 (ftp 레코드 테스트용)
dnf install -y vsftpd
systemctl start vsftpd
```

```bash
# 설치
dnf install -y bind bind-utils

# 주요 설정 파일
/etc/named.conf          # 메인 설정 파일
/var/named/             # 존 파일 저장 디렉터리
```

#### /etc/named.conf 기본 설정

```
options {
    listen-on port 53 { any; };       # 모든 IP에서 수신
    listen-on-v6 { none; };           # IPv6 비활성화
    allow-query { any; };              # 모든 클라이언트 쿼리 허용
    forwarders { 8.8.8.8; 8.8.4.4; }; # 상위 DNS (구글)
    recursion yes;
    dnssec-validation no;              # DNSSEC 검증 비활성화 (실습 환경)
};

zone "example.com" IN {
    type master;
    file "example.com.zone";          # 존 파일
};

zone "10.168.192.in-addr.arpa" IN {  # 역방향 조회
    type master;
    file "192.168.10.rev";
};
```

#### named.rfc1912.zones를 이용한 방법

`/etc/named.conf`에 zone을 직접 쓰는 대신 `named.rfc1912.zones`에 추가하는 방법도 사용한다:

```bash
vi /etc/named.rfc1912.zones

# 정방향 zone 추가
zone "soldesk.com" IN {
    type master;
    file "soldesk.com.dns";
    allow-update { none; };
};

# 역방향 zone 추가
zone "10.168.192.in-addr.arpa" IN {
    type master;
    file "soldesk.com.rev";
    allow-update { none; };
};
```

### Zone 파일 개념

- **Domain(도메인)**: 인터넷에서 쓰는 이름 전체 구조
- **Zone(존)**: 해당 도메인 중에서 이 DNS 서버가 직접 관리하는 부분

```
/etc/named.conf  → 어떤 도메인을 관리할지 선언, zone 파일 위치 지정
/var/named/      → 실제 zone 파일이 저장되는 디렉터리
```

> zone 파일은 기본적으로 `/var/named/` 안에 생성해야 한다.
> `/etc/named.conf`의 `directory` 옵션이 `/var/named`로 설정되어 있기 때문.

| 구분 | 이름 | 설명 |
|------|------|------|
| 프로그램 이름 | BIND | DNS 서버 소프트웨어 이름 (패키지 이름) |
| 데몬(서비스) 이름 | named | 실제로 실행되는 DNS 서버 프로세스 이름 |
| 데이터 디렉터리 | /var/named/ | BIND(named)가 사용하는 zone 파일 저장 위치 |

#### 정방향 존 파일 (/var/named/example.com.zone)

```
$TTL    86400
@   IN  SOA     ns1.example.com. admin.example.com. (
                2024010101  ; Serial
                3600        ; Refresh
                900         ; Retry
                604800      ; Expire
                86400 )     ; Minimum TTL

; Name servers
@       IN  NS      ns1.example.com.
@       IN  NS      ns2.example.com.

; A records
ns1     IN  A       192.168.10.100
ns2     IN  A       192.168.10.200
www     IN  A       192.168.10.100
mail    IN  A       192.168.10.110
ftp     IN  A       192.168.10.120

; MX record
@       IN  MX  10  mail.example.com.
```

#### 역방향 존 파일 (/var/named/192.168.10.rev)

```
$TTL    86400
@   IN  SOA     ns1.example.com. admin.example.com. (
                2024010101
                3600
                900
                604800
                86400 )

@       IN  NS  ns1.example.com.
100     IN  PTR ns1.example.com.
100     IN  PTR www.example.com.
```

### Zone 파일 레코드 상세 설명

| 필드 | 설명 |
|------|------|
| `$TTL` | 다른 서버가 이 정보를 조회 후 캐시에 저장하는 시간. W(주)/D(일)/H(시간)/M(분) 사용 가능 |
| `SOA` | Start Of Authority. zone 파일의 시작을 의미. `@`는 현재 도메인명 |
| `serial` | zone 파일 변경 시마다 증가시키는 버전 번호. Secondary 서버가 변경 여부 판단에 사용. 형식: YYYYMMDD+순번 |
| `refresh` | Secondary 서버가 Master에 데이터 변경 여부를 확인하는 주기 (예: 1D = 하루마다 확인) |
| `retry` | Secondary 서버가 Master 접근 실패 시 재시도 간격 (예: 1H = 1시간 후 재시도) |
| `expire` | Master 접근 계속 실패 시 Secondary가 데이터를 더 이상 신뢰하지 않고 삭제하는 기간 (예: 1W = 1주일) |
| `minimum` | TTL이 명시되지 않은 레코드에 적용되는 최소 TTL 값 |
| `NS` | Nameserver Record. 이 도메인을 관리하는 DNS 서버 이름 지정. 끝에 `.` 필수 |
| `A` | Address Record. 도메인 이름 → IPv4 주소 변환 |
| `AAAA` | 도메인 이름 → IPv6 주소 변환 |
| `MX` | Mail Exchanger. 도메인의 메일 서버 지정 |
| `PTR` | Pointer Record. IP 주소 → 도메인 이름 변환 (역방향 DNS) |

```bash
# 설정 파일 문법 확인
named-checkconf
named-checkzone example.com /var/named/example.com.zone

# 서비스 시작
systemctl start named
systemctl enable named

# 방화벽 설정
firewall-cmd --permanent --add-service=dns
firewall-cmd --reload

# DNS 조회 테스트
nslookup www.example.com
nslookup www.example.com 192.168.10.100
dig @192.168.10.100 www.example.com
host www.example.com 192.168.10.100
```

### Zone 파일 권한 설정

```bash
# zone 파일 소유권 및 권한 설정 (named 프로세스가 읽을 수 있도록)
chown root:named /var/named/example.com.zone
chmod 640 /var/named/example.com.zone

# other에게 권한을 주지 않고 named 그룹만 읽을 수 있게 설정
# -rw-r----- root named ... example.com.zone
```

---

## 역방향 DNS (Reverse DNS)

- **정방향 DNS**: 도메인 → IP 주소 변환 (예: www.example.com → 192.168.10.100)
- **역방향 DNS**: IP 주소 → 도메인 이름 변환 (예: 192.168.10.100 → www.example.com)

### 역방향 DNS가 필요한 이유

**1. 메일 서버 신뢰성**

메일을 수신하는 SMTP 서버는 발신 서버의 역방향 DNS를 검사한다.
- PTR 레코드가 없거나 정방향 결과와 불일치하면 스팸으로 분류되거나 수신 거부된다.
- 이처럼 역방향 조회 후 다시 정방향으로 확인하는 방식을 **FCrDNS (Forward-confirmed Reverse DNS)** 라고 한다.

**2. 로그 분석 및 보안**

로그에는 IP만 기록되므로 역방향 DNS가 없으면 서버 파악이 어렵다.

```
# 역방향 DNS 없을 때
Failed password for 192.168.10.200

# 역방향 DNS 있을 때
Failed password for ftp.example.com
```

### PTR 레코드

- A 레코드: 도메인 요청 → IP 주소 변환
- PTR 레코드: A 레코드와 반대로 IP 주소 → 도메인 이름 변환

```bash
# 역방향 zone 설정 (/etc/named.conf에 추가)
zone "10.168.192.in-addr.arpa" IN {
    type master;
    file "example.com.rev";
};
```

```
# 역방향 존 파일 (/var/named/example.com.rev)
$TTL 1D
@   IN SOA ns.example.com. root.example.com. (
            2024010101  ; serial
            1D          ; refresh
            1H          ; retry
            1W          ; expire
            3H )        ; minimum
@       IN  NS  ns.example.com.
100     IN  PTR www.example.com.    # 192.168.10.100 → www.example.com
200     IN  PTR ftp.example.com.    # 192.168.10.200 → ftp.example.com
```

```bash
# 역방향 zone 파일 검증
named-checkzone 10.168.192.in-addr.arpa /var/named/example.com.rev

# 역방향 조회 테스트
nslookup 192.168.10.100 127.0.0.1
nslookup 192.168.10.200
```

---

### 클라이언트 DNS 설정

```bash
# /etc/resolv.conf 수정
vi /etc/resolv.conf
nameserver 192.168.10.100    # 1차 DNS
nameserver 8.8.8.8           # 2차 DNS (구글)
```

---

## 관련 페이지

- [Linux-10-Remote-Access.md](Linux-10-Remote-Access.md) — SSH, SCP, SFTP, FTP
- [Linux-Rocky9-vs-Rocky10.md](Linux-Rocky9-vs-Rocky10.md) — Rocky 9 vs 10 비교
