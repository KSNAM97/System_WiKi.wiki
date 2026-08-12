# 리눅스 허가권, 소유권, Umask, 특수권한

> 허가권 8진수, chmod · chown, umask, SUID/SGID/Sticky bit, ACL

## 허가권 (Permission)

### 개요

```bash
ls -l /etc/passwd
-rw-r--r--. 1 root root 2842  6월 11 12:13 /etc/passwd
```

| 항목 | 설명 |
|------|------|
| `-` | 파일 종류 (- 일반 파일, d 디렉터리, l 심볼릭 링크) |
| `rw-` | 소유자(User) 권한 |
| `r--` | 그룹(Group) 권한 |
| `r--` | 기타(Other) 권한 |

### rwx 의미

| 기호 | 숫자 | 파일에 대한 의미 | 디렉터리에 대한 의미 |
|------|------|----------------|-------------------|
| r | 4 | 읽기 | 목록 조회 (ls) |
| w | 2 | 쓰기 | 파일 생성/삭제 |
| x | 1 | 실행 | cd로 진입 |

### chmod (권한 변경)

```bash
# 기호 방식
chmod u+x file.sh         # 소유자에 실행 권한 추가
chmod g-w file.txt        # 그룹의 쓰기 권한 제거
chmod o=r file.txt        # 기타 사용자에게 읽기만 허용
chmod a+x script.sh       # 모든 사용자에게 실행 권한 추가
chmod u=rwx,g=rx,o= file  # 각각 따로 설정

# 숫자 방식
chmod 755 file.sh   # rwxr-xr-x
chmod 644 file.txt  # rw-r--r--
chmod 600 file.key  # rw-------
chmod 777 dir/      # rwxrwxrwx (모든 권한)
```

---

## 소유권 (Ownership)

### chown (소유자/그룹 변경)

```bash
# 소유자 변경
chown user1 file.txt

# 소유자 + 그룹 동시 변경
chown user1:group1 file.txt

# 그룹만 변경
chown :group1 file.txt
chgrp group1 file.txt

# 재귀적으로 디렉터리 전체
chown -R user1:group1 /data/
```

---

## Umask

umask는 파일/디렉터리 생성 시 **제거할 권한**을 지정한다.

| 대상 | 기본 최대 권한 | umask | 실제 생성 권한 |
|------|------------|-------|-------------|
| 파일 | 666 | 022 | 644 (rw-r--r--) |
| 디렉터리 | 777 | 022 | 755 (rwxr-xr-x) |

```bash
# 현재 umask 확인
umask           # 0022

# umask 변경
umask 027       # 파일 → 640, 디렉터리 → 750

# 영구 적용 (모든 사용자)
vi /etc/bashrc
umask 027

# 영구 적용 (특정 사용자)
vi ~/.bashrc
umask 027
```

---

## 특수 권한 (Special Permissions)

### Set-UID (4xxx)

- 실행 파일에 설정
- **소유자 권한으로** 프로그램 실행
- 표시: 소유자의 x 자리에 `s` (또는 `S`)

```bash
# 설정
chmod 4755 /usr/bin/passwd
chmod u+s /usr/bin/passwd

# 확인 (-rwsr-xr-x)
ls -l /usr/bin/passwd
-rwsr-xr-x. 1 root root 32648 ... /usr/bin/passwd
```

**예시**: `/usr/bin/passwd` - 일반 사용자가 실행해도 root 권한으로 /etc/shadow 파일 수정 가능

### Sticky Bit (1xxx)

- 디렉터리에 설정
- **자기 자신의 파일만 삭제** 가능 (다른 사람 파일 삭제 불가)
- 표시: 기타 사용자의 x 자리에 `t`

```bash
# 설정
chmod 1777 /tmp
chmod o+t /shared/

# 확인 (drwxrwxrwt)
ls -l /tmp
drwxrwxrwt. 14 root root 4096 ...
```

**예시**: `/tmp` - 누구나 파일 생성 가능하지만 자신의 파일만 삭제 가능

### Set-GID (2xxx)

- 실행 파일: 그룹 권한으로 실행
- **디렉터리에 설정 시**: 디렉터리 내 생성되는 모든 파일의 그룹이 디렉터리의 그룹을 상속

```bash
# 설정
chmod 2770 /shared/
chmod g+s /shared/

# 확인 (drwxrws---)
ls -l /shared/
drwxrws---. 2 root team1 ...
```

### 특수 권한 숫자 표기

| 권한 | 숫자 | 예시 |
|------|------|------|
| Set-UID | 4xxx | `chmod 4755 file` |
| Set-GID | 2xxx | `chmod 2770 dir` |
| Sticky Bit | 1xxx | `chmod 1777 dir` |
| 복합 | 6xxx, 7xxx | `chmod 6755 file` (UID+GID) |

---

## ACL (Access Control List)

기본 `rwx` 권한보다 세밀하게 특정 사용자/그룹에 개별 권한을 부여.

```bash
# ACL 확인
getfacl file.txt
getfacl /data/

# 특정 사용자에게 읽기/쓰기 권한 부여
setfacl -m u:user1:rw file.txt

# 특정 그룹에게 읽기 권한 부여
setfacl -m g:devteam:r /data/

# 기본 ACL 설정 (디렉터리 내 신규 파일에 자동 적용)
setfacl -d -m u:user1:rw /shared/

# 재귀 적용
setfacl -R -m u:user1:rx /data/

# 특정 사용자 ACL 제거
setfacl -x u:user1 file.txt

# 모든 ACL 초기화
setfacl -b file.txt
```

### getfacl 출력 예시

```
# file: file.txt
# owner: root
# group: root
user::rw-          ← 소유자
user:user1:rw-     ← user1에게 ACL로 부여된 권한
group::r--         ← 그룹
mask::rw-          ← 유효 권한 마스크
other::r--         ← 기타
```

> **ACL 활성화**: 파일시스템이 ACL을 지원해야 한다. ext4/xfs는 기본으로 지원.  
> `ls -l`에서 권한 뒤에 `+`가 붙으면 ACL이 적용된 파일이다. (`-rw-rw-r--+`)

---

## 관련 페이지

- [Linux-04-User-Management.md](Linux-04-User-Management.md) — 사용자 계정 관리
- [Linux-06-Compression.md](Linux-06-Compression.md) — 압축 (gzip, tar)
