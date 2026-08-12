# Shell Script: 반복문 (Loops)

> for · while · until 반복문, break · continue, 실용 스크립트 예제

## for 문

### 기본 형식

```bash
for 변수 in 목록; do
    명령어
done
```

### for 문 종류

```bash
# 1) 값 목록으로 반복
for i in 1 2 3 4 5; do
    echo $i
done

# 2) C 스타일 for 문
for ((i=1; i<=5; i++)); do
    echo $i
done

# 3) 범위로 반복
for i in {1..5}; do
    echo $i
done

# 4) 파일 목록 반복
for file in /etc/a*; do
    echo $file
done

# 5) 배열 반복
arr=("apple" "banana" "cherry")
for fruit in "${arr[@]}"; do
    echo $fruit
done
```

### 실습 예제

```bash
# EX1) 1~5 출력 (C 스타일)
for ((i=1; i<=5; i++)); do
    echo $i
done

# EX2) 100~110 출력 (범위)
for i in {100..110}; do
    echo $i
done

# EX3) 1에서 10까지 홀수만 출력
for i in {1..10..2}; do
    echo $i
done

# EX4) 구구단 3단
for i in {1..9}; do
    echo "3 * $i = $((3 * i))"
done

# EX5) /etc/a* 파일들의 이름 출력
for file in /etc/a*; do
    echo $file
done

# EX7) /etc/a* 파일 크기 총합
total=0
for file in /etc/a*; do
    if [ -f "$file" ]; then
        size=$(stat -c %s "$file")
        total=$((total + size))
    fi
done
echo "총 크기: $total bytes"
```

### stat 명령어

```bash
stat -c "%U" 파일명   # 파일 소유자 이름
stat -c "%a" 파일명   # 파일 권한 (숫자)
stat -c "%n" 파일명   # 파일 경로/이름
stat -c "%s" 파일명   # 파일 크기 (bytes)
```

### 응용 스크립트

```bash
#!/bin/bash
# 사용자 홈 디렉터리 권한 점검

for user in $(cut -d: -f1 /etc/passwd); do
    home=$(eval echo "~$user")
    if [ -d "$home" ]; then
        owner=$(stat -c "%U" "$home")
        perms=$(stat -c "%a" "$home")
        echo "$user : $home (owner: $owner, perms: $perms)"
    fi
done
```

---

## while 문

조건이 참인 동안 반복 실행

```bash
while [ 조건 ]; do
    명령어
done
```

### 실습 예제

```bash
# EX1) 1~5 출력
i=1
while [ $i -le 5 ]; do
    echo $i
    ((i++))
done

# EX2) 파일에서 한 줄씩 읽기
while read line; do
    echo "$line"
done < /etc/passwd

# EX3) 무한 루프 (Ctrl+C로 중단)
while true; do
    echo "계속 실행 중..."
    sleep 1
done

# EX4) 사용자 입력을 받아 quit 입력 시 종료
while true; do
    read -p "명령어 입력 (quit 종료): " cmd
    if [ "$cmd" = "quit" ]; then
        echo "종료합니다."
        break
    fi
    eval "$cmd"
done
```

### 파이프와 while

```bash
# /etc/passwd 파싱
while IFS=: read username _ uid gid comment home shell; do
    echo "User: $username, UID: $uid, Home: $home"
done < /etc/passwd
```

---

## until 문

조건이 **거짓인 동안** 반복 (while의 반대)

```bash
until [ 조건 ]; do
    명령어
done
```

### 실습 예제

```bash
# EX1) i가 5가 될 때까지 반복
i=1
until [ $i -gt 5 ]; do
    echo $i
    ((i++))
done

# EX2) 서버가 응답할 때까지 대기
until ping -c1 192.168.0.1 > /dev/null 2>&1; do
    echo "서버 대기 중..."
    sleep 3
done
echo "서버 연결 성공!"
```

---

## break와 continue

### break - 루프 종료

```bash
# 특정 조건에서 루프 탈출
for i in {1..10}; do
    if [ $i -eq 6 ]; then
        break
    fi
    echo $i
done
# 출력: 1 2 3 4 5
```

### continue - 다음 반복으로 이동

```bash
# 특정 값 건너뛰기
for i in {1..10}; do
    if [ $i -eq 5 ]; then
        continue
    fi
    echo $i
done
# 출력: 1 2 3 4 6 7 8 9 10
```

### 중첩 루프에서 break 레벨 지정

```bash
# break 2: 2단계 루프 탈출
for i in {1..3}; do
    for j in {1..3}; do
        if [ $i -eq 2 ] && [ $j -eq 2 ]; then
            break 2
        fi
        echo "$i $j"
    done
done
```

---

## 실용 예제 스크립트

### 서비스 모니터링

```bash
#!/bin/bash
# 여러 서비스 상태 확인

services=("sshd" "crond" "firewalld" "NetworkManager")

for svc in "${services[@]}"; do
    if systemctl is-active "$svc" > /dev/null 2>&1; then
        echo "$svc: 실행 중"
    else
        echo "$svc: 중지됨"
    fi
done
```

### 파일 백업 스크립트

```bash
#!/bin/bash
# 특정 디렉터리의 파일들을 날짜별 백업

src="/var/log"
dest="/backup/log_$(date +%F)"
mkdir -p "$dest"

for file in $src/*.log; do
    if [ -f "$file" ]; then
        cp "$file" "$dest/"
        echo "복사 완료: $file"
    fi
done
echo "백업 완료: $dest"
```

### 사용자 일괄 생성

```bash
#!/bin/bash
# user01~user10 계정 생성

for i in $(seq -w 1 10); do
    username="user${i}"
    if id "$username" &>/dev/null; then
        echo "$username 이미 존재"
    else
        useradd -m "$username"
        echo "$username:password" | chpasswd
        echo "$username 생성 완료"
    fi
done
```

### 구구단 전체 출력

```bash
#!/bin/bash
# 구구단 2단 ~ 9단

for ((i=2; i<=9; i++)); do
    echo "=== ${i}단 ==="
    for ((j=1; j<=9; j++)); do
        echo "$i * $j = $((i * j))"
    done
    echo ""
done
```

---

## 관련 페이지

- [Shell-03-Conditions.md](Shell-03-Conditions.md) — 조건문 (if, case)
- [Shell-05-Cron.md](Shell-05-Cron.md) — cron 작업 스케줄러
