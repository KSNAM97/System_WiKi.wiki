# Shell Script: 변수와 환경변수

> 변수 선언·참조, 환경변수, readonly, 특수변수, 조건부 확장, date 형식

## 커널(Kernel)과 쉘(Shell)

### 커널(Kernel)
- 운영체제의 핵심 부분으로 CPU, 메모리, 디스크, 네트워크 등 하드웨어를 직접 제어
- 응용 프로그램이 하드웨어를 직접 사용할 수 없어 커널이 중간에서 자원을 관리
- 대표 기능: 프로세스 관리, 메모리 관리, 파일 시스템 관리, 네트워크/디바이스 관리

### 쉘(Shell)
사용자가 입력한 명령을 커널에게 전달하는 번역기(명령 해석기)

```
흐름: 사용자 입력 → 쉘 → 커널 → 하드웨어 → 결과를 쉘이 화면에 출력
```

| 쉘 종류 | 특징 |
|---------|------|
| sh | 가장 기본적인 전통적인 유닉스 쉘, POSIX 표준 스크립트 |
| bash | 대부분 리눅스 배포판 기본 쉘, 자동완성/히스토리/배열/함수 지원 |
| zsh | bash보다 강력한 자동완성, oh-my-zsh 플러그인 |
| ksh | 상업용 Unix 계열에서 사용, sh와 bash 중간 기능 |

### 쉘 확인 및 변경
```bash
# 현재 사용 중인 쉘 확인
echo $SHELL

# 사용 가능한 쉘 목록
cat /etc/shells

# 추가 쉘 설치
dnf install -y csh zsh tcsh

# 로그인 쉘 변경
sudo chsh guest           # guest 계정의 쉘 변경
sudo chsh -s /bin/bash guest

# 현재 세션에서 즉시 적용
exec /bin/bash
```

### GUI ↔ CLI 환경 전환
```bash
# GUI → CLI
systemctl set-default multi-user.target
reboot

# CLI → GUI
systemctl set-default graphical.target
reboot
```

---

## 쉘 스크립트(Shell Script)

쉘에서 사용하는 명령어들을 파일로 묶어 자동 실행하는 프로그램

- 확장자: `.sh`
- 사용 이유: 반복 작업 자동화, 여러 명령을 순서대로 실행, cron과 함께 정기 실행

```bash
#!/bin/bash
tar cvf /backup/log_$(date +%F).tar /var/log
```

---

## Bash 변수

### 변수 선언 및 사용

```bash
# 변수 선언 (= 앞뒤에 공백 없음)
name="hong"
age=20

# 변수 참조
echo $name
echo $age
echo "$name is $age years old"

# 명령 치환 - 명령 결과를 변수에 저장
today=$(date)
today=$(date +%F)

# 산술 연산
num1=10
num2=20
echo $((num1 + num2))   # 30
```

### 변수명 규칙

| 항목 | 규칙 |
|------|------|
| 사용 가능 문자 | 영문자(a-z, A-Z), 숫자(0-9), 언더바(_) |
| 시작 문자 | 문자 또는 언더바만 가능 (숫자로 시작 불가) |
| 공백 | 변수명에 공백 불가 |
| 특수문자 | `!`, `@`, `$`, `%` 등 사용 불가 |
| 대소문자 구분 | NAME과 name은 다른 변수 |
| 예약어 | if, then, fi, for, do, done, case 등 사용 불가 |

### 실습 예제

```bash
# EX1) 변수 두 개 공백으로 출력
a=hello; b=world
echo $a $b          # hello world

# EX4) 날짜를 변수에 저장
today=$(date)
echo $today

# EX11) ls -l 결과의 줄 수를 변수에 저장
cnt=$(ls -l | wc -l)
echo $cnt

# EX12) 변수로 디렉터리 및 파일 생성
dir="/temp/testdir"
mkdir -p $dir
touch "$dir/test.txt"
```

### wc 명령어

```bash
# Word Count - 줄 수, 단어 수, 문자 수 계산
ls -l | wc        # 줄수 단어수 바이트수
ls -l | wc -l     # 줄 수 (lines)
ls -l | wc -w     # 단어 수 (words)
ls -l | wc -c     # 바이트 수 (bytes)
ls -l | wc -m     # 문자 수 (characters)
```

---

## 환경 변수 (Environment Variable)

쉘과 그 쉘에서 실행되는 프로그램 전체에 영향을 주는 설정 값

### 일반 변수 vs 환경 변수

| 구분 | 일반 변수 | 환경 변수 |
|------|----------|----------|
| 유효 범위 | 현재 쉘 안에서만 | 현재 쉘 + 자식 프로세스 |
| 선언 방법 | `name=value` | `export name=value` |
| 확인 방법 | `echo $name` | `env \| grep name` |

### 주요 환경 변수

