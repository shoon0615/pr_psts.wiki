개발 환경을 컨테이너로 관리하기 위한 VS Code 기능

---

## 주요 기능

- 개발 환경 통일
- Docker 기반 개발
- 팀 환경 공유
- 의존성 관리
- Onboarding 단순화

---

## 핵심 개념

| 개념              | 설명           |
| ----------------- | -------------- |
| Container         | 개발 환경      |
| Docker            | 실행 플랫폼    |
| Workspace         | 프로젝트 영역  |
| Feature           | 개발 도구 추가 |
| Volume            | 데이터 유지    |
| Mount             | 로컬 연결      |
| devcontainer.json | 환경 설정      |

---

## 이것만 기억하기

```txt id="zrv7pk"
코드는 로컬

개발 환경은 Container

팀원 모두 동일 환경
```

---

## 왜 사용하는가

### 기존 방식

```txt id="t2j49d"
Node 버전 다름

Java 버전 다름

OS 다름

설치 방법 다름
```

↓

환경 문제 발생

---

### DevContainer

```txt id="xvz0c9"
Docker
↓
동일한 개발 환경
```

---

## 실무에서 가장 많이 사용하는 기능

| 기능               | 언제 사용하는가 |
| ------------------ | --------------- |
| devcontainer.json  | 환경 설정       |
| docker-compose.yml | 다중 서비스     |
| Features           | Node, Java 설치 |
| Mount              | 프로젝트 연결   |
| postCreateCommand  | 초기 설정       |
| forwardPorts       | 포트 노출       |

---

## 기본 구조

```txt id="b1h07f"
.devcontainer
├─ devcontainer.json
└─ docker-compose.yml
```

---

## 동작 흐름

```txt id="pglkef"
VSCode
↓
DevContainer
↓
Docker
↓
Container
↓
개발
```

---

## devcontainer.json 패턴

### 기본

```json id="ifkqeo"
{
  "name": "project",
  "dockerComposeFile": ["docker-compose.yml"],
  "service": "app",
  "workspaceFolder": "/workspace"
}
```

---

### Feature

```json id="s1a9me"
{
  "features": {
    "ghcr.io/devcontainers/features/node:1": {}
  }
}
```

---

### 포트

```json id="jdb1pl"
{
  "forwardPorts": [3000, 5432]
}
```

---

### 초기 실행

```json id="zyb4v5"
{
  "postCreateCommand": "pnpm install"
}
```

---

## 실무 패턴

### Frontend

```txt id="kx98l0"
Node

pnpm

ESLint

Prettier
```

---

### Backend

```txt id="m6zj4x"
Java

Gradle

Spring Boot
```

---

### Full Stack

```txt id="a8v4m7"
Frontend

Backend

PostgreSQL

Redis
```

Docker Compose 관리

---

## 주의사항

### DevContainer ≠ Docker

❌

```txt id="kn8x4m"
DevContainer = Docker
```

---

⭕

```txt id="z9w0pq"
Docker
↓
DevContainer
↓
VSCode
```

---

### 로컬 설치 의존 금지

❌

```txt id="bgx7ur"
Node
Java
```

로컬 설치 금지

---

⭕

Container 내부 설치

---

### Mount 경로 주의

WSL

Docker

Windows

환경별 차이 존재

---

## 자주 하는 실수

| 실수                       | 해결              |
| -------------------------- | ----------------- |
| Docker와 DevContainer 혼동 | 역할 구분         |
| 로컬 환경 의존             | Container 사용    |
| postCreateCommand 누락     | 초기 설정 자동화  |
| 포트 누락                  | forwardPorts 설정 |

---

## 관련 기술

- Docker
- WSL2
- VS Code
- Git

---

## 심화 주제

| 기능            | 설명               |
| --------------- | ------------------ |
| Feature         | 개발 도구 추가     |
| Mount           | 로컬 연결          |
| Volume          | 데이터 유지        |
| Multi Container | 다중 서비스        |
| Codespaces      | 클라우드 개발 환경 |
