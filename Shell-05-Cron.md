# Shell Script: cron / anacron (작업 스케줄러)

> crond 데몬, crontab 시간 표현 형식, anacron 차이, at 일회성 예약

## cron 개요

crond는 리눅스에서 주기적으로 명령어나 스크립트를 자동 실행해주는 **데몬(daemon)**이다.

```bash
# crond 서비스 관리
systemctl status crond      # 상태 확인
systemctl start crond       # 시작
systemctl enable crond      # 부팅 시 자동 시작
systemctl restart crond     # 재시작
```

---

## crontab 명령어

```bash
crontab -e    # crontab 편집 (기본 편집기 vim 열림)
crontab -l    # 현재 사용자의 crontab 내용 출력
crontab -r    # 현재 사용자의 crontab 전체 삭제

# 특정 사용자의 crontab 관리 (root만 가능)
crontab -e -u username
crontab -l -u username
```

---

## crontab 형식

```
분  시  일  월  요일  명령어
│   │   │   │   │
│   │   │   │   └── 요일 (0=일, 1=월, 2=화, 3=수, 4=목, 5=금, 6=토, 7=일)
│   │   │   └────── 월 (1-12)
│   │   └────────── 일 (1-31)
│   └────────────── 시 (0-23)
└────────────────── 분 (0-59)
```

### 특수 문자

| 문자 | 의미 | 예시 |
|------|------|------|
| `*` | 모든 값 | `* * * * *` → 매분 |
| `*/n` | n마다 | `*/5 * * * *` → 5분마다 |
| `n,m` | n과 m에 | `0,30 * * * *` → 0분, 30분 |
| `n-m` | n부터 m까지 | `0-5 * * * *` → 0~5분 |

### 스케줄 예시

```bash
# 매일 03:00에 실행
0 3 * * * /scripts/backup.sh

# 5분마다 실행
*/5 * * * * /scripts/check_disk.sh

# 매주 월요일 01:00에 실행
0 1 * * 1 /scripts/weekly.sh

# 매월 1일 새벽 2시 30분에 실행
30 2 1 * * /scripts/monthly.sh

# 매주 토, 일 오전 10시에 실행
0 10 * * 6,7 /scripts/weekend.sh

# 월~금 오전 9시~오후 6시 매 시간 실행
0 9-18 * * 1-5 /scripts/workhour.sh

# 부팅 후 5분 뒤 실행
5 * * * * /scripts/boot_task.sh
```

---

## /etc/crontab - 시스템 crontab

사용자 crontab과 달리 **user 필드**가 추가된 형식

```
분  시  일  월  요일  사용자  명령어
```

```bash
cat /etc/crontab

# Example of job definition:
# .---------------- minute (0 - 59)
# |  .------------- hour (0 - 23)
# |  |  .---------- day of month (1 - 31)
# |  |  |  .------- month (1 - 12) OR jan,feb,mar,...
# |  |  |  |  .---- day of week (0 - 6) (Sunday=0 or 7)
# |  |  |  |  |  .-- user
# |  |  |  |  |  |
  *  *  *  *  * user-name command
```

---

## cron 디렉터리

```bash
/etc/cron.d/         # 패키지별 cron 설정
/etc/cron.hourly/    # 매시간 실행 스크립트
/etc/cron.daily/     # 매일 실행 스크립트
/etc/cron.weekly/    # 매주 실행 스크립트
/etc/cron.monthly/   # 매월 실행 스크립트
```

```bash
# 스크립트 배치 예시 (실행 권한 필요)
chmod +x /etc/cron.daily/backup.sh
```

---

## 특수 키워드 (@)

```bash
@reboot    # 부팅 후 1회 실행
@hourly    # 매시간 (0 * * * * 와 같음)
@daily     # 매일 자정 (0 0 * * * 와 같음)
@weekly    # 매주 일요일 자정
@monthly   # 매월 1일 자정

# 사용 예
@reboot /scripts/init.sh
@daily /scripts/daily_backup.sh
```

---

## 로그 출력 설정

```bash
# 출력을 파일로 저장
0 3 * * * /scripts/backup.sh > /var/log/backup.log 2>&1

# stdout과 stderr 분리
0 3 * * * /scripts/backup.sh > /var/log/out.log 2> /var/log/err.log

# 출력 버리기
*/5 * * * * /scripts/check.sh > /dev/null 2>&1

# 추가(append)로 저장
0 3 * * * /scripts/backup.sh >> /var/log/backup.log 2>&1
```

---

## 실습 예제

### 예제 1: 매분 날짜를 파일에 기록

```bash
# crontab -e 에 추가
* * * * * echo $(date +%F_%T) >> /var/log/cron_test.log

# 확인
tail -f /var/log/cron_test.log
```

### 예제 2: 오래된 로그 파일 자동 삭제

```bash
# 7일 이상 된 .log 파일 삭제
0 0 * * * find /var/log -name "*.log" -mtime +7 -delete
```

