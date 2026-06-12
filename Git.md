분산 버전 관리 시스템

---

## 주요 기능

- 버전 관리
- 브랜치 관리
- 협업
- 이력 추적
- 코드 복구

---

## 핵심 개념

| 개념       | 설명        |
| ---------- | ----------- |
| Repository | 저장소      |
| Commit     | 변경 이력   |
| Branch     | 작업 공간   |
| Merge      | 브랜치 병합 |
| Rebase     | 이력 정리   |
| Remote     | 원격 저장소 |
| Tag        | 버전 표시   |
| Stash      | 임시 저장   |

---

## 이것만 기억하기

```txt id="g1tdz8"
작업 = Branch

저장 = Commit

공유 = Push

동기화 = Pull

병합 = Merge
```

---

## 실무에서 가장 많이 사용하는 기능

| 기능     | 언제 사용하는가 |
| -------- | --------------- |
| clone    | 프로젝트 시작   |
| checkout | 브랜치 이동     |
| switch   | 브랜치 이동     |
| branch   | 브랜치 생성     |
| add      | 변경 파일 등록  |
| commit   | 작업 저장       |
| pull     | 최신 코드 반영  |
| push     | 원격 저장       |
| merge    | 기능 병합       |
| rebase   | 이력 정리       |
| stash    | 임시 저장       |

---

## 실무 브랜치 전략

### 단순 구조

```txt id="g6mjlwm"
main
└─ feature/*
```

개인 프로젝트

---

### 일반 구조

```txt id="18bxv4"
main
└─ develop
   ├─ feature/auth
   ├─ feature/user
   └─ feature/post
```

팀 프로젝트

---

## 기본 흐름

```txt id="xwk4ec"
main
↓
feature 생성
↓
개발
↓
commit
↓
push
↓
merge
```

---

## 자주 사용하는 명령어

### 브랜치 생성

```bash id="ec7y2m"
git switch -c feature/auth
```

---

### 상태 확인

```bash id="tcm4ma"
git status
```

---

### 커밋

```bash id="6lb74i"
git add .

git commit -m "feat: login"
```

---

### Push

```bash id="s0zl5s"
git push origin feature/auth
```

---

### 최신 반영

```bash id="t4vwrz"
git pull origin main
```

---

## Commit Convention

### feat

```txt id="fxkvg0"
새 기능
```

---

### fix

```txt id="3f2m5m"
버그 수정
```

---

### refactor

```txt id="b26otv"
리팩토링
```

---

### test

```txt id="zjqp0f"
테스트
```

---

### docs

```txt id="ffpq0m"
문서
```

---

### chore

```txt id="yjlwm7"
설정 변경
```

---

## 주의사항

### main에서 직접 작업 금지

❌

```txt id="9jyz8v"
main
↓
commit
```

---

⭕

```txt id="vyf5n8"
feature/*
↓
merge
```

---

### 의미 없는 Commit 금지

❌

```txt id="uz6wo0"
update

fix

test
```

---

⭕

```txt id="rsy0w0"
feat: add login form

fix: session validation bug
```

---

### force push 주의

❌

```bash id="5fjlwm"
git push -f
```

---

필요한 경우만 사용

---

### rebase 남용 금지

협업 시 이력 공유 여부 확인

---

## 실무 패턴

### 기능 개발

```txt id="hdp6bf"
feature 생성
↓
개발
↓
commit
↓
push
↓
PR
↓
merge
```

---

### 긴급 수정

```txt id="70rwrz"
main
↓
hotfix
↓
merge
```

---

### 작업 임시 저장

```bash id="v3vnh6"
git stash
```

---

```bash id="cmeq7p"
git stash pop
```

---

## 자주 하는 실수

| 실수               | 해결            |
| ------------------ | --------------- |
| main 직접 작업     | feature 사용    |
| add . 남발         | 변경 내용 확인  |
| force push 남발    | 주의 사용       |
| commit 메시지 부실 | convention 적용 |

---

## 관련 기술

- GitHub
- CI/CD
- Docker

---

## 심화 주제

| 기능        | 설명             |
| ----------- | ---------------- |
| rebase      | 이력 정리        |
| cherry-pick | 특정 Commit 적용 |
| tag         | 버전 관리        |
| submodule   | 저장소 포함      |
