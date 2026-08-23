# 카카오 로그인 & JWT 인증

> 관련 이슈: [#24 카카오 소셜 로그인 구현](https://github.com/Team-likelion-2nd-Project/likelion-devops-7th-team03/issues/24)
> 관련 PR: `feature/#24-kakao-login`

## 1. 개요

Snipy(링크 단축 서비스)는 자체 회원가입 없이 **카카오 소셜 로그인 전용**으로 동작한다. 로그인 필수 정책이며 익명 사용은 없다.

- 최초 로그인 시 자동 회원가입
- 재로그인 시 기존 회원 정보로 로그인 (프로필은 매번 최신화)
- 인증은 JWT(access token) 기반, stateless
- 세션 만료/무효화는 refresh token으로 관리

## 2. 인증 흐름

```
[클라이언트]                [Snipy 서버]                [카카오]
     |--- 인가 요청 ------------------------------------->|
     |<-- 인가코드(code) -----------------------------------|
     |--- 인가코드 전달 -------->|
     |                        |--- 코드 → 액세스토큰 교환 --->|
     |                        |<-- 카카오 액세스토큰 -----------|
     |                        |--- 사용자 정보 조회 --------->|
     |                        |<-- kakao_id, nickname, email 등 --|
     |                        |
     |                   kakao_id로 회원 조회
     |                   있으면: 프로필 갱신
     |                   없으면: 신규가입
     |                        |
     |                   JWT(access) 발급
     |                   refresh token 생성 → 해시 후 DB 저장
     |                        |
     |<-- accessToken, refreshToken, isNewUser --|
```

> ⚠️ **기존 API 명세서와의 차이**: Notion의 `API명세서_V1.0.0 > 로그인 하기` 문서는 클라이언트가 카카오 액세스 토큰(`kakaoAccessToken`)을 직접 서버로 넘기는 방식으로 적혀 있었다. 실제 구현은 **인가코드(authorization code) → 서버가 액세스 토큰으로 교환**하는 방식(Authorization Code Grant)으로 진행했다. 클라이언트가 카카오 토큰을 직접 다루지 않아 보안상 더 안전하다. **API 명세서 업데이트 필요.**

## 3. 도메인 모델

### User (기존 엔티티, 변경 없음)

`kakao_id` 기준으로 회원을 식별한다. 선택 동의항목(닉네임/이메일/프로필사진)은 카카오 동의 여부에 따라 NULL일 수 있어 전부 nullable 처리.

| 컬럼 | 타입 | 비고 |
| --- | --- | --- |
| id | BIGINT | 내부 PK, API 미노출 |
| user_id | VARCHAR(36) | 외부 노출용 UUID |
| kakao_id | BIGINT | 카카오 고유 회원번호, UNIQUE |
| nickname | VARCHAR(50) | NULL 허용 (선택 동의항목) |
| profile_image_url | VARCHAR(500) | NULL 허용 (선택 동의항목) |
| email | VARCHAR(100) | NULL 허용 (선택 동의항목) |
| status | VARCHAR(20) | ACTIVE / WITHDRAWN |

### RefreshToken (신규 — V6 마이그레이션)

로그인 시 발급, 로그아웃 시 삭제하여 무효화한다. 원본 토큰은 저장하지 않고 해시만 저장한다.

| 컬럼 | 타입 | 비고 |
| --- | --- | --- |
| id | BIGINT | 내부 PK |
| user_id | BIGINT | users.id 참조 (FK) — JPA 연관관계는 매핑하지 않음(서비스 컨벤션) |
| token_hash | VARCHAR(255) | SHA-256 해시, UNIQUE |
| expires_at | DATETIME | 만료 시각 |
| created_at | DATETIME | 발급 시각 |

**토큰 생성 방식**: `SecureRandom` 32바이트(256비트) → Base64 URL-safe 인코딩으로 원본 생성 → SHA-256 해시 후 DB 저장. (`UUID.randomUUID()` 조합 대신 이 방식을 택한 이유: `SecureRandom`이 시크릿/토큰 생성 목적에 더 표준적인 패턴이라 판단.)

> **ERD 문서(erd_v5) 반영 필요**: 현재 Notion ERD에는 `refresh_tokens` 테이블이 없다. 이번 구현으로 추가된 테이블이니 ERD 문서에도 추가해야 함.

## 4. API 엔드포인트

| Method | URI | 설명 | 인증 |
| --- | --- | --- | --- |
| POST | `/api/auth/kakao/login` | 인가코드로 로그인 (신규가입 자동 처리) | 불필요 |
| POST | `/api/auth/reissue` | refresh token으로 access/refresh token 재발급 | 불필요 (refresh token 자체가 인증 수단) |
| POST | `/api/auth/logout` | refresh token 삭제(무효화) | 필요 |

### 로그인 응답 예시

```json
{
  "accessToken": "eyJhbGciOi...",
  "refreshToken": "base64url-encoded-random-string",
  "userId": "user-uuid",
  "nickname": "홍길동",
  "isNewUser": false
}
```

### 인증 에러

| 상황 | HTTP Status | 비고 |
| --- | --- | --- |
| 토큰 없음 | 401 | `Authorization: Bearer {access-token}` 헤더 누락 |
| 유효하지 않거나 만료된 access token | 401 | 서명/만료 검증 실패 |
| 로그아웃(무효화)된 refresh token으로 재발급 시도 | 401 | `RefreshToken` 테이블에서 조회 안 됨 |

## 5. 완료 조건 검증

이슈 #24 완료 조건 기준:

- ✅ 카카오 로그인 최초 시도 시 신규 회원 자동 생성
- ✅ 동일 카카오 계정 재로그인 시 기존 회원 정보로 로그인 (프로필 최신화 포함)
- ⚠️ **부분 충족** — 로그아웃 시 refresh token은 즉시 삭제되어 이후 `/reissue` 시도는 401이 반환된다. 다만 **access token은 stateless JWT라 서명·만료만 검증**하고 별도 블랙리스트가 없어, 로그아웃 후에도 access token 자체는 자연 만료(기본 30분)까지 유효하다.
  - 즉시 전면 무효화(access token 블랙리스트)가 필요하면 Redis 기반 블랙리스트를 후속 이슈로 제안.
  - 이번 결정은 팀 MoSCoW 우선순위 기준 "완벽한 리프레시 토큰 인프라 = Could have", "로그아웃/토큰 무효화 = Should have"에 따른 의도적 범위 설정.

## 6. 설계 결정 & 트레이드오프

### Refresh token을 DB에 저장한 이유

Redis(세션/블랙리스트) vs DB vs Stateless(저장 안 함), 세 가지를 검토했다.

| 방식 | 장점 | 단점 |
| --- | --- | --- |
| Redis | 즉시 무효화, TTL 자동 관리 | 클릭 카운터용 Redis와 용도 혼재, Redis 장애 시 세션 전체 영향 |
| **DB (채택)** | 기존 인프라 재사용, 영속성 보장 | 리프레시 요청마다 DB 조회 1회 (MVP 규모에선 무시 가능) |
| Stateless | 구현 최단순 | 로그아웃 무효화 불가능 → Should have 요구사항과 충돌 |

로그아웃 무효화가 Should have로 확정되면서 Stateless는 제외, Redis를 로그인 흐름에 새로 끌어들이는 것보다 기존 User 엔티티와 같은 트랜잭션 경계에서 관리 가능한 **DB 저장**을 선택했다. 만료된 토큰 정리 배치는 이번 범위에서 제외(Could have로 보류).

## 7. 트러블슈팅

### RestClient.Builder 빈 누락

- **증상**: `KakaoOAuthClient` 오토와이어링 실패 (`Unsatisfied dependency ... no bean of type 'Builder'`)
- **원인**: Spring Boot 4.0.7부터 `RestClientAutoConfiguration`이 `spring-boot-restclient` 별도 모듈로 분리됨. `spring-boot-starter-webmvc`만으로는 `RestClient.Builder` 빈이 등록되지 않음.
- **해결**: `build.gradle`에 `implementation 'org.springframework.boot:spring-boot-starter-restclient'` 추가.
- **회귀 방지**: `KakaoOAuthClientWiringTest` — `ApplicationContextRunner`로 `KakaoOAuthClient` 빈만 격리 로드해서 검증하는 테스트 추가. 이 문제는 컴파일 에러도, Mockito 단위 테스트로도 안 걸리고 Spring 컨텍스트가 실제로 떠야만 드러나는 유형이라 별도 안전망이 필요했음.


## 8. 배포 전 체크리스트 (로그인 기능 관련)

- [ ] Kakao Developers 콘솔에 프로덕션 Redirect URI 등록 (HTTPS 필수 — 도메인/ACM 인증서 선행 필요, 미완료)
- [ ] `JWT_SECRET`, `KAKAO_CLIENT_ID`, `KAKAO_CLIENT_SECRET`, `DB_APP_PASSWORD`를 Kubernetes Secret으로 관리 (로컬 테스트값 재사용 금지)
- [ ] CORS 허용 도메인을 프로덕션 프론트 URL로 명시 (`*` 금지)
- [ ] `ClickEvent.java` 이슈 해결 (미해결 시 파드 부팅 자체가 실패)
- [ ] RDS 엔드포인트로 `DB_HOST`/`DB_PORT` 전환, 보안그룹에서 EKS 인바운드 허용
