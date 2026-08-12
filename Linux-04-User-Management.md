# 사용자 계정 관리 (User Management)

> useradd · passwd · groupadd, sudo 권한, /etc/passwd · /etc/shadow 구조

## 계정 관련 파일

| 파일 | 설명 |
|------|------|
| `/etc/passwd` | 사용자 계정 정보 |
| `/etc/shadow` | 사용자 비밀번호 (암호화) |
| `/etc/group` | 그룹 정보 |
| `/etc/gshadow` | 그룹 비밀번호 (암호화) |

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
# .bash_logout  .bash_profile  .bashrc

# 기본 파일 커스터마이징 예시
echo "alias ll='ls -alh'" >> /etc/skel/.bashrc
# 이후 생성되는 모든 사용자의 .bashrc에 alias가 포함됨
```

---

## 사용자 관리

### useradd (사용자 추가)

```bash
# 기본 사용자 추가
useradd user1

# 옵션
useradd -u 1100 user1              # UID 지정
useradd -g group1 user1            # 기본 그룹 지정
useradd -G group2,group3 user1     # 보조 그룹 추가
useradd -d /home/mydir user1       # 홈 디렉터리 지정
useradd -s /bin/bash user1         # 기본 쉘 지정
useradd -c "홍길동" user1           # 설명/주석
useradd -e 2026-12-31 user1        # 만료일 설정
useradd -m -d /home/user1 user1    # 홈 디렉터리 자동 생성
useradd -M user1                   # 홈 디렉터리 생성 안 함
```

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
passwd -l user1           # 비밀번호 잠금
passwd -u user1           # 비밀번호 잠금 해제
passwd -d user1           # 비밀번호 삭제
passwd -e user1           # 다음 로그인 시 비밀번호 변경 강제

# 스크립트에서 비밀번호 자동 설정
echo "user1:password123" | chpasswd
```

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
su - user1           # user1으로 전환 (환경변수 포함)
su user1             # user1으로 전환 (환경변수 유지)
exit                 # 원래 계정으로 복귀

# sudo 권한 관리
visudo               # /etc/sudoers 편집
# user1 ALL=(ALL) ALL    # user1에게 sudo 권한 부여
```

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
