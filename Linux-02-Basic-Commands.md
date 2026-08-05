# 리눅스 기본 명령어 (cd, ls, cp, mv, grep, 와일드카드)

## 경로(Path) 개념

| 구분 | 설명 | 예시 |
|------|------|------|
| 절대경로 | 최상위(/)부터 목적지까지 전부 입력 | `/soldesk/linux/rocky/version9` |
| 상대경로 | 현재 위치 기준으로 목적지 입력 | `../../linux`, `./backup` |

```bash
.   # 현재 디렉터리
..  # 부모(상위) 디렉터리
```

---

## pwd / cd

```bash
# 현재 위치 출력
pwd

# 절대경로로 이동
cd /soldesk/linux/rocky/version9

# 상대경로 이동
cd ../../           # 2단계 위로
cd ../../../soldesk/linux/

# 자주 쓰는 이동
cd            # 홈 디렉터리로 이동
cd ~          # 홈 디렉터리로 이동
cd -          # 직전 디렉터리로 이동
cd /          # 최상위 디렉터리로 이동
```

---

## ls (목록 확인)

```bash
ls          # 기본 목록
ls -l       # 자세히 (권한, 소유자, 크기, 시간)
ls -a       # 숨김 파일(.으로 시작) 포함
ls -h       # 사람이 보기 쉬운 크기 (K, M, G)
ls -S       # 크기순 정렬
ls -r       # 역순 정렬
ls -t       # 최신 수정 시간순 정렬
ls -R       # 하위 디렉터리까지 재귀 출력
ls -d 경로  # 디렉터리 자체 정보만 출력

# 자주 쓰는 조합
ls -al      # 숨김 포함 자세히
ls -alh     # 숨김 포함 + 자세히 + 보기 쉬운 크기
ll          # ls -l 의 별칭(alias)
ll -ahR     # 하위까지 재귀 + 자세히 + 보기 쉬운 크기
```

### ls -l 출력 구조

```
-rw-------. 1 root root 1027  7월  2 19:11 anaconda-ks.cfg
 ┃          ┃ ┃    ┃    ┃     ┃             ┃
 허가권     링크 소유자 그룹  크기  수정시간    파일/디렉터리명
```

---

## cp (파일 복사)

```bash
# 형식
cp [옵션] [원본경로/파일] [목적지경로/파일]
```

| 옵션 | 의미 |
|------|------|
| `-p` | 권한, 소유자, 시간 정보 유지하며 복사 |
| `-R`, `-r` | 디렉터리까지 재귀 복사 |
| `-u` | 원본이 더 최신일 때만 복사(update) |
| `-i` | 덮어쓰기 여부 확인 (기본값) |
| `-f` | 강제 덮어쓰기 (force) |
| `-n` | 기존 파일이 있으면 덮어쓰지 않음 |

```bash
# 같은 이름으로 복사
cp /backup/login.defs ./login.defs
cp /backup/login.defs /home/guest/

# 파일명 생략 (원본명 유지)
cp /backup/inittab ./

# 다른 이름으로 복사
cp /backup/passwd ./guestPasswd

# 속성 유지 복사 (-p)
cp -p /home/guest/guestPasswd /backup

# 최신 파일일 때만 복사 (-u)
cp -u /etc/passwd /backup/passwd

# 다중 파일 복사 (마지막 인자가 목적지)
cp /home/guest/passwd /home/guest/inittab /soldesk/linux/rocky/version9/

# 디렉터리 재귀 복사 (-R)
cp -R /etc/a* /backup/
```

---

## mv (이동 / 이름 변경)

```bash
# 형식
mv [옵션] [원본경로/파일] [목적지경로/파일]
```

| 옵션 | 의미 |
|------|------|
| `-i` | 덮어쓰기 여부 확인 (기본값) |
| `-f` | 강제 덮어쓰기 (force) |
| `-n` | 기존 파일이 있으면 덮어쓰지 않음 |
| `-u` | 원본이 더 최신일 때만 덮어쓰기 |

