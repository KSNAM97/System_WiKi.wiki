## 📚 System Wiki

**[🏠 Home](Home)**

---

### 🐧 Linux

**1. 기초**
- [LNX-00. 개요 · GNU · 커널 · 쉘](Linux-00-Overview)
- [LNX-01. 리눅스 시작 · 기본 세팅](Linux-01-Getting-Started)

**2. 명령어**
- [LNX-02. 기본 명령어 (cd · ls · cp · mv · rm)](Linux-02-Basic-Commands)
- [LNX-03. VI 편집기](Linux-03-Vi-Editor)

**3. 시스템 운영**
- [LNX-04. 사용자 계정 · Group · SUDO](Linux-04-User-Management)
- [LNX-05. 허가권 · 소유권 · 특수권한](Linux-05-Permissions)
- [LNX-06. 압축 (gzip · tar)](Linux-06-Compression)

**4. 스토리지**
- [LNX-07. 파티션 · 마운트](Linux-07-Partition-Mount)
- [LNX-08. RAID · LVM · Disk Quota](Linux-08-Storage-RAID-LVM)

**5. 네트워크**
- [LNX-09. NFS · Samba](Linux-09-Network-Filesystems)
- [LNX-10. SSH · SCP · FTP · SFTP](Linux-10-Remote-Access)
- [LNX-11. DHCP · DNS](Linux-11-Network-Services)

**6. 참고**
- [Rocky 9 vs Rocky 10 비교](Linux-Rocky9-vs-Rocky10)
- [실습 문제](Linux-Practice)

---

### 💻 Shell Script

