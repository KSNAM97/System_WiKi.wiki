# System Wiki

> Rocky Linux 9 기반 시스템 관리, 쉘 스크립트, 데이터베이스, HTML, Docker, Kubernetes, AWS, Python 학습 자료 모음

## 목차

- [Linux (Rocky Linux 9)](#linux)
- [Shell Script](#shell-script)
- [Database (MariaDB/MySQL)](#database)
- [HTML](#html)
- [Docker](#docker)
- [Kubernetes](#kubernetes)
- [AWS](#aws)
- [Python](#python)

---

## Linux

Rocky Linux 9 기반 리눅스 시스템 관리 핵심 정리

| 파일 | 내용 |
|------|------|
| [Linux-00-Overview.md](Linux-00-Overview) | 리눅스 개요, GNU, 가상머신, 커널, 쉘, 배포판, 디렉터리 구조 |
| [Linux-01-Getting-Started.md](Linux-01-Getting-Started) | IP 설정, SELinux, SSH 초기 설정, 종료/재부팅, 호스트명 변경 |
| [Linux-02-Basic-Commands.md](Linux-02-Basic-Commands) | cd, ls, cp, mv, grep, rm, mkdir, 와일드카드 |
| [Linux-03-Vi-Editor.md](Linux-03-Vi-Editor) | Vi/Vim 편집기 - 명령/입력/라인 모드, 검색, 치환 |
| [Linux-04-User-Management.md](Linux-04-User-Management) | useradd, usermod, userdel, passwd, groupadd, su |
| [Linux-05-Permissions.md](Linux-05-Permissions) | chmod, chown, umask, Set-UID, Sticky Bit, Set-GID |
| [Linux-06-Compression.md](Linux-06-Compression) | gzip, bzip2, xz, tar (묶기+압축) |
| [Linux-07-Partition-Mount.md](Linux-07-Partition-Mount) | fdisk, mkfs, mount, /etc/fstab (자동 마운트) |
| [Linux-08-Storage-RAID-LVM.md](Linux-08-Storage-RAID-LVM) | RAID (Linear/0/1/5), mdadm, LVM (PV/VG/LV), Disk Quota |
| [Linux-09-Network-Filesystems.md](Linux-09-Network-Filesystems) | NFS 서버/클라이언트, Samba (SMB) |
| [Linux-10-Remote-Access.md](Linux-10-Remote-Access) | SSH, SCP, SFTP, vsFTP 서버 |
| [Linux-11-Network-Services.md](Linux-11-Network-Services) | DHCP (dhcpd, DORA), DNS (BIND, named.conf, 존 파일) |
| [Linux-Rocky9-vs-Rocky10.md](Linux-Rocky9-vs-Rocky10) | Rocky Linux 9 vs 10 비교 (아키텍처, 소프트웨어, 지원기간) |
| [Linux-Practice.md](Linux-Practice) | 파티션+사용자 통합 문제, LVM 연습, NFS 설정 실습 |

### Rocky Linux 9 vs Rocky Linux 10

주요 차이점 요약:

| 항목 | Rocky 9 | Rocky 10 |
|------|---------|---------|
| 커널 | 5.14 | 6.12 |
| 아키텍처 | x86-64-v2 이상 | x86-64-v3 이상 (v2 지원 중단) |
| Python | 3.9 | 3.12 |
| 데스크톱 | X.Org/Wayland | Wayland 전용 |
| DHCP 서버 | ISC DHCP | Kea DHCP |
| EOL | 2032-05-31 | 2035-05-31 |

자세한 비교: [Linux-Rocky9-vs-Rocky10.md](Linux-Rocky9-vs-Rocky10)

---

## Shell Script

Bash 쉘 스크립트 핵심 문법 정리

| 파일 | 내용 |
|------|------|
| [Shell-01-Variables.md](Shell-01-Variables) | 변수 선언/참조, 환경변수 (PATH, HOME, USER, SHELL, PS1), date 형식 |
| [Shell-02-Metacharacters.md](Shell-02-Metacharacters) | 글롭 (*, ?, []), 중괄호 확장 {a,b}, 명령치환 $(), 산술 $(()) |
| [Shell-03-Conditions.md](Shell-03-Conditions) | exit 코드, test/[], if-then-fi, if-elif-else, case, read |
| [Shell-04-Loops.md](Shell-04-Loops) | for, while, until, break, continue, 실용 반복문 스크립트 |
| [Shell-05-Cron.md](Shell-05-Cron) | crontab 형식 (분 시 일 월 요일), crond, @reboot, anacron |
| [Shell-06-Arrays-Parameters.md](Shell-06-Arrays-Parameters) | 배열 생성/접근/수정/삭제, 위치 매개변수 ($0, $1, $#, $@) |
| [Shell-07-Example-Scripts.md](Shell-07-Example-Scripts) | 실습 문제 - rl9_setup.sh(패키지·셸 환경 일괄 설정), vimrc_setup.sh(.vimrc·alias 배포), guest_setup.sh(guest 계정 재적용) |
| [Shell-08-Functions.md](Shell-08-Functions) | 함수 정의/호출, 함수 매개변수, local 변수, return과 명령 치환, 재귀 함수 |
| [Shell-09-Syntax-Master.md](Shell-09-Syntax-Master) | Shebang, declare 변수 타입, 예약 변수, 이스케이프 문자, 문자열 패턴 치환, 연관 배열, read, 명령 치환, 종료 상태 코드, 콜론 유무에 따른 매개변수 확장 차이 |
| [Shell-10-Script-Execution.md](Shell-10-Script-Execution) | ./script.sh · bash/sh script.sh · source(.) script.sh 실행 방식 비교 |
| [Shell-11-Shell-Types.md](Shell-11-Shell-Types) | 대화형/비대화형 쉘($-, PS1), 로그인/비로그인 쉘($0, shopt), 설정 파일 로딩 조합 |
| [Shell-12-Exit-Status-Advanced.md](Shell-12-Exit-Status-Advanced) | 예약 종료 코드(126·127·128+N·130), $PIPESTATUS·pipefail, &&/|| 단락 평가, exit/return 범위 |
| [Shell-13-Test-Command.md](Shell-13-Test-Command) | test·[·[[ 의 차이, test -t 터미널 검사, [[ =~ ]] 정규식 매치 |
| [Shell-14-Pattern-Matching.md](Shell-14-Pattern-Matching) | 글롭 패턴(*, ?, [...]), POSIX 문자 클래스, extglob(?(),*(),+(),@(),!()) |

### 빠른 참조

```bash
# 변수
name=value; echo $name; echo "${name}suffix"

# 조건
if [ "$x" -gt 5 ]; then echo "ok"; fi
case "$cmd" in start) ... ;; stop) ... ;; *) ... ;; esac

# 반복
for i in {1..10}; do echo $i; done
while [ $i -le 5 ]; do echo $i; ((i++)); done

# cron (매일 03시 실행)
0 3 * * * /scripts/backup.sh >> /var/log/backup.log 2>&1
```

---

## Database

MariaDB/MySQL 데이터베이스 학습 자료

| 파일 | 내용 |
|------|------|
| [DB-01-Setup.md](DB-01-Setup) | MariaDB 설치, 보안 설정, 계정/권한, 방화벽, Workbench |
| [DB-02-SQL-Syntax.md](DB-02-SQL-Syntax) | DDL (CREATE/ALTER/DROP), DML (SELECT/INSERT/UPDATE/DELETE), DCL, 데이터 타입, 제약조건 |
| [DB-03-EMP-DEPT.md](DB-03-EMP-DEPT) | emp/dept 스키마, SELECT/WHERE/ORDER BY/LIKE/GROUP BY/HAVING/INNER JOIN 실습 |
| [DB-04-Constraint.md](DB-04-Constraint) | 제약조건 개념 - 기본키(PK), 고유키(Unique), 외래키(FK) |
| [DB-05-Inner-Join.md](DB-05-Inner-Join) | INNER JOIN 개념, customer/orders 테이블 조인 실습 |
| [DB-Practice.md](DB-Practice) | 종합 실습 문제 (집계, JOIN, 서브쿼리) |

### 빠른 참조

```sql
-- 기본 SELECT
SELECT ename, sal FROM emp WHERE deptno = 10 ORDER BY sal DESC;

-- 집계
SELECT deptno, COUNT(*), AVG(sal) FROM emp GROUP BY deptno HAVING AVG(sal) >= 2000;

-- JOIN
SELECT e.ename, d.dname FROM emp e INNER JOIN dept d ON e.deptno = d.deptno;
```

### emp 테이블 구조

| empno | ename | job | mgr | hiredate | sal | comm | deptno |
|-------|-------|-----|-----|----------|-----|------|--------|
| 7839 | KING | PRESIDENT | - | 1981-11-17 | 5000 | - | 10 |
| 7788 | SCOTT | ANALYST | 7566 | 1987-04-19 | 3000 | - | 20 |
| 7698 | BLAKE | MANAGER | 7839 | 1981-05-01 | 2850 | - | 30 |

---

## HTML

HTML 기초부터 폼까지

| 파일 | 내용 |
|------|------|
| [HTML-Basics.md](HTML-Basics) | HTML 구조, 태그 형식, 텍스트 태그, 블록/인라인, div/span, img, a, input, form |

### HTML 기본 구조

```html
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <title>페이지 제목</title>
</head>
<body>
    <h1>제목</h1>
    <p>문단 내용</p>
</body>
</html>
```

---

## Docker

컨테이너 기반 가상화 플랫폼

| 파일 | 내용 |
|------|------|
| [Docker-00-Install.md](Docker-00-Install) | Ubuntu·Rocky Linux Docker 설치 (get.docker.com, docker-ce Repository), hello-world 확인 |
| [Docker-01-Overview.md](Docker-01-Overview) | Docker 개요, VM vs Container, Image 레이어, 커널 격리(Namespace/cgroups), MSA |
| [Docker-02-Container.md](Docker-02-Container) | Dockerfile 문법, 이미지 빌드/태그/Registry, 실습 예제 |
| [Docker-03-Using-Containers.md](Docker-03-Using-Containers) | 컨테이너 생명주기, exec/attach, 로그, 파일 복사 |
| [Docker-04-Resource-Limits.md](Docker-04-Resource-Limits) | 메모리(-m, --memory-swap), CPU(--cpus, --cpuset-cpus), docker stats/events |
| [Docker-05-Storage.md](Docker-05-Storage) | overlay2, 익명 볼륨, Named Volume, Bind Mount, :ro |
| [Docker-06-Network.md](Docker-06-Network) | docker0, veth pair, 포트 포워딩(-p/-P), 사용자 정의 네트워크, DNS |
| [Docker-07-YAML-Compose.md](Docker-07-YAML-Compose) | YAML 문법, Docker Compose, depends_on, healthcheck, Reverse Proxy |

### 빠른 참조

```bash
# 이미지 빌드 및 실행
docker build -t myapp:v1.0 .
docker run -d --name web -p 8080:80 -v /webdata:/usr/share/nginx/html:ro nginx

# Compose
docker compose up -d
docker compose ps
docker compose logs -f
docker compose down
```

## Kubernetes

컨테이너 오케스트레이션 플랫폼

| 파일 | 내용 |
|------|------|
| [K8s-01-Overview.md](K8s-01-Overview) | VM vs Container, 멀티호스트 도커, 쿠버네티스 소개 및 필요성 |
| [K8s-02-Installation.md](K8s-02-Installation) | Docker 설치, kubeadm 7단계 클러스터 구성, CNI(Flannel) |
| [K8s-03-Pod-Creation.md](K8s-03-Pod-Creation) | kubectl 명령어 구조, Pod·Deployment 생성·관리, 커스텀 이미지 배포 |
| [K8s-04-Architecture.md](K8s-04-Architecture) | Control Plane·Worker Node 컴포넌트, 동작 흐름, Namespace, ResourceQuota, LimitRange |
| [K8s-05-Pod-Concepts.md](K8s-05-Pod-Concepts) | Pod 개념, Single/Multi Container, 생명주기, livenessProbe 3종 |
| [K8s-06-Controller.md](K8s-06-Controller) | RC·RS·Deployment·DaemonSet·StatefulSet·Job·CronJob |
| [K8s-07-Service.md](K8s-07-Service) | ClusterIP·NodePort·LoadBalancer·ExternalName·Headless Service |
| [K8s-07-2-Readiness-Probe.md](K8s-07-2-Readiness-Probe) | Readiness Probe 개념, Liveness Probe와의 차이, HTTP/Exec/TCP 검사 |
| [K8s-08-Ingress.md](K8s-08-Ingress) | Ingress · Ingress Controller · host/path 라우팅 · ingress-nginx |
| [K8s-09-Label.md](K8s-09-Label) | Label·Label Selector·Node Label·nodeSelector |
| [K8s-10-Pod-Scheduling.md](K8s-10-Pod-Scheduling) | nodeSelector·Node/Pod Affinity·Anti-Affinity·Taint&Toleration·Cordon/Drain |
| [K8s-11-Storage.md](K8s-11-Storage) | Volume·PV·PVC·StorageClass, emptyDir·hostPath 실습, NFS 기반 PV/PVC, Dynamic Provisioning |
| [K8s-12-ConfigMap-Secret.md](K8s-12-ConfigMap-Secret) | ConfigMap·Secret 개념, 환경변수/파일 Mount 사용법, Secret+MySQL 실습 |
| [K8s-13-AutoScaling.md](K8s-13-AutoScaling) | HPA·VPA·Cluster Autoscaler 개념, Metrics Server 동작 원리, HPA CPU/Memory 실습 |

### 빠른 참조

```bash
# 클러스터 상태 확인
kubectl get nodes
kubectl get pods --all-namespaces

# Pod 생성
kubectl run webserver --image=nginx:latest --port 80
kubectl apply -f pod.yaml

# Deployment
kubectl create deployment myapp --image=nginx --replicas=3
kubectl scale deployment myapp --replicas=5
kubectl delete deployment myapp
```

## AWS

Amazon Web Services 클라우드 기초 개념 및 핵심 서비스

### 이론

| 파일 | 내용 |
|------|------|
| [AWS-T01-Cloud-Basics.md](AWS-T01-Cloud-Basics) | AWS 개요, EC2·IAM·VPC·S3·Route 53·RDS, 클라우드 컴퓨팅·IaaS/PaaS/SaaS·고가용성, 리전·가용 영역 |
| [AWS-T02-EC2-Deployment.md](AWS-T02-EC2-Deployment) | EC2 인스턴스·EBS·AMI·요금 모델, 보안 그룹, 접속 방법, 생명주기, ENI/Elastic IP, User Data/Meta Data, IAM 역할, 수직/수평 확장, Auto Scaling, ELB·대상 그룹·리스너, EC2 모니터링(CloudWatch), Auto Scaling 정책·기타 기능, EFS, T 타입, EC2 사이즈 변경 |
| [AWS-T03-VPC.md](AWS-T03-VPC) | 사설망·NAT, CIDR·서브넷, VPC·라우트 테이블, 퍼블릭/프라이빗 서브넷·인터넷 게이트웨이, 기본/커스텀 VPC, Bastion Host·NAT Gateway, 보안 그룹·Stateful·Source·Prefix List, NACL(Stateless·규칙 번호·Deny), VPC Endpoint(Interface·Gateway), EICE, VPC Peering, Transit Gateway, Direct Connect |
| [AWS-T04-S3.md](AWS-T04-S3) | 객체 스토리지 개념, 버킷·객체 구성 요소, S3 비용·스토리지 클래스(Standard·IA·Glacier), S3 권한(IAM·버킷 정책·ACL), 버전 관리·객체 잠금(WORM), 수명주기(Lifecycle), 정적 웹 호스팅, 액세스 로깅·이벤트 알림(Lambda 이미지 리사이징) |
| [AWS-T05-RDS.md](AWS-T05-RDS) | RDB 개념, RDS 개요·EC2 연동, Multi-AZ 고가용성·Read Replica, RDS 접속·인증(Username/Password·IAM DB 인증), Amazon Aurora(분산 스토리지·Quorum·Self-Healing·Cluster Failover), Aurora Global Database(RPO/RTO), 백업·Clone·Backtrack |
| [AWS-T06-Monitoring.md](AWS-T06-Monitoring) | CloudWatch 지표·로그·경보·Composite Alarm, CloudTrail(Trail·Management/Data/Insight Event), AWS KMS 개요 |
| [AWS-T07-Decoupling-SQS.md](AWS-T07-Decoupling-SQS) | 디커플링 개념, 결합(Coupling) 유형, Amazon SQS(Standard/FIFO, 멱등성, 메시지 상태, Producer/Consumer, Visibility Timeout, Long/Short Polling) |
| [AWS-T08-SNS.md](AWS-T08-SNS) | Amazon SNS(Pub/Sub, Fan Out), SNS vs SQS, 메시지 필터링, SQS/SNS FIFO(Deduplication ID, Message Group ID), SNS FIFO Archive/Replay |
| [AWS-T09-Route53.md](AWS-T09-Route53) | DNS 개념, 도메인·APEX·서브도메인, 레코드 종류(A·AAAA·CNAME·Alias·NS·MX·TXT), TTL, Hosted Zone, Alias Record 우선 사용 이유, 라우팅 정책, 도메인 등록(Route 53 vs 외부) |
| [AWS-T10-Route53-HealthCheck-RoutingPolicy.md](AWS-T10-Route53-HealthCheck-RoutingPolicy) | Route 53 Health Check(모니터링 대상·리소스 점검 방식·18% 상태 판정 규칙·조합), 8가지 라우팅 정책(Simple·Failover·Geolocation·Geoproximity·Latency-Based·IP-based·Multivalue Answer·Weighted) 비교와 실무 포인트 |
| [AWS-T11-CloudFront.md](AWS-T11-CloudFront) | CloudFront CDN 개념, 엣지 로케이션, 정적/동적 콘텐츠 비교, S3 Origin·Custom Origin·Origin Group·Origin Custom Header, Behavior·Viewer 설정·Policy(Cache/Origin Request/Response Headers), API 연동과 ALB, OAC, 캐시 파일 관리(Invalidation vs 버저닝) |

### 가이드

| 파일 | 내용 |
|------|------|
| [AWS-G01-Signup.md](AWS-G01-Signup) | AWS 계정 가입 실습, 프리 티어 정책(무료/유료 플랜), 가입 절차, 가입 후 체크리스트(IAM·예산 알림·MFA·리전) |
| [AWS-G02-IAM-MFA.md](AWS-G02-IAM-MFA) | IAM 개념·기능, IAM 사용자 추가하기(세부 정보·권한·검토·암호 확인), 가상 MFA 디바이스 할당(QR·Google OTP), MFA 로그인 강제 IAM 정책(JSON), 사용자 그룹 연결, MFA 적용 IAM 사용자 생성 |
| [AWS-G03-EC2-Setup.md](AWS-G03-EC2-Setup) | 리전, 보안 그룹 생성 실습, IP·Port 개념, 인스턴스 시작(AMI·유형·키 페어·스토리지), 인스턴스 세부 내용, 인스턴스 종료 |
| [AWS-G04-EC2-Connect.md](AWS-G04-EC2-Connect) | EC2 인스턴스 접속 실습 - AWS 콘솔(EC2 Instance Connect), 터미널 SSH 접속, 키 페어 권한(chmod) 오류 해결 |
| [AWS-G05-Elastic-IP.md](AWS-G05-Elastic-IP) | 탄력적 IP(Elastic IP) 개념, 인스턴스 재시작 시 퍼블릭 IP 변경 문제, 탄력적 IP 할당·연결 실습 |
| [AWS-G06-Load-Balancer-AutoScaling.md](AWS-G06-Load-Balancer-AutoScaling) | VPC 3-tier 보안 그룹(sg-alb·sg-web·sg-rds) 구성, ALB 생성·대상 그룹·헬스 체크 API(Node.js), Auto Scaling(시작 템플릿·대상 추적 정책) 그룹 생성 |
| [AWS-G07-EC2-S3.md](AWS-G07-EC2-S3) | S3 버킷 생성, S3 접근 권한 IAM 역할 생성·EC2 연결, AWS CLI(cp·sync)로 파일 주고받기, User Data로 S3 콘텐츠 자동 배포 |
| [AWS-G08-WordPress-3Tier.md](AWS-G08-WordPress-3Tier) | IAM 역할·VPC·RDS·EFS·S3 준비, User Data 자동 배포, AMI·ASG·ALB 구성, ALB 환경 정적 리소스 CORS 트러블슈팅, 보안 그룹 강화, 리소스 삭제 |
| [AWS-G09-CloudWatch-Monitoring.md](AWS-G09-CloudWatch-Monitoring) | EC2 웹 서버 로그 → CloudWatch Agent 수집 → Metric Filter로 404 지표화 → Alarm → SNS 연동 실습, CloudTrail로 Management/Data Event 추적 실습 |
| [AWS-G10-SNS-Practice.md](AWS-G10-SNS-Practice) | S3 업로드를 Lambda로 감지해 SNS 알림 발행, EventBridge 이벤트 패턴 필터링(버킷+접두사/버킷만/필터 없음) |
| [AWS-G11-SNS-FIFO-Practice.md](AWS-G11-SNS-FIFO-Practice) | EC2에 SQS FIFO 소비자(user-data) 배포, SNS FIFO 알림 발행·수신 확인, SNS 메시지 봉투 구조와 필드별 의미 |
| [AWS-G12-HA-Web-Service-Practice.md](AWS-G12-HA-Web-Service-Practice) | VPC(Public/Private Subnet)+S3+IAM Role+보안 그룹+Launch Template(User Data)+Target Group+ALB+Auto Scaling Group+Route 53을 통합한 고가용성 웹 서비스 구축, 트래픽 흐름 정리, 장애 테스트 |
| [AWS-G13-Route53-Failover-Practice.md](AWS-G13-Route53-Failover-Practice) | Primary/Secondary EC2 준비(User Data 자동화 vs scp 수동 배포), S3 정적 웹 호스팅 백업(선택), Route 53 Health Check 생성, Failover 레코드(Primary/Secondary) 구성, 장애 조치 테스트, DNS 전파 확인(whatsmydns.net), Health Check 조합 활용 |
| [AWS-G14-CloudFront-Practice.md](AWS-G14-CloudFront-Practice) | S3 Origin + OAC로 CloudFront 전용 접근 구성, Origin Group으로 Primary/Secondary EC2 장애 조치, Behavior로 정적 콘텐츠(S3)와 API(ALB→EC2) 요청 분기, 캐시 무효화(Invalidation) vs 버저닝 실습 팁 |

### AWS 강의 노트 (HWP 원본)

| 파일 | 내용 |
|------|------|
| [AWS-N01-Cloud-Fundamentals.md](AWS-N01-Cloud-Fundamentals) | AWS 클라우드 기초 개념 - 강의 노트 (HWP 원본 이미지·설정 포함) |
| [AWS-N02-EC2-Deployment-1.md](AWS-N02-EC2-Deployment-1) | AWS EC2 - 배포 (1) - 강의 노트 (HWP 원본 이미지·설정 포함) |
| [AWS-N03-EC2-Deployment-2.md](AWS-N03-EC2-Deployment-2) | AWS EC2 - 배포 (2) - 강의 노트 (HWP 원본 이미지·설정 포함) |
| [AWS-N04-VPC.md](AWS-N04-VPC) | Amazon VPC - 강의 노트 (HWP 원본 이미지·설정 포함) |
| [AWS-N05-Endpoint-EFS.md](AWS-N05-Endpoint-EFS) | VPC Endpoint · EFS - 강의 노트 (HWP 원본 이미지·설정 포함) |
| [AWS-N06-S3.md](AWS-N06-S3) | AWS S3 - 강의 노트 (HWP 원본 이미지·설정 포함) |
| [AWS-N07-S3-Policy.md](AWS-N07-S3-Policy) | S3 정책 만들기 - 강의 노트 (HWP 원본 이미지·설정 포함) |
| [AWS-N08-RDS.md](AWS-N08-RDS) | AWS RDS - 강의 노트 (HWP 원본 이미지·설정 포함) |
| [AWS-N09-3Tier-Practice.md](AWS-N09-3Tier-Practice) | 3-Tier Architecture 실습 - 강의 노트 (HWP 원본 이미지·설정 포함) |
| [AWS-N10-WordPress-Cluster.md](AWS-N10-WordPress-Cluster) | WordPress 서버 클러스터 구성 - 강의 노트 (HWP 원본 이미지·설정 포함) |
| [AWS-N11-CloudWatch.md](AWS-N11-CloudWatch) | Amazon CloudWatch 기초 - 강의 노트 (HWP 원본 이미지·설정 포함) |
| [AWS-N12-Decoupling-SQS.md](AWS-N12-Decoupling-SQS) | AWS 디커플링 서비스 (SQS) - 강의 노트 (HWP 원본 이미지·설정 포함) |
| [AWS-N13-Decoupling-SNS.md](AWS-N13-Decoupling-SNS) | AWS 디커플링 서비스 (SNS) - 강의 노트 (HWP 원본 이미지·설정 포함) |
| [AWS-N14-Route53.md](AWS-N14-Route53) | Amazon Route 53 - 강의 노트 (HWP 원본 이미지·설정 포함) |
| [AWS-N15-Route53-HealthCheck.md](AWS-N15-Route53-HealthCheck) | Route 53 Health Check · Routing Policy - 강의 노트 (HWP 원본 이미지·설정 포함) |
| [AWS-N16-CloudFront.md](AWS-N16-CloudFront) | Amazon CloudFront - 강의 노트 (HWP 원본 이미지·설정 포함) |

### AWS 실습 파일

| 파일 | 내용 |
|------|------|
| [AWS-L01-EC2-Lab-Files.md](AWS-L01-EC2-Lab-Files) | 이론 2. AWS EC2 - 배포와 가이드 3~5에서 사용하는 명령어·User Data·SDK 예제 파일을 모은 문서다. 인증 정보 값은 `<ACCESS_KEY_ID>`, `<SECRET_ACCESS_KEY>`로 가렸다. |
| [AWS-L02-VPC-Lab-Files.md](AWS-L02-VPC-Lab-Files) | 이론 3. AWS VPC와 가이드 6·7·12에서 사용하는 User Data, MariaDB 접속 계정, VPC Endpoint 구분, EFS 마운트 cloud-config를 모은 문서다. |
| [AWS-L03-S3-Lab-Files.md](AWS-L03-S3-Lab-Files) | 이론 4. AWS S3와 가이드 7에서 사용하는 AWS CLI 명령, 버킷 정책 JSON, 이미지 리사이즈 Lambda 코드를 모은 문서다. |
| [AWS-L04-RDS-Lab-Files.md](AWS-L04-RDS-Lab-Files) | 이론 5. AWS RDS와 가이드 8(WordPress 3-Tier)에서 사용하는 SQL·IAM DB 인증 명령, User Data, wp-config 템플릿을 모은 문서다. DB 비밀번호와 엔드포인트는 가렸다. |
| [AWS-L06-Monitoring-Lab-Files.md](AWS-L06-Monitoring-Lab-Files) | 이론 6. AWS CloudWatch와 가이드 9에서 사용하는 CloudWatch Agent 설정, 로그 수집 JSON, httpd.conf를 모은 문서다. |
| [AWS-L07-Decoupling-Lab-Files.md](AWS-L07-Decoupling-Lab-Files) | 이론 9·10과 가이드 10·11에서 사용하는 Lambda 코드, EventBridge 이벤트 패턴, SNS 메시지 봉투 예시를 모은 문서다. 계정 ID는 `123456789012`로 가렸다. |
| [AWS-L08-Route53-Lab-Files.md](AWS-L08-Route53-Lab-Files) | 이론 11과 가이드 13에서 사용하는 User Data와 확인 명령을 모은 문서다. |
| [AWS-L09-CloudFront-Lab-Files.md](AWS-L09-CloudFront-Lab-Files) | 이론 12와 가이드 14에서 사용하는 명령, Origin 테스트 페이지, 버저닝 정적 파일을 모은 문서다. |

## Terraform

Terraform(IaC) 환경 구축

| 파일 | 내용 |
|------|------|
| [TF-01-Environment-Setup.md](TF-01-Environment-Setup) | AWS CLI 프로파일, 플러그인 캐시(TF_PLUGIN_CACHE_DIR), VS Code 포맷터, main.tf 골격, user_data 예시, init/plan/apply 순서 |
| [TF-02-AWS-Overview.md](TF-02-AWS-Overview) | Terraform - AWS와 Terraform 개요 이론·실습 정리 |
| [TF-03-HCL.md](TF-03-HCL) | Terraform - HCL 문법 이론·실습 정리 |
| [TF-04-Provider.md](TF-04-Provider) | Terraform - Provider 이론·실습 정리 |
| [TF-05-EC2-VPC.md](TF-05-EC2-VPC) | Terraform - EC2 · VPC 이론·실습 정리 |
| [TF-06-Modules.md](TF-06-Modules) | Terraform - Modules 이론·실습 정리 |
| [TF-07-S3.md](TF-07-S3) | Terraform - S3 이론·실습 정리 |
| [TF-08-RDS.md](TF-08-RDS) | Terraform - RDS 이론·실습 정리 |
| [TF-09-ALB-ASG.md](TF-09-ALB-ASG) | Terraform - ALB · ASG 이론·실습 정리 |
| [TF-10-IAM.md](TF-10-IAM) | Terraform - IAM 이론·실습 정리 |
| [TF-11-Practice-Files.md](TF-11-Practice-Files) | Terraform 실습 파일 모음(폴더별 개요, 핵심 리소스, 저장소 링크) |

## Python

Python 기초 문법 정리

| 파일 | 내용 |
|------|------|
| [PY-00-Install.md](PY-00-Install) | 온라인 컴파일러, Anaconda 설치(Windows), VS Code + Python 확장 설치, REPL/스크립트 실행으로 설치 확인 |
| [PY-01-Basics.md](PY-01-Basics) | 순차 실행, print() 함수(sep·end 옵션), 주석(#, '''/\"\"\") |
| [PY-02-Variables.md](PY-02-Variables) | 변수 선언/재할당, 값 복사 vs 참조, 자료형과 type(), 산술 연산자·우선순위, 형변환, 복합 대입 연산자, 변수명 규칙 |
| [PY-03-Functions.md](PY-03-Functions) | def 문법, 매개변수·타입 힌트, 기본값 매개변수, 반환값, 지역/전역 변수, 변수 가림, 중첩 함수, 상호 재귀 |
| [PY-04-Lists-Dictionaries.md](PY-04-Lists-Dictionaries) | 리스트 인덱싱·2차원 리스트·슬라이싱·sum/min/max/len, append/extend/del/remove/pop, 딕셔너리 생성·keys()·values() |
| [PY-05-Conditions-Loops.md](PY-05-Conditions-Loops) | if/elif/else, 비교·불리언 연산자, while/for/range/enumerate/zip, 중첩 반복문과 break, 홀수 필터링·약수·최대공약수 실전 예제 |
| [PY-06-Classes.md](PY-06-Classes) | 절차 지향 vs 객체 지향, __init__ 생성자, self, 상속, super(), 메서드 오버라이딩, 학생 출석·성적 관리 실전 예제 |
| [PY-07-Modules-Libraries.md](PY-07-Modules-Libraries) | import 문법, from import, 패키지·점 표기법, 와일드카드 임포트, math·os·shutil, pip으로 matplotlib 설치 |
| [PY-08-Error-Handling.md](PY-08-Error-Handling) | 에러 메시지·스택 트레이스 읽는 법, try/except/else/finally, VS Code 디버거, 흔한 실수, 특정 버전 pip 설치 |
| [PY-09-Control-Flow-Advanced.md](PY-09-Control-Flow-Advanced) | match 문(패턴 매칭), *args/**kwargs, 인자 언패킹, 위치·키워드 전용 매개변수, lambda, 함수 애너테이션, PEP 8 |
| [PY-10-Data-Structures-Advanced.md](PY-10-Data-Structures-Advanced) | 스택/큐(deque), 리스트·딕셔너리 컴프리헨션, 중첩 컴프리헨션, 튜플 언패킹, 집합 연산, sorted()/reversed(), 시퀀스 비교 |
| [PY-11-IO-Files.md](PY-11-IO-Files) | f-string 포맷 스펙, str.format(), 파일 입출력(open/with), 파일 객체 메서드, json 모듈 |
| [PY-12-Exceptions-Advanced.md](PY-12-Exceptions-Advanced) | raise, raise ... from ..., 사용자 정의 예외, finally/with 컨텍스트 매니저, except (튜플)/except*, add_note() |
| [PY-13-Classes-Advanced.md](PY-13-Classes-Advanced) | LEGB 스코프 규칙, 클래스 변수 vs 인스턴스 변수, 비공개 변수(_·__), 이터레이터(__iter__/__next__), 제너레이터(yield), 제너레이터 표현식 |
| [PY-14-Stdlib-Tour.md](PY-14-Stdlib-Tour) | sys.argv/sys.exit(), glob, re(정규표현식), datetime/timedelta, random, time, collections(Counter/defaultdict) |
| [PY-15-Venv-Precision.md](PY-15-Venv-Precision) | venv/pip와 requirements.txt 협업 워크플로, 부동소수점 오차와 decimal.Decimal, REPL 팁(탭 완성·히스토리·_), 학습 로드맵 정리 |
| [PY-16-Stdlib-Advanced.md](PY-16-Stdlib-Advanced) | logging 모듈(레벨·getLogger), threading 기초(Thread·join·GIL·Lock), urllib(urlopen·URLError/HTTPError), unittest·doctest로 테스트 작성 |
| [PY-17-Language-Advanced.md](PY-17-Language-Advanced) | 데코레이터(functools.wraps·데코레이터 팩토리), dataclasses(field default_factory·frozen), typing 심화(Optional/Union/제네릭/Protocol), functools.lru_cache/partial·itertools, pathlib, argparse |
| [PY-18-Packaging.md](PY-18-Packaging) | src 레이아웃, pyproject.toml([build-system]/[project]), pip install -e .·python -m build, PyPI/TestPyPI 업로드 개념, 시맨틱 버저닝 |