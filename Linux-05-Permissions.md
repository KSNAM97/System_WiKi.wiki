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

## 기본 생성 권한

### root 계정 기본 권한

| 대상 | 기본 권한 | 표기 |
|------|----------|------|
| 디렉터리 생성 | 755 | rwx r-x r-x |
| 파일 생성 | 644 | rw- r-- r-- |

- 소유주(root)는 읽기·쓰기 가능, 그룹과 기타 사용자는 읽기만 가능
- 새 파일에는 실행(x) 권한이 자동 부여되지 않음

### 일반 사용자 계정 기본 권한

| 대상 | 기본 권한 | 표기 |
|------|----------|------|
| 디렉터리 생성 | 755 | rwx r-x r-x |
| 파일 생성 | 644 | rw- r-- r-- |

### 홈 디렉터리 기본 권한

`useradd` 명령어로 홈 디렉터리를 생성할 시 보안을 위해 강제로 700이 부여된다.

| 대상 | 기본 권한 | 이유 |
|------|----------|------|
| 홈 디렉터리 | 700 (rwx --- ---) | 다른 사용자가 내부 조회 시 개인정보·설정 파일 노출 위험 방지 |

---

## 권한 구분 — 파일 vs 디렉터리

| 권한 | 파일 | 디렉터리 |
|------|------|---------|
| r (read) | 파일 내용 확인 (cat, vi) | 디렉터리 내 목록 조회 (ls -l) |
| w (write) | 파일 데이터 수정/변경 | 하위 파일·디렉터리 생성/변경/삭제 |
| x (execute) | 파일 실행 (스크립트·실행파일) | 해당 디렉터리로 진입 (cd) |

> 디렉터리에 777을 부여하면 공유 폴더 개념으로 사용 가능하다.

---

## Umask 계산 방식 (시각화)

```
umask 0022 적용 시:

 디렉터리  =  rwx rwx rwx
 umask     =  --- -w- -w-
             -------------------
              rwx r-x r-x  = 755

 파일      =  rw- rw- rw-
 umask     =  --- -w- -w-
             -------------------
              rw- r-- r--  = 644
```

| umask | 디렉터리 결과 | 파일 결과 |
|-------|------------|---------|
| 0022 | 755 (rwxr-xr-x) | 644 (rw-r--r--) |
| 0002 | 775 (rwxrwxr-x) | 664 (rw-rw-r--) |
| 0011 | 766 (rwxrw-rw-) | 666 (rw-rw-rw-) |
| 0033 | 744 (rwxr--r--) | 644 (rw-r--r--) |

---

## chown 사용 패턴

```bash
chown user1 file.txt          # 소유주만 변경
chown user1:group1 file.txt   # 소유주 + 그룹 동시 변경
chown :group1 file.txt        # 그룹만 변경
chown user1: file.txt         # 소유주 변경, 그룹은 user1의 기본 그룹으로 변경
chown -R user1:group1 /dir/   # 재귀 적용
```

> 일반 사용자가 소유 그룹을 변경하려면 (1) 해당 파일의 소유주여야 하고, (2) 변경하려는 그룹에 자신이 포함되어야 한다.

---

## 특수 권한 개요

리눅스의 3계층(소유주, 그룹, 기타) 권한 체계 외에 특수한 환경에서 사용하는 추가 권한이다.

| 특수 권한 | 숫자 | 표기 | 설명 |
|----------|------|------|------|
| Set-UID | 4xxx | rws r-x r-x | 실행 중 소유주 권한으로 동작 |
| Set-GID | 2xxx | rwx rws r-x | 실행 중 소유 그룹 권한으로 동작; 디렉터리에 적용 시 하위 파일이 디렉터리 그룹을 상속 |
| Sticky-bit | 1xxx | rwx rwx rwt | 자기 소유 파일만 삭제 가능 (공유 디렉터리 보호) |

### Set-UID 동작 원리

`/usr/bin/passwd` 파일은 기본적으로 Set-UID가 설정되어 있다.

```bash
ls -l /usr/bin/passwd
-rwsr-xr-x. 1 root root 32656 ... /usr/bin/passwd
```

일반 사용자가 `passwd` 명령을 실행하면 **파일이 실행되는 동안 한시적으로 root 권한**이 부여되어 `/etc/shadow`를 수정할 수 있다.

```
chmod 750  /usr/bin/passwd  # other에 x 없음 → 실행 불가
chmod 755  /usr/bin/passwd  # 실행은 가능하나 w 없어 /etc/shadow 수정 불가
chmod 4755 /usr/bin/passwd  # Set-UID → 실행 시 root 권한으로 동작, 비밀번호 변경 가능
```

### Set-GID 동작 원리

Set-GID가 설정된 디렉터리 안에서 사용자가 파일이나 디렉터리를 생성하면, **사용자 기본 그룹과 무관하게 상위 디렉터리의 소유 그룹**으로 만들어진다.

```
/project 디렉터리 소유 그룹 : teamA, Set-GID 설정

user1이 파일 생성 → 소유그룹 teamA
user2가 파일 생성 → 소유그룹 teamA
user3이 디렉터리 생성 → 소유그룹 teamA
```

### Sticky-bit 동작 원리

777 공유 디렉터리에서는 누구나 남의 파일도 삭제·이름 변경 가능하다. Sticky-bit를 설정하면 **자신이 소유주인 파일만 삭제·이름 변경**할 수 있다.

```
chmod 1777 /share    # drwxrwxrwt
```

| 동작 | Sticky-bit 없음(777) | Sticky-bit(1777) |
|------|---------------------|-----------------|
| 자신의 파일 생성/수정/삭제 | O | O |
| 타인의 파일 읽기/복사 | O | O |
| 타인의 파일 이름 변경/삭제 | O | **X** |

---

## 관련 페이지

- [Linux-04-User-Management.md](Linux-04-User-Management.md) — 사용자 계정 관리
- [Linux-06-Compression.md](Linux-06-Compression.md) — 압축 (gzip, tar)
