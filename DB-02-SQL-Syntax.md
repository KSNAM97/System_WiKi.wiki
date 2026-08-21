# SQL 문법 (DDL / DML / DCL)

> DDL(CREATE/DROP), DML(SELECT/INSERT/UPDATE/DELETE), JOIN, 집계·날짜·문자열 함수, 트랜잭션

## SQL 분류

| 분류 | 설명 | 명령어 |
|------|------|--------|
| DDL | 데이터 정의 언어 | CREATE, ALTER, DROP, TRUNCATE |
| DML | 데이터 조작 언어 | SELECT, INSERT, UPDATE, DELETE |
| DCL | 데이터 제어 언어 | GRANT, REVOKE |

---

## DDL (Data Definition Language)

### 데이터베이스 관리

```sql
-- 데이터베이스 생성
CREATE DATABASE mydb;
CREATE DATABASE IF NOT EXISTS mydb CHARACTER SET utf8mb4;

-- 데이터베이스 목록
SHOW DATABASES;

-- 데이터베이스 선택
USE mydb;

-- 데이터베이스 삭제
DROP DATABASE mydb;
```

### 테이블 생성 (CREATE TABLE)

```sql
CREATE TABLE member (
    member_id    INT AUTO_INCREMENT PRIMARY KEY,
    username     VARCHAR(30) NOT NULL UNIQUE,
    password     VARCHAR(100) NOT NULL,
    email        VARCHAR(100) UNIQUE,
    phone        VARCHAR(20),
    birth_date   DATE,
    join_date    DATETIME DEFAULT NOW(),
    status       VARCHAR(10) DEFAULT 'active',
    last_login   TIMESTAMP,
    age          INT CHECK(age >= 0)
);
```

### 테이블 수정 (ALTER TABLE)

```sql
-- 컬럼 추가
ALTER TABLE member ADD COLUMN nickname VARCHAR(30);
ALTER TABLE member ADD phone VARCHAR(20), ADD regdate DATETIME;  -- 다중 추가

-- 컬럼 삭제
ALTER TABLE member DROP COLUMN nickname;

-- 컬럼 타입/속성 변경
ALTER TABLE member MODIFY COLUMN phone VARCHAR(15);

-- 컬럼명 변경
ALTER TABLE member CHANGE COLUMN phone phone_number VARCHAR(15);

-- 테이블명 변경
ALTER TABLE member RENAME TO users;
```

### 테이블 삭제

```sql
-- 테이블 삭제 (구조+데이터 모두 삭제)
DROP TABLE member;

-- 데이터만 삭제 (구조 유지, 롤백 불가)
TRUNCATE TABLE member;
```

---

## 데이터 타입

### 숫자형

| 타입 | 크기 | 범위 |
|------|------|------|
| `INT` | 4 bytes | -21억 ~ 21억 |
| `BIGINT` | 8 bytes | 매우 큰 정수 |
| `FLOAT` | 4 bytes | 단정밀도 부동소수점 |
| `DOUBLE` | 8 bytes | 배정밀도 부동소수점 |
| `DECIMAL(p,s)` | 가변 | 고정소수점, p=전체자리, s=소수점 |

### 문자형

| 타입 | 설명 |
|------|------|
| `CHAR(n)` | 고정 길이(n 글자), 빈 공간 공백으로 채움 |
| `VARCHAR(n)` | 가변 길이, 최대 n 글자 |
| `TEXT` | 긴 텍스트 (65,535 bytes) |
| `LONGTEXT` | 매우 긴 텍스트 (4GB) |

### 날짜/시간형

| 타입 | 형식 | 설명 |
|------|------|------|
| `DATE` | YYYY-MM-DD | 날짜만 |
| `TIME` | HH:MM:SS | 시간만 |
| `DATETIME` | YYYY-MM-DD HH:MM:SS | 날짜+시간 |
| `TIMESTAMP` | YYYY-MM-DD HH:MM:SS | 자동 현재시간 기록 가능 |

### 기타

| 타입 | 설명 |
|------|------|
| `BOOLEAN` | TRUE(1) / FALSE(0) |
| `ENUM('v1','v2')` | 열거형, 지정 값 중 하나 |

---

## 제약조건 (Constraints)

테이블에 들어가는 데이터를 규칙으로 관리하는 장치. 잘못된 데이터, 중복 데이터가 들어가지 않도록 막는 안전장치다.

### 제약조건 종합 예제 (test 테이블)

