# 리눅스 시작 실습 (IP 설정, SELinux, SSH, 종료, 가상 콘솔)

> 네트워크 IP 설정, SELinux 비활성화, SSH 허용, 종료·재부팅, 호스트명 변경

## 1. 네트워크(IP) 확인

```bash
# 인터페이스 정보 확인
ifconfig                    # net-tools 패키지 필요
ip addr                     # 모든 인터페이스 주소
ip addr show ens160         # 특정 인터페이스만 확인

# net-tools 설치 (ifconfig 없을 때)
dnf install -y bind-utils net-tools
```

---

## 2. 고정 IP 설정 (NetworkManager)

```bash
cd /etc/NetworkManager/system-connections/
gedit ens160.nmconnection
```

설정 파일 내용:

```ini
[ipv4]
method=manual
address1=192.168.10.100/24,192.168.10.2   # IP/넷마스크, 게이트웨이
dns=192.168.10.2                           # DNS 서버
```

```bash
# 설정 적용 (연결 재시작)
nmcli connection down ens160
nmcli connection up ens160

# IP가 안 바뀌면 재부팅
reboot

# 변경 확인
ifconfig
```

---

## 3. 시스템 업데이트

```bash
dnf -y update
```

---

## 4. SELinux 설정

SELinux(Security Enhanced Linux): 리눅스 보안 강화 모듈

| 모드 | 설명 |
|------|------|
| enforcing | 강제 모드 (정책 위반 시 차단) |
| permissive | 경고 모드 (허용하나 로그 기록) |
| disabled | 비활성화 |

```bash
# 현재 상태 확인
sestatus
getenforce

# 방법 1) grubby 사용 (커널 부팅 옵션)
grubby --update-kernel ALL --args selinux=0

# 방법 2) 설정 파일 수정
vi /etc/selinux/config
# SELINUX=enforcing → SELINUX=disabled

# 되돌리기 (재활성화)
grubby --update-kernel ALL --remove-args selinux

# 적용을 위해 재부팅
reboot

# 확인
sestatus
getenforce
```

---

## 5. SSH root 원격 접속 허용

SSH(Secure Shell): 원격지에서 서버에 안전하게 접속하는 프로토콜 (포트 22)

```bash
vi /etc/ssh/sshd_config
```

```
# Authentication:
PermitRootLogin yes      # 주석(#) 제거, root SSH 로그인 허용
```

```bash
# sshd 재시작
systemctl restart sshd

# 패키지 확인
rpm -qa | grep ssh
# openssh-server
# openssh-clients
```

---

## 6. 시스템 종료 / 재부팅

```bash
# 즉시 종료
shutdown now
halt -p

# 재부팅
reboot

# 예약 종료 (10분 후)
shutdown -P +10

# 예약 종료 취소
shutdown -c

# 경고 메시지만 전송 (실제 종료 X)
shutdown -k +30

# 지정 시간에 재부팅
shutdown -r 23:00
```

### shutdown 옵션

| 옵션 | 의미 |
|------|------|
| `-P` | Power off (전원 종료) |
| `-r` | Reboot (재부팅) |
| `-H` | Halt (정지) |
| `-c` | 예약된 종료 취소 |
| `-k` | 경고 메시지만 전송 (실제 종료 X) |
| `+10` | 10분 후 |
| `23:00` | 23시 정각 |

---

## 7. 가상 콘솔 (tty) 전환

리눅스는 여러 개의 가상 콘솔(tty)을 단축키로 전환하며 관리 가능

| 단축키 | 동작 |
|--------|------|
| Ctrl + Alt + F1 | 그래픽(GUI) 콘솔 |
| Ctrl + Alt + F2~F6 | 텍스트 콘솔(tty2~tty6) |

---

## 8. 서버 이름(호스트명) 변경

```bash
hostnamectl set-hostname Server-A
exec bash     # 현재 쉘 재실행 (프롬프트 즉시 반영)
# 결과: [root@Server-A ~]#

---

## 관련 페이지

- [Linux-00-Overview.md](Linux-00-Overview.md) — 리눅스 개요, 커널·쉘 구조
- [Linux-02-Basic-Commands.md](Linux-02-Basic-Commands.md) — 기본 명령어 정리
```
