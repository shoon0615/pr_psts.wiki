애플리케이션을 컨테이너 단위로 실행하기 위한 플랫폼

---

## 주요 기능

- 환경 통일
- 컨테이너 실행
- 서비스 분리
- 네트워크 연결
- 데이터 영속성

---

## 핵심 개념

| 개념       | 설명               |
| ---------- | ------------------ |
| Image      | 실행 템플릿        |
| Container  | 실행 중인 인스턴스 |
| Volume     | 데이터 저장소      |
| Network    | 컨테이너 통신      |
| Dockerfile | 이미지 생성        |
| Compose    | 다중 컨테이너 관리 |
| Registry   | 이미지 저장소      |

---

## 이것만 기억하기

```txt id="pjlwm9"
Image = 설계도

Container = 실행 결과

Volume = 데이터

Compose = 여러 컨테이너 실행
```

---

## 실무에서 가장 많이 사용하는 기능

| 기능                | 언제 사용하는가  |
| ------------------- | ---------------- |
| Dockerfile          | 이미지 생성      |
| docker build        | 이미지 빌드      |
| docker run          | 컨테이너 실행    |
| docker ps           | 실행 확인        |
| docker logs         | 로그 확인        |
| docker exec         | 컨테이너 접속    |
| docker compose up   | 전체 서비스 실행 |
| docker compose down | 전체 서비스 종료 |
| Volume              | DB 데이터 유지   |
| Network             | 서비스 연결      |

---

## 기본 흐름

```txt id="bjlwm1"
Dockerfile
↓
Image
↓
Container
↓
Application
```

---

## Compose 흐름

```txt id="6jlwm3"
Frontend
↓
Backend
↓
PostgreSQL
↓
Redis
```

한 번에 실행

---

## Dockerfile 패턴

### Node

```dockerfile
FROM node:22

WORKDIR /app

COPY . .

RUN pnpm install

CMD ["pnpm", "dev"]
```

---

### Spring

```dockerfile
FROM eclipse-temurin:21

COPY app.jar app.jar

ENTRYPOINT ["java", "-jar", "app.jar"]
```

---

## Docker Compose 패턴

### PostgreSQL

```yaml
services:
  postgres:
    image: postgres:17
```

---

### Redis

```yaml
services:
  redis:
    image: redis:7
```

---

### Application

```yaml
services:
  frontend:
    build: .
```

---

## Volume 패턴

### 사용

```txt id="qjlwm2"
PostgreSQL

Redis

Elasticsearch
```

---

### 목적

```txt id="vjlwm4"
Container 삭제
↓
데이터 유지
```

---

## Network 패턴

### 컨테이너 통신

```txt id="jjlwm7"
frontend
↓
backend
↓
postgres
```

---

서비스 이름으로 접근

```txt id="cjlwm6"
postgres:5432
```

---

## 자주 사용하는 명령어

### 실행

```bash
docker compose up -d
```

---

### 종료

```bash
docker compose down
```

---

### 상태 확인

```bash
docker ps
```

---

### 로그 확인

```bash
docker logs container-name
```

---

### 컨테이너 접속

```bash
docker exec -it container-name bash
```

---

### 이미지 확인

```bash
docker images
```

---

## 주의사항

### Container와 Image 구분

❌

```txt id="sjlwm5"
Image = 실행중
```

---

⭕

```txt id="qjlwm5"
Image = 설계도

Container = 실행 결과
```

---

### DB 데이터는 Volume 사용

❌

```txt id="hjlwm1"
Container 삭제
↓
데이터 삭제
```

---

⭕

```txt id="xjlwm8"
Volume 사용
```

---

### localhost 사용 금지

컨테이너 내부에서는

❌

```txt id="mjlwm2"
localhost
```

---

⭕

```txt id="rjlwm4"
postgres

redis

backend
```

서비스명 사용

---

### 하나의 Container = 하나의 역할

❌

```txt id="njlwm7"
nginx

node

postgres

redis
```

전부 한 컨테이너

---

⭕

서비스 분리

---

## 실무 패턴

### Next.js

```txt id="kjlwm3"
Next.js
↓
Docker
↓
Container
```

---

### Full Stack

```txt id="vjlwm1"
Frontend

Backend

PostgreSQL

Redis
```

Compose 관리

---

### Local 개발환경

```txt id="wjlwm9"
Docker
↓
DevContainer
↓
VSCode
```

---

## 자주 하는 실수

| 실수                     | 해결          |
| ------------------------ | ------------- |
| localhost 사용           | 서비스명 사용 |
| Volume 미사용            | Volume 연결   |
| Image와 Container 혼동   | 개념 구분     |
| 모든 서비스 한 Container | 역할 분리     |

---

## 관련 기술

- Git
- DevContainer
- PostgreSQL
- Redis
- Kubernetes

---

## 심화 주제

| 기능              | 설명               |
| ----------------- | ------------------ |
| Multi Stage Build | 이미지 최적화      |
| Health Check      | 상태 확인          |
| Bind Mount        | 로컬 디렉토리 연결 |
| Registry          | 이미지 저장소      |
| Kubernetes        | 오케스트레이션     |
