# 스토리지 관리 (RAID, LVM, Quota)

> RAID 레벨(0/1/5/6/10), LVM 볼륨 그룹·논리 볼륨 구성, Disk Quota

## RAID (Redundant Array of Independent Disks)

여러 개의 물리 디스크를 하나로 묶어 성능·용량·안정성을 향상시키는 기술

### RAID 레벨 비교

| RAID | 최소 디스크 | 장점 | 단점 | 사용 목적 |
|------|-----------|------|------|---------|
| Linear | 2개 | 단순 용량 합산 | 안정성 없음 | 용량 확장 |
| RAID 0 | 2개 | 속도 향상 (스트라이핑) | 1개만 고장나도 전체 손실 | 고성능 |
| RAID 1 | 2개 | 완전 미러링 (복구 가능) | 용량 50% 손실 | 중요 데이터 |
| RAID 5 | 3개 | 속도+안정성, 1개 고장 허용 | 2개 고장 시 손실 | 범용 서버 |
| RAID 6 | 4개 | 2개 고장 허용 | 비용 높음 | 고가용성 |
| RAID 10 | 4개 | 속도+미러링 | 용량 50% 손실 | 고성능+안정성 |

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
