# 네트워크 파일시스템 (NFS, Samba)

> NFS 서버·클라이언트 설정, Samba 구성 (Linux↔Windows 파일 공유)

## NFS (Network File System)

리눅스/Unix 시스템 간 네트워크를 통해 디렉터리를 공유하는 프로토콜

### NFS 개념

NFS는 TCP/IP 네트워크를 통해 서버의 디렉터리를 클라이언트에서 마치 로컬 디스크처럼 사용할 수 있게 해주는 파일 공유 프로토콜이다.

- **서버** : 공유할 디렉터리를 `/etc/exports`에 등록하고 NFS 서비스를 실행
- **클라이언트** : 서버의 공유 디렉터리를 마운트하여 사용

| 항목 | 설명 |
|------|------|
| 포트 | 2049/tcp (NFS), 111/tcp·udp (RPC/rpcbind) |
| RPC | NFS는 RPC(Remote Procedure Call) 기반으로 동작. rpcbind(port 111)가 포트 중개 역할 |
| 패키지 | `nfs-utils` |

### NFS 서버 설정

```bash
# 설치
dnf install -y nfs-utils

# 서비스 시작 및 자동 시작
systemctl start nfs-server
systemctl enable nfs-server

# 공유 디렉터리 설정
mkdir -p /share/nfs
chmod 777 /share/nfs

vi /etc/exports
```

#### /etc/exports 형식

```
/share/nfs    *(rw,sync,no_root_squash)
/share/nfs    192.168.10.0/24(rw,sync)
/share/nfs    client-ip(옵션1,옵션2)
```

| 옵션 | 설명 |
|------|------|
| `rw` | 읽기/쓰기 허용 |
| `ro` | 읽기 전용 |
| `sync` | 즉시 디스크에 쓰기 |
| `no_root_squash` | 클라이언트 root를 서버 root로 매핑 |
| `root_squash` | 클라이언트 root를 nobody로 매핑 (기본값) |
| `all_squash` | 모든 클라이언트 사용자를 nobody로 매핑 (완전 익명화) |
| `no_subtree_check` | 하위 디렉터리 검사 비활성화 (성능 향상, 현재 기본값) |

```bash
# exports 적용
exportfs -a        # /etc/exports 설정 전체 적용
exportfs -r        # 재갱신 (설정 다시 읽기)
exportfs -v        # 현재 공유 목록 확인

# 방화벽 설정 (--permanent: 재부팅 후에도 유지. --reload 전까지 즉시 적용 안 됨)
firewall-cmd --permanent --add-service=nfs
firewall-cmd --permanent --add-service=rpc-bind
firewall-cmd --permanent --add-service=mountd
firewall-cmd --reload
```

### NFS 클라이언트 설정

```bash
# NFS 서버의 공유 목록 확인
showmount -e 서버IP
showmount -e 192.168.10.100

# 마운트 포인트 생성
mkdir /mnt/nfs

# 마운트
mount -t nfs 서버IP:/share/nfs /mnt/nfs
mount -t nfs 192.168.10.100:/share/nfs /mnt/nfs

# 마운트 확인
df -h | grep nfs

# 자동 마운트 (/etc/fstab)
echo "192.168.10.100:/share/nfs  /mnt/nfs  nfs  defaults  0  0" >> /etc/fstab
```

---

## NFS 실습 시나리오

### 시나리오 구성

- **Server-A** (192.168.10.100): NFS 서버, 추가 HDD 10G 장착
- **Server-B** (192.168.10.200): NFS 클라이언트 (4G 파티션 마운트)
- **Client-L** (192.168.10.130): NFS 클라이언트 (2G 파티션 마운트)

### 서버 측 설정 (Server-A)

```bash
# 1. 파티션 포맷
mkfs.ext4 /dev/sdb1    # 4G → Server-B용
mkfs.ext4 /dev/sdb2    # 2G → Client-L용

# 2. 마운트 디렉터리 생성 및 마운트
mkdir /NFS_SB           # Server-B용
mkdir /NFS_LC           # Client-L용
mount /dev/sdb1 /NFS_SB
mount /dev/sdb2 /NFS_LC

# 3. 방화벽 설정
firewall-cmd --permanent --add-port=2049/tcp
firewall-cmd --permanent --add-service=nfs
firewall-cmd --permanent --add-port=111/tcp
firewall-cmd --permanent --add-port=111/udp
firewall-cmd --permanent --add-service=rpc-bind
firewall-cmd --reload

# 4. /etc/exports 설정
vi /etc/exports
# /NFS_LC 192.168.10.130(rw,no_root_squash,sync)
# /NFS_SB 192.168.10.200(rw,no_root_squash,sync)

# 5. 적용 및 서비스 재시작
exportfs -ra
systemctl restart nfs-server

# 6. 공유 목록 확인
showmount -e
```

### 클라이언트 측 설정 (Server-B / Client-L)

