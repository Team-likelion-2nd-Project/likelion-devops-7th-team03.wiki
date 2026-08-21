# API 명세서

> ⚠️ **작성 상태 안내**
> - **인증(로그인/로그아웃/재발급)**: 실제 구현된 방식으로 작성됨 ✅
> - **그 외 엔드포인트(링크/통계)**: 아직 구현 중이라 Notion 초안을 그대로 옮김. 구현되는 대로 실제 방식으로 교체 예정 🔄

---

## 1. 인증 (구현 완료 — 실제 구현 기준)

### 1-1. 로그인

**Method**: `POST`
**URI**: `/api/auth/kakao/login`
**액세스 토큰**: 불필요

**Request Body**
```json
{
  "code": "카카오_인가코드_xxxx"
}
```

| key | 설명 | 타입 | 필수 | Nullable |
| --- | --- | --- | --- | --- |
| code | 카카오 인가 서버가 발급한 인가코드 | String | O | X |

> 클라이언트가 카카오 액세스 토큰을 직접 다루지 않고, 인가코드만 전달한다. 실제 카카오 액세스 토큰 교환은 서버(`KakaoOAuthClient`)에서 처리한다.

**Response — 200 OK**
```json
{
  "code": 200,
  "data": {
    "accessToken": "eyJhbGciOi...",
    "refreshToken": "base64url-encoded-random-string",
    "userId": "user-uuid",
    "nickname": "홍길동",
    "isNewUser": false
  },
  "message": "로그인에 성공했습니다."
}
```

**Response — 401 Unauthorized** (인가코드/카카오 토큰 검증 실패)
```json
{
  "code": 401,
  "error": { "type": "INVALID_KAKAO_TOKEN", "message": "유효하지 않은 카카오 인증 토큰입니다.", "details": {} },
  "timestamp": "2026-08-10T15:20:00Z"
}
```

**Response — 400 Bad Request** (인가코드 만료/재사용 등 카카오 API 호출 실패)
```json
{
  "code": 400,
  "error": { "type": "KAKAO_AUTH_FAILED", "message": "카카오 인증 처리에 실패했습니다.", "details": {} },
  "timestamp": "2026-08-10T15:20:00Z"
}
```

### 1-2. 토큰 재발급

**Method**: `POST`
**URI**: `/api/auth/reissue`
**액세스 토큰**: 불필요 (refresh token 자체가 인증 수단)

**Request Body**
```json
{ "refreshToken": "base64url-encoded-random-string" }
```

**Response — 200 OK**
```json
{
  "code": 200,
  "data": {
    "accessToken": "eyJhbGciOi...(new)",
    "refreshToken": "base64url-encoded-random-string(new, rotated)"
  },
  "message": "토큰이 재발급되었습니다."
}
```

**Response — 401 Unauthorized** (무효화되었거나 만료된 refresh token)
```json
{
  "code": 401,
  "error": { "type": "INVALID_REFRESH_TOKEN", "message": "유효하지 않거나 만료된 토큰입니다.", "details": {} },
  "timestamp": "2026-08-10T15:20:00Z"
}
```

### 1-3. 로그아웃

**Method**: `POST`
**URI**: `/api/auth/logout`
**액세스 토큰**: 필요 (`Authorization: Bearer {access-token}`)

**Response — 200 OK**
```json
{ "code": 200, "data": null, "message": "로그아웃되었습니다." }
```

> 로그아웃 시 서버에 저장된 refresh token(해시)이 삭제된다. 이후 해당 refresh token으로 `/api/auth/reissue`를 호출하면 401. access token(JWT) 자체는 stateless라 로그아웃 이후에도 자연 만료(30분) 전까지는 유효함 — 상세는 [[기능별 구현 문서]] 참고.

### 1-4. 인증 관련 공통 에러

| 상황 | HTTP Status | type |
| --- | --- | --- |
| 토큰 없음 | 401 | `MISSING_TOKEN` |
| access token 유효하지 않음/만료 | 401 | `INVALID_TOKEN` |
| refresh token 유효하지 않음/만료 | 401 | `INVALID_REFRESH_TOKEN` |
| 인가코드/카카오 토큰 검증 실패 | 401 | `INVALID_KAKAO_TOKEN` |
| 카카오 API 호출 자체 실패 | 400 | `KAKAO_AUTH_FAILED` |

