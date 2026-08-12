# 파티션과 마운트 (Partition & Mount)

> MBR/GPT 비교, fdisk 파티션 작업, mkfs 포맷, mount 명령, /etc/fstab 영구 등록

## 파티션 테이블 종류 (MBR vs GPT)

| 항목 | MBR | GPT |
|------|-----|-----|
| 최대 디스크 크기 | 2TB | 8ZB (사실상 무제한) |
| 최대 파티션 수 | 4개 기본 (확장 파티션으로 추가 가능) | 128개 |
| 부트 방식 | BIOS | UEFI (BIOS 호환도 가능) |
| 도구 | `fdisk` | `gdisk`, `parted` |
| 복구 정보 | 단일 MBR | GPT 헤더 앞뒤 이중 저장 |

```bash
# 파티션 테이블 확인
fdisk -l /dev/sdb          # MBR/GPT 모두 표시
parted /dev/sdb print      # 상세 정보
```

---

## 파티션 개념

하나의 물리적 디스크를 논리적으로 나누는 것

```
/dev/sda       ← 물리 디스크
├── /dev/sda1  ← 파티션 1
├── /dev/sda2  ← 파티션 2
└── /dev/sda3  ← 파티션 3
```

---

## fdisk (파티션 생성)

```bash
# 파티션 작업 시작
fdisk /dev/sdb

# fdisk 내부 명령
n     # new - 새 파티션 생성
p     # print - 파티션 테이블 출력
d     # delete - 파티션 삭제
l     # list - 파티션 타입 목록
t     # type - 파티션 타입 변경
w     # write - 변경사항 저장 후 종료
q     # quit - 저장하지 않고 종료
m     # help - 도움말
```

### 파티션 생성 예시

```bash
fdisk /dev/sdb

Command: n         # 새 파티션
Select: p          # 기본(primary)
Partition number: 1
First sector: (Enter)
Last sector: +5G   # 5GB 크기

Command: w         # 저장
```

```bash
# 파티션 변경사항 적용
partprobe /dev/sdb

# 파티션 확인
lsblk
fdisk -l /dev/sdb
```

---

## 파일시스템 생성 (mkfs)

```bash
# ext4 파일시스템 생성
mkfs.ext4 /dev/sdb1
mkfs -t ext4 /dev/sdb1

# xfs 파일시스템 생성
mkfs.xfs /dev/sdb1

# 정보 확인
blkid /dev/sdb1
```

---

## 마운트 (Mount)

파일시스템을 디렉터리에 연결하는 것

```bash
# 마운트 포인트 생성
mkdir /data

# 마운트
mount /dev/sdb1 /data

# 마운트 확인
mount | grep /data
df -h
lsblk

# 언마운트
umount /data
umount /dev/sdb1
```

---

## 자동 마운트 (/etc/fstab)

부팅 시 자동 마운트를 위한 설정 파일

```bash
cat /etc/fstab
```

### fstab 형식

```
장치명(UUID)    마운트포인트    파일시스템    옵션    dump    fsck
```

```
# /etc/fstab 예시
UUID=xxxx-xxxx    /data    ext4    defaults    0    0
/dev/sdb1         /data    ext4    defaults    0    0
```

| 필드 | 설명 |
|------|------|
| 장치명/UUID | `/dev/sdb1` 또는 UUID 값 |
| 마운트 포인트 | `/data`, `/mnt/backup` 등 |
| 파일시스템 | ext4, xfs, nfs, swap 등 |
| 옵션 | defaults, ro, rw, noauto 등 |
| dump | 백업 여부 (0=미사용, 1=사용) |
| fsck | 부팅 시 파일시스템 검사 순서 (0=생략) |

### 주요 마운트 옵션

