# emp/dept 스키마 및 실습

> 고전 emp/dept 예제 스키마, SELECT · JOIN · 집계 · NULL 처리 실습 쿼리

## emp/dept 테이블 구조

Oracle 스타일의 고전적인 예제 스키마다.

### dept 테이블

```sql
CREATE TABLE dept (
    deptno  INT(2) NOT NULL,
    dname   VARCHAR(14),
    loc     VARCHAR(13),
    CONSTRAINT pk_dept PRIMARY KEY (deptno)
);
```

| deptno | dname | loc |
|--------|-------|-----|
| 10 | ACCOUNTING | NEW YORK |
| 20 | RESEARCH | DALLAS |
| 30 | SALES | CHICAGO |
| 40 | OPERATIONS | BOSTON |

### emp 테이블

```sql
CREATE TABLE emp (
    empno    INT(4) NOT NULL,
    ename    VARCHAR(10),
    job      VARCHAR(9),
    mgr      INT(4),
    hiredate DATE,
    sal      DECIMAL(7,2),
    comm     DECIMAL(7,2),
    deptno   INT(2),
    CONSTRAINT pk_emp PRIMARY KEY (empno),
    CONSTRAINT fk_deptno FOREIGN KEY (deptno) REFERENCES dept(deptno)
);
```

| empno | ename | job | mgr | hiredate | sal | comm | deptno |
|-------|-------|-----|-----|----------|-----|------|--------|
| 7369 | SMITH | CLERK | 7902 | 1980-12-17 | 800.00 | - | 20 |
| 7499 | ALLEN | SALESMAN | 7698 | 1981-02-20 | 1600.00 | 300.00 | 30 |
| 7521 | WARD | SALESMAN | 7698 | 1981-02-22 | 1250.00 | 500.00 | 30 |
| 7566 | JONES | MANAGER | 7839 | 1981-04-02 | 2975.00 | - | 20 |
| 7654 | MARTIN | SALESMAN | 7698 | 1981-09-28 | 1250.00 | 1400.00 | 30 |
| 7698 | BLAKE | MANAGER | 7839 | 1981-05-01 | 2850.00 | - | 30 |
| 7782 | CLARK | MANAGER | 7839 | 1981-06-09 | 2450.00 | - | 10 |
| 7788 | SCOTT | ANALYST | 7566 | 1987-04-19 | 3000.00 | - | 20 |
| 7839 | KING | PRESIDENT | - | 1981-11-17 | 5000.00 | - | 10 |
| 7844 | TURNER | SALESMAN | 7698 | 1981-09-08 | 1500.00 | 0.00 | 30 |
| 7876 | ADAMS | CLERK | 7788 | 1987-05-23 | 1100.00 | - | 20 |
| 7900 | JAMES | CLERK | 7698 | 1981-12-03 | 950.00 | - | 30 |
| 7902 | FORD | ANALYST | 7566 | 1981-12-03 | 3000.00 | - | 20 |
| 7934 | MILLER | CLERK | 7782 | 1982-01-23 | 1300.00 | - | 10 |

---

## SELECT 실습

### 기본 조회

```sql
-- 전체 조회
SELECT * FROM emp;

-- 특정 컬럼
SELECT empno, ename, sal FROM emp;

-- 연산 컬럼 (값 변경 없음, 조회 시에만 계산)
SELECT empno, ename, sal, sal * 12 FROM emp;

-- 실수령액 (70%)
SELECT empno, ename, sal, (sal * 12) * 0.7 FROM emp;

-- 별칭(AS) 사용
SELECT sal AS '월급', sal * 0.7 AS '실수령액', sal * 12 AS '연봉' FROM emp;
```

### CONCAT 사용

```sql
SELECT ename, CONCAT(ename, '_USA') FROM emp;
SELECT ename, CONCAT(ename, ' 사원') FROM emp;

-- 부서번호 10인 사원에 '사원' 붙이기
SELECT ename, CONCAT(ename, '사원'), deptno
FROM emp
WHERE deptno = 10;
```

---

## ORDER BY 실습

```sql
-- EX1) 사원번호 오름차순
SELECT * FROM emp ORDER BY empno ASC;

-- EX2) 사원번호 내림차순
SELECT * FROM emp ORDER BY empno DESC;

-- EX3) 이름 알파벳 오름차순
SELECT ename, job FROM emp ORDER BY ename ASC;

-- EX5) 부서번호 오름차순, 같은 부서 내에서 급여 내림차순
SELECT ename, deptno, sal
FROM emp
ORDER BY deptno ASC, sal DESC;

-- EX6) 급여 2000 미만 사원, 급여 높은 순
SELECT empno, ename, sal
FROM emp
WHERE sal < 2000
ORDER BY sal DESC;

-- EX7) 연봉 실수령액 낮은 순 정렬
SELECT ename, job, sal AS salary,
       sal * 12 AS annual_salary_total,
       (sal * 12) * 0.7 AS annual_salary
FROM emp
ORDER BY annual_salary ASC;
```

