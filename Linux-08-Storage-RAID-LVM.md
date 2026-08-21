# 스토리지 관리 (RAID, LVM, Quota)

> RAID 레벨(0/1/5/6/10), LVM 볼륨 그룹·논리 볼륨 구성, Disk Quota

## RAID (Redundant Array of Independent Disks)

여러 개의 물리 디스크를 하나로 묶어 성능·용량·안정성을 향상시키는 기술

### Hardware RAID vs Software RAID

| 구분 | Hardware RAID | Software RAID |
|------|--------------|---------------|
| 처리 주체 | 전용 RAID 컨트롤러 카드 | 운영체제(OS), CPU |
| 성능 | 고성능 (CPU 부담 없음) | CPU 사용량 증가 |
| 비용 | 높음 (전용 카드 필요) | 낮음 (HDD/SSD만 필요) |
| Hot Swap | 완전 지원 | 제한적 |
| 구성 도구 | RAID 카드 전용 소프트웨어 | `mdadm` (Linux) |
| 적합 환경 | 기업 서버, 대규모 환경 | 소규모, 클라우드 환경 |

- Linux Software RAID: `mdadm` 명령어로 구성
- RAID 카드 고장 시 같은 제조사/모델/펌웨어가 필요할 수 있어 주의

### RAID 레벨 비교

| RAID | 최소 디스크 | 장점 | 단점 | 사용 목적 | 공간효율 |
|------|-----------|------|------|---------|---------|
| Linear | 2개 | 단순 용량 합산 | 안정성 없음 | 용량 확장 | 100% |
| RAID 0 | 2개 | 속도 향상 (스트라이핑) | 1개만 고장나도 전체 손실 | 고성능 | 100%* |
| RAID 1 | 2개 | 완전 미러링 (복구 가능) | 용량 50% 손실 | 중요 데이터 | 50% |
| RAID 5 | 3개 | 속도+안정성, 1개 고장 허용 | 2개 고장 시 손실 | 범용 서버 | (n-1)/n |
| RAID 6 | 4개 | 2개 고장 허용 | 비용 높음 | 고가용성 | (n-2)/n |
| RAID 10 | 4개 | 속도+미러링 | 용량 50% 손실 | 고성능+안정성 | 50% |

> **RAID 0**: 용량이 다른 디스크 혼용 시 가장 작은 디스크 용량 기준으로 계산 (예: 10T+1T+1T+1T = 4T)
> **RAID 5 공간효율**: HDD 4개=75%, 5개=80%, 10개=90% — HDD 수가 많을수록 효율 증가
> **RAID 6**: 패리티 비트 2개 사용 → RAID 5보다 안정성 높으나 공간효율은 낮음. 일반적으로 HDD 10개 이상 환경에 사용

### mdadm (소프트웨어 RAID)

```bash
# mdadm 설치
dnf install -y mdadm

# RAID 생성
# Linear RAID
mdadm --create /dev/md0 --level=linear --raid-devices=2 /dev/sdb1 /dev/sdc1

# RAID 0 (스트라이핑)
mdadm --create /dev/md0 --level=0 --raid-devices=2 /dev/sdb1 /dev/sdc1

# RAID 1 (미러링)
mdadm --create /dev/md1 --level=1 --raid-devices=2 /dev/sdb1 /dev/sdc1

# RAID 5
mdadm --create /dev/md5 --level=5 --raid-devices=3 /dev/sdb1 /dev/sdc1 /dev/sdd1

# RAID 상태 확인
mdadm --detail /dev/md0
cat /proc/mdstat

# 파일시스템 생성 및 마운트
mkfs.ext4 /dev/md0
mkdir /raid
mount /dev/md0 /raid

# mdadm 설정 저장
mdadm --detail --scan >> /etc/mdadm.conf

# /etc/fstab 등록
echo "/dev/md0  /raid  ext4  defaults  0  0" >> /etc/fstab
```

### MD127 문제 해결

RAID 재부팅 후 `/dev/md0` 대신 `/dev/md127`로 자동 생성되는 경우가 있다. 디스크에 이전 RAID 메타데이터(Superblock)가 남아 있어 OS가 임시 장치 번호를 할당하는 현상이다.

```bash
# 1. 자동 조립된 RAID 정지
mdadm --stop /dev/md127

# 2. 메타데이터 초기화 (superblock 삭제)
mdadm --zero-superblock /dev/sdb1
mdadm --zero-superblock /dev/sdc1

# 3. RAID 재생성
mdadm --create /dev/md0 --level=linear --raid-devices=2 /dev/sdb1 /dev/sdc1

# 4. mdadm.conf 저장 (현재 조립된 RAID 정보 기록)
mdadm --detail --scan > /etc/mdadm.conf

# 5. initramfs 갱신 (재부팅 후 자동 인식되도록)
dracut -fv
```

---

## LVM (Logical Volume Manager)

물리 디스크를 논리적 볼륨으로 유연하게 관리하는 시스템

