# 네트워크 서비스 (DHCP, DNS)

> DHCP 서버 구성, DNS(named) zone 파일 설정, 클라이언트 테스트

## DHCP (Dynamic Host Configuration Protocol)

클라이언트에게 IP 주소, 서브넷 마스크, 게이트웨이, DNS 등을 자동으로 할당하는 프로토콜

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

```
# 기본 설정
default-lease-time 600;
max-lease-time 7200;

# 서브넷 설정
subnet 192.168.10.0 netmask 255.255.255.0 {
    range 192.168.10.150 192.168.10.200;    # IP 할당 범위
    option routers 192.168.10.2;            # 게이트웨이
    option subnet-mask 255.255.255.0;       # 서브넷 마스크
    option domain-name-servers 192.168.10.2; # DNS 서버
    option domain-name "example.com";        # 도메인 이름
}

# 특정 클라이언트에 고정 IP 할당
host client-pc {
    hardware ethernet 00:0C:29:xx:xx:xx;   # MAC 주소
    fixed-address 192.168.10.110;           # 고정 IP
}
```

```bash
# 서비스 시작
systemctl start dhcpd
systemctl enable dhcpd

# 방화벽 설정
firewall-cmd --permanent --add-service=dhcp
firewall-cmd --reload

# 로그 확인
journalctl -u dhcpd --since "30 min ago"
cat /var/lib/dhcpd/dhcpd.leases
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

### BIND 설치 및 설정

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
    allow-query { any; };              # 모든 클라이언트 쿼리 허용
    forwarders { 8.8.8.8; 8.8.4.4; }; # 상위 DNS (구글)
    recursion yes;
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