### 1-5. 내 정보 조회 (미구현 — Notion 초안)

**Method**: (명시 안 됨) · **URI**: `/api/v1/users/me` · **액세스 토큰**: 필수

```json
{
  "code": 200,
  "data": { "userId": "user-123", "nickname": "홍길동", "totalLinks": 12, "createdAt": "2026-01-15T10:00:00Z" },
  "message": "사용자 정보 조회 성공"
}
```

---

## 2. 링크 관리 (구현 중 — Notion 초안)

### 2-1. 새 링크 생성

**Method**: `POST` · **URI**: `/api/v1/links` · **액세스 토큰**: 필수

Request
```json
{
  "originalUrl": "https://example.com/very/long/path?query=1",
  "expiresAt": "2026-12-31T23:59:59Z",
  "name": "my-blog"
}
```

Response
```json
{
  "code": 200,
  "urlId": "url_01H...",
  "shortCode": "my-link",
  "shortUrl": "https://s.short.ly/my-linkABCDEFG",
  "originalUrl": "https://example.com/very/long/path?query=1",
  "ownerId": "usr_01H...",
  "createdAt": "2026-07-28T10:00:00Z",
  "expiresAt": "2026-12-31T23:59:59Z",
  "status": "ACTIVE"
}
```
> 단축 URL은 랜덤 Base62로 생성, 중복 검사는 하지 않음(초안 기준 — 실제 구현 시 재검토 필요).

### 2-2. 내 링크 목록 조회

**Method**: `GET` · **URI**: `/api/v1/links` · **액세스 토큰**: 필수

```json
{
  "code": 200,
  "data": {
    "links": [
      {
        "linkId": "550e8400-e29b-41d4-a716-446655440001",
        "shortUrl": "https://short.ly/my-link",
        "originalUrl": "https://example.com/very/long/path",
        "status": "ACTIVE",
        "totalClicks": 342,
        "createdAt": "2026-07-28T15:30:00Z"
      }
    ],
    "pagination": { "page": 0, "size": 20, "totalElements": 12, "totalPages": 1 }
  },
  "message": "링크 목록 조회 성공"
}
```

### 2-3. 링크 수정

**Method**: `PATCH` · **URI**: `/api/v1/links/{linkId}` · **액세스 토큰**: 필수

Request
```json
{ "originalUrl": "https://example.com/updated-path", "expiresAt": "2027-01-01T00:00:00Z" }
```

Response — 403 Forbidden (소유자 불일치)
```json
{
  "code": 403,
  "error": { "type": "NOT_LINK_OWNER", "message": "본인이 생성한 링크만 수정할 수 있습니다.", "details": { "linkId": "550e8400-e29b-41d4-a716-446655440001" } },
  "timestamp": "2026-07-28T16:00:00Z"
}
```

### 2-4. 링크 영구 삭제

**Method**: `DELETE` · **URI**: `/api/v1/links/{linkId}` · **액세스 토큰**: 필수

동일한 `NOT_LINK_OWNER` 403 에러 패턴 적용.

### 2-5. URL 리다이렉트

**Method**: `GET` · **URI**: `/{shortUrl}` · **액세스 토큰**: 불필요

```
HTTP/1.1 302 Found
Location: https://example.com/target-url
```
링크 조회 실패 시 에러 페이지로 리다이렉트 (`/error/invalid-link`).

---

## 3. 통계
 
### 3-1. 기간별 클릭/방문자 수
Method: `GET` · URI: `/api/links/{linkId}/stats/daily` · 액세스 토큰: 필요
 
| key | 설명 | 타입 | 필수 | Nullable |
|---|---|---|---|---|
| linkId | 조회할 링크 ID (path variable) | String | O | X |
| from | 조회 시작일 | Date (YYYY-MM-DD) | O | X |
| to | 조회 종료일 | Date (YYYY-MM-DD) | O | X |
 
Response — 200 OK
```json
{
  "daily": [
    { "date": "2026-07-01", "clickCount": 120, "visitorCount": 98 }
  ],
  "summary": {
    "totalClicks": 3420,
    "sumOfDailyVisitors": 2810,
    "avgDailyClicks": 122.1,
    "peakClicks": 340,
    "activeDays": 28
  }
}
```
 
