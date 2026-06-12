관계형 데이터베이스(Relational Database Management System)

대부분의 웹 서비스와 기업 시스템에서 사용하는 데이터 저장 방식이다.

---

## 주요 기능

- 데이터 저장
- 트랜잭션
- 인덱스
- 조인
- 제약 조건
- 정렬 및 검색

---

## 핵심 개념

| 개념        | 설명           |
| ----------- | -------------- |
| Table       | 데이터 저장    |
| Row         | 데이터 한 건   |
| Column      | 데이터 속성    |
| Primary Key | 고유 식별자    |
| Foreign Key | 관계 연결      |
| Index       | 조회 성능 향상 |
| Join        | 테이블 연결    |
| Transaction | 작업 단위      |

---

## 이것만 기억하기

```txt
Table = 데이터
Index = 조회 속도
Join = 관계 조회
Transaction = 작업 단위
```

---

## 실무에서 가장 많이 사용하는 기능

| 기능        | 언제 사용하는가 |
| ----------- | --------------- |
| SELECT      | 조회            |
| INSERT      | 등록            |
| UPDATE      | 수정            |
| DELETE      | 삭제            |
| JOIN        | 관계 조회       |
| INDEX       | 성능 개선       |
| ORDER BY    | 정렬            |
| LIMIT       | 페이지네이션    |
| TRANSACTION | 데이터 일관성   |

---

## 기본 구조

### 조회

```sql
SELECT *
FROM users;
```

### 등록

```sql
INSERT INTO users(name)
VALUES ('kim');
```

### 수정

```sql
UPDATE users
SET name = 'lee'
WHERE id = 1;
```

### 삭제

```sql
DELETE
FROM users
WHERE id = 1;
```

---

## 실무 패턴

| 패턴        | 설명                |
| ----------- | ------------------- |
| Join        | 관계 데이터 조회    |
| Index       | 조회 성능 최적화    |
| Pagination  | 목록 조회           |
| Soft Delete | 삭제 이력 유지      |
| Audit       | 생성/수정 시간 기록 |

### Join 패턴

```sql id="jlwm0v"
SELECT *
FROM users u
JOIN posts p
ON u.id = p.user_id;
```

> 가장 많이 사용

### Index 패턴

```sql id="mjlwm5"
CREATE INDEX
idx_users_email
ON users(email);
```

---

사용 예시:

```txt id="hjlwm2"
email
created_at
status
```

> 검색

### Transaction 패턴

| 단계     | 설명          |
| -------- | ------------- |
| BEGIN    | 트랜잭션 시작 |
| SQL 실행 | 작업 수행     |
| COMMIT   | 성공          |
| ROLLBACK | 실패          |

사용 예시:

```txt id="kjlwm3"
주문 생성
재고 차감
```

#### 흐름

⭕ 성공

```txt id="zjlwm1"
BEGIN
↓
SQL 실행
↓
COMMIT
```

❌ 실패

```txt id="xjlwm0"
ROLLBACK
```

### Pagination 패턴

```sql id="vjlwm6"
LIMIT 10
OFFSET 20;
```

---

## 주의사항

### SELECT \* 사용 지양

필요한 컬럼만 조회한다.

### WHERE 없는 UPDATE 주의

전체 데이터가 수정될 수 있다.

### Index 남용 금지

쓰기 성능이 저하된다.

### N+1 문제 주의

Join 또는 Fetch Join을 고려한다.

---

## 자주 하는 실수

| 실수               | 해결               |
| ------------------ | ------------------ |
| SELECT \* 사용     | 필요한 컬럼만 조회 |
| Index 과다 생성    | 조회 조건 위주     |
| JOIN 누락          | 관계 데이터 확인   |
| Transaction 미사용 | 작업 단위 관리     |

---

## 관련 기술

- Prisma
- JPA
- QueryDSL
- Redis

---

## 심화 주제

- Composite Index
- Explain Analyze
- Lock
- Partition
- MVCC
