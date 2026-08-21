# 파티션과 마운트 (Partition & Mount)

> MBR/GPT 비교, fdisk 파티션 작업, mkfs 포맷, mount 명령, /etc/fstab 영구 등록

## 신규 디스크 추가 및 사용 절차 요약

신규 HDD를 추가하면 OS가 인식은 하지만 파티션과 파일시스템이 없으면 저장공간으로 사용할 수 없다.

| 단계 | 명령 | 설명 |
|------|------|------|
| 1) 디스크 추가 | `lsblk`, `fdisk -l` | HDD 장착 후 장치명 확인 (`/dev/sdb` 등) |
| 2) 파티션 생성 | `fdisk /dev/sdb` | n → p → 크기 → w |
| 3) 파일시스템 생성 | `mkfs.ext4 /dev/sdb1` | 포맷으로 저장 구조 생성 |
| 4) 마운트 | `mount /dev/sdb1 /data` | 디렉터리에 연결 후 사용 가능 |

영구 사용: `/etc/fstab`에 등록

---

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

## 파티션 구성 목적

| 목적 | 설명 |
|------|------|
| 멀티부팅 | 각 파티션에 다른 OS 설치 (Windows / Linux 공존) |
| 독립적인 정책 적용 | 파일시스템, 쿼터, 보안 정책을 파티션별로 개별 구성 |
| 안정성 확보 | 특정 파티션 손상 시 나머지 데이터 보호 |
| 부팅 최적화 | /boot 분리 시 복구 용이, fsck 일부 파티션만 검사 |
| 리소스 관리 | /var/log 폭주가 전체 / 용량을 채워 서비스 다운되는 상황 방지 |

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

# 기존 파일시스템이 남아있는 경우 강제 덮어쓰기 (-f)
mkfs -t xfs -f /dev/sdb1
mkfs -t ext4 -f /dev/sdb5

# 정보 확인
blkid /dev/sdb1
```

> **참고**: ext4 포맷 후 파티션에 `lost+found` 디렉터리가 자동 생성된다. 이는 ext 파일시스템의 정상적인 복구 디렉터리다.

> **주의**: 마운트 포인트에 계정을 먼저 생성하면 마운트 후 홈 디렉터리 파일이 숨겨진다. **디렉터리 생성 → 마운트 → 계정 생성** 순서를 지켜야 한다. 만약 계정을 먼저 생성했다면 `/etc/skel`의 파일을 해당 계정 디렉터리로 복사해야 한다.
> ```bash
> cp -a /etc/skel/. /homeLG/mmUser1
> ```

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
df -h       # 파티션별 사용량 (보기 쉬운 단위)
df -T       # 파일시스템 종류(ext4, xfs 등) 포함
df -Th      # 파일시스템 종류 + 보기 쉬운 단위
lsblk
lsblk -f    # 파일시스템 정보, UUID 포함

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

## 파티션 종류 (MBR 기준)

| 종류 | 설명 |
|------|------|
| 주 파티션 (Primary) | 운영체제가 직접 인식·부팅 가능. 최대 4개 (주+확장 합산) |
| 확장 파티션 (Extended) | 데이터 저장 영역이 아닌 논리 파티션 컨테이너. 디스크당 1개만 가능 |
| 논리 파티션 (Logical) | 확장 파티션 내부에 생성하는 실제 저장 파티션. 번호는 항상 5번부터 시작 |

```
5개 파티션이 필요한 경우 예시:
  |  P  |  P  |  L  |  L  |  L  |
              --------E-----------