- [SH-01. 변수 · 환경변수](Shell-01-Variables)
- [SH-02. Metacharacters](Shell-02-Metacharacters)
- [SH-03. 조건문 (if · case)](Shell-03-Conditions)
- [SH-04. 반복문 (for · while)](Shell-04-Loops)
- [SH-05. cron · crond](Shell-05-Cron)
- [SH-06. 배열 · 위치 매개변수](Shell-06-Arrays-Parameters)
- [SH-07. 실습 문제](Shell-07-Example-Scripts)
- [SH-08. 함수 (Function)](Shell-08-Functions)
- [SH-09. 문법 총정리 (Syntax Master)](Shell-09-Syntax-Master)
- [SH-10. 스크립트 실행 방법](Shell-10-Script-Execution)
- [SH-11. 대화형/비대화형 · 로그인/비로그인 쉘](Shell-11-Shell-Types)
- [SH-12. 종료 상태 코드 심화](Shell-12-Exit-Status-Advanced)
- [SH-13. test · [ · [[ 명령 심화](Shell-13-Test-Command)
- [SH-14. 패턴 매칭 (Globbing)](Shell-14-Pattern-Matching)

---

### 🗄️ Database (MariaDB)

- [DB-01. 설치 · 계정 · 권한](DB-01-Setup)
- [DB-02. SQL 문법 · DDL · DML](DB-02-SQL-Syntax)
- [DB-03. emp · dept 실습](DB-03-EMP-DEPT)
- [DB-04. 제약조건 (PK · Unique · FK)](DB-04-Constraint)
- [DB-05. INNER JOIN 실습](DB-05-Inner-Join)
- [실습 문제](DB-Practice)

---

### 🌐 HTML

- [HTML-01. HTML 기초 · 태그 정리](HTML-Basics)

---

### 🐳 Docker

**1. 기초**
- [DKR-00. Docker 설치](Docker-00-Install)
- [DKR-01. 도커 개요 · VM vs Container](Docker-01-Overview)
- [DKR-02. Dockerfile · 이미지 빌드](Docker-02-Container)

**2. 운영**
- [DKR-03. 컨테이너 생명주기 · exec](Docker-03-Using-Containers)
- [DKR-04. 메모리 · CPU 자원 제한](Docker-04-Resource-Limits)

**3. 스토리지 & 네트워크**
- [DKR-05. Volume · Bind Mount](Docker-05-Storage)
- [DKR-06. docker0 · 포트포워딩 · 네트워크](Docker-06-Network)

**4. Compose**
- [DKR-07. YAML 문법 · Docker Compose](Docker-07-YAML-Compose)

---

### ☸️ Kubernetes

- [K8s-01. 소개 · VM vs Container · K8s란](K8s-01-Overview)
- [K8s-02. 설치 (Docker · kubeadm · CNI)](K8s-02-Installation)
- [K8s-03. Pod · Deployment 생성 및 관리](K8s-03-Pod-Creation)
- [K8s-04. 아키텍처 · Namespace · ResourceQuota](K8s-04-Architecture)
- [K8s-05. Pod 개념 · livenessProbe](K8s-05-Pod-Concepts)
- [K8s-06. Controller (RC·RS·Deploy·DS·SS·Job·CronJob)](K8s-06-Controller)
- [K8s-07. Service (ClusterIP · NodePort · LoadBalancer · ExternalName · Headless)](K8s-07-Service)
- [K8s-07-2. Readiness Probe](K8s-07-2-Readiness-Probe)
- [K8s-08. Ingress (경로 기반 라우팅 · Ingress Controller)](K8s-08-Ingress)
- [K8s-09. Label · Label Selector · Node Label · nodeSelector](K8s-09-Label)
- [K8s-10. Pod Scheduling (nodeSelector · Affinity · Taint&Toleration · Cordon/Drain)](K8s-10-Pod-Scheduling)
- [K8s-11. Storage (Volume · PV/PVC · StorageClass · NFS · Dynamic Provisioning)](K8s-11-Storage)
- [K8s-12. ConfigMap · Secret](K8s-12-ConfigMap-Secret)
- [K8s-13. AutoScaling (HPA · VPA · Cluster Autoscaler)](K8s-13-AutoScaling)

---

### ☁️ AWS

**1. 이론**
- [AWS-T01. 클라우드 기초 개념](AWS-T01-Cloud-Basics)
- [AWS-T02. EC2 배포](AWS-T02-EC2-Deployment)
- [AWS-T03. VPC](AWS-T03-VPC)
- [AWS-T04. S3](AWS-T04-S3)
- [AWS-T05. RDS](AWS-T05-RDS)
- [AWS-T06. 모니터링 (CloudWatch · CloudTrail · KMS)](AWS-T06-Monitoring)
- [AWS-T07. 디커플링 서비스와 SQS](AWS-T07-Decoupling-SQS)
- [AWS-T08. SNS (Simple Notification Service)](AWS-T08-SNS)
- [AWS-T09. Route 53](AWS-T09-Route53)
- [AWS-T10. Route 53 Health Check와 라우팅 정책](AWS-T10-Route53-HealthCheck-RoutingPolicy)
- [AWS-T11. CloudFront](AWS-T11-CloudFront)

**2. 가이드**
- [AWS-G01. AWS 가입하기](AWS-G01-Signup)
- [AWS-G02. IAM MFA 설정](AWS-G02-IAM-MFA)
- [AWS-G03. EC2 설정](AWS-G03-EC2-Setup)
- [AWS-G04. EC2 접속하기](AWS-G04-EC2-Connect)
- [AWS-G05. 탄력적 IP](AWS-G05-Elastic-IP)
- [AWS-G06. ALB · Auto Scaling](AWS-G06-Load-Balancer-AutoScaling)
- [AWS-G07. EC2와 S3 연동](AWS-G07-EC2-S3)
- [AWS-G08. 3-Tier 워드프레스 클러스터](AWS-G08-WordPress-3Tier)
- [AWS-G09. CloudWatch 모니터링 실습](AWS-G09-CloudWatch-Monitoring)
- [AWS-G10. SNS 실습 (S3 업로드 알림 · EventBridge)](AWS-G10-SNS-Practice)
- [AWS-G11. SNS FIFO 실습 (SQS FIFO 소비자 배포)](AWS-G11-SNS-FIFO-Practice)
- [AWS-G12. 고가용성 웹 서비스 구축 종합 실습 (VPC+S3+EC2+ALB+ASG+Route53)](AWS-G12-HA-Web-Service-Practice)
- [AWS-G13. Route 53 Failover 라우팅 실습 (Health Check + Failover)](AWS-G13-Route53-Failover-Practice)
- [AWS-G14. CloudFront 실습 (OAC 접근 제어 · Origin Group Failover · Behavior 라우팅)](AWS-G14-CloudFront-Practice)

- [AWS-N01. AWS 클라우드 기초 개념 - 강의 노트](AWS-N01-Cloud-Fundamentals)
- [AWS-N02. AWS EC2 - 배포 (1) - 강의 노트](AWS-N02-EC2-Deployment-1)
- [AWS-N03. AWS EC2 - 배포 (2) - 강의 노트](AWS-N03-EC2-Deployment-2)
- [AWS-N04. Amazon VPC - 강의 노트](AWS-N04-VPC)
- [AWS-N05. VPC Endpoint · EFS - 강의 노트](AWS-N05-Endpoint-EFS)
- [AWS-N06. AWS S3 - 강의 노트](AWS-N06-S3)
- [AWS-N07. S3 정책 만들기 - 강의 노트](AWS-N07-S3-Policy)
- [AWS-N08. AWS RDS - 강의 노트](AWS-N08-RDS)
- [AWS-N09. 3-Tier Architecture 실습 - 강의 노트](AWS-N09-3Tier-Practice)
- [AWS-N10. WordPress 서버 클러스터 구성 - 강의 노트](AWS-N10-WordPress-Cluster)
- [AWS-N11. Amazon CloudWatch 기초 - 강의 노트](AWS-N11-CloudWatch)
- [AWS-N12. AWS 디커플링 서비스 (SQS) - 강의 노트](AWS-N12-Decoupling-SQS)
- [AWS-N13. AWS 디커플링 서비스 (SNS) - 강의 노트](AWS-N13-Decoupling-SNS)
- [AWS-N14. Amazon Route 53 - 강의 노트](AWS-N14-Route53)
- [AWS-N15. Route 53 Health Check · Routing Policy - 강의 노트](AWS-N15-Route53-HealthCheck)
- [AWS-N16. Amazon CloudFront - 강의 노트](AWS-N16-CloudFront)
- [AWS-L01. AWS EC2 - 실습 파일](AWS-L01-EC2-Lab-Files)
- [AWS-L02. AWS VPC - 실습 파일](AWS-L02-VPC-Lab-Files)
- [AWS-L03. AWS S3 - 실습 파일](AWS-L03-S3-Lab-Files)
- [AWS-L04. AWS RDS - 실습 파일](AWS-L04-RDS-Lab-Files)
- [AWS-L06. AWS CloudWatch - 실습 파일](AWS-L06-Monitoring-Lab-Files)
- [AWS-L07. AWS 디커플링(SQS · SNS) - 실습 파일](AWS-L07-Decoupling-Lab-Files)
- [AWS-L08. Amazon Route 53 - 실습 파일](AWS-L08-Route53-Lab-Files)
- [AWS-L09. Amazon CloudFront - 실습 파일](AWS-L09-CloudFront-Lab-Files)

---

### 🏗️ Terraform

- [TF-01. Terraform 환경 구축 (AWS CLI · 플러그인 캐시 · VS Code)](TF-01-Environment-Setup)
- [TF-02. Terraform - AWS와 Terraform 개요](TF-02-AWS-Overview)
- [TF-03. Terraform - HCL 문법](TF-03-HCL)
- [TF-04. Terraform - Provider](TF-04-Provider)
- [TF-05. Terraform - EC2 · VPC](TF-05-EC2-VPC)
- [TF-06. Terraform - Modules](TF-06-Modules)
- [TF-07. Terraform - S3](TF-07-S3)
- [TF-08. Terraform - RDS](TF-08-RDS)
- [TF-09. Terraform - ALB · ASG](TF-09-ALB-ASG)
- [TF-10. Terraform - IAM](TF-10-IAM)
- [TF-11. Terraform 실습 파일 모음](TF-11-Practice-Files)

---

### 🐍 Python

- [PY-00. Python 설치](PY-00-Install)
- [PY-01. 파이썬의 기본](PY-01-Basics)
- [PY-02. 변수와 자료형](PY-02-Variables)
- [PY-03. 함수](PY-03-Functions)
- [PY-04. 리스트와 딕셔너리](PY-04-Lists-Dictionaries)
- [PY-05. 조건문과 반복문](PY-05-Conditions-Loops)
- [PY-06. 클래스](PY-06-Classes)
- [PY-07. 모듈과 라이브러리](PY-07-Modules-Libraries)
- [PY-08. 에러 처리](PY-08-Error-Handling)
- [PY-09. 제어 흐름 심화](PY-09-Control-Flow-Advanced)
- [PY-10. 자료구조 심화](PY-10-Data-Structures-Advanced)
- [PY-11. 입력과 출력](PY-11-IO-Files)
- [PY-12. 예외 처리 심화](PY-12-Exceptions-Advanced)
- [PY-13. 클래스 심화](PY-13-Classes-Advanced)
- [PY-14. 표준 라이브러리 살펴보기](PY-14-Stdlib-Tour)
- [PY-15. 가상 환경 심화와 부동소수점](PY-15-Venv-Precision)
- [PY-16. 표준 라이브러리 심화와 테스트](PY-16-Stdlib-Advanced)
- [PY-17. 언어 심화](PY-17-Language-Advanced)
- [PY-18. 패키징과 배포](PY-18-Packaging)