```sql
CREATE TABLE test (
    id    VARCHAR(16)  PRIMARY KEY,
    pw    VARCHAR(20)  NOT NULL,
    age   INT          DEFAULT 18  CHECK (age >= 18 AND age <= 65),
    birth DATE
);

-- 데이터 삽입
INSERT INTO test VALUES('hong', '1234', 20, '2026-07-31');
```

```sql
CREATE TABLE emp (
    empno    INT PRIMARY KEY,          -- 기본키
    ename    VARCHAR(10) NOT NULL,     -- NULL 불가
    email    VARCHAR(100) UNIQUE,      -- 고유값
    sal      DECIMAL(7,2) DEFAULT 0,   -- 기본값
    age      INT CHECK(age > 0),       -- 조건 체크
    deptno   INT,
    FOREIGN KEY (deptno) REFERENCES dept(deptno)  -- 외래키
);
```

| 제약조건 | 특징 |
|---------|------|
| PRIMARY KEY | 유일 + NOT NULL, 테이블당 1개 |
| UNIQUE | 중복 불가, NULL 허용, 여러 개 가능 |
| NOT NULL | NULL 값 불허 |
| DEFAULT | 값 미입력 시 기본값 사용 |
| CHECK | 조건 검사 |
| AUTO_INCREMENT | 자동 증가 정수 |
| FOREIGN KEY | 다른 테이블 PK 참조 |

### PRIMARY KEY (기본키)

각 행을 구별하는 기준 컬럼. **테이블당 1개**, 중복 금지, NULL 금지.

```sql
CREATE TABLE student (
    student_no INT PRIMARY KEY,   -- 기본키
    name       VARCHAR(50),
    major      VARCHAR(50)
);
-- 같은 student_no로 INSERT → 오류
-- student_no에 NULL 삽입 → 오류
```

### UNIQUE (고유키)

중복을 허용하지 않으나 NULL은 허용. 테이블당 **여러 개** 지정 가능.

| 구분 | PRIMARY KEY | UNIQUE |
|------|------------|--------|
| 중복 | 불가 | 불가 |
| NULL | 불가 | 허용 |
| 개수 | 테이블당 1개 | 여러 개 가능 |
| 역할 | 대표 식별자 | 중복 방지 보조 |

```sql
CREATE TABLE member (
    member_id INT PRIMARY KEY,
    username  VARCHAR(30) UNIQUE,   -- 고유키
    email     VARCHAR(100) UNIQUE,  -- 고유키 (여러 개 가능)
    phone     VARCHAR(20)
);
```

### FOREIGN KEY (외래키)

다른 테이블의 기본키(또는 UNIQUE 키)를 참조하는 컬럼. 부모 테이블에 없는 값은 삽입 불가.

```sql
-- 부모 테이블
CREATE TABLE dept (
    deptno INT PRIMARY KEY,
    dname  VARCHAR(50)
);

-- 자식 테이블
CREATE TABLE emp (
    empno  INT PRIMARY KEY,
    ename  VARCHAR(50),
    deptno INT,
    FOREIGN KEY (deptno) REFERENCES dept(deptno)
);
-- dept에 없는 deptno로 emp INSERT → 오류
```

**부모 행 삭제 시 동작**

| 옵션 | 설명 |
|------|------|
| 기본(없음) | 자식 행이 있으면 부모 삭제 차단 |
| `ON DELETE CASCADE` | 부모 삭제 시 자식 행도 함께 삭제 |

```sql
FOREIGN KEY (deptno) REFERENCES dept(deptno) ON DELETE CASCADE
-- 부서 삭제 시 그 부서 소속 사원도 함께 삭제
```

> **외래키의 역할**: 데이터 일관성 유지 (존재하지 않는 부서에 사원 등록 방지) + JOIN의 기준

### ALTER TABLE 실습 예제 (member 테이블)

아래 member 테이블을 기준으로 한 ALTER TABLE 순차 실습이다.

```sql
CREATE TABLE member (
    member_id   INT(10) PRIMARY KEY,
    username    VARCHAR(50) NOT NULL,
    password    VARCHAR(100) NOT NULL,
    email       VARCHAR(100),
    phone       VARCHAR(20),
    birth_date  DATE,
    join_date   DATETIME DEFAULT NOW(),
    status      CHAR(1) DEFAULT 'A'
);
```

