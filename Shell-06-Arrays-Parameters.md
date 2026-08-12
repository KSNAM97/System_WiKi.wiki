# Shell Script: 배열(Array)과 위치 매개변수

> 배열 선언·접근·반복, shift, 위치 매개변수, 함수 정의·반환값·지역변수

## 배열 (Array)

배열은 여러 개의 값을 하나의 변수에 순서대로 저장하는 자료 구조다.

### 배열 생성

```bash
# 기본 형식: 배열명=("값1" "값2" "값3")
num=(10 20 30 40)
name=("kim" "lee" "park")
fruits=("사과" "바나나" "오렌지")
```

### 배열 요소 접근 (인덱스: 0부터 시작)

```bash
name=("kim" "lee" "park" "ryu")

echo ${name[0]}    # kim
echo ${name[1]}    # lee
echo ${name[2]}    # park
echo ${name[3]}    # ryu
```

### 배열 전체 출력

```bash
echo ${name[@]}    # kim lee park ryu (각 요소 개별)
echo ${name[*]}    # kim lee park ryu (전체를 하나의 문자열)
```

| 문법 | 의미 |
|------|------|
| `${name[@]}` | 각 요소를 독립된 값으로 처리 |
| `${name[*]}` | 모든 요소를 하나의 문자열처럼 처리 |
| `${#name[@]}` | 배열의 요소 개수 |
| `${!name[@]}` | 배열의 인덱스 번호 목록 |

```bash
echo ${name[@]}     # kim lee park ryu
echo ${#name[@]}    # 4
echo ${!name[@]}    # 0 1 2 3
```

### 배열 요소 추가

```bash
# 방법1: 인덱스 지정
name[4]="hong"

# 방법2: += 연산자 (가장 마지막 인덱스 다음에 추가)
name+=("choi")

echo ${name[@]}     # kim lee park ryu hong choi
```

### 배열 요소 수정

```bash
name[3]="jung"      # 3번 인덱스 값을 jung으로 변경
echo ${name[@]}     # kim lee park jung hong choi
```

### 배열 요소 삭제

```bash
unset 'name[2]'     # 2번 인덱스 요소 삭제
echo ${name[@]}     # kim lee jung hong choi
echo ${!name[@]}    # 0 1 3 4 5  (인덱스 번호가 재정렬되지 않음)
```

### $RANDOM 변수

```bash
# Bash 내장 특수 변수
# 범위: 0 ~ 32767 사이의 임의의 정수 생성
echo $RANDOM         # 예: 14352
echo $((RANDOM % 101))       # 0~100 범위 랜덤
echo $((( RANDOM % 71) + 30))  # 30~100 범위 랜덤
```

### 배열 활용 예제

```bash
#!/bin/bash
# 짝수만 출력하기

num=()
for ((i=0; i<10; i++)); do
    num[i]=$((RANDOM))
done

echo "배열안의 값 : ${num[@]}"
echo "짝수 값 출력"
for number in "${num[@]}"; do
    if ((number % 2 == 0)); then
        echo "$number"
    fi
done
```

```bash
#!/bin/bash
# 학생별 3과목 평균과 합격 여부

kor=(); eng=(); math=()
pass=0; fail=0

for ((i=0; i<10; i++)); do
    kor[i]=$(((RANDOM % 71) + 30))
    eng[i]=$(((RANDOM % 71) + 30))
    math[i]=$(((RANDOM % 71) + 30))
done

for ((i=0; i<10; i++)); do
    total=$((kor[i] + eng[i] + math[i]))
    avg=$((total / 3))
    echo "$((i+1))번 학생: 국어 ${kor[i]} / 영어 ${eng[i]} / 수학 ${math[i]} / 평균 $avg"
    if ((avg >= 60 && kor[i] >= 40 && eng[i] >= 40 && math[i] >= 40)); then
        echo "결과: 합격"; ((pass++))
    else
        echo "결과: 불합격"; ((fail++))
    fi
done

echo "합격: ${pass}명  불합격: ${fail}명"
```

---

