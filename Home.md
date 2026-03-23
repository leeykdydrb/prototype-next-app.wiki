# Prototype Next.js App 위키

`prototype-next-app`은 **Next.js 기반의 웹 애플리케이션 프레임워크**입니다.

이 프로젝트는 신입 개발자도 빠르게 개발 환경을 세팅하고, 프로젝트 구조를 이해할 수 있도록 설계되었습니다.

## 주요 특징

- 🔐 **Keycloak OIDC + NextAuth v5 인증 시스템** (JWT, SSO, 토큰 자동 갱신)
- 👥 **역할 기반 접근 제어 (RBAC)** (Role, Permission, Menu, Keycloak 동기화)
- 🎨 **shadcn/ui 기반 커스텀 컴포넌트 시스템**
- 🗄️ **Prisma ORM을 통한 타입 안전한 데이터베이스 접근**
- 🚀 **TanStack Query를 통한 효율적인 서버 상태 관리**
- 🐳 **Docker 기반 개발/배포 환경 통합**
- 📨 **메시지 큐 연동** (Kafka, RabbitMQ)

## 빠른 시작

```bash
# 개발 서버 시작
npm run dev

# 데이터베이스 시작
npm run db:start
```

자세한 내용은 [[시작하기|시작하기]] 섹션을 참조하세요.