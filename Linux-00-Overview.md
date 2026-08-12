# 리눅스 개요 (Linux Overview)

> GNU/Linux 개요, 커널·쉘 구조, 배포판 종류 및 특징

## 리눅스란?

- **운영체제(OS)**: 하드웨어를 제어하고 응용 프로그램이 동작하는 환경을 제공하는 소프트웨어
- **리눅스**: Unix 기반 오픈소스 운영체제 커널
- 1991년 **리누스 토르발스(Linus Torvalds)** 가 개발

---

## GNU/Linux 철학

| 원칙 | 내용 |
|------|------|
| Free Software | 소프트웨어를 자유롭게 사용, 복사, 수정, 배포 가능 |
| Open Source | 소스 코드가 공개됨 |
| GPL | GNU 일반 공중 사용 허가서 - 배포 시 소스 공개 의무 |

**GNU**: "GNU is Not Unix" - 유닉스 호환이지만 자유로운 소프트웨어 프로젝트

---

## 가상머신 (Virtual Machine)

하나의 물리 컴퓨터에서 여러 운영체제를 동시에 실행하는 기술

```
물리 컴퓨터
├── Windows 10 (호스트 OS)
│   └── VMware / VirtualBox
│       ├── Rocky Linux 9 (Server-A)
│       ├── Rocky Linux 9 (Server-B)
│       └── Rocky Linux 9 (Client-L)
```

| 소프트웨어 | 특징 |
|---------|------|
| VMware Workstation | 기업용, 안정적 |
| VirtualBox | 무료, 개인용 |

---

## 커널(Kernel)

운영체제의 핵심으로 하드웨어와 소프트웨어 사이의 중간 역할

```
사용자 프로그램
    ↓
  쉘(Shell)     ← 명령 해석기
    ↓
커널(Kernel)    ← 하드웨어 제어
    ↓
하드웨어 (CPU, Memory, Disk, Network)
```

### 커널 버전 확인

```bash
uname -r        # 커널 버전
uname -a        # 전체 시스템 정보
```

---

## 쉘(Shell)

사용자의 명령을 커널에게 전달하는 **명령 해석기**

```
사용자 → [쉘 입력] → 커널 → 하드웨어 → 결과 → 쉘 화면 출력
```

| 쉘 종류 | 특징 |
|---------|------|
| sh | 전통적인 Bourne Shell, POSIX 표준 |
| bash | Rocky Linux 기본 쉘, 자동완성, 히스토리 |
| zsh | 강력한 자동완성, oh-my-zsh 플러그인 |
| tcsh, ksh | 상업용 Unix 계열 |

```bash
# 현재 쉘 확인
echo $SHELL

# 사용 가능한 쉘 목록
cat /etc/shells

# 쉘 변경
chsh -s /bin/zsh
```

---

## 리눅스 배포판(Distribution)

리눅스 커널 + GNU 도구 + 패키지 관리자 + 설정 도구 묶음

| 계열 | 배포판 | 특징 |
|------|--------|------|
| Red Hat 계열 | RHEL, Rocky Linux, AlmaLinux, CentOS | 기업용, dnf 패키지 관리 |
| Debian 계열 | Ubuntu, Debian, Kali Linux | 개인/서버, apt 패키지 관리 |
| SUSE 계열 | openSUSE, SLES | 유럽 기업용 |
| Arch 계열 | Arch, Manjaro | 롤링 릴리즈, 최신 패키지 |

### Rocky Linux

- RHEL(Red Hat Enterprise Linux)의 완전한 호환 배포판
- CentOS 8 단종 이후 대안으로 등장
- 기업 환경에서 가장 많이 사용

```bash
# Rocky Linux 버전 확인
cat /etc/rocky-release
cat /etc/os-release
```

---

## 리눅스 디렉터리 구조 (FHS)

Filesystem Hierarchy Standard - 표준 디렉터리 구조

| 디렉터리 | 설명 |
|---------|------|
| `/` | 루트(최상위) 디렉터리 |
| `/root` | root 사용자 홈 디렉터리 |
| `/home` | 일반 사용자 홈 디렉터리 |
| `/etc` | 시스템 설정 파일 |
| `/bin`, `/usr/bin` | 사용자 명령어 |
| `/sbin`, `/usr/sbin` | 시스템 관리 명령어 |
| `/var` | 로그, 스풀 등 가변 데이터 |
| `/tmp` | 임시 파일 (재부팅 시 삭제) |
| `/dev` | 장치 파일 |
| `/proc` | 프로세스/커널 가상 파일시스템 |
| `/sys` | 커널 하드웨어 정보 |
| `/boot` | 커널, 부트로더 파일 |
| `/lib`, `/usr/lib` | 라이브러리 |
| `/opt` | 추가 소프트웨어 |
| `/mnt`, `/media` | 임시 마운트 포인트 |

---

## 패키지 관리 (dnf)

```bash
# 패키지 설치
dnf install -y httpd

# 패키지 삭제
dnf remove -y httpd

# 패키지 업데이트
dnf update -y httpd
dnf update -y          # 전체 업데이트

# 패키지 검색
dnf search httpd

# 패키지 정보
dnf info httpd

# 설치된 패키지 목록
rpm -qa
rpm -qa | grep httpd

# 패키지 파일 확인
rpm -ql httpd
```

---

## 기본 시스템 명령어

```bash
# 시스템 정보
uname -a            # 전체 시스템 정보
hostname            # 호스트명 확인
uptime              # 가동 시간 및 로드
who                 # 현재 로그인 사용자
w                   # 로그인 사용자 상세
last                # 최근 로그인 기록

# 프로세스
ps -ef              # 전체 프로세스
ps aux              # BSD 스타일
top                 # 실시간 프로세스 모니터링
htop                # top의 개선 버전
kill PID            # 프로세스 종료
kill -9 PID         # 강제 종료

# 네트워크
ip addr             # IP 주소 확인
ss -tuln            # 포트 확인
ping IP             # 네트워크 연결 테스트
netstat -tuln       # 네트워크 상태

# 디스크/메모리
df -h               # 디스크 사용량
du -sh 경로         # 디렉터리 크기
free -h             # 메모리 사용량
lsblk               # 블록 장치 목록
```

---

## 관련 페이지

- [Linux-01-Getting-Started.md](Linux-01-Getting-Started.md) — IP 설정, SELinux, SSH, 시스템 종료
- [Linux-02-Basic-Commands.md](Linux-02-Basic-Commands.md) — 기본 명령어 정리