## 위치 매개변수 (Positional Parameters)

스크립트 실행 시 명령어 뒤에 전달한 값이 자동으로 저장되는 특수 변수

```bash
./script.sh  apple  banana  cherry
# $1 = apple
# $2 = banana
# $3 = cherry
```

### 주요 특수 변수

| 변수 | 의미 |
|------|------|
| `$0` | 스크립트 이름 (자기 자신) |
| `$1`, `$2`, `$3` ... | 1번, 2번, 3번 인자 |
| `$#` | 전달된 인자의 개수 |
| `$@` | 모든 인자를 각각 독립된 값으로 |
| `$*` | 모든 인자를 하나의 문자열로 |

```bash
#!/bin/bash
echo "스크립트명: $0"
echo "첫번째 값: $1"
echo "두번째 값: $2"
echo "세번째 값: $3"
echo "인자 개수: $#"
echo "모든 값: $@"
```

```bash
# 실행 결과
./script/test.sh  apple  banana  cherry
# 스크립트명: ./script/test.sh
# 첫번째 값: apple
# 두번째 값: banana
# 세번째 값: cherry
# 인자 개수: 3
# 모든 값: apple banana cherry
```

### 인자 수 검증

```bash
#!/bin/bash
# 두 숫자 중 큰 값 출력

if [ $# -ne 2 ]; then
    echo "Usage: $0 number1 number2"
    exit 1
fi

num1=$1; num2=$2

if [ "$num1" -gt "$num2" ]; then
    echo "큰 수: $num1"
else
    echo "큰 수: $num2"
fi
```

### $@ 반복

```bash
#!/bin/bash
# 인자로 받은 모든 숫자의 합 계산

if (($# == 0)); then
    echo "Usage: $0 int1 int2 ..."
    exit 1
fi

for num in "$@"; do
    if ! [[ "$num" =~ ^[0-9]+$ ]]; then
        echo "정수가 아닌 값: $num"
        exit 1
    fi
done

sum=0
for num in "$@"; do
    sum=$((sum + num))
done

echo "인자 개수: $#"
echo "인자 총합: $sum"
```

```bash
./script.sh 1 2 3 4 5     # 인자 개수: 5  인자 총합: 15
./script.sh {1..10}        # 인자 개수: 10  인자 총합: 55
```

### 서비스 제어 스크립트 (인자 활용)

```bash
#!/bin/bash
# 서비스 설치 및 제어 (positional_example03.sh)

if [ $# -ne 2 ]; then
    echo "Usage: $0 {install|start|stop|restart|status} service-name"
    exit 1
fi

action="$1"
service="$2"

case "$action" in
    install)
        [ "$service" = "sshd" ] && package="openssh-server" || package="$service"
        dnf install -y $package
        [ $? -eq 0 ] && echo "$package 설치 성공" || echo "$package 설치 실패";;
    start|stop|restart|status)
        systemctl "$action" "$service";;
    *)
        echo "Unknown Action: $action"
        exit 1;;
esac
```

### 백업 스크립트 (인자 활용)

```bash
#!/bin/bash
# 디렉터리 백업 (positional_example04.sh)
# 사용법: $0 source_dir dest_dir

if [ $# -ne 2 ]; then
    echo "Usage: $0 source_dir dest_dir"
    exit 1
fi

src="$1"; dest="$2"

[ ! -d "$src" ]  && echo "백업 대상 없음: $src" && exit 1
[ ! -d "$dest" ] && echo "저장 디렉터리 없음: $dest" && exit 1

base=$(basename "$src")
today=$(date +%F_%T)
backup_file="${dest}/${base}_${today}.tar.gz"

echo "백업 시작: $backup_file"
tar czf "$backup_file" "$src"
echo "백업 완료"
```

```bash
# 사용 예
./positional_example04.sh /temp/sqlDB /backup/mysqlDB_backup
```

---

## 함수 (Function)

반복 사용하는 코드를 묶어 이름을 붙인 블록. 한 번 정의하면 여러 번 호출 가능하다.

### 함수 선언 형식

