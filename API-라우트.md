## API 라우트 구조

Next.js App Router의 Route Handlers를 사용합니다.

### 디렉토리 구조

```
src/app/api/
├── auth/              # 인증 API (NextAuth)
│   ├── [...nextauth]/ # NextAuth 핸들러
│   ├── signin/        # 로그인
│   └── logout/        # 로그아웃 콜백
├── user/              # 사용자 API
│   └── [id]/
├── role/              # 역할 API
│   └── [id]/
├── permission/        # 권한 API
│   └── [id]/
├── menu/              # 메뉴 API
│   └── [id]/
├── code/              # 코드 API
│   └── [id]/
├── code-group/        # 코드 그룹 API
│   └── [id]/
├── equipment/         # 설비 API
│   └── [id]/
├── dashboard/         # 대시보드 API
└── jobs/              # 작업 API (메시지 큐)
```

## API 라우트 작성 규칙

### 기본 구조

`withAuthGuard`를 사용하여 인증을 처리합니다. 수동으로 `auth()`를 호출할 필요가 없습니다.

```typescript
// src/app/api/equipment/route.ts
import { withAuthGuard } from "@/lib/auth/withAuthGuard";
import { ApiResponse } from "@/lib/api/apiResponse";
import { prisma } from "@/lib/prisma";

export const GET = withAuthGuard(async (req) => {
  const data = await prisma.equipment.findMany();
  return ApiResponse.success(data);
});

export const POST = withAuthGuard(async (req) => {
  const body = await req.json();
  const data = await prisma.equipment.create({ data: body });
  return ApiResponse.success(data, "설비가 생성되었습니다.");
});
```

### 권한이 필요한 라우트

`withPermissionGuard`를 사용하면 인증 + 권한 확인을 동시에 처리합니다.

```typescript
// src/app/api/user/route.ts
import { withPermissionGuard } from "@/lib/auth/withPermissionGuard";
import { ApiResponse } from "@/lib/api/apiResponse";
import { prisma } from "@/lib/prisma";

export const GET = withPermissionGuard("user.read", async (req) => {
  const users = await prisma.user.findMany({
    include: { role: true },
  });
  return ApiResponse.success(users);
});

export const POST = withPermissionGuard("user.create", async (req) => {
  const body = await req.json();
  const user = await prisma.user.create({ data: body });
  return ApiResponse.success(user, "사용자가 등록되었습니다.");
});
```

### 동적 라우트

Next.js 15에서 `params`는 `Promise`이므로 `await`가 필요합니다.

```typescript
// src/app/api/user/[id]/route.ts
import { withPermissionGuard } from "@/lib/auth/withPermissionGuard";
import { ApiResponse } from "@/lib/api/apiResponse";
import { prisma } from "@/lib/prisma";

export const GET = withPermissionGuard("user.read", async (_req, { params }) => {
  const { id } = await params;

  const user = await prisma.user.findUnique({
    where: { id },
    include: { role: true },
  });

  if (!user) {
    return ApiResponse.error("사용자를 찾을 수 없습니다.", 404);
  }

  return ApiResponse.success(user);
});

export const PUT = withPermissionGuard("user.update", async (req, { params }) => {
  const { id } = await params;
  const body = await req.json();

  const user = await prisma.user.update({
    where: { id },
    data: body,
  });

  return ApiResponse.success(user, "사용자 정보가 수정되었습니다.");
});

export const DELETE = withPermissionGuard("user.delete", async (_req, { params }) => {
  const { id } = await params;

  await prisma.user.delete({ where: { id } });
  return ApiResponse.success("사용자가 삭제되었습니다.");
});
```

## 응답 형식

### ApiResponse 유틸리티

모든 API 응답은 `ApiResponse`를 사용하여 통일된 형식으로 반환합니다.

```typescript
import { ApiResponse } from "@/lib/api/apiResponse";

// 성공: { success: true, message: "...", data: T }
ApiResponse.success(data);
ApiResponse.success(data, "커스텀 메시지");

// 에러: { success: false, message: "...", data: null }
ApiResponse.error("에러 메시지", 400);
ApiResponse.error("에러 메시지", 404);
ApiResponse.error("서버 오류", 500);

// 인증 실패: { success: false, message: "인증되지 않은 요청입니다.", data: null }
ApiResponse.unauthorized();
```

## 인증 가드

### withAuthGuard

인증만 확인합니다. 미인증 시 자동으로 401 응답을 반환합니다.

```typescript
import { withAuthGuard } from "@/lib/auth/withAuthGuard";

export const GET = withAuthGuard(async (req) => {
  const userId = req.auth.user?.id;
  // ...
});
```

### withPermissionGuard

인증 + 특정 권한을 확인합니다. 권한이 없으면 403 응답을 반환합니다.

```typescript
import { withPermissionGuard } from "@/lib/auth/withPermissionGuard";

export const POST = withPermissionGuard("equipment.create", async (req) => {
  // "equipment.create" 권한이 있는 사용자만 접근
  // ...
});
```

> 가드는 내부적으로 에러 처리도 포함하므로, 별도의 try-catch가 필요하지 않습니다.

## 에러 처리

가드 외부에서 추가 에러 처리가 필요한 경우:

```typescript
export const POST = withPermissionGuard("user.create", async (req) => {
  const { email } = await req.json();

  const existing = await prisma.user.findUnique({ where: { email } });
  if (existing) {
    return ApiResponse.error("이미 존재하는 이메일입니다.", 400);
  }

  // ...
});
```

## 참고 자료

- [Next.js Route Handlers](https://nextjs.org/docs/app/building-your-application/routing/route-handlers)
