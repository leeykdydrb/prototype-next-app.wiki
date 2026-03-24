API 엔드포인트 및 규칙에 대한 문서입니다.

## API 구조

API는 Next.js App Router의 Route Handlers를 사용합니다.

## 데이터 흐름
```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant TQ as TanStack Query<br/>(useApiQuery /<br/>useApiMutation)
    participant AC as apiClient<br/>(fetch)
    participant API as API Route<br/>(withPermissionGuard)
    participant Prisma
    participant DB as Database

    User->>Browser: 사용자 액션

    %% ── GET 요청 (조회) ──
    Browser->>TQ: useApiQuery(queryKey, url, params)
    TQ->>AC: apiClient(url)
    AC->>API: GET /api/resource (with session cookie)

    API->>API: auth() 세션 검증 + 권한 확인
    API->>Prisma: 비즈니스 쿼리 실행
    Prisma->>DB: SQL 실행
    DB-->>Prisma: 결과
    Prisma-->>API: 데이터

    API-->>AC: { success: true, message: "...", data: [...] }
    AC->>AC: result.data 추출
    AC-->>TQ: data (배열/객체)
    TQ-->>Browser: { data, isLoading, error }
    Browser-->>User: UI 렌더링

    %% ── POST/PUT/DELETE 요청 (변경) ──
    User->>Browser: 생성/수정/삭제 액션
    Browser->>TQ: useApiMutation(url, method).mutate(variables)
    TQ->>AC: apiClient(url, { method, body })
    AC->>API: POST /api/resource (JSON body)

    API->>API: auth() 세션 검증 + 권한 확인
    API->>Prisma: create / update / delete
    Prisma->>DB: INSERT / UPDATE / DELETE
    DB-->>Prisma: 결과
    Prisma-->>API: 데이터

    API-->>AC: { success: true, message: "성공", data: {...} }
    AC-->>TQ: data
    TQ-->>Browser: 성공 처리
    Browser-->>User: UI 업데이트

    %% ── 에러 발생 시 ──
    Note over AC: !res.ok || !result.success<br/>→ throw ApiError(message, status)

    alt 401 Unauthorized
        Note over Browser: toast.error → signOut()
    else 기타 에러 (400/403/500)
        Note over Browser: showError(message)
    end
```

### API 라우트 위치

```
src/app/api/
├── auth/          # 인증 API (NextAuth)
│   ├── [...nextauth]/  # NextAuth 핸들러
│   ├── signin/         # 로그인
│   └── logout/         # 로그아웃 콜백
├── user/          # 사용자 API
├── role/          # 역할 API
├── permission/    # 권한 API
├── menu/          # 메뉴 API
├── code/          # 코드 API
├── code-group/    # 코드 그룹 API
├── equipment/     # 설비 API
├── dashboard/     # 대시보드 API
└── jobs/          # 작업 API (메시지 큐)
```

## API 규칙

### HTTP 메서드

- **GET**: 데이터 조회
- **POST**: 데이터 생성
- **PUT**: 데이터 전체 업데이트
- **DELETE**: 데이터 삭제

### 응답 형식

모든 API는 `ApiResponse` 유틸리티를 사용하여 통일된 응답 구조를 반환합니다.

```typescript
// 성공 응답
{
  "success": true,
  "message": "요청이 성공적으로 처리되었습니다.",
  "data": { ... }
}

// 에러 응답
{
  "success": false,
  "message": "에러 메시지",
  "data": null
}
```

#### ApiResponse 유틸리티

```typescript
import { ApiResponse } from "@/lib/api/apiResponse";

ApiResponse.success(data);                    // 200, 성공
ApiResponse.success(data, "커스텀 메시지");    // 200, 커스텀 메시지
ApiResponse.error("에러 메시지", 400);         // 400, 에러
ApiResponse.unauthorized();                    // 401, 인증 실패
```

### 인증 및 권한

보호된 API는 `withAuthGuard` 또는 `withPermissionGuard`를 사용합니다.

```typescript
import { withAuthGuard } from "@/lib/auth/withAuthGuard";

export const GET = withAuthGuard(async (req) => {
  // req.auth.user로 인증된 사용자 정보 접근
  return ApiResponse.success(data);
});
```

```typescript
import { withPermissionGuard } from "@/lib/auth/withPermissionGuard";

export const GET = withPermissionGuard("user.read", async (req) => {
  // 인증 + "user.read" 권한이 있는 사용자만 접근
  return ApiResponse.success(data);
});
```

