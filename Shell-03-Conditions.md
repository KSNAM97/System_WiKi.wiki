# Shell Script: 조건문 (Conditional Statements)

> exit 코드, if/elif/else/fi, 테스트 연산자 [ ] · [[ ]], case 문

## exit와 종료 코드

### 종료 코드(Exit Status)

리눅스의 모든 명령은 종료 시 숫자를 반환하며, `$?` 변수에 저장됨

| 코드 | 의미 |
|------|------|
| 0 | 성공 (Success) |
| 1 | 일반적인 에러 |
| 2 | Syntax error (문법/옵션 오류) |
| 126 | 실행 불가 (Permission 문제) |
| 127 | 명령이 존재하지 않음 (command not found) |
| 130 | Ctrl+C로 종료 (128 + SIGINT 2) |
| 137 | kill -9로 종료 (128 + SIGKILL 9) |

```bash
# 성공/실패 확인
ls /etc/hosts
echo $?         # 0 (성공)

rm 없는파일.txt
echo $?         # 1 (실패)

abc123
echo $?         # 127 (명령 없음)
```

---

## test 명령어

조건을 검사하여 참(0) 또는 거짓(1)을 종료 코드로 반환

### 형식

```bash
test 조건식
[ 조건식 ]      # [] 안쪽에 반드시 공백 필요
```

### 숫자 비교 옵션

| 옵션 | 의미 |
|------|------|
| `[ $x -eq $y ]` | x와 y가 같으면 참 |
| `[ $x -ne $y ]` | x와 y가 다르면 참 |
| `[ $x -gt $y ]` | x가 y보다 크면 참 |
| `[ $x -lt $y ]` | x가 y보다 작으면 참 |
| `[ $x -ge $y ]` | x가 y보다 크거나 같으면 참 |
| `[ $x -le $y ]` | x가 y보다 작거나 같으면 참 |

### 문자열 비교 옵션

| 옵션 | 의미 |
|------|------|
| `[ "$x" = "$y" ]` | 문자열이 같으면 참 |
| `[ "$x" != "$y" ]` | 문자열이 다르면 참 |
| `[ -z "$x" ]` | x가 빈 문자열이면 참 |
| `[ -n "$x" ]` | x가 비어있지 않으면 참 |

### 파일 테스트 옵션

| 옵션 | 의미 |
|------|------|
| `[ -e 파일 ]` | 파일/디렉터리가 존재 |
| `[ -f 파일 ]` | 일반 파일이면 참 |
| `[ -d 디렉터리 ]` | 디렉터리면 참 |
| `[ -L 파일 ]` | 심볼릭 링크면 참 |
| `[ -r 파일 ]` | 읽기 가능 |
| `[ -w 파일 ]` | 쓰기 가능 |
| `[ -x 파일 ]` | 실행 가능 |
| `[ -s 파일 ]` | 파일 크기가 0보다 크면 참 |
| `[ $x -nt $y ]` | x가 y보다 최신 파일이면 참 |
| `[ $x -ot $y ]` | x가 y보다 오래된 파일이면 참 |
| `[ $x -ef $y ]` | inode가 같으면 참 (하드링크) |

### 논리 연산

```bash
[ 조건1 ] && [ 조건2 ]    # 둘 다 참일 때
[ 조건1 ] || [ 조건2 ]    # 둘 중 하나만 참이면
```

---

## if 문

### 기본 형식

```bash
# 단순 if
if [ 조건 ]; then
    명령
fi

# if-else
if [ 조건 ]; then
    명령1
else
    명령2
fi

# if-elif-else
if [ 조건1 ]; then
    명령1
elif [ 조건2 ]; then
    명령2
else
    명령3
fi
```

### 실습 예제

```bash
# EX1) x=10일 때 x가 5보다 크면 "big" 출력
x=10
if [ $x -gt 5 ]; then
    echo big
fi

# EX2) name이 "root"면 "admin user" 출력
name="root"
if [ "$name" = "root" ]; then
    echo "admin user"
fi

# EX4) ls 명령 성공하면 "ls OK", 실패하면 "ls Fail" (출력은 숨김)
if ls /root > /dev/null 2>&1; then
    echo "ls OK"
else
    echo "ls Fail"
fi

# EX5) 현재 사용자가 root면 ls -l, 아니면 pwd
user=$(whoami)
if [ "$user" = "root" ]; then
    ls -l
else
    pwd
fi

# EX7) 파일/디렉터리 존재 여부 확인 후 종류 구분
path="/backup/soldesk"
if [ -e "$path" ]; then
    if [ -f "$path" ]; then
        echo "$path는 파일입니다."
    else
        echo "$path는 디렉터리입니다."
    fi
else
    echo "$path 파일 또는 디렉터리가 없습니다."
fi
```

### 스크립트 파일로 작성하기

```bash
#!/bin/bash
# 파일명: check_hosts.sh

if [ -e /etc/hosts ]
then
    echo "hosts OK"
else
    echo "hosts NOT FOUND"
fi
```

```bash
# 실행 권한 부여 후 실행
chmod +x ./script/check_hosts.sh
./script/check_hosts.sh

# 문법 오류 체크
bash -n ./script/check_hosts.sh
```

### 실용 스크립트 예제