---

## LIKE 실습

```sql
SELECT * FROM emp WHERE ename LIKE 'S%';      -- S로 시작
SELECT * FROM emp WHERE ename LIKE '%S';       -- S로 끝남
SELECT * FROM emp WHERE ename LIKE '%S%';      -- S 포함
SELECT * FROM emp WHERE ename LIKE '_C%';      -- 두번째 글자 C
SELECT * FROM emp WHERE ename NOT LIKE 'S%';   -- S로 시작 안함
```

---

## GROUP BY 실습

```sql
-- EX1) 부서별 사원 수
SELECT deptno, COUNT(*) FROM emp GROUP BY deptno;
-- 결과: 10→3명, 20→5명, 30→6명

-- EX2) 직무별 최고 급여
SELECT job, MAX(sal) FROM emp GROUP BY job;

-- EX3) 직무별 평균 급여
SELECT job, AVG(sal) FROM emp GROUP BY job;

-- EX4) 부서별 급여 총합 (부서번호 정렬)
SELECT deptno, SUM(sal) FROM emp GROUP BY deptno ORDER BY deptno;
-- 결과: 10→8750, 20→10875, 30→9400

-- 복합 집계
SELECT deptno, COUNT(*), SUM(sal), AVG(sal)
FROM emp
GROUP BY deptno
ORDER BY deptno;
```

---

## HAVING 실습

```sql
-- EX1) 부서별 평균 급여가 2000 이상인 부서
SELECT deptno, AVG(sal)
FROM emp
GROUP BY deptno
HAVING AVG(sal) >= 2000;
-- 결과: 10(2916.7), 20(2175.0)

-- EX2) 부서별 급여 합계가 9000 이상인 부서
SELECT deptno, SUM(sal) AS total_sal
FROM emp
GROUP BY deptno
HAVING SUM(sal) >= 9000;
-- 결과: 20(10875), 30(9400)

-- EX4) 직무별 평균 급여 1500 이상, 내림차순 정렬
SELECT job, AVG(sal) AS avg_sal
FROM emp
GROUP BY job
HAVING AVG(sal) >= 1500
ORDER BY avg_sal DESC;

-- EX7) 급여 합계 5000 이상 AND 사원 수 2명 이상인 직무
SELECT job, SUM(sal) AS total_sal, COUNT(*) AS job_cnt
FROM emp
GROUP BY job
HAVING SUM(sal) >= 5000 AND COUNT(*) >= 2;

-- EX8) 급여 1500 이상 사원의 부서별 평균 급여가 2500 이상인 부서
SELECT deptno, AVG(sal) AS avg_sal
FROM emp
WHERE sal >= 1500
GROUP BY deptno
HAVING AVG(sal) >= 2500;

-- EX9) 전체 평균 급여보다 높은 부서 (서브쿼리)
SELECT deptno, AVG(sal) AS avg_sal
FROM emp
GROUP BY deptno
HAVING AVG(sal) > (SELECT AVG(sal) FROM emp);
-- 전체 평균: 2073.21
-- 결과: 10(2916.7), 20(2175.0)
```

---

## INNER JOIN 실습

### customer / orders 테이블

```sql
-- 고객 테이블
CREATE TABLE customer (
    customer_id  VARCHAR(30) PRIMARY KEY,
    name         VARCHAR(50) NOT NULL,
    gender       ENUM('M', 'F'),
    age          INT,
    phone        VARCHAR(20),
    city         VARCHAR(20),
    join_date    DATE
);

-- 주문 테이블
CREATE TABLE orders (
    order_id     INT PRIMARY KEY AUTO_INCREMENT,
    customer_id  VARCHAR(30),
    product      VARCHAR(100),
    category     VARCHAR(30),
    amount       INT,
    order_status ENUM('READY', 'PAID', 'CANCEL'),
    order_date   DATE,
    FOREIGN KEY (customer_id) REFERENCES customer(customer_id)
);
```

### JOIN 예제

