# SQL 문법 (DDL / DML / DCL)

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

### 외래키 삭제 옵션

```sql
FOREIGN KEY (deptno) REFERENCES dept(deptno) ON DELETE CASCADE
-- 부모 행 삭제 시 자식 행도 함께 삭제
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