```bash
# 파일 이동
mv /backup/aliases /soldesk/linux/rocky/version9/

# 이름 변경 (rename)
mv oldname.txt newname.txt

# 강제 덮어쓰기 (-f)
mv -f /backup/passwd /lg/uplus/display

# 기존 파일 있으면 이동 안 함 (-n)
mv -n /backup/passwd /lg/uplus/display/passwd
```

---

## mkdir / rm

```bash
# 디렉터리 생성
mkdir test              # 1개 생성
mkdir -p a/b/c          # 중간 경로까지 한 번에 생성

# 파일/디렉터리 삭제
rm file                 # 파일 삭제
rm -r dir               # 디렉터리 재귀 삭제
rm -f file              # 강제 삭제 (확인 X)
rm -rf dir              # 디렉터리 강제 재귀 삭제 (★ 복구 불가)
```

---

## grep (문자열 검색)

```bash
# 형식
명령어 | grep [찾을 단어]
grep [찾을 단어] [파일명]
```

```bash
# 설치된 패키지 중 ssh 검색
rpm -qa | grep ssh

# ls 결과에서 디렉터리만 검색 (^d = d로 시작하는 줄)
ls -l /backup/ | grep "^d"

# ls 결과에서 a 포함 줄
ls -l /backup/ | grep a

# /etc/passwd에서 root 검색
grep root /etc/passwd

# 대소문자 구분 없이 검색
grep -i "root" /etc/passwd

# 패턴 없는 줄만 출력 (반대)
grep -v "nologin" /etc/passwd

# 줄 번호 함께 출력
grep -n "bash" /etc/passwd
```

| 옵션/패턴 | 의미 |
|---------|------|
| `^d` | d로 시작하는 줄 (디렉터리) |
| `^-` | -로 시작하는 줄 (일반 파일) |
| `-i` | 대소문자 구분 없이 검색 |
| `-v` | 해당 문자열이 없는 줄만 출력 |
| `-n` | 줄 번호 함께 출력 |
| `-r` | 하위 디렉터리까지 재귀 검색 |

---

## 와일드카드 (Wildcard)

파일명 패턴 매칭에 사용

| 패턴 | 의미 | 예시 매칭 |
|------|------|----------|
| `A*` | A로 시작하는 모든 것 | A, Abc, A123 |
| `*.txt` | .txt로 끝나는 모든 것 | a.txt, b.txt |
| `*log*` | log가 포함된 모든 것 | syslog, log1 |
| `ABC?` | ABC + 정확히 1글자 | ABC1, ABCa |
| `AB??` | AB + 2글자 | ABC1, AB1D |
| `s???` | s로 시작하는 4글자 | sshd, smtp |
| `?r???` | 둘째 글자가 r인 5글자 | rrrrr, cron |

```bash
# 와일드카드 활용
cp /backup/*        ./test/     # 모든 파일
cp /backup/g*       ./sol/      # g로 시작
cp /backup/*.repo   ./repo/     # .repo 확장자
cp -R /etc/s???     /backup2    # s로 시작 4글자
cp -R /etc/?r???    /backup4    # 둘째 글자가 r, 5글자

ls /etc/a*          # /etc에서 a로 시작하는 파일/디렉터리
ls /tmp/*.log       # /tmp에서 .log로 끝나는 파일
```

---

## 파일 내용 확인 (cat / head / tail / less)

```bash
# 파일 전체 출력
cat /etc/passwd
cat -n file.txt          # 줄 번호 포함

# 앞부분만 출력
head file.txt            # 기본 10줄
head -n 5 file.txt       # 5줄만

# 뒷부분만 출력
tail file.txt            # 기본 10줄
tail -n 5 file.txt       # 5줄만
tail -f /var/log/messages  # 실시간 로그 모니터링 (Ctrl+C로 종료)

# 페이지 단위로 보기
less /etc/passwd         # 방향키/PgUp/PgDn으로 탐색, q로 종료
more /etc/passwd         # 한 페이지씩 (스페이스바)
```

