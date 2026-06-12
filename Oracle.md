기업 환경에서 가장 많이 사용되는 상용 관계형 데이터베이스(RDBMS)이다.

금융, 공공, 대기업 시스템에서 여전히 높은 점유율을 가지고 있다.

---

## 주요 기능

- 데이터 저장
- 트랜잭션 처리
- 고가용성
- 보안
- 대용량 처리

---

## 핵심 개념

Oracle을 이해하기 위한 핵심 개념

| 개념       | 설명                |
| ---------- | ------------------- |
| RDBMS      | 관계형 데이터베이스 |
| ACID       | 트랜잭션 특성       |
| Tablespace | 데이터 저장 공간    |
| Sequence   | PK 생성 객체        |
| Redo Log   | 복구 로그           |
| RAC        | 다중 서버 클러스터  |

---

## 동작 흐름

```txt
Application
↓
JDBC / ORM
↓
Oracle
```

---

## 이것만 기억하기

```txt
Sequence

Transaction

Index

Execution Plan
```

---

## 실무에서 가장 많이 사용하는 기능

| 기능        | 용도          | 설명        |
| ----------- | ------------- | ----------- |
| Sequence    | PK 생성       | Oracle 특징 |
| Index       | 조회 최적화   | 성능 핵심   |
| Join        | 데이터 조회   | 실무 필수   |
| Procedure   | 배치 처리     | 금융권 다수 |
| Partition   | 대용량 처리   | 성능 향상   |
| Transaction | 데이터 무결성 | ACID 보장   |

---

## Oracle vs PostgreSQL

| 항목            | Oracle    | PostgreSQL        |
| --------------- | --------- | ----------------- |
| 라이선스        | 상용      | 오픈소스          |
| 비용            | 높음      | 무료              |
| 시장            | 금융/공공 | 스타트업/클라우드 |
| 확장성          | 강함      | 강함              |
| 클라우드 친화성 | 보통      | 높음              |
| 커뮤니티        | 제한적    | 활발              |

---

## Oracle vs MySQL

| 항목        | Oracle     | MySQL       |
| ----------- | ---------- | ----------- |
| 대상        | Enterprise | Web Service |
| 비용        | 높음       | 낮음        |
| 기능        | 풍부       | 단순        |
| 금융권      | 매우 많음  | 적음        |
| 대용량 처리 | 강점       | 보통        |

---

## 실무 프로젝트 구조

### Spring

```txt
Controller
↓
Service
↓
Repository
↓
Oracle
```

### MyBatis

```txt
Mapper
↓
SQL
↓
Oracle
```

### JPA

```txt
Entity
↓
Repository
↓
Oracle
```

---

## 실무 패턴

| 패턴      | 설명          |
| --------- | ------------- |
| Sequence  | PK 생성       |
| Join      | 데이터 조회   |
| Index     | 성능 최적화   |
| Procedure | 배치 처리     |
| Partition | 대용량 데이터 |
| Scheduler | 정기 작업     |

---

## 실무에서 자주 보는 SQL

### Sequence

```sql
SELECT user_seq.NEXTVAL
FROM dual;
```

### Paging

```sql
SELECT *
FROM (
  SELECT
    ROW_NUMBER() OVER (
      ORDER BY created_at DESC
    ) rn,
    t.*
  FROM users t
)
WHERE rn BETWEEN 1 AND 10;
```

---

## 주의사항

### 1. SELECT \* 사용 지양

필요한 컬럼만 조회한다.

---

### 2. Index 남용 금지

조회는 빨라지지만 쓰기는 느려진다.

---

### 3. 실행 계획 확인

성능 문제 발생 시 가장 먼저 확인한다.

```txt
EXPLAIN PLAN
```

---

### 4. N+1 문제 주의

JPA 사용 시 자주 발생한다.

Fetch Join 또는 QueryDSL을 고려한다.

---

## 자주 하는 질문

### Q. Oracle을 아직 많이 사용하는가?

금융, 공공, 대기업에서는 여전히 매우 많다.

---

### Q. PostgreSQL로 이관하는 이유는?

라이선스 비용과 클라우드 환경 때문이다.

---

### Q. Oracle을 꼭 배워야 하는가?

금융권, SI, 공공 프로젝트를 목표로 한다면 필요하다.

---

## 관련 기술

- Spring
- JPA
- QueryDSL
- MyBatis
- JDBC

---

## 심화 주제

- RAC
- Data Guard
- Partition
- Execution Plan
- AWR
- Hint
