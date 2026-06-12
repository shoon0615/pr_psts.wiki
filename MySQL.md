가장 널리 사용되는 오픈소스 관계형 데이터베이스

---

## 목적 / 문제 해결

- 데이터 저장
- 데이터 조회
- 데이터 관계 관리
- 트랜잭션 처리

---

## 핵심 개념

| 개념        | 설명        |
| ----------- | ----------- |
| Table       | 데이터 저장 |
| Row         | 데이터      |
| Column      | 속성        |
| Index       | 검색 최적화 |
| Transaction | 작업 단위   |

---

## 실무에서 가장 중요한 것

### PK

```sql
id bigint
```

---

### FK

```sql
user_id
```

---

### Index

```sql
create index idx_title
```

조회 성능 향상

---

## 실무 테이블 예시

```txt
users

posts

comments

orders
```

---

## 자주 사용하는 컬럼

```sql
id

created_at

updated_at

deleted_at
```

---

## 조회 성능

### 나쁜 예

```sql
select *
```

---

### 좋은 예

```sql
select id, title
```

---

## Pagination

```sql
limit 10
offset 0
```

---

## 검색

```sql
where title like '%test%'
```

---

## 실무 패턴

### Soft Delete

```sql
deleted_at
```

---

### Audit

```sql
created_at

updated_at
```

---

### Status

```sql
ACTIVE

INACTIVE
```

---

## ORM 관계

```txt
Prisma

JPA

QueryDSL
```

모두 결국 SQL 실행

---

## 자주 하는 실수

| 나쁜 예    | 이유           |
| ---------- | -------------- |
| select \*  | 불필요 데이터  |
| index 남발 | 쓰기 성능 저하 |
| join 남발  | 성능 저하      |
| n+1 문제   | 조회 증가      |

---

## 이것만 기억하기

```txt
PK

FK

Index

Transaction

이 4개가 핵심
```
