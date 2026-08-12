# 리눅스 압축 (gzip, bzip2, xz, tar)

> gzip · bzip2 · xz 파일 압축, tar 아카이브 생성 및 백업 자동화 패턴

## 단일 파일 압축 도구

### gzip

```bash
# 압축
gzip file.txt           # file.txt → file.txt.gz (원본 삭제)
gzip -k file.txt        # 원본 파일 유지
gzip -9 file.txt        # 최대 압축률
gzip -l file.txt.gz     # 압축 정보 확인

# 압축 해제
gzip -d file.txt.gz     # file.txt.gz → file.txt
gunzip file.txt.gz      # 동일한 결과
```

### bzip2

```bash
# 압축
bzip2 file.txt          # file.txt → file.txt.bz2
bzip2 -k file.txt       # 원본 유지

# 압축 해제
bzip2 -d file.txt.bz2
bunzip2 file.txt.bz2
```

### xz

```bash
# 압축
xz file.txt             # file.txt → file.txt.xz
xz -k file.txt          # 원본 유지

# 압축 해제
xz -d file.txt.xz
unxz file.txt.xz
```

### 압축 도구 비교

| 도구 | 확장자 | 압축률 | 속도 |
|------|--------|--------|------|
| gzip | .gz | 낮음 | 빠름 |
| bzip2 | .bz2 | 중간 | 보통 |
| xz | .xz | 높음 | 느림 |

---

## tar (여러 파일 묶기 + 압축)

tar는 여러 파일을 하나로 묶는(아카이브) 도구다. 압축 옵션을 함께 사용하면 묶기+압축을 동시에 처리한다.

### 기본 옵션

| 옵션 | 의미 |
|------|------|
| `c` | create - 새 아카이브 생성 |
| `x` | extract - 파일 추출(압축 해제) |
| `t` | list - 아카이브 내 목록 확인 |
| `v` | verbose - 진행 파일 목록 출력 |
| `f` | file - 아카이브 파일명 지정 (반드시 필요) |
| `z` | gzip 압축/해제 (.tar.gz, .tgz) |
| `j` | bzip2 압축/해제 (.tar.bz2) |
| `J` | xz 압축/해제 (.tar.xz) |
| `p` | 권한 정보 유지 |
| `C` | 압축 해제 경로 지정 |

### 아카이브 생성 (묶기)

```bash
# 묶기만 (압축 없음)
tar cvf archive.tar /etc/

# gzip 압축
tar cvzf archive.tar.gz /etc/
tar cvzf backup_$(date +%F).tar.gz /var/log/

# bzip2 압축
tar cvjf archive.tar.bz2 /etc/

# xz 압축
tar cvJf archive.tar.xz /etc/
```

### 아카이브 해제 (풀기)

```bash
# 압축 해제 (현재 디렉터리에)
tar xvf archive.tar
tar xvzf archive.tar.gz
tar xvjf archive.tar.bz2
tar xvJf archive.tar.xz

# 특정 경로에 해제
tar xvzf archive.tar.gz -C /tmp/
tar xvzf archive.tar.gz -C /restore/
```

### 아카이브 내용 확인

```bash
tar tvf archive.tar
tar tvzf archive.tar.gz
```

### 실용 예제

```bash
# /etc 디렉터리를 날짜로 백업
tar cvzf /backup/etc_$(date +%F).tar.gz /etc/

# /var/log를 백업하고 7일 이상 된 백업 삭제
tar cvzf /backup/log_$(date +%F).tar.gz /var/log/
find /backup -name "*.tar.gz" -mtime +7 -delete

# 여러 디렉터리를 하나로 묶어 백업
tar cvzf /backup/multi_$(date +%F).tar.gz /etc/ /var/ /home/

# 특정 확장자만 묶기
tar cvzf logs.tar.gz /var/log/*.log
```

---

## 관련 페이지

- [Linux-05-Permissions.md](Linux-05-Permissions.md) — 허가권, 소유권, 특수권한
- [Linux-07-Partition-Mount.md](Linux-07-Partition-Mount.md) — 파티션, 마운트
