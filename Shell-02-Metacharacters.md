# Shell Script: 메타문자 (Metacharacters)

메타문자는 쉘에서 일반 문자와 다르게 **특별한 의미로 해석**되는 문자다.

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
