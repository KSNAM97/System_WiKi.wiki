# 데이터베이스 개요 및 MariaDB 설치

> MariaDB 설치, 보안 초기 설정, 계정 생성, 방화벽·외부 접속 설정

## 데이터와 정보

### 데이터(Data) vs 정보(Information)

| 구분 | 설명 | 특징 |
|------|------|------|
| 데이터 | 가공되지 않은 사실(raw facts) | 의미 없는 원시 값 |
| 정보 | 데이터를 처리하여 의미를 가진 형태 | 결정의 기반, 가치 있음 |

**예시:**
- 데이터: 시험 점수 85
- 정보: 반 평균보다 높은 성적 (합격)

### 데이터베이스가 필요한 이유

이커머스 쇼핑몰 예시 (DB 없이 파일로 관리할 때 문제):

| 문제 상황 | DB 없을 때 | DB 사용 시 |
|---------|-----------|-----------|
| 대량 상품 관리 | 즉시 검색/수정 어려움 | 구조적 저장, 빠른 검색 |
| 동시 접속 사용자 | 파일 충돌, 재고 오류 | 트랜잭션으로 데이터 정합성 유지 |
| 매출/재고 분석 | 수작업, 실수 발생 | SQL 한 줄로 즉시 분석 |
| 시즌/지역별 분석 | 거의 불가능 | GROUP BY, 집계 함수로 간단 처리 |
| 고객 구매 이력 | 데이터 연결 어려움 | JOIN으로 다중 테이블 분석 |

**데이터베이스의 목적: 데이터 저장이 아니라 정보 가치 창출**

---

## MariaDB 설치 및 초기 설정

### 설치

```bash
# MariaDB 서버 설치
dnf install -y mariadb-server

# 설치 확인
rpm -qa | grep mariadb-server
```

### 서비스 시작 및 자동 시작 설정

```bash
systemctl start mariadb
systemctl enable mariadb
systemctl status mariadb
```

### 보안 초기 설정

```bash
mysql_secure_installation
```

대화형 설정 내용:
1. 기존 root 비밀번호 입력 (처음이면 Enter)
2. Unix socket 인증 방식 사용: **n**
3. root 비밀번호 설정: **y** → `admin1234`
4. 익명 사용자 접속 허용: **n**
5. root 원격 접속 차단: **n**
6. 테스트 데이터베이스 삭제: **y**
7. 권한 테이블 즉시 적용: **y**

### MariaDB 접속

```bash
mysql -u root -p
# Enter password: admin1234
```

---

## 사용자 계정 생성 및 권한

```sql
-- 계정 생성 (모든 IP에서 접속 허용)
CREATE USER 'user1'@'%' IDENTIFIED BY '1234';

-- 모든 권한 부여
GRANT ALL PRIVILEGES ON *.* TO 'user1'@'%';

-- 권한 적용
FLUSH PRIVILEGES;

-- 접속 종료
exit
```

| 명령 구성 | 의미 |
|---------|------|
| `'user1'@'%'` | 모든 호스트에서 접속 가능한 user1 계정 |
| `'user1'@'localhost'` | 로컬에서만 접속 가능한 user1 계정 |
| `ALL PRIVILEGES` | 모든 권한(SELECT, INSERT, UPDATE, DELETE, CREATE, DROP 등) |
| `ON *.*` | 모든 데이터베이스의 모든 테이블 |

---

## 방화벽 및 네트워크 설정

```bash
# 포트 개방
firewall-cmd --permanent --add-port=3306/tcp
firewall-cmd --permanent --add-service=mysql
firewall-cmd --reload

# 확인
firewall-cmd --list-port      # 3306/tcp
firewall-cmd --list-service   # cockpit dhcpv6-client mysql ssh
```

### 외부 접속 허용 (bind-address 설정)

```bash
vi /etc/my.cnf.d/mariadb-server.cnf

# 다음 주석 해제:
bind-address=0.0.0.0

systemctl restart mariadb
```

---

## GUI 클라이언트

MySQL Workbench 다운로드: https://dev.mysql.com/downloads/workbench/

접속 정보:
- Host: 서버 IP 주소
- Port: 3306
- User: user1 (또는 root)
- Password: 설정한 비밀번호

---

## 관련 페이지

- [DB-02-SQL-Syntax.md](DB-02-SQL-Syntax.md) — SQL 문법 (DDL/DML/DCL)