| 옵션 | 설명 |
|------|------|
| `defaults` | rw, suid, dev, exec, auto, nouser, async 조합 |
| `ro` | 읽기 전용 |
| `rw` | 읽기/쓰기 |
| `noexec` | 실행 파일 실행 금지 |
| `nosuid` | Set-UID/GID 비트 무시 |
| `noauto` | `mount -a` 시 자동 마운트 제외 |
| `nofail` | 마운트 실패해도 부팅 계속 진행 |
| `_netdev` | 네트워크 연결 후 마운트 (NFS 등에 사용) |

### UUID 확인

```bash
blkid /dev/sdb1
# /dev/sdb1: UUID="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx" TYPE="ext4"
```

### fstab 적용 확인

```bash
# fstab에 등록된 모든 항목 마운트
mount -a

# 오류 확인
mount -av
```

---

## ext4 vs xfs 비교

| 항목 | ext4 | xfs |
|------|------|-----|
| 최대 파일 크기 | 16TB | 8EB |
| 최대 볼륨 크기 | 1EB | 8EB |
| 복구 속도 | 느림 | 빠름 |
| 축소 | 가능 (`resize2fs`) | **불가** |
| 기본 파일시스템 | Ubuntu 계열 | **RHEL/Rocky 계열** |
| 저널링 | O | O |

---

## 스왑 (Swap)

물리 메모리가 부족할 때 디스크 공간을 임시 메모리처럼 사용하는 영역.

### 스왑 파티션 설정

```bash
# 1. 파티션 생성 (fdisk에서 타입을 Linux swap으로 변경)
fdisk /dev/sdb
# n → p → 번호 → 크기 → t → 82(Linux swap) → w

# 2. 스왑 포맷
mkswap /dev/sdb2

# 3. 스왑 활성화
swapon /dev/sdb2

# 4. 스왑 확인
swapon -s
free -h

# 5. 비활성화
swapoff /dev/sdb2
```

### 스왑 파일 생성 (파티션 없이)

```bash
# 1. 스왑 파일 생성 (2GB)
dd if=/dev/zero of=/swapfile bs=1M count=2048

# 2. 권한 설정 (root만 읽기/쓰기)
chmod 600 /swapfile

# 3. 스왑 포맷
mkswap /swapfile

# 4. 활성화
swapon /swapfile

# 5. /etc/fstab에 등록 (영구)
echo "/swapfile none swap defaults 0 0" >> /etc/fstab
```

---

## 파일시스템 검사 및 복구

### ext4 파일시스템 — fsck

```bash
# 마운트 해제 후 검사 (마운트 상태에서 실행 금지)
umount /dev/sdb1
fsck /dev/sdb1
fsck -y /dev/sdb1      # 모든 질문에 yes 자동 응답
fsck -n /dev/sdb1      # 읽기 전용 검사 (수정 안 함)
e2fsck -f /dev/sdb1    # 강제 검사
```

### xfs 파일시스템 — xfs_repair

```bash
umount /dev/sdb1
xfs_repair /dev/sdb1       # 검사 및 복구
xfs_repair -n /dev/sdb1    # 읽기 전용 (수정 안 함)
xfs_check /dev/sdb1        # 검사만 (구형, xfs_repair -n 권장)
```

---

## 실습: 새 디스크 추가 절차

```bash
# 1. 디스크 확인
lsblk
fdisk -l

# 2. 파티션 생성
fdisk /dev/sdb
# n → p → 1 → Enter → +10G → w

# 3. partprobe로 갱신
partprobe /dev/sdb

# 4. 파일시스템 생성
mkfs.ext4 /dev/sdb1

# 5. 마운트 포인트 생성
mkdir /data

# 6. 마운트
mount /dev/sdb1 /data

# 7. 확인
df -h /data

# 8. /etc/fstab에 영구 등록
blkid /dev/sdb1
echo "UUID=xxxx /data ext4 defaults 0 0" >> /etc/fstab

# 9. 검증
umount /data
mount -a
df -h /data
```

---

## 관련 페이지

- [Linux-06-Compression.md](Linux-06-Compression.md) — 압축 (gzip, tar)
- [Linux-08-Storage-RAID-LVM.md](Linux-08-Storage-RAID-LVM.md) — RAID, LVM, Quota
