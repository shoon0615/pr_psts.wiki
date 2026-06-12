가장 널리 사용되는 오픈소스 관계형 데이터베이스(RDBMS)

웹 서비스와 CRUD 중심 애플리케이션에서 많이 사용된다.

---

## 핵심 개념

| 개념           | 설명         |
| -------------- | ------------ |
| InnoDB         | 기본 엔진    |
| Auto Increment | PK 자동 증가 |
| Replication    | 데이터 복제  |
| Read Replica   | 조회 분산    |
| Foreign Key    | 참조 무결성  |

---

## MySQL의 강점

| 기능           | 설명        |
| -------------- | ----------- |
| Auto Increment | 단순 PK     |
| CRUD           | 단순 서비스 |
| Replication    | 읽기 분산   |
| 운영 난이도    | 쉬움        |
| 생태계         | 매우 큼     |

---

## MySQL vs PostgreSQL

| 항목        | MySQL | PostgreSQL |
| ----------- | ----- | ---------- |
| 학습 난이도 | 쉬움  | 보통       |
| CRUD        | 강점  | 강점       |
| JSON        | JSON  | JSONB      |
| 확장성      | 보통  | 높음       |
| 복잡한 조회 | 보통  | 강점       |

---

## 실무 패턴

| 패턴           | 설명         |
| -------------- | ------------ |
| Auto Increment | PK 생성      |
| Soft Delete    | deleted_at   |
| Audit          | created_at   |
| Read Replica   | 조회 분산    |
| Pagination     | limit offset |

---

## 실무 조합

```txt
Spring
↓
JPA
↓
MySQL
```

```txt
NestJS
↓
Prisma
↓
MySQL
```

---

## 주의사항

### 1. Offset Paging 주의

대용량 데이터에서 성능 저하

### 2. Index 남용 금지

쓰기 성능 저하

### 3. N+1 문제 주의

ORM 사용 시 발생

---

## 관련 기술

- Prisma
- Spring Data JPA
- QueryDSL
- Docker

---

## 심화 주제

- Replication
- Sharding
- Cluster
- Read Replica
- Execution Plan