```sql
-- 기본 INNER JOIN
SELECT c.name, o.product, o.amount
FROM customer c
INNER JOIN orders o ON c.customer_id = o.customer_id;

-- 서울 고객의 주문 (WHERE)
SELECT c.name, c.city, o.product
FROM customer c
INNER JOIN orders o ON c.customer_id = o.customer_id
WHERE c.city = '서울';

-- 결제 완료(PAID) 주문
SELECT c.name, o.product, o.order_status
FROM customer c
INNER JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_status = 'PAID';

-- 주문금액 10만원 이상
SELECT c.name, o.product, o.amount
FROM customer c
INNER JOIN orders o ON c.customer_id = o.customer_id
WHERE o.amount >= 100000;

-- 날짜 범위 (BETWEEN)
SELECT c.name, o.product, o.order_date
FROM customer c
INNER JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_date BETWEEN '2024-01-01' AND '2024-03-31';

-- 상품명에 '노트북' 포함
SELECT c.name, o.product, o.amount
FROM customer c
INNER JOIN orders o ON c.customer_id = o.customer_id
WHERE o.product LIKE '%노트북%';

-- 도시가 부산 또는 대구
SELECT c.name, c.city, o.product
FROM customer c
INNER JOIN orders o ON c.customer_id = o.customer_id
WHERE c.city IN ('부산', '대구');

-- 도시별 주문 수와 총 금액 (GROUP BY)
SELECT c.city, COUNT(*) AS order_cnt, SUM(o.amount) AS total_amount
FROM customer c
INNER JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.city
ORDER BY total_amount DESC;

-- 2건 이상 주문한 도시 (HAVING)
SELECT c.city, COUNT(*) AS order_cnt
FROM customer c
INNER JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.city
HAVING COUNT(*) >= 2;
```

### emp-dept JOIN

```sql
-- 사원 이름과 소속 부서명 출력
SELECT e.ename, d.dname, d.loc
FROM emp e
INNER JOIN dept d ON e.deptno = d.deptno;

-- 부서별 사원 목록 (DALLAS 부서)
SELECT e.ename, d.dname
FROM emp e
INNER JOIN dept d ON e.deptno = d.deptno
WHERE d.loc = 'DALLAS';
```

---

## LEFT JOIN / RIGHT JOIN

INNER JOIN은 두 테이블에 모두 있는 행만 반환. OUTER JOIN은 한쪽에만 있는 행도 포함.

```sql
-- LEFT JOIN: 왼쪽(customer) 전체 + 오른쪽(orders) 매칭 없으면 NULL
SELECT c.name, o.product, o.amount
FROM customer c
LEFT JOIN orders o ON c.customer_id = o.customer_id;
-- 주문이 없는 고객도 포함, 주문 관련 컬럼은 NULL

-- RIGHT JOIN: 오른쪽(orders) 전체 + 왼쪽(customer) 매칭 없으면 NULL
SELECT c.name, o.product
FROM customer c
RIGHT JOIN orders o ON c.customer_id = o.customer_id;

-- 주문한 적 없는 고객만 조회 (LEFT JOIN + IS NULL)
SELECT c.name
FROM customer c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.customer_id IS NULL;

-- emp-dept LEFT JOIN (부서가 없는 사원도 출력)
SELECT e.ename, e.deptno, d.dname
FROM emp e
LEFT JOIN dept d ON e.deptno = d.deptno;
```

### JOIN 종류 비교

| 종류 | 설명 |
|------|------|
| `INNER JOIN` | 두 테이블 모두 일치하는 행만 |
| `LEFT JOIN` | 왼쪽 테이블 전체 + 오른쪽 일치 행 |
| `RIGHT JOIN` | 오른쪽 테이블 전체 + 왼쪽 일치 행 |

---

## DISTINCT (중복 제거)

```sql
-- 직무 종류만 조회 (중복 제거)
SELECT DISTINCT job FROM emp;

-- 부서번호 목록 (중복 제거)
SELECT DISTINCT deptno FROM emp ORDER BY deptno;

-- 여러 컬럼 조합의 중복 제거
SELECT DISTINCT job, deptno FROM emp ORDER BY deptno, job;
```

---

## NULL 처리

```sql
-- comm이 NULL인 사원 조회
SELECT ename, comm FROM emp WHERE comm IS NULL;

-- comm이 NULL이 아닌 사원
SELECT ename, comm FROM emp WHERE comm IS NOT NULL;

-- NULL을 0으로 대체 (IFNULL)
SELECT ename, sal, IFNULL(comm, 0) AS comm FROM emp;

-- NULL 포함 합계 계산
SELECT ename, sal + IFNULL(comm, 0) AS total FROM emp;

-- COALESCE: 여러 값 중 NULL이 아닌 첫 번째 값 반환
SELECT ename, COALESCE(comm, 0) AS comm FROM emp;
```

---

## DML (INSERT / UPDATE / DELETE)

### INSERT — 데이터 삽입

