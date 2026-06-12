가장 널리 사용되는 오픈소스 관계형 데이터베이스(RDBMS)

Prisma, Supabase, Spring Boot와 자주 함께 사용된다.

---

## 주요 기능

- JSONB
- Full Text Search
- Extension
- MVCC
- Window Function

---

## 핵심 개념

| 개념             | 설명               |
| ---------------- | ------------------ |
| MVCC             | 동시성 처리        |
| JSONB            | JSON 저장          |
| Sequence         | PK 생성            |
| Extension        | 기능 확장(PostGIS) |
| Full Text Search | 검색 기능          |
| Window Function  | 통계 처리          |

---

## PostgreSQL vs MySQL

| 항목        | PostgreSQL | MySQL |
| ----------- | ---------- | ----- |
| JSON        | JSONB      | JSON  |
| 동시성      | 강함       | 보통  |
| 복잡한 조회 | 강함       | 보통  |
| 확장성      | 높음       | 보통  |
| Prisma      | 강점       | 보통  |

---

## 실무 패턴

| 패턴             | 설명       |
| ---------------- | ---------- |
| UUID             | PK 생성    |
| JSONB            | JSON 저장  |
| Soft Delete      | deleted_at |
| Audit            | created_at |
| Full Text Search | 검색       |
| Composite Index | 복합 인덱스 |
| Explain Analyze | 실행 계획   |
| Lock            | 동시성 제어 |
| Partition       | 테이블 분할 |

---

## 실무 조합

```txt
Next.js
↓
Prisma
↓
PostgreSQL
```

```txt
NestJS
↓
Prisma
↓
PostgreSQL
```

```txt
Supabase
↓
PostgreSQL
```

---

## 주의사항

### 1. JSONB 남용 금지

관계 데이터는 테이블로 관리한다.

### 2. UUID 전략 고려

PK 성능에 영향을 줄 수 있다.

### 3. Index 과다 생성 금지

쓰기 성능 저하

---

## 관련 기술

- Prisma
- Supabase
- QueryDSL
- Spring Data JPA

---

## 심화 주제

- JSONB
- MVCC
- Full Text Search
- PostGIS
- Replication