| 명령어 | 특징 |
|--------|------|
| `cat` | 전체 한 번에 출력 |
| `head` | 앞부분만 |
| `tail` | 뒷부분만, `-f`로 실시간 추적 |
| `less` | 페이지 탐색, 검색 가능 (권장) |

---

## touch (파일 생성 / 시간 갱신)

```bash
# 빈 파일 생성
touch newfile.txt

# 여러 파일 생성
touch file1.txt file2.txt file3.txt

# 파일이 이미 존재하면 수정 시간만 갱신
touch existing.txt
```

---

## ln (링크)

```bash
# 하드 링크 생성 (같은 inode, 원본 삭제해도 유지)
ln original.txt hardlink.txt

# 심볼릭(소프트) 링크 생성 (원본 경로를 가리킴)
ln -s /etc/nginx/nginx.conf /home/user1/nginx.conf
ln -s /data/shared /home/user1/shared

# 링크 확인
ls -l /home/user1/nginx.conf
# lrwxrwxrwx. 1 root root 21 ... nginx.conf -> /etc/nginx/nginx.conf
```

| 구분 | 하드 링크 | 심볼릭 링크 |
|------|---------|-----------|
| inode | 동일 | 별도 |
| 원본 삭제 시 | 데이터 유지 | 링크 깨짐 |
| 디렉터리 링크 | 불가 | 가능 |
| 파티션 간 | 불가 | 가능 |

---

## wc (줄 / 단어 / 바이트 수)

```bash
wc file.txt              # 줄 단어 바이트 출력
wc -l file.txt           # 줄 수만
wc -w file.txt           # 단어 수만
wc -c file.txt           # 바이트 수만

# 파이프 활용
cat /etc/passwd | wc -l  # 계정 수 확인
ls /etc | wc -l          # /etc 파일 개수
```

---

## find (파일 검색)

```bash
# 이름으로 검색
find / -name "passwd"             # 이름이 passwd인 파일
find /etc -name "*.conf"          # /etc 에서 .conf 확장자
find /home -name "*.sh" -type f   # .sh 파일만

# 타입으로 검색
find /tmp -type f     # 파일만
find /tmp -type d     # 디렉터리만
find /tmp -type l     # 심볼릭 링크만

# 크기로 검색
find / -size +100M           # 100MB 초과
find / -size -1k             # 1KB 미만
find /var/log -size +10M     # 로그 중 10MB 초과

# 수정 시간으로 검색
find /var/log -mtime +7      # 7일 이상 된 파일
find /tmp -mtime -1          # 1일 이내 수정된 파일

# 권한으로 검색
find / -perm 777             # 777 권한 파일
find / -perm /4000           # Set-UID 파일

# 검색 후 명령 실행
find /tmp -name "*.log" -delete           # 검색 후 삭제
find /backup -mtime +30 -exec rm {} \;   # 30일 이상 된 백업 삭제
```

---

## ps (프로세스 상태 확인)

현재 실행 중인 프로세스 목록을 출력한다.

```bash
ps            # 현재 셸에서 실행 중인 프로세스만
ps -e         # 모든 프로세스
ps -f         # 전체 형식(full format)으로 출력
ps aux        # BSD 스타일: 모든 프로세스 + CPU/메모리 정보
ps -ef        # 유닉스 스타일: 모든 프로세스 + 전체 형식
```

### ps aux 출력 항목

```
USER    PID  %CPU %MEM   VSZ   RSS TTY STAT START   TIME COMMAND
root      1   0.0  0.2 171828  7156 ?  Ss  Jul01   0:10 /usr/lib/systemd/systemd
```

| 항목 | 의미 |
|------|------|
| `PID` | 프로세스 ID |
| `%CPU` | CPU 사용률 |
| `%MEM` | 메모리 사용률 |
| `VSZ` | 가상 메모리 크기 (KB) |
| `RSS` | 실제 물리 메모리 사용량 (KB) |
| `STAT` | 프로세스 상태 (S=슬립, R=실행, Z=좀비, D=IO대기) |
| `COMMAND` | 실행 명령어 |

```bash
# 특정 프로세스 검색
ps aux | grep httpd
ps -ef | grep sshd

# 프로세스 트리 형태로 출력
ps -ef --forest
```

