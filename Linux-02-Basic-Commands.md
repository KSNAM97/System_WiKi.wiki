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
