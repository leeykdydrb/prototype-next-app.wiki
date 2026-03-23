## 브랜치 전략

### 주요 브랜치

- **main**: 프로덕션 배포 브랜치
- **dev**: 개발 통합 브랜치
- **feature/**: 기능 개발 브랜치
- **fix/**: 버그 수정 브랜치
- **hotfix/**: 긴급 수정 브랜치

### 브랜치 네이밍

```bash
feature/user-management
fix/login-error
hotfix/security-patch
```

## 커밋 메시지 규칙

### 형식

```
<type>: <subject>

<body>
```

### Type

- `feat`: 새로운 기능
- `fix`: 버그 수정
- `docs`: 문서 수정
- `style`: 코드 포맷팅
- `refactor`: 리팩토링
- `test`: 테스트 추가/수정
- `chore`: 빌드 설정 등

### 예시

```bash
feat: 사용자 관리 기능 추가

- 사용자 목록 조회
- 사용자 생성/수정/삭제
- 권한 관리 연동
```

## 워크플로우

### 1. 기능 개발

```bash
# 브랜치 생성
git checkout -b feature/new-feature

# 작업 및 커밋
git add .
git commit -m "feat: 새로운 기능 추가"

# 푸시
git push origin feature/new-feature
```

### 2. Pull Request

1. GitHub/GitLab에서 Pull Request 생성
2. 코드 리뷰 요청
3. 리뷰 승인 후 머지

### 3. 머지 후 정리

```bash
# 브랜치 삭제
git branch -d feature/new-feature
git push origin --delete feature/new-feature
```

## 참고 자료

- [Conventional Commits](https://www.conventionalcommits.org/)
- [Git Flow](https://nvie.com/posts/a-successful-git-branching-model/)