### 예제 3: 매일 자정 시스템 정보 수집

```bash
#!/bin/bash
# /scripts/sysinfo.sh

echo "=== $(date) ==="
echo "-- Disk --"
df -h
echo "-- Memory --"
free -h
echo "-- Load --"
uptime
```

```bash
# crontab 등록
0 0 * * * /scripts/sysinfo.sh >> /var/log/sysinfo.log 2>&1
```

---

## anacron

anacron은 시스템이 **꺼져 있는 시간에 놓친 작업을 나중에 실행**하도록 보장하는 도구

- cron: 시스템이 꺼져 있으면 해당 시간 작업 건너뜀
- anacron: 재부팅 후 지정된 지연 시간 후 실행

### /etc/anacrontab 형식

```
기간(일)  지연(분)  작업ID  명령어
```

```bash
cat /etc/anacrontab

# Example:
# These replace cron's entries for /etc/cron.daily, weekly, and monthly
1          5    cron.daily    run-parts /etc/cron.daily
7         25    cron.weekly   run-parts /etc/cron.weekly
@monthly  45    cron.monthly  run-parts /etc/cron.monthly
```

| 필드 | 설명 |
|------|------|
| 기간 | 실행 주기(일). 1=매일, 7=매주, @monthly=매월 |
| 지연 | 실행 전 대기 시간(분) |
| 작업ID | 고유 작업 식별자 |
| 명령어 | 실행할 명령 |

### anacron 강제 실행

```bash
anacron -n    # 지연 없이 즉시 실행 (-n: no delay)
anacron -f    # 타임스탬프 무시하고 강제 실행 (-f: force)
anacron -n -f # 지연 없이 강제 실행
```

### run-parts

```bash
# 디렉터리 안의 스크립트를 모두 실행
run-parts /etc/cron.daily

# 테스트 (실행하지 않고 어떤 스크립트가 있는지만 출력)
run-parts --test /etc/cron.daily
```

---

## cron 관련 로그 확인

```bash
# Rocky Linux / RHEL
grep cron /var/log/cron | tail -20
journalctl -u crond --since "1 hour ago"
```

---

## cron 환경변수 설정

cron은 로그인 쉘과 다른 최소 환경에서 실행되므로 PATH가 달라 스크립트가 실패하는 경우가 많다.

```bash
# crontab -e 상단에 환경변수 선언
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
MAILTO=admin@example.com    # 오류 발생 시 메일 수신 (빈 값이면 메일 안 보냄)
MAILTO=""                   # 메일 발송 비활성화

# 실제 crontab 예시 (상단에 환경변수 선언)
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=""

0 3 * * * /scripts/backup.sh >> /var/log/backup.log 2>&1
```

> **팁**: 스크립트 내부에서도 명령어 절대경로를 사용하면 PATH 문제를 방지할 수 있다.  
> `tar`, `find` 대신 `/bin/tar`, `/usr/bin/find` 형식으로 작성.

### cron 접근 제어

```bash
# /etc/cron.allow  : 이 파일이 있으면, 파일에 적힌 사용자만 crontab 사용 가능
# /etc/cron.deny   : 이 파일이 있으면, 파일에 적힌 사용자는 crontab 사용 불가

# cron.allow 존재 시 → 목록에 있는 사용자만 허용
echo "user1" >> /etc/cron.allow

# cron.deny 존재 시 → 목록에 없는 사용자는 모두 허용
echo "baduser" >> /etc/cron.deny
```

---

## at (일회성 예약 실행)

cron이 반복 실행이라면, `at`은 **지정한 시각에 한 번만** 명령을 실행한다.

```bash
# at 설치 (없는 경우)
dnf install -y at
systemctl start atd
systemctl enable atd
```

### at 기본 사용법

```bash
# 특정 시각에 실행
at 02:30
at> /scripts/backup.sh
at> 		# Ctrl+D 로 입력 종료

# 날짜/시간 지정
at 14:00 2026-12-31
at noon tomorrow          # 내일 정오
at midnight               # 자정
at now + 30 minutes       # 지금부터 30분 후
at now + 2 hours          # 2시간 후
at now + 1 day            # 1일 후

# 파일로 명령 전달
at now + 10 minutes < /scripts/task.sh
```

### at 작업 관리

```bash
atq              # 예약된 작업 목록 확인
at -l            # atq와 동일

atrm 3           # 작업 번호 3번 삭제
at -d 3          # atrm과 동일
```

### at 접근 제어

```bash
# /etc/at.allow  : 이 파일이 있으면, 목록에 있는 사용자만 at 사용 가능
# /etc/at.deny   : 이 파일이 있으면, 목록에 없는 사용자는 모두 사용 가능
```

---

## 관련 페이지

- [Shell-04-Loops.md](Shell-04-Loops.md) — 반복문 (for, while, until)
- [Shell-06-Arrays-Parameters.md](Shell-06-Arrays-Parameters.md) — 배열, 위치 매개변수, 함수
