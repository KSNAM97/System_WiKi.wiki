# 사용자 계정 관리 (User Management)

> useradd · passwd · groupadd, sudo 권한, /etc/passwd · /etc/shadow 구조

## 계정 관련 파일

| 파일 | 설명 |
|------|------|
| `/etc/passwd` | 사용자 계정 정보 (계정ID, UID, GID, 홈 디렉터리, 로그인 쉘) |
| `/etc/shadow` | 사용자 비밀번호 (암호화, root만 읽기 가능) |
| `/etc/group` | 그룹 이름, GID, 보조 그룹 구성원 정보 |
| `/etc/gshadow` | 그룹 비밀번호 (암호화) |
| `/etc/default/useradd` | useradd 명령으로 계정 생성 시 적용되는 기본 설정 |
| `/etc/login.defs` | UID/GID 범위, 비밀번호 정책 등 시스템 전역 설정 |
| `/etc/skel/` | 신규 계정 생성 시 홈 디렉터리로 복사될 기본 파일 템플릿 |
| `/var/spool/mail/` | 계정 생성 시 동일 이름의 메일박스 파일이 자동 생성됨 |

### /etc/passwd 구조

```
root:x:0:0:root:/root:/bin/bash
사용자명:x:UID:GID:설명:홈디렉터리:기본쉘
```

### UID 범위 규칙

| 범위 | 용도 |
|------|------|
| 0 | root (슈퍼유저) |
| 1 ~ 999 | 시스템 계정 (서비스용, 로그인 불가) |
| 1000 ~ | 일반 사용자 계정 |

> **배포판별 차이**: 구 RedHat 계열(RHEL 6, CentOS 6 이하)은 일반 사용자 UID가 500부터 시작. RHEL 7 이상(CentOS 7, Rocky Linux, AlmaLinux)은 1000부터 시작. UID 정책은 `/etc/login.defs`의 `UID_MIN`, `UID_MAX` 값으로 확인할 수 있다.

### /etc/shadow 구조

```
root:$6$hash...:19900:0:99999:7:::
사용자명:암호화비밀번호:최종변경일:최소:최대:경고:비활성:만료일:예약
```

| 필드 | 설명 |
|------|------|
| 사용자명 | 로그인 이름 |
| 암호화비밀번호 | `$6$`=SHA-512, `!`=잠금, `*`=로그인 불가 |
| 최종변경일 | 마지막 비밀번호 변경일 (1970-01-01 기준 일수) |
| 최소 | 변경 후 최소 유지일 (0=언제든 변경 가능) |
| 최대 | 비밀번호 최대 유효일 (99999=거의 무제한) |
| 경고 | 만료 몇 일 전부터 경고 메시지 |
| 비활성 | 만료 후 계정 비활성화까지의 유예일 |
| 만료일 | 계정 자체 만료일 (1970-01-01 기준 일수) |

### /etc/group 구조

```
wheel:x:10:user1,user2
그룹명:x:GID:멤버목록
```

```bash
cat /etc/group | grep wheel
```

### /etc/skel 디렉터리

신규 사용자 생성 시 홈 디렉터리에 자동으로 복사되는 기본 파일 템플릿.

```bash
ls -la /etc/skel/
# .bash_logout  .bash_profile  .bashrc  .mozilla/

# 기본 파일 커스터마이징 예시
echo "alias ll='ls -alh'" >> /etc/skel/.bashrc
# 이후 생성되는 모든 사용자의 .bashrc에 alias가 포함됨
```

부서별 skel 디렉터리를 분리하여 역할에 맞는 초기 환경을 제공할 수 있다:

```bash
# 부서별 skel 디렉터리 구성
mkdir /etc/skel-eng
mkdir /etc/skel-insa
mkdir /etc/skel-sales

# 기본 skel 파일 복사 (-a: 권한·소유권·숨김파일 포함)
cp -a /etc/skel/. /etc/skel-eng
cp -a /etc/skel/. /etc/skel-insa

# 부서별 파일 추가
mkdir /etc/skel-eng/Engineer
touch /etc/skel-eng/eng-manual
```

### /etc/default/useradd

useradd 명령 실행 시 적용되는 기본값을 정의하는 파일.

