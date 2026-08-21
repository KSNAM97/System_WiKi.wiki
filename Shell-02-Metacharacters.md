# Shell Script: 메타문자 (Metacharacters)

> 쉘에서 특별한 의미로 해석되는 메타문자, 산술 연산, 리다이렉션, 명령 연결 연산자

## 메타문자 종류

| 분류 | 문자 | 설명 |
|------|------|------|
| 글롭/패턴 | `*`, `?`, `[]`, `[!]` | 파일명 패턴 매칭 |
| 중괄호 확장 | `{a,b}`, `{1..5}` | 문자열 자동 생성 |
| 변수/치환 | `$`, `${}`, `$()`, `$(())` | 변수 참조, 명령 치환 |
| 리다이렉션/파이프 | `>`, `>>`, `<`, `\|`, `2>` | 입출력 방향 전환 |
| 명령 연결 | `;`, `&&`, `\|\|`, `&` | 명령 순서 제어 |
| 주석 | `#` | 주석 처리 |

---

## 1) 글롭(Glob) - 패턴 매칭

### 와일드카드

| 문자 | 의미 | 예시 |
|------|------|------|
| `*` | 0글자 이상 아무 문자 | `ls *.txt` → 모든 .txt 파일 |
| `?` | 정확히 1글자 | `file?.txt` → file1.txt, fileA.txt |

### 대괄호 `[]` - 문자 집합

```bash
# 기본 사용
ls file[abc].txt      # filea.txt, fileb.txt, filec.txt
ls file[0-9].txt      # file0.txt ~ file9.txt
ls backup[ABC]        # backupA, backupB, backupC

# 범위 지정
[a-z]   # 소문자 a~z 중 하나
[A-Z]   # 대문자 A~Z 중 하나
[0-9]   # 숫자 0~9 중 하나
[0-9a-zA-Z]  # 숫자 또는 영문자

# 부정 패턴 (! 또는 ^)
ls file[^ABC]*    # fileA, fileB, fileC를 제외한 file*
ls ?[^0-9]*       # 두 번째 글자가 숫자가 아닌 파일
```

### 실습 예제

```bash
# EX1) filea.txt, fileb.txt, filec.txt만 출력
ls -l file[abc].txt

# EX2) file0.txt ~ file9.txt만 출력
ls -l file[0-9].txt

# EX3) backupA, backupB, backupC만 출력 (정확히 1글자)
ls -l backup[ABC]

# EX4) .png 또는 .jpg 파일만 출력
ls -l *.[pj][np]g

# EX5) a~c로 시작하고 6글자인 파일
ls [a-c]?????

# EX6) 두 자리 숫자 이름(file00~file99)
ls -l file[0-9][0-9]

# EX14) 숨김 파일 중 두 번째 문자가 숫자인 파일
ls .[0-9]*

# EX15) 세 글자 이름 중 가운데가 p 또는 q
ls -l ?[pq]?
```

---

## 2) 중괄호 확장 (Brace Expansion)

파일 존재 여부와 **무관하게** 문자열을 여러 개로 자동 생성

```bash
# 기본 사용
echo file{1,3,5}.txt      # file1.txt file3.txt file5.txt
echo test{A,B,C}.log      # testA.log testB.log testC.log

# 범위 확장
echo Soldesk{1..5}        # Soldesk1 Soldesk2 Soldesk3 Soldesk4 Soldesk5
echo Soldesk{01..10}      # Soldesk01 ~ Soldesk10
echo Soldesk{A..D}        # SoldeskA SoldeskB SoldeskC SoldeskD
echo Soldesk{a..f}        # Soldeska Soldeskb ... Soldeskf

# 조합
echo {A,B}{1,2}.txt       # A1.txt A2.txt B1.txt B2.txt
echo {A,B}{1,2,3}.txt     # A1.txt A2.txt A3.txt B1.txt ...

# 디렉터리 생성
mkdir /data/{log,backup,temp}
mkdir -p project/{src,bin,conf}/{dev,prod}
```

> **주의**: 중괄호 내부 값 앞뒤에 공백이 있으면 확장 안 됨  
> `echo File{A, B, C}` → 그대로 출력됨

### 실습 예제