```
물리 볼륨(PV) → 볼륨 그룹(VG) → 논리 볼륨(LV) → 파일시스템
/dev/sdb1        vg_data          lv_data           ext4
/dev/sdc1    ────┘
```

### LVM 구성 요소

| 구성요소 | 약자 | 설명 |
|---------|------|------|
| Physical Volume | PV | 실제 디스크 또는 파티션 |
| Volume Group | VG | PV를 묶은 풀(Pool) |
| Logical Volume | LV | VG에서 잘라 쓰는 논리 파티션 |
| Physical Extent | PE | VG를 구성하는 최소 단위 (기본 4MB) |

### LVM 생성 순서

```bash
# 1. 파티션 생성 (fdisk에서 타입을 8e Linux LVM으로 설정)
fdisk /dev/sdb      # n → p → 1 → Enter → Enter → t → 8e → w
partprobe /dev/sdb

# 2. 물리 볼륨(PV) 생성
pvcreate /dev/sdb1 /dev/sdc1
pvs                 # PV 목록 확인
pvdisplay           # PV 상세 정보

# 3. 볼륨 그룹(VG) 생성
vgcreate vg_data /dev/sdb1 /dev/sdc1
vgs                 # VG 목록 확인
vgdisplay           # VG 상세 정보

# 4. 논리 볼륨(LV) 생성
lvcreate -L 10G -n lv_data vg_data   # 10GB LV 생성
lvcreate -l 100%FREE -n lv_all vg_data  # 남은 공간 전부 사용
lvs                 # LV 목록
lvdisplay           # LV 상세

# 5. 파일시스템 생성 및 마운트
mkfs.ext4 /dev/vg_data/lv_data
mkdir /data
mount /dev/vg_data/lv_data /data

# 6. /etc/fstab 등록
echo "/dev/vg_data/lv_data  /data  ext4  defaults  0  0" >> /etc/fstab
```

### LVM 확장

```bash
# LV 확장 (온라인 확장 가능)
lvextend -L +5G /dev/vg_data/lv_data
resize2fs /dev/vg_data/lv_data    # ext4 파일시스템 확장
xfs_growfs /data                   # xfs 파일시스템 확장

# VG에 디스크 추가 후 LV 확장
pvcreate /dev/sdd1
vgextend vg_data /dev/sdd1
lvextend -L +10G /dev/vg_data/lv_data
resize2fs /dev/vg_data/lv_data
```

### LVM 제거

```bash
umount /data
lvremove /dev/vg_data/lv_data
vgremove vg_data
pvremove /dev/sdb1 /dev/sdc1
```

---

## Disk Quota

특정 사용자나 그룹의 디스크 사용량을 제한하는 기능

### Quota가 필요한 이유

- 리눅스는 기본적으로 사용자의 디스크 사용량을 제한하지 않는다 — 특정 사용자가 전체 용량을 차지할 수 있다
- 운영체제가 설치된 파티션의 용량이 부족해지면 시스템 또는 프로세스가 다운될 수 있다
- 사용자 계정은 OS 파티션이 아닌 별도 파티션에 생성하는 것을 권장한다

**활용 예시**
- 대학 서버: 학생 계정마다 2GB 제한으로 타 학생 공간 침해 방지
- 기업 서버: 특정 프로젝트 그룹에만 500GB 할당
- 웹호스팅 서버: 사용자별 저장 공간 제한으로 서비스 품질 유지

### Quota 설정 절차

```bash
# 1. 패키지 설치
dnf install -y quota

# 2. /etc/fstab 에 usrquota 옵션 추가
# /dev/sdb1  /data  ext4  defaults,usrquota  0  0
vi /etc/fstab

# 3. 파일시스템 재마운트
mount -o remount /data

# 4. quota DB 파일 생성
quotacheck -cugm /data

# 5. quota 활성화
quotaon /data

# 6. 사용자 quota 설정 (edquota)
edquota user1   # vi 편집기 열림
# soft: 경고 한도, hard: 절대 한도 (블록=KB, 아이노드=파일 개수)

# 7. quota 상태 확인
repquota /data
quota user1
```

### edquota 설정 형식

```
Disk quotas for user user1 (uid 1001):
  Filesystem  blocks  soft  hard  inodes  soft  hard
  /dev/sdb1   0       500000 600000  0    0     0
```

| 항목 | 설명 |
|------|------|
| blocks | 현재 사용 블록 수 |
| soft (블록) | 경고 한도 (grace period 후 차단) |
| hard (블록) | 절대 한도 (초과 불가) |
| inodes | 현재 파일 개수 |
| soft (inode) | 파일 개수 경고 한도 |
| hard (inode) | 파일 개수 절대 한도 |

---

## 관련 페이지

- [Linux-07-Partition-Mount.md](Linux-07-Partition-Mount.md) — 파티션, 마운트
- [Linux-09-Network-Filesystems.md](Linux-09-Network-Filesystems.md) — NFS, Samba
