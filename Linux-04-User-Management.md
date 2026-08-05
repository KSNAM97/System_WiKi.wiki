# 사용자 계정 관리 (User Management)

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