```sql
-- EX1) phone 컬럼명을 smartPhone으로 변경
ALTER TABLE member CHANGE phone smartPhone VARCHAR(20);

-- EX2) status 컬럼의 타입을 CHAR(1) → VARCHAR(10)으로 변경
ALTER TABLE member MODIFY status VARCHAR(10);

-- EX3) email 컬럼에 NOT NULL 제약 추가
ALTER TABLE member MODIFY email VARCHAR(100) NOT NULL;

-- EX4) last_login 컬럼 추가 (마지막 로그인 시간)
ALTER TABLE member ADD last_login DATETIME;

-- EX5) birth_date 컬럼 삭제
ALTER TABLE member DROP COLUMN birth_date;

-- EX6) 3자리 정수형 age 컬럼 추가
ALTER TABLE member ADD age INT(3);

-- EX7) age 컬럼의 기본값을 18로 설정
ALTER TABLE member MODIFY age INT(3) DEFAULT 18;

-- 데이터 삽입 예시
INSERT INTO member (member_id, username, password, email)
VALUES (1, 'kim', 'passwd1234', 'kim@example.com');

-- 전체 조회
SELECT * FROM member;

-- 특정 컬럼만 조회
SELECT username, email FROM member;
```

---

## DML (Data Manipulation Language)

### SELECT

```sql
-- 전체 조회
SELECT * FROM emp;

-- 특정 컬럼 조회
SELECT empno, ename, sal FROM emp;

-- 컬럼 별칭(AS)
SELECT sal AS '월급', sal * 12 AS '연봉' FROM emp;

-- 계산식
SELECT ename, sal * 12 AS annual_salary FROM emp;

-- CONCAT 문자 연결
SELECT CONCAT(ename, '사원') FROM emp;
SELECT CONCAT(ename, '_', deptno) FROM emp;
```

### WHERE 조건

```sql
-- 비교 연산자
SELECT * FROM emp WHERE sal >= 3000;
SELECT * FROM emp WHERE job != 'SALESMAN';
SELECT * FROM emp WHERE empno = 7782;

-- AND / OR
SELECT * FROM emp WHERE sal >= 2000 AND sal < 3000;
SELECT * FROM emp WHERE deptno = 10 OR sal = 2500;

-- NOT
SELECT * FROM emp WHERE NOT (sal >= 2000 AND sal < 3000);

-- 날짜 비교
SELECT * FROM emp WHERE hiredate > '1981-12-31';
```

### LIKE 패턴 검색

```sql
SELECT * FROM emp WHERE ename LIKE 'S%';      -- S로 시작
SELECT * FROM emp WHERE ename LIKE '%S';       -- S로 끝남
SELECT * FROM emp WHERE ename LIKE '%S%';      -- S 포함
SELECT * FROM emp WHERE ename LIKE '_C%';      -- 두 번째 글자가 C
SELECT * FROM emp WHERE ename LIKE '__C%';     -- 세 번째 글자가 C
SELECT * FROM emp WHERE ename NOT LIKE 'S%';   -- S로 시작하지 않음
SELECT * FROM emp WHERE LOWER(ename) LIKE 's%'; -- 대소문자 무관
```

### ORDER BY 정렬

```sql
-- 오름차순 (기본값, ASC 생략 가능)
SELECT * FROM emp ORDER BY sal ASC;

-- 내림차순
SELECT * FROM emp ORDER BY sal DESC;

-- 다중 정렬 (부서번호 오름차순 + 같은 부서내 급여 내림차순)
SELECT ename, deptno, sal
FROM emp
ORDER BY deptno ASC, sal DESC;
```

### GROUP BY + 집계함수

```sql
-- 집계함수
SELECT deptno, COUNT(*)   FROM emp GROUP BY deptno;   -- 부서별 사원 수
SELECT job,    MAX(sal)   FROM emp GROUP BY job;       -- 직무별 최고 급여
SELECT job,    AVG(sal)   FROM emp GROUP BY job;       -- 직무별 평균 급여
SELECT deptno, SUM(sal)   FROM emp GROUP BY deptno;    -- 부서별 급여 합계
SELECT deptno, MIN(sal)   FROM emp GROUP BY deptno;    -- 부서별 최저 급여

-- 복합 집계
SELECT deptno, COUNT(*), SUM(sal), AVG(sal)
FROM emp
GROUP BY deptno
ORDER BY deptno;
```

### HAVING (그룹 조건)

```sql
-- WHERE: 개별 행 조건 / HAVING: 그룹 조건
-- 집계함수는 WHERE에서 사용 불가 → HAVING 사용

-- 부서별 평균 급여가 2000 이상인 부서
SELECT deptno, AVG(sal)
FROM emp
GROUP BY deptno
HAVING AVG(sal) >= 2000;

-- 직무별 최대 급여 3000 이상
SELECT job, MAX(sal)
FROM emp
GROUP BY job
HAVING MAX(sal) >= 3000;

-- 서브쿼리 활용 (전체 평균보다 높은 부서)
SELECT deptno, AVG(sal) AS avg_sal
FROM emp
GROUP BY deptno
HAVING AVG(sal) > (SELECT AVG(sal) FROM emp);
```