```bash
# 형식 1 (function 키워드)
function 함수명() {
    명령어
}

# 형식 2 (function 키워드 생략)
함수명() {
    명령어
}
```

> **규칙**: 함수는 **호출보다 먼저 정의**되어야 한다.

### 기본 사용 예제

```bash
#!/bin/bash
# 함수 정의
say_hello() {
    echo "Hello, Shell Script!"
}

# 함수 호출
say_hello          # Hello, Shell Script!
say_hello          # 반복 호출 가능
```

### 함수 인자 (매개변수)

함수도 위치 매개변수(`$1`, `$2`, ...)로 인자를 전달받는다.

```bash
#!/bin/bash
# 인자를 받는 함수
greet() {
    echo "안녕하세요, $1 님!"
    echo "나이: $2 살"
}

greet "홍길동" 30   # 안녕하세요, 홍길동 님! / 나이: 30 살
greet "김철수" 25
```

### 반환값 (return)

bash 함수는 숫자(0~255)만 `return`으로 반환할 수 있다. 문자열 결과는 `echo`로 출력하고 `$(함수명)`으로 받는다.

```bash
#!/bin/bash
# return: 종료 코드(숫자) 반환
is_even() {
    if (( $1 % 2 == 0 )); then
        return 0    # 참(성공)
    else
        return 1    # 거짓(실패)
    fi
}

is_even 4 && echo "짝수" || echo "홀수"   # 짝수
is_even 7 && echo "짝수" || echo "홀수"   # 홀수

# echo로 문자열 반환
add() {
    echo $(( $1 + $2 ))
}

result=$(add 10 20)
echo "합계: $result"    # 합계: 30
```

### 지역 변수 (local)

함수 안에서 선언한 변수는 기본으로 전역. `local` 키워드로 함수 내부에서만 유효하게 제한한다.

```bash
#!/bin/bash
x=100   # 전역 변수

test_scope() {
    local x=999   # 지역 변수 (함수 밖에서는 보이지 않음)
    echo "함수 안: $x"
}

test_scope          # 함수 안: 999
echo "함수 밖: $x"  # 함수 밖: 100
```

### 실용 예제

```bash
#!/bin/bash
# 디스크 사용량 경고 함수

check_disk() {
    local path="$1"
    local threshold="${2:-80}"    # 기본값 80%
    local usage=$(df "$path" | awk 'NR==2 {print $5}' | tr -d '%')

    if (( usage >= threshold )); then
        echo "경고: $path 사용량 ${usage}% (임계값: ${threshold}%)"
        return 1
    else
        echo "정상: $path 사용량 ${usage}%"
        return 0
    fi
}

check_disk /          # 기본 임계값 80% 적용
check_disk /var 70    # 임계값 70% 적용
```

```bash
#!/bin/bash
# 서비스 상태 확인 함수

check_service() {
    local svc="$1"
    if systemctl is-active "$svc" > /dev/null 2>&1; then
        echo "$svc: 실행 중"
    else
        echo "$svc: 중지됨"
    fi
}

# 여러 서비스 확인
for service in sshd crond firewalld; do
    check_service "$service"
done
```

```bash
#!/bin/bash
# 두 수 중 큰 값 반환

max() {
    if [ "$1" -gt "$2" ]; then
        echo "$1"
    else
        echo "$2"
    fi
}

big=$(max 30 50)
echo "최댓값: $big"   # 최댓값: 50
```

### 함수 vs 스크립트 비교

| 구분 | 함수 | 외부 스크립트 |
|------|------|------------|
| 정의 위치 | 같은 파일 내 | 별도 .sh 파일 |
| 실행 속도 | 빠름 (서브쉘 불필요) | 느림 (서브쉘 생성) |
| 변수 공유 | 전역 변수 공유 가능 | 환경 변수만 공유 |
| 재사용 범위 | 해당 스크립트 내 | 어디서든 호출 가능 |

---

## 관련 페이지

- [Shell-05-Cron.md](Shell-05-Cron.md) — cron 작업 스케줄러, at