| 변수 | 설명 | 예시 |
|------|------|------|
| PATH | 명령어 탐색 경로 | `/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin` |
| HOME | 홈 디렉터리 경로 | `/root` |
| USER | 현재 로그인 사용자 | `root` |
| SHELL | 기본 쉘 경로 | `/bin/bash` |
| LANG | 시스템 기본 언어 | `ko_KR.UTF-8` |
| PS1 | 프롬프트 형식 | `[\u@\h \W]\$` |

### 환경 변수 사용

```bash
# 환경 변수 출력
echo $PATH
echo $HOME
echo $USER

# 환경 변수로 승격
NAME=lee
export NAME           # 방법 1 (선언 후 승격)
export NAME=lee       # 방법 2 (동시에)

# 환경 변수 확인
env
env | grep NAME

# 환경 변수 삭제
unset NAME

# PATH 복구 (예시)
export PATH=/root/.local/bin:/root/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin
```

### 프롬프트(PS1) 변수

```bash
# PS1 특수 문자
# \u : 현재 사용자 이름
# \h : 호스트 이름의 첫 번째 부분
# \W : 현재 작업 디렉터리의 마지막 이름
# \w : 현재 작업 디렉터리의 전체 이름
# \$ : root는 #, 일반 사용자는 $
# \t : 현재 시간 HH:MM:SS
# \d : 현재 날짜

# 현재 PS1 확인
echo $PS1        # [\u@\h \W]\$

# 프롬프트 변경
PS1='[TEST] '
PS1='\h:\W \$ '                     # Server-A:~ #
PS1='[\t \u@\h \W]\$ '              # [11:30:25 root@Server-A ~]#

# .bashrc에 영구 저장
vi ~/.bashrc
PS1='[\u@\h \W]\$ '
source ~/.bashrc
```

## 변수 기본값 / 조건부 확장

변수가 없거나 빈 값일 때 대체 값을 제공하는 패턴.

| 구문 | 의미 |
|------|------|
| `${var:-default}` | var가 없거나 빈 값이면 default 사용 (변수는 변경 안 됨) |
| `${var:=default}` | var가 없거나 빈 값이면 default로 설정하고 사용 |
| `${var:+value}` | var가 있으면 value 사용, 없으면 빈 값 |
| `${var:?message}` | var가 없으면 오류 메시지 출력 후 종료 |

```bash
# ${var:-default}  -- 가장 자주 사용
name=""
echo "${name:-홍길동}"    # 홍길동 (name은 여전히 빈 값)

# 함수 인자 기본값
backup() {
    local dest="${1:-/backup}"
    echo "백업 위치: $dest"
}
backup              # 백업 위치: /backup
backup /tmp/bak     # 백업 위치: /tmp/bak

# ${var:=default}
unset COLOR
echo "${COLOR:=blue}"   # blue
echo $COLOR             # blue (변수도 변경됨)

# ${var:?message} -- 필수 변수 검증
echo "${DB_HOST:?DB_HOST 환경변수를 설정하세요}"
```

---

## readonly (읽기 전용 변수)

한 번 설정하면 변경/삭제할 수 없는 상수 선언.

```bash
readonly MAX_RETRY=3
readonly LOG_DIR=/var/log/myapp

echo $MAX_RETRY         # 3
MAX_RETRY=5             # 오류: readonly variable

# 읽기 전용 변수 목록 확인
readonly -p

# 환경 변수로 export + readonly
readonly -x APP_VERSION="1.0.0"
```

---

## 특수 변수

| 변수 | 의미 |
|------|------|
| `$?` | 직전 명령의 종료 코드 (0=성공, 1~=실패) |
| `$$` | 현재 쉘의 PID |
| `$!` | 마지막 백그라운드 프로세스의 PID |
| `$0` | 스크립트 이름 |
| `$1`~`$9` | 위치 매개변수 (인자) |
| `$#` | 인자 개수 |
| `$@` | 모든 인자 (각각 독립) |
| `$*` | 모든 인자 (하나의 문자열) |

```bash
# $? 종료 코드 활용
ls /tmp
echo $?          # 0 (성공)
ls /존재안함
echo $?          # 2 (실패)

# 종료 코드로 분기
if [ $? -eq 0 ]; then
    echo "성공"
else
    echo "실패"
fi

# $$ 현재 PID - 임시 파일 이름에 활용
tmpfile="/tmp/myapp_$$.tmp"
echo "임시파일: $tmpfile"
```

---

### date 명령어 형식

```bash
date +%Y        # 연도(4자리): 2026
date +%y        # 연도(2자리): 26
date +%m        # 월: 07
date +%d        # 일: 22
date +%F        # YYYY-MM-DD: 2026-07-22
date +%T        # HH:MM:SS: 10:13:32
date +"%F %T"   # 2026-07-22 10:14:36
date +%H        # 시간(24시)
date +%M        # 분
date +%S        # 초
```

---

## 관련 페이지

- [Shell-02-Metacharacters.md](Shell-02-Metacharacters.md) — 메타문자, 리다이렉션, 산술 연산