---
 
### 3-2. 링크별 클릭/방문자 수 비교
Method: `GET` · URI: `/api/links/stats/compare` · 액세스 토큰: 필요
 
| key | 설명 | 타입 | 필수 | Nullable |
|---|---|---|---|---|
| linkIds | 비교할 링크 ID 목록 | List\<String\> | O | X |
| from | 조회 시작일 | Date (YYYY-MM-DD) | O | X |
| to | 조회 종료일 | Date (YYYY-MM-DD) | O | X |
 
Response — 200 OK
```json
[
  {
    "linkId": "550e8400-...440001",
    "slug": "my-link",
    "title": "블로그",
    "totalClicks": 3420,
    "sumOfDailyVisitors": 2810,
    "peakDailyClicks": 340
  }
]
```
 
---
 
### 3-3. 유입 경로 분석
Method: `GET` · URI: `/api/links/{linkId}/stats/referrers` · 액세스 토큰: 필요
 
| key | 설명 | 타입 | 필수 | Nullable |
|---|---|---|---|---|
| linkId | 조회할 링크 ID (path variable) | String | O | X |
| from | 조회 시작일 | Date (YYYY-MM-DD) | O | X |
| to | 조회 종료일 | Date (YYYY-MM-DD) | O | X |
 
Response — 200 OK
```json
[
  { "referrerCategory": "INSTAGRAM", "clickCount": 1200, "percentage": 35.1 }
]
```
 
---
 
### 3-4. 일별 증감률 조회
Method: `GET` · URI: `/api/links/{linkId}/stats/daily-change` · 액세스 토큰: 필요
 
| key | 설명 | 타입 | 필수 | Nullable |
|---|---|---|---|---|
| linkId | 조회할 링크 ID (path variable) | String | O | X |
| baseDate | 기준일 (미지정 시 어제(KST)) | Date (YYYY-MM-DD) | X | O |
 
기준: base(baseDate, 기본값 어제) vs previous(그 전날) — 오늘 값은 배치 전이라 미확정이므로 비교에서 제외.
 
Response — 200 OK
```json
{
  "linkId": "550e8400-e29b-41d4-a716-446655440001",
  "baseDate": "2026-07-28",
  "clicks": { "base": 145, "previous": 120, "changeRate": 20.8 },
  "visitors": { "base": 110, "previous": 98, "changeRate": 12.2 }
}
```
 
---
 
### 3-5. 기타 분포 조회 (디바이스 · 지역)
Method: `GET` · URI: `/api/links/{linkId}/stats/breakdown` · 액세스 토큰: 필요
 
| key | 설명 | 타입 | 필수 | Nullable |
|---|---|---|---|---|
| linkId | 조회할 링크 ID (path variable) | String | O | X |
| type | `DEVICE` 또는 `REGION` | String | O | X |
| from | 조회 시작일 | Date (YYYY-MM-DD) | O | X |
| to | 조회 종료일 | Date (YYYY-MM-DD) | O | X |
 
유입경로(REFERRER)는 3-3 API를 따로 씀. 이 API는 DEVICE/REGION 전용.
 
Response — 200 OK
```json
{
  "linkId": "550e8400-e29b-41d4-a716-446655440001",
  "dimensionType": "DEVICE",
  "breakdown": [
    { "value": "MOBILE", "clickCount": 1200, "percentage": 62.5 },
    { "value": "DESKTOP", "clickCount": 720, "percentage": 37.5 }
  ]
}
```
 
---
 
### 3-6. 실시간 통계 조회
Method: `GET` · URI: `/api/links/{linkId}/stats/realtime` · 액세스 토큰: 필요
 
| key | 설명 | 타입 | 필수 | Nullable |
|---|---|---|---|---|
| linkId | 조회할 링크 ID (path variable) | String | O | X |
 
오늘(KST) 잠정 클릭·UV를 Redis에서 즉시 조회한다. UV는 HyperLogLog 근사치이며, 배치가 도는 익일 이전까지는 `link_daily_stats`(3-1)의 확정치와 별개의 잠정값이다.
 
Response — 200 OK
```json
{
  "linkId": "550e8400-e29b-41d4-a716-446655440001",
  "realtimeClickCount": 6,
  "realtimeUniqueVisitorCount": 2
}
```