### SQL 처리 순서

```
1) FROM      : 테이블 읽기
2) WHERE     : 개별 행 필터링
3) GROUP BY  : 그룹 묶기
4) HAVING    : 그룹 필터링
5) SELECT    : 출력할 컬럼 선택
6) ORDER BY  : 정렬
```

### INSERT

```sql
-- 전체 컬럼 삽입
INSERT INTO dept VALUES (10, 'ACCOUNTING', 'NEW YORK');

-- 특정 컬럼만 삽입
INSERT INTO dept (deptno, dname) VALUES (50, 'MARKETING');

-- 다중 행 삽입
INSERT INTO dept VALUES
(10, 'ACCOUNTING', 'NEW YORK'),
(20, 'RESEARCH', 'DALLAS');
```

### UPDATE

```sql
-- 조건에 맞는 행 수정 (WHERE 생략 시 전체 수정!)
UPDATE emp SET sal = 1000 WHERE empno = 7369;
UPDATE emp SET sal = sal * 1.1 WHERE deptno = 20;
```

### DELETE

```sql
-- 조건에 맞는 행 삭제 (WHERE 생략 시 전체 삭제!)
DELETE FROM emp WHERE empno = 7369;
DELETE FROM emp WHERE deptno = 40;
```

---

## WHERE 보조 연산자

### BETWEEN (범위)

```sql
-- 급여 2000~3000 사이
SELECT * FROM emp WHERE sal BETWEEN 2000 AND 3000;

-- 날짜 범위
SELECT * FROM emp WHERE hiredate BETWEEN '1981-01-01' AND '1981-12-31';

-- NOT BETWEEN
SELECT * FROM emp WHERE sal NOT BETWEEN 2000 AND 3000;
```

### IN (목록)

```sql
-- 직무가 MANAGER 또는 ANALYST인 사원
SELECT * FROM emp WHERE job IN ('MANAGER', 'ANALYST');

-- 부서 10, 20번 사원
SELECT * FROM emp WHERE deptno IN (10, 20);

-- NOT IN
SELECT * FROM emp WHERE deptno NOT IN (30);
```

### IS NULL / IS NOT NULL

```sql
-- 보너스(comm)가 NULL인 사원
SELECT ename, comm FROM emp WHERE comm IS NULL;

-- 보너스가 있는 사원
SELECT ename, comm FROM emp WHERE comm IS NOT NULL;
```

---

## JOIN

여러 테이블의 데이터를 연결하여 조회.

### INNER JOIN (교집합)

두 테이블 모두에 일치하는 행만 반환.

```sql
-- 사원 이름과 소속 부서명
SELECT e.ename, d.dname, d.loc
FROM emp e
INNER JOIN dept d ON e.deptno = d.deptno;

-- JOIN + WHERE
SELECT e.ename, d.dname
FROM emp e
INNER JOIN dept d ON e.deptno = d.deptno
WHERE d.loc = 'DALLAS';
```

### LEFT JOIN (왼쪽 기준)

왼쪽 테이블 전체 + 오른쪽 일치 행 (없으면 NULL).

```sql
-- 부서 전체 + 소속 사원 (사원 없는 부서도 표시)
SELECT d.dname, e.ename
FROM dept d
LEFT JOIN emp e ON d.deptno = e.deptno;
```

### RIGHT JOIN (오른쪽 기준)

오른쪽 테이블 전체 + 왼쪽 일치 행 (없으면 NULL).

```sql
SELECT d.dname, e.ename
FROM emp e
RIGHT JOIN dept d ON e.deptno = d.deptno;
```

### JOIN 비교

| JOIN 유형 | 결과 |
|----------|------|
| INNER JOIN | 양쪽 모두 일치하는 행만 |
| LEFT JOIN | 왼쪽 전체 + 오른쪽 일치 (없으면 NULL) |
| RIGHT JOIN | 오른쪽 전체 + 왼쪽 일치 (없으면 NULL) |

---

## 서브쿼리 (SubQuery)

쿼리 안에 포함된 쿼리. 괄호 `()`로 감쌈.

```sql
-- 전체 평균 급여보다 높은 사원
SELECT ename, sal
FROM emp
WHERE sal > (SELECT AVG(sal) FROM emp);

-- 가장 급여가 높은 사원의 이름
SELECT ename, sal
FROM emp
WHERE sal = (SELECT MAX(sal) FROM emp);

-- 부서 20번 사원과 같은 직무를 가진 사원
SELECT ename, job
FROM emp
WHERE job IN (SELECT DISTINCT job FROM emp WHERE deptno = 20);

-- SELECT 절 서브쿼리 (스칼라 서브쿼리)
SELECT ename, sal,
       (SELECT AVG(sal) FROM emp) AS avg_sal
FROM emp;
```

