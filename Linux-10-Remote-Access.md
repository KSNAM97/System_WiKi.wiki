# 원격 접속 (SSH, SCP, SFTP, vsFTP)

> SSH 키 인증, SCP/SFTP 파일 전송, vsftpd FTP 서버 설정

## SSH (Secure Shell)

암호화된 원격 터미널 접속 프로토콜 (포트 22)

### SSH 서버 설정

```bash
# 설치 확인
rpm -qa | grep openssh

# 설정 파일
vi /etc/ssh/sshd_config

# 주요 설정 옵션
Port 22                  # SSH 포트 (변경 가능)
PermitRootLogin yes      # root 로그인 허용
PasswordAuthentication yes  # 비밀번호 인증 허용
MaxAuthTries 6           # 최대 인증 시도 횟수
ClientAliveInterval 300  # 비활성 세션 유지 시간 (초)
AllowUsers user1 user2   # 특정 사용자만 허용

# 서비스 재시작
systemctl restart sshd

# 방화벽 설정
firewall-cmd --permanent --add-service=ssh
firewall-cmd --reload
```

### SSH 클라이언트 접속

```bash
# 기본 접속
ssh root@192.168.10.100
ssh -p 2222 user@서버IP    # 포트 변경 시

# 원격 명령 실행
ssh root@서버IP 'ls -l /etc'
ssh user@서버IP 'df -h'

# 접속 테스트
ssh -v root@서버IP         # 디버그 모드
```

---

## SSH 키 기반 인증

비밀번호 없이 공개키/개인키 쌍으로 인증. 보안성이 높고 자동화 스크립트에 필수.

### 키 생성 (클라이언트에서)

```bash
# RSA 4096비트 키 쌍 생성
ssh-keygen -t rsa -b 4096

# 저장 경로: 기본값 ~/.ssh/id_rsa (개인키), ~/.ssh/id_rsa.pub (공개키)
# 패스프레이즈: 비워두면 비밀번호 없이 접속 가능

# 키 목록 확인
ls -l ~/.ssh/
# id_rsa      ← 개인키 (절대 공유 금지, 권한 600 필수)
# id_rsa.pub  ← 공개키 (서버에 등록)
```

### 공개키 서버에 등록

```bash
# 방법1: ssh-copy-id (자동, 권장)
ssh-copy-id user@서버IP
ssh-copy-id -i ~/.ssh/id_rsa.pub user@서버IP

# 방법2: 수동 복사
cat ~/.ssh/id_rsa.pub | ssh user@서버IP 'cat >> ~/.ssh/authorized_keys'

# 서버에서 직접 작성
mkdir -p ~/.ssh
vi ~/.ssh/authorized_keys    # 공개키 내용 붙여넣기
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

### 키 인증 접속 테스트

```bash
ssh user@서버IP              # 비밀번호 없이 접속
ssh -i ~/.ssh/id_rsa user@서버IP   # 키 파일 명시
```

### sshd_config 키 인증 설정

```bash
vi /etc/ssh/sshd_config

PubkeyAuthentication yes          # 공개키 인증 허용
AuthorizedKeysFile .ssh/authorized_keys
PasswordAuthentication no         # 비밀번호 인증 비활성화 (키만 허용 시)

systemctl restart sshd
```

---

## ~/.ssh/config (클라이언트 설정)

자주 접속하는 서버를 별칭으로 등록해 접속 편의성을 높인다.

```bash
vi ~/.ssh/config
```

```
# 서버 별칭 설정
Host web1
    HostName 192.168.10.100
    User root
    Port 22
    IdentityFile ~/.ssh/id_rsa

Host db-server
    HostName 192.168.10.200
    User dbadmin
    Port 2222
    IdentityFile ~/.ssh/id_rsa
```

```bash
# 등록 후 단축 접속
ssh web1
ssh db-server

chmod 600 ~/.ssh/config    # 권한 설정 필수
```

---

## SCP (Secure Copy)

SSH를 이용한 파일 전송

```bash
# 형식
scp [옵션] [원본] [목적지]

# 로컬 → 원격 전송
scp /local/file.txt user@서버IP:/remote/path/
scp /etc/hosts root@192.168.10.200:/tmp/

# 원격 → 로컬 수신
scp user@서버IP:/remote/file.txt /local/path/
scp root@192.168.10.200:/etc/passwd /tmp/

# 디렉터리 전송 (-r)
scp -r /local/dir/ user@서버IP:/remote/

# 포트 변경 (-P 대문자)
scp -P 2222 file.txt user@서버IP:/tmp/

# 진행 상태 표시 (-v)
scp -v /bigfile.tar.gz user@서버IP:/backup/
```

---

## SFTP (SSH File Transfer Protocol)

SSH 기반의 안전한 FTP 대체 프로토콜

```bash
# SFTP 접속
sftp user@서버IP

# SFTP 명령어 (접속 후)
ls          # 원격 파일 목록
lls         # 로컬 파일 목록
pwd         # 원격 현재 위치
lpwd        # 로컬 현재 위치
cd /remote  # 원격 디렉터리 이동
lcd /local  # 로컬 디렉터리 이동

get 파일명  # 원격 → 로컬 다운로드
put 파일명  # 로컬 → 원격 업로드

get -r 디렉터리  # 디렉터리 다운로드
put -r 디렉터리  # 디렉터리 업로드

exit        # SFTP 종료
```

---

## vsFTP (Very Secure FTP)

리눅스에서 가장 많이 사용되는 FTP 서버

> FTP는 암호화가 없어 보안상 취약. 가능하면 SFTP 사용 권장.

### vsFTP 설치 및 설정

```bash
# 설치
dnf install -y vsftpd

# 서비스 시작
systemctl start vsftpd
systemctl enable vsftpd

# 설정 파일
vi /etc/vsftpd/vsftpd.conf
```

#### 주요 설정 옵션

```ini
# 익명 접속 (보안상 권장하지 않음)
anonymous_enable=NO

# 로컬 사용자 접속
local_enable=YES
write_enable=YES

# 업로드 허용
local_umask=022

# chroot (사용자를 홈 디렉터리에 가두기)
chroot_local_user=YES
allow_writeable_chroot=YES

# 패시브 모드 포트 범위
pasv_min_port=1024
pasv_max_port=1048

# 배너 메시지
ftpd_banner=Welcome to FTP Service
```

```bash
# 서비스 재시작
systemctl restart vsftpd

# 방화벽 설정
firewall-cmd --permanent --add-service=ftp
firewall-cmd --permanent --add-port=1024-1048/tcp   # 패시브 모드
firewall-cmd --reload
```

### FTP 클라이언트 접속

```bash
# Linux ftp 클라이언트
ftp 서버IP

# 접속 후 명령어
ls          # 파일 목록
get file    # 다운로드
put file    # 업로드
binary      # 바이너리 전송 모드
ascii       # ASCII 전송 모드
bye/quit    # 종료
```

---

## 관련 페이지

- [Linux-09-Network-Filesystems.md](Linux-09-Network-Filesystems.md) — NFS, Samba
- [Linux-11-Network-Services.md](Linux-11-Network-Services.md) — DHCP, DNS