```bash
cat /etc/default/useradd
# useradd defaults file
# GROUP=100          ← 기본 GID (RedHat 계열 제외)
# HOME=/home         ← 홈 디렉터리 기본 경로
# INACTIVE=-1        ← 비밀번호 만료 후 비활성화 (-1=비활성화)
# EXPIRE=            ← 계정 만료일 (기본: 없음)
# SHELL=/bin/bash    ← 기본 로그인 쉘
# SKEL=/etc/skel     ← skel 디렉터리 경로
# CREATE_MAIL_SPOOL=yes  ← 메일박스 자동 생성 여부

# 현재 기본값 조회
useradd -D

# 기본값 변경 (명령행으로)
useradd -D -b /solhome    # 기본 홈 디렉터리 상위 경로 변경
useradd -D -s /bin/tcsh   # 기본 쉘 변경
# SKEL 변경은 vi로 직접 /etc/default/useradd 편집 필요
```

### /etc/login.defs

계정 생성 시 UID/GID 범위, 비밀번호 정책 등 시스템 전역 설정 파일.

```bash
cat /etc/login.defs
# UID_MIN    1000   ← 일반 사용자 UID 최솟값
# UID_MAX   60000   ← 일반 사용자 UID 최댓값
# GID_MIN    1000
# GID_MAX   60000
# CREATE_HOME  yes  ← 홈 디렉터리 자동 생성 여부
# PASS_MAX_DAYS  99999
# PASS_MIN_DAYS  0
# PASS_WARN_AGE  7
```

---

## 사용자 관리

### useradd (사용자 추가)

```bash
# 기본 사용자 추가
useradd user1

# 옵션
useradd -u 1100 user1              # UID 지정
useradd -g group1 user1            # 기본 그룹 지정 (지정 전 groupadd 필요)
useradd -G group2,group3 user1     # 보조 그룹 추가
useradd -d /home/mydir user1       # 홈 디렉터리 지정
useradd -s /bin/bash user1         # 기본 쉘 지정
useradd -c "홍길동" user1           # 설명/주석 (5번째 필드)
useradd -e 2026-12-31 user1        # 만료일 설정
useradd -m -d /home/user1 user1    # 홈 디렉터리 자동 생성
useradd -M user1                   # 홈 디렉터리 생성 안 함
useradd -mk /etc/skel-eng user1    # 사용자 지정 skel 디렉터리 사용
                                   # -k: 대체 skel 지정, -m과 함께 써야 함

# 복합 예시: 홈 경로, 쉘, skel, comment 동시 지정
useradd -c mango -s /bin/tcsh -m -k /etc/skel-eng -d /solhome/user6 user6
```

계정 생성 시 `/etc/default/useradd`, `/etc/login.defs`, `/etc/skel` 세 파일을 참조한다.

### usermod (사용자 수정)

```bash
usermod -s /bin/zsh user1          # 쉘 변경
usermod -d /new/home user1         # 홈 디렉터리 변경
usermod -G group2 user1            # 보조 그룹 변경 (기존 그룹 대체)
usermod -aG group2 user1           # 보조 그룹 추가 (-a 옵션 중요!)
usermod -L user1                   # 계정 잠금(Lock)
usermod -U user1                   # 계정 잠금 해제(Unlock)
```

### userdel (사용자 삭제)

```bash
userdel user1             # 계정만 삭제 (홈 디렉터리 유지)
userdel -r user1          # 계정 + 홈 디렉터리 삭제
```

### passwd (비밀번호 설정)

```bash
passwd user1              # user1의 비밀번호 변경
passwd -S user1           # 비밀번호 상태 확인 (PS=설정됨, LK=잠금)
passwd -l user1           # 비밀번호 잠금 (Login 차단)
passwd -u user1           # 비밀번호 잠금 해제
passwd -d user1           # 비밀번호 삭제
passwd -e user1           # 다음 로그인 시 비밀번호 변경 강제

# 스크립트에서 비밀번호 자동 설정
echo "user1:password123" | chpasswd
```

**passwd -S 출력 해석**

```
guest PS 2026-07-02 0 99999 7 -1 (비밀번호가 설정되어있습니다, SHA512 암호화.)
```

| 항목 | 의미 |
|------|------|
| `PS` | Password Set — 비밀번호 설정됨 |
| `LK` | Locked — 비밀번호 잠금 상태 (`passwd -l` 적용 후) |
| `2026-07-02` | 마지막 비밀번호 변경 날짜 |
| `0` | 변경 후 재변경까지 최소 일수 (0=언제든 변경 가능) |
| `99999` | 비밀번호 만료까지 기간 (99999=사실상 무제한) |
| `7` | 만료 7일 전부터 경고 메시지 출력 |
| `-1` | 만료 후 계정 비활성화 유예일 (-1=비활성화 미사용) |