```bash
# Server-B에서 4G 공유 마운트
dnf install -y nfs-utils
mkdir /NFS_SBC
mount -t nfs 192.168.10.100:/NFS_SB /NFS_SBC
df -h   # 마운트 확인

# 재부팅 후에도 유지되도록 /etc/fstab 등록
echo "192.168.10.100:/NFS_SB  /NFS_SBC  nfs  defaults  0  0" >> /etc/fstab

# Client-L에서 2G 공유 마운트 (sudo 권한으로)
sudo mkdir /NFS_CLINET
sudo mount -t nfs 192.168.10.100:/NFS_LC /NFS_CLINET
df -h   # 마운트 확인

# 파일 복사 테스트
sudo cp -r /etc/a* /NFS_CLINET/
ls -l /NFS_CLINET/
```

---

## Samba (SMB/CIFS)

리눅스와 Windows 간 파일/프린터 공유 프로토콜

### Windows Samba 서버를 Linux에서 마운트

Windows 공유 폴더(SMB 서버)를 Linux 클라이언트에서 접근하는 방법.

```bash
# Windows 공유 목록 확인
smbclient -L //192.168.10.50 -U Administrator

# 마운트 포인트 생성
mkdir /smbClient

# CIFS 마운트
mount -t cifs //192.168.10.50/winShare /smbClient \
    -o username=Administrator,password=비밀번호

# /etc/fstab 자동 마운트 등록
# //IP/공유명  /마운트포인트  cifs  username=유저,password=패스,iocharset=utf8,_netdev  0  0
```

> `_netdev` : 네트워크가 준비된 후 마운트하도록 지시하는 옵션

### Samba 서버 설정

Samba는 두 개의 데몬으로 구성된다:

| 데몬 | 포트 | 역할 |
|------|------|------|
| `smbd` | TCP 445, 139 | 파일/프린터 공유 (실제 데이터 전송) |
| `nmbd` | UDP 137, 138 | NetBIOS 이름 서비스 (이름 등록·탐색) |

```bash
# 설치 (samba* : samba, samba-client, samba-common 포함)
dnf install -y samba samba-client

# 서비스 시작
systemctl start smb nmb
systemctl enable smb nmb

# Samba 사용자 생성 (Linux 계정이 먼저 있어야 함)
useradd smbusr1
smbpasswd -a smbusr1     # Samba 비밀번호 설정
smbpasswd -e smbusr1     # 계정 활성화

# 공유 디렉터리 생성
mkdir -p /share/samba
chmod 777 /share/samba
chown smbusr1:smbusr1 /share/samba

# SELinux 컨텍스트 설정 (SELinux 활성화 시)
chcon -t samba_share_t /share/samba
```

#### /etc/samba/smb.conf 설정

그룹 기반 공유 설정 예시 (공유 디렉터리에 sticky bit 적용):

```bash
# 그룹 생성 및 사용자 추가
groupadd smbgrp
useradd -G smbgrp smbusr1
useradd -G smbgrp smbusr2
smbpasswd -a smbusr1
smbpasswd -a smbusr2

# 공유 디렉터리 설정 (sticky bit: 1777 → 자신의 파일만 삭제 가능)
mkdir -p /share/samba
chmod 1777 /share/samba     # sticky bit 설정
chgrp smbgrp /share/samba
```

```ini
[global]
    workgroup = WORKGROUP
    server string = Samba Server
    security = user

[shared]
    comment = Samba Share Directory
    path = /share/samba
    writable = yes
    browseable = yes
    guest ok = no
    valid users = @smbgrp      # @ : 그룹 지정
    force group = smbgrp
    create mask = 0660
    directory mask = 0770
```

> `create mask` / `directory mask`: 새로 생성되는 파일·디렉터리의 최대 권한 마스크

```bash
# 설정 파일 문법 확인
testparm

# 서비스 재시작
systemctl restart smb nmb

# 방화벽 설정
firewall-cmd --permanent --add-service=samba
firewall-cmd --reload
```

### Samba 클라이언트 (Linux에서 접속)

```bash
# 서버의 공유 목록 확인
smbclient -L //서버IP -U smbusr1

# 마운트
mkdir /mnt/samba
mount -t cifs //서버IP/shared /mnt/samba -o username=smbusr1,password=비밀번호

# 자동 마운트 (/etc/fstab)
echo "//192.168.10.100/shared  /mnt/samba  cifs  username=smbusr1,password=pass  0  0" >> /etc/fstab
```

### Windows에서 접속

1. 탐색기 주소창에 입력: `\\서버IP\shared`
2. 사용자 이름: smbusr1
3. 비밀번호: 설정한 Samba 비밀번호

---

## 관련 페이지

- [Linux-08-Storage-RAID-LVM.md](Linux-08-Storage-RAID-LVM.md) — RAID, LVM, Quota
- [Linux-10-Remote-Access.md](Linux-10-Remote-Access.md) — SSH, SCP, SFTP, FTP