```bash
#!/bin/bash
# 디스크 사용량 모니터링 (check_disk.sh)

use=$(df -h / | grep / | awk '{print $5}' | tr -d '%')

if (( use >= 60 )); then
    echo "DISK WARNING: ${use}% 사용 중"
else
    echo "DISK OK: ${use}%"
fi
```

```bash
#!/bin/bash
# 특정 파일이 비어있으면 데이터 입력 (EX9)

file="/backup/shellscript"
if [ ! -s "$file" ]; then
    echo "New Data Insert" > "$file"
    cat "$file"
fi
```

---

## read 명령어 (사용자 입력)

```bash
# 기본 입력
read name age            # 공백으로 구분하여 두 변수에 저장

# -p: 입력 안내 메시지
read -p "이름을 입력하세요: " name

# -s: 입력 내용 화면에 표시 안 함 (비밀번호)
read -s -p "비밀번호: " passwd

# -t: 입력 대기 시간(초)
read -s -t 10 -p "비밀번호: " passwd
```

### 스크립트 예제

```bash
#!/bin/bash
# 이름/나이 입력 후 출력

read -p "이름 입력: " name
read -p "나이 입력: " age
echo "입력한 이름은 ${name}입니다."
echo "입력한 나이는 ${age}살입니다."
```

```bash
#!/bin/bash
# 파일 복사 스크립트

read -p "복사할 파일의 경로: " src
read -p "복사할 파일의 대상 경로: " dest
filename=$(basename $src)

cp -r "$src" "$dest"

if [ -f "$dest/${filename}" ]; then
    echo "${filename} 파일이 복사되었습니다."
fi
```

```bash
#!/bin/bash
# 파일/디렉터리 검색 스크립트

read -p "검색대상 [파일(f) / 디렉터리(d)]: " type
read -p "파일명 또는 디렉터리명: " name

if [ "$type" = "f" ]; then
    result=$(find / -type f -name "$name" 2>/dev/null)
elif [ "$type" = "d" ]; then
    result=$(find / -type d -name "$name" 2>/dev/null)
else
    echo "잘못된 입력입니다."
    exit 1
fi

if [ -n "$result" ]; then
    echo "$result"
else
    echo "검색 결과가 없습니다."
fi
```

---

## case 문

하나의 변수에 대해 여러 패턴을 비교하는 조건문

```bash
case 변수 in
    패턴1)
        명령어1 ;;
    패턴2)
        명령어2 ;;
    패턴3 | 패턴4)
        명령어3 ;;
    *)
        기본 실행문 ;;
esac
```

### 실습 예제

```bash
#!/bin/bash
# 번호 선택 메뉴 (number_select.sh)

read -p "정수입력(1/2/3): " num

case $num in
    1) echo "1번 선택) cmd 1 running";;
    2) echo "2번 선택) cmd 2 running";;
    3) echo "3번 선택) cmd 3 running";;
    *) echo "잘못된 입력입니다.";;
esac
```

```bash
#!/bin/bash
# y/n 입력 처리 (yesno.sh)

shopt -s nocasematch    # 대소문자 구분 안 함

read -p "게임을 계속 진행하시겠습니까? (y/n): " answer

case "$answer" in
    y|yes) echo "YES 선택 - 게임을 계속 진행합니다.";;
    n|no)  echo "NO 선택 - 게임을 종료합니다.";;
    *)     echo "잘못 입력했습니다. y 또는 n를 입력하세요";;
esac
```

```bash
#!/bin/bash
# vsftpd 서비스 관리 (vsftpd_service.sh)

read -p "install/ start / stop / restart /status 중 하나를 입력하세요:" cmd

case "$cmd" in
    install)
        dnf install -y vsftpd
        echo "vsftpd 설치 완료"
        echo "상태: $(systemctl is-active vsftpd)";;
    start)
        systemctl start vsftpd
        echo "vsftpd Start"
        echo "상태: $(systemctl is-active vsftpd)";;
    stop)
        systemctl stop vsftpd
        echo "vsftpd Stop"
        echo "상태: $(systemctl is-active vsftpd)";;
    restart)
        systemctl restart vsftpd
        echo "vsftpd Restart"
        echo "상태: $(systemctl is-active vsftpd)";;
    *)
        echo "잘못 입력하셨습니다.";;
esac
```

### 방화벽 스크립트

```bash
#!/bin/bash
# 방화벽 서비스 추가/삭제

read -p "방화벽에 적용할 서비스명 (예: http, https, ftp): " servicename
read -p "추가(add) 또는 삭제(remove): " action

case "$action" in
    add)
        if firewall-cmd --permanent --add-service="$servicename" > /dev/null 2>&1; then
            firewall-cmd --reload > /dev/null 2>&1
            echo "$servicename 서비스 방화벽 추가 완료"
        else
            echo "$servicename 서비스 방화벽 추가 실패"
        fi;;
    remove)
        if firewall-cmd --permanent --remove-service="$servicename" > /dev/null 2>&1; then
            firewall-cmd --reload > /dev/null 2>&1
            echo "$servicename 서비스 방화벽 삭제 완료"
        else
            echo "$servicename 서비스 방화벽 삭제 실패"
        fi;;
    *)
        echo "지원하지 않는 명령입니다. add 또는 remove를 입력하세요.";;
esac
```

---

## 관련 페이지

- [Shell-02-Metacharacters.md](Shell-02-Metacharacters.md) — 메타문자, 리다이렉션
- [Shell-04-Loops.md](Shell-04-Loops.md) — 반복문 (for, while, until)