> 권한 이름은 `{리소스}.{동작}` 형식을 사용합니다 (예: `user.read`, `equipment.create`).

## 주요 API 엔드포인트

### 인증

| 메서드 | 경로 | 설명 |
|--------|------|------|
| GET, POST | `/api/auth/[...nextauth]` | NextAuth 핸들러 |
| - | `/api/auth/signin/[provider]` | Provider 로그인 |
| - | `/api/auth/logout/callback` | 로그아웃 콜백 |

### 사용자 관리

| 메서드 | 경로 | 권한 | 설명 |
|--------|------|------|------|
| GET | `/api/user` | `user.read` | 사용자 목록 조회 |
| POST | `/api/user` | `user.create` | 사용자 생성 |
| GET | `/api/user/[id]` | `user.read` | 사용자 상세 조회 |
| PUT | `/api/user/[id]` | `user.update` | 사용자 수정 |
| DELETE | `/api/user/[id]` | `user.delete` | 사용자 삭제 |

### 역할 관리

| 메서드 | 경로 | 권한 | 설명 |
|--------|------|------|------|
| GET | `/api/role` | `role.read` | 역할 목록 |
| POST | `/api/role` | `role.create` | 역할 생성 |
| GET | `/api/role/[id]` | `role.read` | 역할 상세 |
| PUT | `/api/role/[id]` | `role.update` | 역할 수정 |
| DELETE | `/api/role/[id]` | `role.delete` | 역할 삭제 |

### 권한 관리

| 메서드 | 경로 | 권한 | 설명 |
|--------|------|------|------|
| GET | `/api/permission` | `permission.read` | 권한 목록 |
| POST | `/api/permission` | `permission.create` | 권한 생성 |
| PUT | `/api/permission/[id]` | `permission.update` | 권한 수정 |
| DELETE | `/api/permission/[id]` | `permission.delete` | 권한 삭제 |

### 메뉴 관리

| 메서드 | 경로 | 권한 | 설명 |
|--------|------|------|------|
| GET | `/api/menu` | `menu.read` | 메뉴 목록 |
| POST | `/api/menu` | `menu.create` | 메뉴 생성 |
| PUT | `/api/menu/[id]` | `menu.update` | 메뉴 수정 |
| DELETE | `/api/menu/[id]` | `menu.delete` | 메뉴 삭제 |

### 코드 관리

| 메서드 | 경로 | 권한 | 설명 |
|--------|------|------|------|
| GET | `/api/code` | `code.read` | 코드 목록 |
| POST | `/api/code` | `code.create` | 코드 생성 |
| PUT | `/api/code/[id]` | `code.update` | 코드 수정 |
| DELETE | `/api/code/[id]` | `code.delete` | 코드 삭제 |
| GET | `/api/code-group` | `code.read` | 코드 그룹 목록 |
| POST | `/api/code-group` | `code.create` | 코드 그룹 생성 |
| PUT | `/api/code-group/[id]` | `code.update` | 코드 그룹 수정 |
| DELETE | `/api/code-group/[id]` | `code.delete` | 코드 그룹 삭제 |

### 설비 관리

| 메서드 | 경로 | 권한 | 설명 |
|--------|------|------|------|
| GET | `/api/equipment` | `equipment.read` | 설비 목록 |
| POST | `/api/equipment` | `equipment.create` | 설비 생성 |
| GET | `/api/equipment/[id]` | `equipment.read` | 설비 상세 |
| PUT | `/api/equipment/[id]` | `equipment.update` | 설비 수정 |
| DELETE | `/api/equipment/[id]` | `equipment.delete` | 설비 삭제 |

### 기타

| 메서드 | 경로 | 설명 |
|--------|------|------|
| GET | `/api/dashboard` | 대시보드 데이터 조회 |
| GET | `/api/jobs` | 작업 목록 조회 |
| POST | `/api/jobs` | 작업 생성 (메시지 큐 발행) |

## 클라이언트 API 호출

클라이언트에서는 `apiClient` 함수를 사용하여 API를 호출합니다.

```typescript
import { apiClient } from "@/lib/api/apiClient";

// apiClient는 응답에서 data를 자동으로 추출합니다
const users = await apiClient<UserData[]>("/api/user");
```

- 응답의 `success`가 `false`이면 `ApiError`를 throw
- 401 응답 시 자동으로 로그아웃 처리 (QueryCache에서 처리)

## 참고 자료

- [Next.js Route Handlers](https://nextjs.org/docs/app/building-your-application/routing/route-handlers)
- [Auth.js (NextAuth v5)](https://authjs.dev/)