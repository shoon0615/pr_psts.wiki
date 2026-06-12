오픈소스 관계형 데이터베이스(RDBMS)

---

## 주요 기능

- 데이터 저장
- 트랜잭션
- 인덱스
- 조인
- 제약 조건
- JSON 지원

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

```txt id="93yjlwm"
Table = 데이터

Index = 조회 속도

Join = 관계 조회

Transaction = 하나의 작업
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

### User

```sql id="ax9p1z"
id
name
email
```

---

### Post

```sql id="2jlwm6"
id
title
user_id
```

---

### 관계

```txt id="4jlwm9"
User
↓
Post
```

1:N

---

## CRUD 패턴

### 조회

```sql id="7jlwm2"
SELECT *
FROM users;
```

---

### 등록

```sql id="jlwm4m"
INSERT INTO users
(name)
VALUES
('kim');
```

---

### 수정

```sql id="jlwm7q"
UPDATE users
SET name = 'lee'
WHERE id = 1;
```

---

### 삭제

```sql id="jlwm8t"
DELETE
FROM users
WHERE id = 1;
```

---

## Join 패턴

### 가장 많이 사용

```sql id="jlwm0v"
SELECT *
FROM users u
JOIN posts p
ON u.id = p.user_id;
```

---

사용 예

```txt id="qjlwm7"
게시글

작성자
```

동시 조회

---

## Index 패턴

### 생성

```sql id="mjlwm5"
CREATE INDEX
idx_users_email
ON users(email);
```

---

사용 예

```txt id="hjlwm2"
email

created_at

status
```

검색

---

## Transaction 패턴

### 사용 예

```txt id="kjlwm3"
주문 생성

재고 차감
```

---

### 흐름

```txt id="zjlwm1"
BEGIN

↓

SQL 실행

↓

COMMIT
```

---

실패

```txt id="xjlwm0"
ROLLBACK
```

---

## Pagination 패턴

### Offset

```sql id="vjlwm6"
LIMIT 10
OFFSET 20;
```

---

### Prisma

```txt id="bjlwm8"
skip

take
```

대응

---

## 주의사항

### SELECT \* 사용 지양

❌

```sql id="cjlwm2"
SELECT *
```

---

⭕

```sql id="njlwm4"
SELECT
id,
name
```

---

### Index 남발 금지

❌

```txt id="wjlwm3"
모든 컬럼
```

Index

---

쓰기 성능 저하

---

### WHERE 없는 UPDATE 주의

❌

```sql id="tjlwm8"
UPDATE users
SET role = 'ADMIN';
```

---

전체 수정

---

### N+1 문제

❌

```txt id="gjlwm9"
User 조회

↓

Post 반복 조회
```

---

⭕

Join

---

## 자주 하는 실수

| 실수               | 해결               |
| ------------------ | ------------------ |
| SELECT \* 사용     | 필요한 컬럼만 조회 |
| Index 과다 생성    | 조회 조건 위주     |
| JOIN 누락          | 관계 데이터 확인   |
| Transaction 미사용 | 작업 단위 관리     |

---

## PostgreSQL + Prisma

```txt id="5jlwm1"
Prisma
↓
SQL
↓
PostgreSQL
```

---

## PostgreSQL + Spring

```txt id="jjlwm7"
Repository
↓
JPA
↓
PostgreSQL
```

---

## 관련 기술

- Prisma
- JPA
- QueryDSL
- Redis

---

## 심화 주제

| 기능            | 설명        |
| --------------- | ----------- |
| Composite Index | 복합 인덱스 |
| Explain Analyze | 실행 계획   |
| Lock            | 동시성 제어 |
| Partition       | 테이블 분할 |
| JSONB           | JSON 저장   |