```bash
# EX1) file1.txt, file3.txt, file7.txt 생성
touch ~/file{1,3,7}.txt

# EX2) file11~file15 생성
touch ~/file{11..15}.txt

# EX3) /data/log, /data/backup, /data/temp 생성
mkdir /data/{log,backup,temp}

# EX4) user01~user10 출력
echo user{01..10}

# EX9) file-A1.txt, file-A2.txt, file-B1.txt, file-B2.txt
echo file-{A,B}{1,2}.txt

# EX13) log_2023_01 ~ log_2023_12
echo log_2023_{01..12}
```

---

## 3) 변수 및 치환 관련 메타문자

### 환경 변수

쉘에서 자주 사용하는 주요 환경 변수:

| 변수 | 설명 | 예시 |
|------|------|------|
| `$USER` | 현재 로그인한 사용자 이름 | `guest` |
| `$HOME` | 현재 사용자의 홈 디렉터리 | `/home/guest` |
| `$PATH` | 명령어를 찾는 디렉터리 목록 | `/usr/bin:/bin:/usr/sbin:...` |
| `$SHELL` | 현재 사용 중인 쉘 경로 | `/bin/bash` |
| `$HOSTNAME` | 호스트(시스템) 이름 | `Server-A` |
| `$PWD` | 현재 작업 디렉터리 | `/home/guest` |
| `$?` | 직전 명령의 종료 코드 (0 = 성공) | `0` |

```bash
echo $USER      # 현재 사용자
echo $HOME      # 홈 디렉터리
echo $PATH      # PATH 확인
echo $SHELL     # 사용 중인 쉘
```

### `$` - 변수 참조

```bash
name=Park
echo $name          # Park
echo "$name"        # Park (큰따옴표 안에서 변수 확장)
echo '$name'        # $name (작은따옴표 안에서는 확장 안 됨)
```

### 큰따옴표 vs 작은따옴표

| 구분 | 큰따옴표 `""` | 작은따옴표 `''` |
|------|-------------|----------------|
| 변수 확장 | O | X |
| 명령 치환 | O | X |
| 산술 확장 | O | X |
| 메타문자 | 일부만 차단 | 모두 차단 |

```bash
name="Park"
echo "Hello $name"    # Hello Park
echo 'Hello $name'    # Hello $name

# ${변수} - 변수명 경계 명확히
var=10
echo "$varfile"        # 빈 값 (varfile이라는 변수 없음)
echo "${var}file"      # 10file
```

### `$()` - 명령 치환 (Command Substitution)

명령의 실행 결과를 값으로 반환

#### date 명령 주요 포맷 옵션

| 포맷 | 설명 | 출력 예 |
|------|------|---------|
| `%Y` | 4자리 연도 | `2026` |
| `%y` | 2자리 연도 | `26` |
| `%m` | 2자리 월 | `08` |
| `%d` | 2자리 일 | `21` |
| `%D` | 날짜 (MM/DD/YY) | `08/21/26` |
| `%F` | 날짜 (YYYY-MM-DD) | `2026-08-21` |
| `%H` | 24시간 형식 시 | `14` |
| `%I` | 12시간 형식 시 | `02` |
| `%M` | 분 | `30` |
| `%S` | 초 | `45` |
| `%p` | AM/PM | `PM` |
| `%T` | 시:분:초 (HH:MM:SS) | `14:30:45` |
| `%R` | 시:분 (HH:MM) | `14:30` |

```bash
date +%F          # 2026-08-21
date +%T          # 14:30:45
date +"%Y/%m/%d"  # 2026/08/21
date +"%F %T"     # 2026-08-21 14:30:45
```

#### tty vs pts

`who` 명령 출력에서 터미널 유형을 확인할 수 있다:

| 유형 | 설명 |
|------|------|
| `tty` | 물리적 콘솔 (직접 연결된 터미널) |
| `pts` | Pseudo Terminal Slave - SSH나 터미널 에뮬레이터를 통해 연결한 가상 터미널 |

```bash
who         # 현재 로그인 사용자와 터미널 확인
# guest   pts/0   2026-08-21 14:25 (192.168.10.1)
# guest   pts/1   2026-08-21 14:26 (192.168.10.1)
tty         # 현재 세션의 터미널 장치 확인
```

```bash
# 현재 날짜를 변수에 저장
today=$(date +%F)
echo "오늘 날짜는 $today 입니다."

# 명령 치환 활용
echo "사용자: $(whoami)"
echo "파일 개수: $(ls | wc -l)"
echo "현재 위치: $(basename $(pwd))"      # 중첩 명령 치환

# 옛날 방식 (백틱 - 권장하지 않음)
d=`date`
```