---

## kill / killall / pkill (프로세스 종료)

```bash
# 기본 형식
kill [시그널] PID
```

| 시그널 | 번호 | 의미 |
|--------|------|------|
| `SIGTERM` | 15 | 정상 종료 요청 (기본값) |
| `SIGKILL` | 9 | 강제 종료 (무시 불가) |
| `SIGHUP` | 1 | 설정 파일 재로드 |

```bash
# PID로 종료
kill 1234           # SIGTERM (정상 종료 요청)
kill -9 1234        # SIGKILL (강제 종료)
kill -1 1234        # SIGHUP (재시작/재로드)

# 프로세스 이름으로 종료
killall httpd       # httpd 이름의 모든 프로세스 종료
pkill -9 nginx      # nginx 이름 패턴 매칭 후 강제 종료

# 시그널 목록 확인
kill -l
```

---

## top / htop (실시간 프로세스 모니터링)

```bash
top               # 실시간 프로세스 목록 (기본 3초 갱신)
top -d 1          # 1초마다 갱신
top -u root       # root 사용자 프로세스만

htop              # 색상 UI, 마우스 지원 (별도 설치 필요)
```

### top 실행 중 단축키

| 키 | 동작 |
|----|------|
| `q` | 종료 |
| `k` | 프로세스 종료 (PID 입력) |
| `r` | nice 값 변경 |
| `M` | 메모리 사용량 순 정렬 |
| `P` | CPU 사용량 순 정렬 (기본) |
| `1` | CPU 코어별 사용률 표시 |

---

## ss (소켓 상태 확인)

`netstat`의 대체 명령어. 리스닝 포트, 연결 상태를 확인한다.

```bash
ss -tuln          # TCP/UDP 리스닝 포트 (숫자)
ss -t             # TCP 연결만
ss -u             # UDP 연결만
ss -l             # 리스닝 상태만
ss -n             # 숫자(IP:포트) 형식으로 출력
ss -p             # 프로세스 이름/PID 함께 출력
ss -s             # 소켓 요약 통계
ss -an            # 모든 소켓 (숫자 형식)
```

```bash
# 특정 포트 확인
ss -tuln | grep :80
ss -tuln | grep :22

# 연결 상태(ESTABLISHED) 확인
ss -t state established
```

| 옵션 조합 | 의미 |
|---------|------|
| `ss -tuln` | TCP/UDP 리스닝 포트 전체 (가장 자주 사용) |
| `ss -tulnp` | 위 + 프로세스 정보 |
| `ss -an` | 모든 연결 (숫자 형식) |

---

## netstat (구형, Rocky 10에서 비기본)

Rocky 9까지 주로 사용. Rocky 10부터 기본 설치에서 제외 (`dnf install net-tools`로 설치 가능).

```bash
netstat -tuln     # 리스닝 포트 (ss -tuln과 동일한 역할)
netstat -an       # 모든 연결
netstat -r        # 라우팅 테이블 (ip route와 동일)
netstat -p        # 프로세스 이름 포함
```

| 구 명령어 | 대체 명령어 |
|---------|-----------|
| `netstat -tuln` | `ss -tuln` |
| `netstat -an` | `ss -an` |
| `netstat -r` | `ip route` |
| `ifconfig` | `ip addr` |

---

## lsof (열린 파일/포트 확인)

LiSt Open Files. 프로세스가 열고 있는 파일, 소켓, 포트를 확인한다.

```bash
lsof -i            # 네트워크 연결 전체
lsof -i :80        # 80번 포트를 사용 중인 프로세스
lsof -i :22        # SSH 포트 확인
lsof -i TCP        # TCP 연결만
lsof -p 1234       # PID 1234가 열고 있는 파일
lsof -u root       # root 사용자가 열고 있는 파일
lsof /var/log/messages  # 특정 파일을 연 프로세스
```

```bash
# 포트 충돌 시 어떤 프로세스가 사용 중인지 확인
lsof -i :8080
ss -tulnp | grep :8080
```
