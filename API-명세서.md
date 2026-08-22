# 📖 API 명세서

## 📑 목차
1. [공통 규칙](#1-공통-규칙)
2. [사용자 관리](#2-사용자-관리)
3. [링크 관리](#3-링크-관리)
4. [링크 리다이렉트](#4-링크-리다이렉트)
5. [통계 조회](#5-통계-조회)

---

## 1. 공통 규칙

### 1.1 개요
* **Base URL:** `https://{domain}/api`
* **Content-Type:** `application/json`
* **인증(Auth):** `Authorization: Bearer {Access_Token}` (인증 필요 API에 한함)

### 1.2 공통 성공 응답 형식

모든 성공 응답은 아래 JSON 구조를 따릅니다.

```json
{
  "code": 200,
  "data": {},
  "message": "요청이 성공했습니다."
}

```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `code` | Integer | O | HTTP 상태 코드와 동일한 성공 코드 |
| `data` | Object / Array / null | O | API별 응답 데이터 |
| `message` | String | O | 성공 결과 메시지 |

### 1.3 공통 오류 응답 형식

모든 오류 발생 시 아래 JSON 구조를 반환합니다.

```json
{
  "code": 400,
  "error": {
    "type": "INVALID_REQUEST",
    "message": "요청 값을 확인해주세요.",
    "details": {}
  }
}

```

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `code` | Integer | O | HTTP 상태 코드와 동일한 오류 코드 |
| `error.type` | String | O | 오류 식별 코드 |
| `error.message` | String | O | 사용자에게 표시할 오류 메시지 |
| `error.details` | Object | O | 오류 원인에 대한 추가 정보 (없을 경우 빈 객체 `{}`) |

### 1.4 전체 오류 코드
| 카테고리 | HTTP | `error.type` | 설명 |
|:---:|:---:|---|---|
| 🌐 **공통** | `400` | `INVALID_REQUEST` | 필수 파라미터 누락, 타입/포맷/길이 오류, 날짜 포맷 오류 등 |
| | `500` | `INTERNAL_SERVER_ERROR` | 서버 내부 오류 |
| 🔐 **인증** | `400` | `KAKAO_AUTH_FAILED` | 카카오 API 통신 실패 (인가코드 만료 및 재사용 등) |
| | `401` | `MISSING_TOKEN` | 요청 헤더에 Access Token 누락 |
| | `401` | `INVALID_TOKEN` | Access Token 만료 및 유효성 검증 실패 |
| | `401` | `INVALID_REFRESH_TOKEN`| Refresh Token 만료 및 이미 무효화된 토큰 |
| | `401` | `INVALID_KAKAO_TOKEN` | 전달된 카카오 인가코드 또는 카카오 토큰 검증 실패 |
| 🔗 **링크·통계**| `400` | `INVALID_EXPIRATION` | 만료일 규칙 위반 (과거 시각 지정, 정책상 최대 기간 초과 등) |
| | `400` | `LINK_LIMIT_EXCEEDED`| 사용자당 생성 가능한 최대 링크 개수(기본 100개) 초과 |
| | `403` | `NOT_LINK_OWNER` | 본인이 생성하지 않은 링크에 대한 접근/수정/삭제/통계 조회 시도 |
| | `404` | `LINK_NOT_FOUND` | 요청한 링크가 존재하지 않거나 이미 삭제(Soft Delete)된 상태 |

## 2. 사용자 인증 및 관리

### 2-1. 로그인
* **설명:** 카카오 인가코드를 이용한 로그인 및 자체 토큰 발급
* **Signature:** `POST` /auth/kakao/login
* **Auth:** `None`

#### Request

* **Body**
```json
{
  "code": "카카오_인가코드_xxxx"
}

```

| 필드 | 타입 | 필수 | 검증 규칙 및 설명 |
| --- | --- | --- | --- |
| `code` | String | O | 카카오 인가 서버가 발급한 인가코드 |

#### Response (200 OK)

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

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `data.accessToken` | String | API 인증용 Access Token (JWT) |
| `data.refreshToken` | String | 토큰 재발급용 Refresh Token |
| `data.userId` | String(UUID) | 내부 사용자 식별자 |
| `data.nickname` | String | 사용자 닉네임 |
| `data.isNewUser` | Boolean | 신규 가입(최초 로그인) 여부 |

#### Errors

| HTTP Status | `error.type` | 발생 조건 |
| --- | --- | --- |
| `400` | `KAKAO_AUTH_FAILED` | 인가코드 만료/재사용 등 카카오 API 호출 실패 |
| `401` | `INVALID_KAKAO_TOKEN` | 인가코드 또는 카카오 토큰 검증 실패 |

#### 💡 비즈니스 로직 참고

* 클라이언트는 카카오 액세스 토큰을 직접 다루지 않으며, 서버(`KakaoOAuthClient`)가 전달받은 인가코드로 카카오와 통신하여 처리합니다.

---

### 2-2. 토큰 재발급
* **설명:** Refresh Token을 이용한 Access Token 재발급
* **Signature:** `POST` /auth/reissue
* **Auth:** `None` (Refresh Token 자체가 인증 수단)

#### Request

* **Body**

```json
{
  "refreshToken": "base64url-encoded-random-string"
}

```

#### Response (200 OK)

```json
{
  "code": 200,
  "data": {
    "accessToken": "eyJhbGciOi...(new)",
    "refreshToken": "base64url-encoded-random-string(new)"
  },
  "message": "토큰이 재발급되었습니다."
}

```

#### Errors

| HTTP Status | `error.type` | 발생 조건 |
| --- | --- | --- |
| `401` | `INVALID_REFRESH_TOKEN` | 무효화되었거나 만료된 Refresh Token |

---

### 2-3. 로그아웃

* **설명:** 사용자 로그아웃 처리
* **Signature:** `POST` /auth/logout
* **Auth:** `Required`

#### Request

* **Body:** 없음

#### Response (200 OK)

```json
{
  "code": 200,
  "data": null,
  "message": "로그아웃되었습니다."
}

```

#### 💡 비즈니스 로직 참고

* 로그아웃 시 서버에 저장된 Refresh Token 해시가 삭제됩니다.
* Access Token(JWT)은 Stateless 특성상 로그아웃 후에도 자연 만료(기본 30분) 전까지는 유효할 수 있습니다.

---

### 2-4. 내 정보 조회

* **설명:** 내 정보 조회
* **Signature:** `GET` /users/me
* **Auth:** `Required`

#### Request

* **Body:** 없음

#### Response (200 OK)

```json
{
  "code": 200,
  "data": {
    "userId": "user-123",
    "nickname": "홍길동",
    "totalLinks": 12,
    "createdAt": "2026-01-15T10:00:00Z"
  },
  "message": "사용자 정보 조회 성공"
}

```

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `data.userId` | String | 사용자 고유 식별자 |
| `data.nickname` | String | 카카오 프로필 기반 닉네임 |
| `data.totalLinks` | Integer | 사용자가 생성한 활성 링크 개수 |
| `data.createdAt` | DateTime | 최초 가입 시각 (UTC) |


---

## 3. 링크 관리

### 3-1. 단축 링크 생성
* **설명:** 인증된 사용자가 새 단축 링크를 생성한다.
* **Signature:** `POST` /links
* **Auth:** `Required`

#### Request

* **Body**
```json
{
  "originalUrl": "[https://example.com/very/long/path?query=1](https://example.com/very/long/path?query=1)",
  "expiresAt": "2027-08-10T00:00:00Z",
}

```

| 필드 | 타입 | 필수 | 검증 규칙 및 설명                                                 |
| --- | --- | --- |------------------------------------------------------------|
| `originalUrl` | String | O | 절대 HTTP/HTTPS URL, 최대 2048자                                |
| `expiresAt` | DateTime | O | UTC ISO-8601 형식(`Z`). 현재보다 미래 시점이어야 하며 정책상 최대 기간(기본 3년) 이내 |
| `title` | String | X | 링크 표시용 제목, 최대 100자                                         |

#### Response (200 OK)

```json
{
  "code": 200,
  "data": {
    "linkId": "550e8400-e29b-41d4-a716-446655440001",
    "title": "my-blog",
    "shortUrl": "[https://s.short.ly/Ab3dE9f](https://s.short.ly/Ab3dE9f)",
    "originalUrl": "[https://example.com/very/long/path?query=1](https://example.com/very/long/path?query=1)",
    "createdAt": "2026-08-10T12:00:00Z",
    "expiresAt": "2027-08-10T00:00:00Z"
  },
  "message": "링크가 생성되었습니다."
}

```

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `data.linkId` | String(UUID) | 외부 노출용 링크 식별자 |
| `data.title` | String / null | 표시용 제목 |
| `data.shortUrl` | String | 생성된 단축 URL |
| `data.originalUrl` | String | 저장된 원본 URL |
| `data.createdAt` | DateTime | 생성 시각 (UTC) |
| `data.expiresAt` | DateTime | 만료 시각 (UTC) |

#### Errors

| HTTP Status | `error.type` | 발생 조건 |
| --- | --- | --- |
| `400` | `INVALID_REQUEST` | URL 누락, URL 형식 오류, title 길이 초과 |
| `400` | `INVALID_EXPIRATION` | expiresAt 누락, 과거/현재 시각, 정책 최대 기간(3년) 초과 |
| `400` | `LINK_LIMIT_EXCEEDED` | 사용자당 최대 링크 수(기본 100개) 초과 |
| `401` | `UNAUTHORIZED` | 토큰 누락, 만료, 위조, 형식 오류 |

#### 💡 비즈니스 로직 참고

* **링크 제한 개수:** 사용자당 최대 100개 (soft-delete된 링크는 카운트 제외, 만료된 링크는 포함)
* **최대 만료 기간:** 3년
* **Slug 생성:** 랜덤 Base62 7자리 (기존 slug와 충돌 시 자동 재시도)


### 3-2. 링크 목록 조회
* **설명:** 인증된 사용자가 본인의 링크 목록을 페이지 단위로 조회한다.
* **Signature:** `GET` /links
* **Auth:** `Required`

#### Request

* **Query Params**

| 이름 | 타입 | 필수 | 기본값 | 검증 규칙 및 설명 |
|---|---|:---:|:---:|---|
| `page` | Integer | X | `0` | 조회할 페이지 번호 (0 이상) |
| `size` | Integer | X | `20` | 페이지당 링크 수 (1 이상 100 이하) |

* **Body:** 없음

#### Response (200 OK)

```json
{
  "code": 200,
  "data": {
    "links": [
      {
        "linkId": "550e8400-e29b-41d4-a716-446655440001",
        "title": "my-blog",
        "shortUrl": "[https://s.short.ly/Ab3dE9f](https://s.short.ly/Ab3dE9f)",
        "originalUrl": "[https://example.com/very/long/path?query=1](https://example.com/very/long/path?query=1)",
        "createdAt": "2026-08-10T12:00:00Z",
        "expiresAt": "2027-08-10T00:00:00Z"
      }
    ],
    "pagination": {
      "page": 0,
      "size": 20,
      "totalElements": 12,
      "totalPages": 1
    }
  },
  "message": "링크 목록 조회 성공"
}
```
* **`data.links` 필드 상세**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `linkId` | String(UUID) | 외부 노출용 링크 식별자 |
| `title` | String / null | 표시용 제목 |
| `shortUrl` | String | 단축 URL |
| `originalUrl` | String | 원본 URL |
| `createdAt` | DateTime | 생성 시각 (UTC) |
| `expiresAt` | DateTime | 만료 시각 (UTC) |

* **`data.pagination` 필드 상세**

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `page` | Integer | 현재 페이지 번호 |
| `size` | Integer | 요청한 페이지 크기 |
| `totalElements` | Integer | 전체 링크 개수 |
| `totalPages` | Integer | 전체 페이지 수 |

> **참고:** 조회 결과가 없어도 `200 OK`와 빈 배열(`[]`)을 반환합니다.
> ```json
> {
>   "code": 200,
>   "data": { "links": [], "pagination": { "page": 0, "size": 20, "totalElements": 0, "totalPages": 0 } },
>   "message": "링크 목록 조회 성공"
> }
> 
> ```

#### Errors

| HTTP Status | `error.type` | 발생 조건 |
| --- | --- | --- |
| `400` | `INVALID_REQUEST` | `page`가 음수이거나 `size`가 1 미만/100 초과인 경우 |
| `401` | `UNAUTHORIZED` | 토큰 누락, 만료, 위조, 형식 오류 |

#### 💡 비즈니스 로직 참고

* **조회 조건:** 본인 소유이며 활성화된(`isVisible=true`) 링크만 조회됩니다. 삭제된 링크는 제외됩니다.
* **만료된 링크:** 삭제되지 않았다면 목록에 포함됩니다. (`expiresAt`으로 만료 여부 클라이언트에서 판단)
* **정렬 기준:** 최신순 정렬 (`createdAt DESC`, 동일 시각일 경우 내부 `id DESC`)

### 3.3 단축 링크 수정
* **설명:** 인증된 사용자가 본인 링크의 속성을 수정한다.
* **Signature:** `PATCH` /links/{linkId}
* **Auth:** `Required`

#### Request

* **Path Variables**

| 이름 | 타입 | 필수 | 설명 |
|---|---|:---:|---|
| `linkId` | String | O | 수정할 링크의 외부 식별자(UUID) |

* **Body**
> **참고:** 아래 세 필드 중 **하나 이상을 전송해야 하며, 전송하지 않은 필드는 기존 값을 유지**합니다. `linkId`, `shortUrl`, `slug`는 수정할 수 없습니다.

```json
{
  "originalUrl": "[https://example.com/updated-path](https://example.com/updated-path)",
  "expiresAt": "2027-08-10T00:00:00Z",
  "title": "수정한 제목"
}

```

| 필드 | 타입 | 필수 | 검증 규칙 및 설명 |
| --- | --- | --- | --- |
| `originalUrl` | String | X | 절대 HTTP/HTTPS URL, 최대 2048자 (`null` 불가) |
| `expiresAt` | DateTime | X | UTC ISO-8601 형식(`Z`). 현재보다 미래 시점, 정책 최대 기간 이내 (`null` 불가) |
| `title` | String / null | X | 표시용 제목, 최대 100자 (제목 제거 시 `null` 전달) |

#### Response (200 OK)

```json
{
  "code": 200,
  "data": {
    "linkId": "550e8400-e29b-41d4-a716-446655440001",
    "title": "수정한 제목",
    "shortUrl": "[https://s.short.ly/Ab3dE9f](https://s.short.ly/Ab3dE9f)",
    "originalUrl": "[https://example.com/updated-path](https://example.com/updated-path)",
    "createdAt": "2026-08-10T12:00:00Z",
    "expiresAt": "2027-08-10T00:00:00Z"
  },
  "message": "링크가 수정되었습니다."
}

```

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `data.linkId` | String(UUID) | 외부 노출용 링크 식별자 |
| `data.title` | String / null | 수정된 제목 (제거 시 `null`) |
| `data.shortUrl` | String | 기존 단축 URL (수정되지 않음) |
| `data.originalUrl` | String | 수정된 원본 URL |
| `data.createdAt` | DateTime | 최초 생성 시각 (UTC) |
| `data.expiresAt` | DateTime | 수정된 만료 시각 (UTC) |

#### Errors

| HTTP Status | `error.type` | 발생 조건 |
| --- | --- | --- |
| `400` | `INVALID_REQUEST` | Body/수정 필드 없음, URL 형식/길이 오류, title 길이 초과 |
| `400` | `INVALID_EXPIRATION` | 과거/현재 만료일, 정책 최대 기간 초과, `null` 전달 시 |
| `401` | `UNAUTHORIZED` | 토큰 누락, 만료, 위조, 형식 오류 |
| `403` | `NOT_LINK_OWNER` | 본인이 생성한 링크가 아님 (`details`에 요청한 `linkId` 포함) |
| `404` | `LINK_NOT_FOUND` | 해당하는 링크가 없거나 이미 삭제됨 |

#### 💡 비즈니스 로직 참고

* **접근 권한:** 본인 소유의 활성화된(`isVisible=true`) 링크만 수정할 수 있습니다.
* **만료된 링크 수정:** 만료된 링크도 수정 가능하며, `expiresAt`을 미래로 변경할 경우 **다시 유효한 링크로 활성화**됩니다.


### 3.4 단축 링크 삭제
* **설명:** 인증된 사용자가 본인 링크를 삭제한다.
* **Signature:** `DELETE` /links/{linkId}
* **Auth:** `Required`

#### Request

* **Path Variables**

| 이름 | 타입 | 필수 | 설명 |
|---|---|:---:|---|
| `linkId` | String | O | 삭제할 링크의 외부 식별자(UUID) |

* **Body:** 없음

#### Response (200 OK)

```json
{
  "code": 200,
  "data": null,
  "message": "링크가 삭제되었습니다."
}

```

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `data` | null | 삭제 API는 반환 데이터가 없으므로 `null` 반환 |

#### Errors

| HTTP Status | `error.type` | 발생 조건 |
| --- | --- | --- |
| `401` | `UNAUTHORIZED` | 토큰 누락, 만료, 위조, 형식 오류 |
| `403` | `NOT_LINK_OWNER` | 본인이 생성한 링크가 아님 (`details`에 요청한 `linkId` 포함) |
| `404` | `LINK_NOT_FOUND` | 해당하는 링크가 없거나 이미 삭제됨 |

#### 💡 비즈니스 로직 참고

* **삭제 방식 (Soft Delete):** 실제 DB 데이터를 삭제하지 않고 `isVisible=false` 상태로 변경합니다.
* **할당량(Quota) 복구:** 삭제된 링크는 사용자당 생성 가능한 링크 최대 개수(기본 100개) 제한 카운트에서 제외됩니다.
* **목록 및 수정 제외:** 삭제 처리된 링크는 이후 '내 링크 목록 조회' 및 '링크 수정' 시 노출되거나 접근할 수 없습니다.
* **통계 데이터 보존:** 링크가 삭제되더라도 해당 링크와 연결된 기존 클릭 및 통계 데이터는 삭제되지 않고 그대로 보존됩니다.

## 4. 통계 조회

### 4-1. 기간별 클릭/방문자 수
* **설명:** 특정 기간 동안의 일별 클릭 수 및 방문자 수(UV) 요약 조회
* **Signature:** `GET` /api/links/{linkId}/stats/daily
* **Auth:** `Required`

#### Request
* **Path Variables**

| 이름 | 타입 | 필수 | 설명 |
|---|---|:---:|---|
| `linkId` | String | O | 조회할 링크 ID |

* **Query Params**

| 이름 | 타입 | 필수 | 설명 |
|---|---|:---:|---|
| `from` | Date | O | 조회 시작일 (`YYYY-MM-DD`) |
| `to` | Date | O | 조회 종료일 (`YYYY-MM-DD`) |

#### Response (200 OK)
```json
{
  "code": 200,
  "data": {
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
  },
  "message": "요청이 성공했습니다."
}

```

---

### 4-2. 링크별 클릭/방문자 수 비교

* **설명:** 여러 링크의 특정 기간 내 통계 수치를 비교 조회
* **Signature:** `GET` /api/links/stats/compare
* **Auth:** `Required`

#### Request

* **Query Params**

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `linkIds` | List | O | 비교할 링크 ID 목록 (예: `?linkIds=id1,id2` 또는 `?linkIds=id1&linkIds=id2`) |
| `from` | Date | O | 조회 시작일 (`YYYY-MM-DD`) |
| `to` | Date | O | 조회 종료일 (`YYYY-MM-DD`) |

#### Response (200 OK)

```json
{
  "code": 200,
  "data": [
    {
      "linkId": "550e8400-e29b-41d4-a716-446655440001",
      "slug": "my-link",
      "title": "블로그",
      "totalClicks": 3420,
      "sumOfDailyVisitors": 2810,
      "peakDailyClicks": 340
    }
  ],
  "message": "요청이 성공했습니다."
}

```

---

### 4-3. 유입 경로 분석

* **설명:** 링크 클릭을 유발한 유입 경로(Referrer) 카테고리별 통계
* **Signature:** `GET` /api/links/{linkId}/stats/referrers
* **Auth:** `Required`

#### Request

* **Path Variables / Query Params** (4-1과 동일)

#### Response (200 OK)

```json
{
  "code": 200,
  "data": [
    { "referrerCategory": "INSTAGRAM", "clickCount": 1200, "percentage": 35.1 }
  ],
  "message": "요청이 성공했습니다."
}

```

---

### 4-4. 일별 증감률 조회

* **설명:** 기준일과 그 전날의 클릭/방문자 수를 비교하여 증감률 반환
* **Signature:** `GET` /api/links/{linkId}/stats/daily-change
* **Auth:** `Required`

#### Request

* **Path Variables / Query Params**

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `linkId` | String | O | 조회할 링크 ID |
| `baseDate` | Date | X | 기준일 (`YYYY-MM-DD`). 미지정 시 어제(KST)로 기본 설정 |

#### Response (200 OK)

```json
{
  "code": 200,
  "data": {
    "linkId": "550e8400-e29b-41d4-a716-446655440001",
    "baseDate": "2026-07-28",
    "clicks": { "base": 145, "previous": 120, "changeRate": 20.8 },
    "visitors": { "base": 110, "previous": 98, "changeRate": 12.2 }
  },
  "message": "요청이 성공했습니다."
}

```

#### 💡 비즈니스 로직 참고

* **비교 기준:** `base(기준일)` vs `previous(그 전날)`
* 오늘(Today)의 데이터는 자정 배치 처리 전이므로, 확정 데이터 비교를 위해 조회 대상에서 제외됩니다.

---

### 4-5. 기타 분포 조회 (디바이스/지역)

* **설명:** 디바이스 또는 지역(Region) 기준의 통계 분포 조회
* **Signature:** `GET` /api/links/{linkId}/stats/breakdown
* **Auth:** `Required`

#### Request

* **Path Variables** (`linkId`)
* **Query Params**

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `type` | String | O | `DEVICE` 또는 `REGION` (유입경로 REFERRER는 4-3 API 사용) |
| `from` | Date | O | 조회 시작일 (`YYYY-MM-DD`) |
| `to` | Date | O | 조회 종료일 (`YYYY-MM-DD`) |

#### Response (200 OK)

```json
{
  "code": 200,
  "data": {
    "linkId": "550e8400-e29b-41d4-a716-446655440001",
    "dimensionType": "DEVICE",
    "breakdown": [
      { "value": "MOBILE", "clickCount": 1200, "percentage": 62.5 },
      { "value": "DESKTOP", "clickCount": 720, "percentage": 37.5 }
    ]
  },
  "message": "요청이 성공했습니다."
}

```

---

### 4-6. 실시간 통계 조회

* **설명:** 오늘(KST) 기준 잠정 클릭 수 및 방문자 수(UV) 실시간 조회
* **Signature:** `GET` /api/links/{linkId}/stats/realtime
* **Auth:** `Required`

#### Request

* **Path Variables** (`linkId`)

#### Response (200 OK)

```json
{
  "code": 200,
  "data": {
    "linkId": "550e8400-e29b-41d4-a716-446655440001",
    "realtimeClickCount": 6,
    "realtimeUniqueVisitorCount": 2
  },
  "message": "요청이 성공했습니다."
}

```

#### 💡 비즈니스 로직 참고

* Redis에서 실시간으로 집계된 데이터를 즉시 조회합니다.
* UV(Unique Visitor)는 **HyperLogLog**를 이용한 근사치입니다.
* 배치 작업이 도는 익일 자정 이전까지는 4-1 API의 일별 확정 통계와 별개인 '잠정값'으로 취급됩니다.

---

### 🚨 통계 조회 공통 Errors

| HTTP Status | `error.type` | 발생 조건 |
| --- | --- | --- |
| `400` | `INVALID_REQUEST` | 날짜 형식 오류, 필수 파라미터 누락, 시작일이 종료일보다 늦은 경우 |
| `401` | `UNAUTHORIZED` | 인증 토큰 누락 또는 유효하지 않음 |
| `403` | `NOT_LINK_OWNER` | 본인 소유가 아닌 링크의 통계를 조회하려고 시도한 경우 |
| `404` | `LINK_NOT_FOUND` | 링크가 존재하지 않거나 삭제된 상태 |


## 5. 링크 리다이렉트

> **⚠️ 주의:** 이 API는 내부 시스템 API가 아닙니다. 공통 `Base URL(/api)`을 따르지 않으며, **도메인 루트(`https://{domain}/`)**를 Base URL로 사용합니다.

### 5-1. 단축 링크 접근 및 리다이렉트
* **설명:** 사용자가 단축 URL에 접근할 때 원본 URL로 리다이렉트 처리
* **Signature:** `GET` /{slug}
* **Auth:** `None`

#### Request

* **Path Variables**

| 이름 | 타입 | 필수 | 설명 |
|---|---|:---:|---|
| `slug` | String | O | 조회할 단축 링크 슬러그 |

* **Body:** 없음

#### Response (302 Found)
> 리다이렉트 처리를 위해 **응답 본문(Body)은 반환하지 않으며**, 헤더 정보만 전달합니다.

* **Headers**

| 응답 요소 | 타입 | 예시 | 설명 |
|---|---|---|---|
| `Location` | String | `https://destination.example/path` | 링크에 저장된 원본 URL |
| `Set-Cookie`| String | `visitor_id=<uuid>; Max-Age=31536000; Path=/; HttpOnly; SameSite=Lax` | 유효한 방문자 식별 쿠키가 없을 때만 설정 |

> **참고:** `Set-Cookie`의 `Secure` 속성은 서버 설정에 따라 HTTPS 환경에서 추가됩니다.

#### Errors

| HTTP Status | 발생 조건 |
|:---:|---|
| `404 Not Found` | 슬러그에 해당하는 링크가 없거나, 삭제(`isVisible=false`)되었거나, 만료된 경우 |

> **참고:** 외부 공격이나 스크래핑을 방지하기 위해 링크 없음·삭제됨·만료됨 상태를 구분하지 않고, 모두 동일하게 응답 본문 없이 `404 Not Found`를 반환합니다.

#### 💡 비즈니스 로직 참고
* **유효성 검증:** `isVisible=true`이면서 만료일(`expiresAt`)이 현재 시각보다 미래인 경우에만 리다이렉트합니다. (현재 시각과 같아도 만료로 간주)
* **캐시 처리 (성능 최적화):** Redis 캐시를 최우선으로 조회하며, Cache Miss 또는 만료된 캐시인 경우에만 DB를 조회합니다.
* **통계 처리:** 유효한 링크로 판별된 경우에만 클릭 로그를 생성합니다. (실패한 요청은 로그를 남기지 않음)
* **방문자 추적 (방문자 중복 제거용):** 유효한 `visitor_id` 쿠키가 없는 클라이언트에게만 새 UUID를 생성해 쿠키로 설정합니다.