```

> 주 파티션 번호 1~4가 Primary/Extended에 예약되므로, 논리 파티션은 자동으로 5번부터 할당된다.

---

## 파일시스템 종류

| 종류 | 설명 |
|------|------|
| ext2 | 16GB 단일 파일, 최대 4TB 볼륨 지원 |
| ext3 | ext2 + 저널링(Journaling). 2TB 단일 파일, 최대 16TB |
| ext4 | 16TB 단일 파일, 최대 1EB. ext2/ext3 호환. CentOS 6까지 기본 |
| xfs | CentOS 7/Rocky 9 기본. 16EB 최대 볼륨, 대용량 고성능 환경에 적합 |
| swap | RAM 부족 시 디스크를 가상 메모리로 사용 |

### Journaling File System

파일시스템 변경 사항을 저널(log)에 먼저 기록한 뒤 실제 데이터 블록에 반영한다. 시스템이 갑자기 종료되어도 저널 정보로 빠른 복구가 가능하다.

### SWAP 권장 용량 (Red Hat 기준)

| RAM 용량 | 권장 SWAP |
|---------|----------|
| 4GB 이하 | 최소 2GB |
| 4GB ~ 16GB | 최소 4GB |
| 16GB ~ 64GB | 최소 8GB |
| 64GB ~ 256GB | 최소 16GB |
| 256GB ~ 512GB | 최소 32GB |

---

## UUID (Universally Unique Identifier)

UUID는 디스크 파티션의 파일시스템을 식별하는 고유 ID이다.

- 장치명(`/dev/sdb1`)은 디스크 인식 순서에 따라 재부팅 시 변경될 수 있다.
- UUID는 장치명이 바뀌어도 동일 파일시스템에 대해 그대로 유지된다.
- `/etc/fstab`에 UUID로 등록하면 장치명 변경에도 안정적으로 마운트된다.

```bash
blkid             # 모든 파티션의 UUID 확인
lsblk -f          # 파일시스템 정보와 UUID 함께 표시
```

---

## 디스크 타입 (Disk Type)

### IDE (Integrated Drive Electronics)

- 가장 오래된 규격으로 40개의 핀으로 구성된 직사각형 포트
- CPU에서 직접 하드 관리하기 때문에 CPU 소모율이 증가하며, 부팅 중 장착 불가
- 최신 규격에서는 초당 133MB 데이터 전송
- 장치명: `/dev/hda`, `/dev/hdb`, `/dev/hdc` (CentOS 7 이상에서는 `/dev/sda`, `/dev/sdb`로 출력)

### SATA (Serial Advanced Technology Attachment)

- IDE를 대체한 직렬 전송 방식의 하드디스크 규격
- 속도: SATA1 = 150MB/s, SATA2 = 300MB/s, SATA3 = 600MB/s
- Hot-plug(전원 유지 상태에서 장치 연결/제거) 기능 지원
- 장치명: `/dev/sda`, `/dev/sdb`, `/dev/sdc`

### SSD (Solid State Drive)

- 플래시 메모리 기반 반도체 저장 장치 (기계적 회전 부품 없음)
- 랜덤 액세스 속도가 HDD보다 뛰어나고 지연 시간(latency) 낮음
- 충격에 강하고 소음이 거의 없으며 소비 전력도 HDD보다 적음
- 장치명: `/dev/sda`, `/dev/sdb`, `/dev/sdc`

### SCSI (Small Computer System Interface)

- 서버·워크스테이션용 고속 디스크/장치 인터페이스 규격
- 내부 SCSI 컨트롤러 칩이 디스크를 직접 관리 → IDE보다 CPU 부하 적음
- Hot-plug 기능 지원, 전용 SCSI 컨트롤러(확장 카드) 필요
- 장치명: 최신 리눅스에서는 `/dev/sda`, `/dev/sdb`, `/dev/sdc` 형태로 통합 표시

### SAS (Serial Attached SCSI)

- SCSI 규격을 직렬 방식으로 발전시킨 인터페이스, 주로 서버·스토리지 장비에 사용
- SATA 하드디스크를 SAS 장치에 연결 가능하지만 반대(SAS → SATA)는 불가
- 고성능·고신뢰성 환경(DB 서버, 엔터프라이즈 스토리지)에 적합
- 장치명: `/dev/sda`, `/dev/sdb`, `/dev/sdc`

---

## fstab 등록 방법

재부팅 후에도 마운트를 유지하려면 `/etc/fstab`에 등록한다.

### 방법1 — 장치명으로 등록

```bash
vi /etc/fstab
```

```
/dev/sdb1    /GIT    xfs     defaults    0 0
/dev/sdb5    /data   ext4    defaults    0 0
```

> 주의: 장치명은 디스크 인식 순서에 따라 재부팅 시 변경될 수 있어 권장하지 않음

### 방법2 — UUID로 등록 (권장)

```bash
# UUID 확인
blkid

# fstab 편집
vi /etc/fstab
```

```
UUID=84c8cce4-41dd-40ca-9cc7-515da1bcd086    /GIT    xfs     defaults    0 0
UUID=d5e90034-1c84-4599-8617-02bb70a1cc7e    /data   ext4    defaults    0 0
```

> UUID는 장치명이 바뀌어도 동일한 파일시스템을 정확히 찾을 수 있어 권장 방식

### fstab 옵션 상세

| 옵션 | 설명 |
|------|------|
| `defaults` | 일반적인 HDD 사용 설정 (rw, exec, auto, nouser, async 포함) |
| `exec` | 파일 실행 허용 |
| `noexec` | 파일 실행 허용하지 않음 |
| `ro` | 읽기 전용 |
| `rw` | 읽기/쓰기 모두 가능 |
| `user` | 일반 사용자도 마운트 가능 |
| `nouser` | 일반 사용자는 마운트 불가 (root만 가능) |
| `nosuid` | Set-UID, Set-GID 사용 불가 |

### dump 필드

| 값 | 의미 |
|----|------|
| `0` | dump를 사용하여 파일 백업 안 함 |
| `1` | dump를 사용하여 파일 백업 수행 |

### fsck 필드 (부팅 시 파일시스템 검사 순서)

| 값 | 의미 |
|----|------|
| `0` | 재부팅 시 fsck 검사 생략 |
| `1` | 재부팅 시 `/` (root) 파일시스템부터 먼저 검사 |
| `2` | 재부팅 시 root 이외의 파일시스템 검사 (root 다음 순서) |

```bash
# fstab 수정 후 적용
mount -a        # fstab에 등록된 항목 모두 마운트
mount -av       # 상세 출력으로 오류 확인
```

---

## CD-ROM 마운트 예제

```bash
# 마운트 포인트 생성
mkdir -p /media/cdrom

# CD-ROM 장치 확인
ls -l /dev/sr*
# brw-rw----+ 1 root cdrom 11, 0 ... /dev/sr0

# 마운트 (CD-ROM은 자동으로 읽기 전용 마운트)
mount /dev/sr0 /media/cdrom/
# mount: /media/cdrom: WARNING: source write-protected, mounted read-only.

# 언마운트
umount /media/cdrom
```

---

## 관련 페이지

- [Linux-06-Compression.md](Linux-06-Compression.md) — 압축 (gzip, tar)
- [Linux-08-Storage-RAID-LVM.md](Linux-08-Storage-RAID-LVM.md) — RAID, LVM, Quota
