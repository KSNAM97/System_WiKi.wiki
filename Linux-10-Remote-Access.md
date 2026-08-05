# 원격 접속 (SSH, SCP, SFTP, vsFTP)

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