```sql
-- 단일 행 삽입
INSERT INTO dept (deptno, dname, loc)
VALUES (50, 'IT', 'SEOUL');

-- 컬럼 생략 (전체 컬럼 순서대로)
INSERT INTO dept VALUES (60, 'HR', 'BUSAN');

-- 여러 행 동시 삽입
INSERT INTO dept VALUES
(70, 'FINANCE', 'INCHEON'),
(80, 'LEGAL',   'DAEGU');
```

### UPDATE — 데이터 수정

```sql
-- 특정 조건의 행 수정
UPDATE emp SET sal = 3500 WHERE empno = 7369;

-- 여러 컬럼 동시 수정
UPDATE emp SET sal = 3000, comm = 500 WHERE ename = 'SMITH';

-- 계산식 사용
UPDATE emp SET sal = sal * 1.1 WHERE deptno = 20;

-- 전체 행 수정 (WHERE 없이 → 주의!)
UPDATE emp SET comm = 0;
```

### DELETE — 데이터 삭제

```sql
-- 조건에 맞는 행 삭제
DELETE FROM emp WHERE empno = 9999;

-- 특정 부서 사원 삭제
DELETE FROM emp WHERE deptno = 50;

-- 전체 삭제 (WHERE 없이 → 주의!)
DELETE FROM emp;

-- TRUNCATE: 전체 삭제 (DELETE보다 빠름, 롤백 불가)
TRUNCATE TABLE emp;
```

---

## 문자열 함수

```sql
-- 대/소문자 변환
SELECT UPPER(ename) FROM emp;     -- SMITH → SMITH (이미 대문자)
SELECT LOWER(ename) FROM emp;     -- SMITH → smith
SELECT UPPER('hello')             -- HELLO

-- 문자열 길이
SELECT ename, LENGTH(ename) FROM emp;
SELECT ename FROM emp WHERE LENGTH(ename) = 5;  -- 이름이 5글자

-- 부분 문자열
SELECT SUBSTRING('HELLO WORLD', 1, 5);   -- HELLO (1번째부터 5글자)
SELECT SUBSTR(ename, 1, 3) FROM emp;     -- 이름 앞 3글자

-- 공백 제거
SELECT TRIM('  hello  ');      -- 'hello'
SELECT LTRIM('  hello  ');     -- 'hello  '
SELECT RTRIM('  hello  ');     -- '  hello'

-- 문자열 연결
SELECT CONCAT(ename, ' (', job, ')') FROM emp;   -- SMITH (CLERK)

-- 문자열 치환
SELECT REPLACE(ename, 'A', '*') FROM emp;   -- ALLEN → *LLEN

-- 문자열 위치
SELECT LOCATE('LL', 'ALLEN');   -- 2 (LL이 2번째 위치)
```

---

## 날짜 함수

```sql
-- 현재 날짜/시간
SELECT NOW();             -- 2026-08-05 10:30:00
SELECT CURDATE();         -- 2026-08-05
SELECT CURTIME();         -- 10:30:00

-- 날짜 구성 요소 추출
SELECT YEAR(hiredate), MONTH(hiredate), DAY(hiredate) FROM emp;
SELECT YEAR(hiredate) AS 입사년도 FROM emp WHERE ename = 'SMITH';

-- 날짜 차이 계산
SELECT ename, hiredate,
       DATEDIFF(CURDATE(), hiredate) AS 근무일수
FROM emp;

-- 날짜 포맷 변환
SELECT DATE_FORMAT(hiredate, '%Y년 %m월 %d일') AS 입사일 FROM emp;
SELECT DATE_FORMAT(NOW(), '%Y-%m-%d %H:%i:%s');

-- 날짜 더하기/빼기
SELECT DATE_ADD(hiredate, INTERVAL 1 YEAR) FROM emp;   -- 1년 후
SELECT DATE_SUB(NOW(), INTERVAL 30 DAY);               -- 30일 전
```

---

## 숫자 함수

```sql
-- 반올림 / 올림 / 내림
SELECT ROUND(sal, 0) FROM emp;          -- 소수점 반올림
SELECT ROUND(1234.567, 1);              -- 1234.6
SELECT CEIL(1.1);                       -- 2 (올림)
SELECT FLOOR(1.9);                      -- 1 (내림)

-- 절댓값 / 나머지
SELECT ABS(-1500);                      -- 1500
SELECT MOD(10, 3);                      -- 1 (10 % 3)
SELECT 10 % 3;                          -- 1 (동일)

-- 집계 함수
SELECT COUNT(*), SUM(sal), AVG(sal), MAX(sal), MIN(sal) FROM emp;
```

---

## 관련 페이지

- [DB-02-SQL-Syntax.md](DB-02-SQL-Syntax.md) — SQL 문법 (DDL/DML/DCL)
- [DB-Practice.md](DB-Practice.md) — 데이터베이스 실습 문제