---

## VIEW (뷰)

실제 데이터를 저장하지 않고, SELECT 결과를 **가상 테이블**로 저장한 객체.
복잡한 쿼리를 단순화하거나 특정 컬럼만 노출할 때 사용한다.

```sql
-- VIEW 생성
CREATE VIEW view_emp_dept AS
SELECT e.empno, e.ename, e.sal, d.dname, d.loc
FROM emp e
INNER JOIN dept d ON e.deptno = d.deptno;

-- VIEW 조회 (테이블처럼 사용)
SELECT * FROM view_emp_dept;
SELECT ename, dname FROM view_emp_dept WHERE loc = 'DALLAS';

-- VIEW 수정
CREATE OR REPLACE VIEW view_emp_dept AS
SELECT e.empno, e.ename, e.job, e.sal, d.dname
FROM emp e
INNER JOIN dept d ON e.deptno = d.deptno;

-- VIEW 삭제
DROP VIEW view_emp_dept;

-- VIEW 목록 확인
SHOW FULL TABLES WHERE Table_type = 'VIEW';
```

| 특징 | 설명 |
|------|------|
| 가상 테이블 | 데이터 저장 없음, 쿼리 결과만 표현 |
| 단순화 | 복잡한 JOIN/서브쿼리를 간단히 재사용 |
| 보안 | 특정 컬럼만 노출하여 민감 정보 숨김 |
| 항상 최신 | 원본 테이블 변경 시 VIEW도 자동 반영 |

---

## 트랜잭션 (Transaction)

여러 SQL 작업을 하나의 논리적 단위로 묶어 **모두 성공하거나 모두 취소**되도록 보장하는 기능.

### ACID 원칙

| 원칙 | 설명 |
|------|------|
| Atomicity (원자성) | 전부 실행되거나 전부 취소 |
| Consistency (일관성) | 트랜잭션 전후 데이터 무결성 유지 |
| Isolation (격리성) | 트랜잭션끼리 서로 간섭하지 않음 |
| Durability (지속성) | COMMIT된 데이터는 영구 저장 |

### 트랜잭션 명령어

```sql
-- 자동 커밋 끄기 (트랜잭션 시작)
SET autocommit = 0;

-- 또는 명시적으로
START TRANSACTION;

-- 작업 수행
UPDATE emp SET sal = sal * 1.1 WHERE deptno = 20;
DELETE FROM emp WHERE empno = 9999;

-- 성공 시 저장
COMMIT;

-- 실패 시 되돌리기
ROLLBACK;
```

### 세이브포인트 (SAVEPOINT)

트랜잭션 중간 지점을 저장하여 일부만 롤백할 수 있다.

```sql
START TRANSACTION;

INSERT INTO emp (empno, ename, deptno) VALUES (9001, 'TEST1', 10);
SAVEPOINT sp1;

INSERT INTO emp (empno, ename, deptno) VALUES (9002, 'TEST2', 20);
SAVEPOINT sp2;

INSERT INTO emp (empno, ename, deptno) VALUES (9003, 'TEST3', 30);

-- sp2 이후 작업만 취소 (TEST3 삽입 취소)
ROLLBACK TO SAVEPOINT sp2;

-- TEST1, TEST2만 저장
COMMIT;
```

### autocommit 설정

```sql
-- 현재 autocommit 확인
SELECT @@autocommit;

-- autocommit 켜기 (기본값 — 즉시 저장)
SET autocommit = 1;

-- autocommit 끄기 (COMMIT 전까지 저장 안 됨)
SET autocommit = 0;
```

> **주의**: DDL(CREATE, ALTER, DROP, TRUNCATE)은 자동으로 COMMIT되어 ROLLBACK 불가.

---

## DCL (Data Control Language)

```sql
-- 권한 부여
GRANT SELECT ON mydb.emp TO 'user1'@'%';
GRANT ALL PRIVILEGES ON *.* TO 'user1'@'%';

-- 권한 회수
REVOKE SELECT ON mydb.emp FROM 'user1'@'%';

-- 권한 적용
FLUSH PRIVILEGES;
```

---

## 관련 페이지

- [DB-01-Setup.md](DB-01-Setup.md) — MariaDB 설치, 계정 생성
- [DB-03-EMP-DEPT.md](DB-03-EMP-DEPT.md) — emp/dept 스키마 실습