### 실습 예제

```bash
# EX6) 현재 IP 주소 출력
echo "Server-A IP 주소 : $(hostname -I)"

# EX7) 현재 시간 출력
echo "현재 시각 : $(date +%T)"

# EX8) 접속 세션 수 출력
echo "세션 개수 : $(who | wc -l)"
```

---

## 4) Bash 산술 연산

### `$(( ))` - 산술 확장 (결과를 값으로 반환)

```bash
echo $((10 + 20))     # 30
echo $((10 - 3))      # 7
echo $((10 * 3))      # 30
echo $((10 / 3))      # 3 (정수 나눗셈)
echo $((10 % 3))      # 1 (나머지)
echo $((10 ** 3))     # 1000 (거듭제곱)

# 변수 사용
a=10; b=20
c=$((a + b))
echo $c               # 30
```

### `(( ))` - 산술 평가 (조건 판단, 화면 출력 안 함)

```bash
# 변수 값 변경
num=10
((num += 5))          # num = 15
((++num))             # num = 16
((num++))             # 후위 증가

# 조건 판단
x=10
((x > 5)) && echo "True"
((x < 5)) && echo "True"   # 출력 없음
```

### 증감 연산자

| 연산자 | 설명 |
|--------|------|
| `++변수` | 먼저 1 증가 후 사용 |
| `변수++` | 현재 값 사용 후 1 증가 |
| `--변수` | 먼저 1 감소 후 사용 |
| `변수--` | 현재 값 사용 후 1 감소 |

### 복합 대입 연산자

| 연산자 | 의미 |
|--------|------|
| `+=` | 더한 후 대입 |
| `-=` | 뺀 후 대입 |
| `*=` | 곱한 후 대입 |
| `/=` | 나눈 후 대입 |
| `%=` | 나머지 계산 후 대입 |

### 비교 연산자 (산술)

```bash
echo $((10 > 5))      # 1 (참)
echo $((10 < 5))      # 0 (거짓)
echo $((10 == 10))    # 1
echo $((10 != 5))     # 1

# AND, OR, NOT
echo $(( 10 > 5 && 20 < 30 ))   # 1
echo $(( 10 > 5 || 20 > 30 ))   # 1
echo $(( !(10 < 20) ))           # 0
```

### 산술 실습

```bash
# EX7) 파일 개수에 100 더하기
echo $(( $(ls -l | wc -l) + 100 ))

# EX11) x=5 일 때 x > 3 이면 OK 출력
x=5
(( x > 3 )) && echo "OK"

# EX12) y=2 일 때 y == 5 가 거짓이면 FAIL 출력
y=2
(( y == 5 )) || echo "FAIL"
```

---

## 5) expr / let — 외부·내장 산술 명령어

### `expr` — 외부 명령 기반 산술 연산기

쉘에서 가장 오래된 정수 계산 명령어로, 결과를 표준출력으로 출력한다.

```bash
expr 3 + 4       # 7
expr 10 \* 2     # 20  (* 는 escape 필수)
expr 7 / 2       # 3  (정수 나눗셈)
expr 10 % 3      # 1  (나머지)
```

**expr 특징**
- 값과 연산자 사이에 **공백 필수** (`expr 3+7` → 오류)
- `*`, `>`, `<` 등 메타문자는 반드시 `\`로 escape
- 결과를 화면에 출력만 함 → 변수에 저장하려면 `$()` 사용

```bash
a=7; b=5
expr $a + $b           # 12 (화면 출력)
total=$(expr $a + $b)  # 변수에 저장
echo "결과: $total"    # 결과: 12

