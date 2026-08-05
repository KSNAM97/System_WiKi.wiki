# 파티션과 마운트 (Partition & Mount)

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