---

## 그룹 관리

```bash
# 그룹 생성
groupadd group1
groupadd -g 1500 group1      # GID 지정

# 그룹 수정
groupmod -n newname group1   # 그룹명 변경
groupmod -g 1600 group1      # GID 변경

# 그룹 삭제
groupdel group1

# 사용자 그룹 확인
groups user1
id user1
```

---

## 계정 정보 확인

```bash
# 사용자 ID 정보
id
id user1

# 로그인 사용자 확인
who
w
whoami

# 사용자 전환
su - user1           # user1으로 전환 (환경변수 포함, 홈 디렉터리로 이동)
su user1             # user1으로 전환 (환경변수 유지, 현재 디렉터리 유지)
exit                 # 원래 계정으로 복귀

# sudo 권한 관리
visudo               # /etc/sudoers 편집
# user1 ALL=(ALL) ALL    # user1에게 sudo 권한 부여
```

### su vs su - 차이

| 구분 | `su user1` | `su - user1` |
|------|-----------|--------------|
| 환경변수 | 현재 사용자 환경변수 유지 | user1의 환경변수로 완전 전환 |
| 작업 디렉터리 | 현재 위치 유지 | user1의 홈 디렉터리로 이동 |
| PATH | 전환 전 PATH 유지 | user1의 PATH 적용 |
| 효과 | 불완전한 권한 전환 | 완전한 권한 전환 (로그인과 동일) |

`su -` (하이픈 포함) 사용을 권장한다. root로 전환 시 `su -`를 사용해야 root의 완전한 권한을 획득한다.

### SSH root 직접 접속 차단 (보안)

보안상 root 계정의 SSH 직접 로그인을 차단하는 것이 표준 운영 방식이다.

```bash
# SSH 설정 파일 편집
vi /etc/ssh/sshd_config

# PermitRootLogin 값 변경
# PermitRootLogin yes   → 허용 (기본값)
# PermitRootLogin no    → 차단 (권장)

# 변경 후 SSH 서비스 재시작
systemctl restart sshd
```

- root 차단 후에는 일반 계정으로 로그인 → `su -` 로 root 전환
- 리눅스는 계정 이름이 아닌 UID로 권한을 판단하므로, UID=0인 계정은 이름에 상관없이 root 권한을 갖는다

---

## chage (비밀번호 에이징 정책)

비밀번호 유효기간, 만료, 경고 등 계정 수명 주기를 관리한다.

```bash
chage -l user1              # 현재 에이징 정보 조회
chage -d 0 user1            # 다음 로그인 시 비밀번호 변경 강제
chage -M 90 user1           # 비밀번호 최대 유효일: 90일
chage -m 7 user1            # 비밀번호 변경 후 최소 유지일: 7일
chage -W 14 user1           # 만료 14일 전부터 경고
chage -I 30 user1           # 만료 후 30일간 비활성화 유예
chage -E 2027-12-31 user1   # 계정 만료일 설정
chage -E -1 user1           # 만료일 해제
```

---

## getent (계정/그룹 정보 조회)

NSS(Name Service Switch)를 통해 로컬 파일뿐 아니라 LDAP 등 외부 디렉터리까지 통합 조회.

```bash
getent passwd user1         # 특정 사용자 정보
getent passwd               # 전체 사용자 목록 (/etc/passwd와 동일)
getent group wheel          # 특정 그룹 정보
getent group                # 전체 그룹 목록
```

---

## 일괄 사용자 생성 예시

```bash
#!/bin/bash
# user01~user10 일괄 생성

for i in $(seq -w 1 10); do
    username="user${i}"
    if id "$username" &>/dev/null; then
        echo "$username 이미 존재"
    else
        useradd -m -s /bin/bash "$username"
        echo "${username}:Password1!" | chpasswd
        echo "$username 생성 완료"
    fi
done
```

---

## 관련 페이지

- [Linux-03-Vi-Editor.md](Linux-03-Vi-Editor.md) — Vi/Vim 편집기
- [Linux-05-Permissions.md](Linux-05-Permissions.md) — 허가권, 소유권, 특수권한