expr $a \* $b          # 35 (곱셈, * escape)
```

### `let` — Bash 내장 정수 산술 명령어

```bash
let x=3+5      # x=8
let x++        # x 1 증가
let y=x*2      # y=x의 2배
```

**let 특징**
- 변수 앞에 `$` 불필요 (`let x=5+3`, `let y=x*2`)
- 공백이 있으면 반드시 따옴표 필요 (`let "x = 5 + 3"`)
- 계산만 수행, 출력하지 않음 → 확인하려면 `echo $변수`
- 정수 계산만 가능 (소수점 버림: `5/2 → 2`)
- `++`, `--` 증감 연산자 지원

```bash
let a=10
let a+=5       # a=15
let a++        # a=16
let b=a*2      # b=32
echo $b        # 32
```

### expr / let / $(( )) 비교

| | `expr` | `let` | `$(( ))` |
|--|--------|-------|---------|
| 종류 | 외부 명령어 | Bash 내장 | 산술 확장 |
| `$` 필요 | 필요 (`$a`) | 불필요 | 필요 (`$a`) |
| 출력 | 자동 출력 | 출력 안 함 | 값으로 반환 |
| `*` escape | 필요 (`\*`) | 불필요 | 불필요 |
| 권장 | 구형 방식 | 내부 연산용 | **현대적 방식** |

---

## 6) 리다이렉션 (Redirection)

명령의 표준 입력/출력/에러를 파일이나 다른 곳으로 돌린다.

### 파일 디스크립터

| 번호 | 이름 | 기본 방향 |
|------|------|---------|
| 0 | stdin (표준 입력) | 키보드 |
| 1 | stdout (표준 출력) | 화면 |
| 2 | stderr (표준 에러) | 화면 |

### 출력 리다이렉션

```bash
# stdout → 파일 (덮어쓰기)
ls -l > list.txt

# stdout → 파일 (추가)
echo "hello" >> list.txt

# stderr → 파일
find / -name "*.conf" 2> error.log

# stdout + stderr → 같은 파일
command > all.log 2>&1
command &> all.log          # bash 단축형

# stdout, stderr 분리
command > out.log 2> err.log
```

### /dev/null (블랙홀)

출력을 버릴 때 사용.

```bash
# 에러 메시지 숨기기
find / -name "passwd" 2> /dev/null

# 모든 출력 버리기
command > /dev/null 2>&1

# cron 등에서 불필요한 메일 방지
*/5 * * * * /scripts/check.sh > /dev/null 2>&1
```

### 입력 리다이렉션

```bash
# 파일을 stdin으로 전달
wc -l < /etc/passwd
sort < names.txt

# 메일 본문을 파일에서 읽기
mail -s "제목" user@example.com < message.txt
```

### Here Document (heredoc) — <<

스크립트 안에서 여러 줄의 텍스트를 stdin으로 전달.

```bash
# 기본 형식 (EOF는 임의의 구분자)
cat << EOF
이 줄들이
그대로 출력됨
EOF

# 변수 확장 O
name="hong"
cat << EOF
안녕하세요, $name 님
오늘 날짜: $(date +%F)
EOF

# 변수 확장 X (구분자를 따옴표로 감싸기)
cat << 'EOF'
$name 은 확장 안 됨
EOF

# 파일에 여러 줄 쓰기
cat << EOF > /etc/motd
Welcome to Server
Unauthorized access is prohibited.
EOF

# tee로 화면 출력과 파일 저장 동시
echo "작업 완료" | tee /var/log/result.log    # 덮어쓰기
echo "작업 완료" | tee -a /var/log/result.log # 추가
```

---

## 7) 명령 연결 연산자

| 연산자 | 의미 | 설명 |
|--------|------|------|
| `;` | 순차 실행 | 앞 명령 성공/실패 무관하게 다음 실행 |
| `&&` | AND 조건 | 앞 명령 성공(종료코드 0)일 때만 다음 실행 |
| `\|\|` | OR 조건 | 앞 명령 실패(종료코드 ≠ 0)일 때만 다음 실행 |
| `&` | 백그라운드 실행 | 명령을 백그라운드에서 실행하고 프롬프트 즉시 반환 |

```bash
# ; 순차 실행 (결과와 무관)
mkdir /data ; cd /data ; ls

# && 앞이 성공해야 뒤 실행
mkdir /backup && tar czf /backup/etc.tar.gz /etc
# mkdir 실패 시 tar 실행 안 함

# || 앞이 실패해야 뒤 실행
ping -c1 8.8.8.8 || echo "네트워크 연결 안 됨"

# && + || 조합 (if-else 대체)
mount /dev/sdb1 /data && echo "마운트 성공" || echo "마운트 실패"

# & 백그라운드 실행
tar czf /backup/big.tar.gz /data &
jobs                # 백그라운드 작업 목록
wait                # 모든 백그라운드 작업 완료 대기
```

---

## 관련 페이지

- [Shell-01-Variables.md](Shell-01-Variables.md) — 변수, 환경변수, 특수변수
- [Shell-03-Conditions.md](Shell-03-Conditions.md) — 조건문 (if, case)
