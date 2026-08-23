# 통계 API & 대시보드 (기간별/링크비교/유입경로 + 실시간 반영)

> 관련 PR: [#153 통계 대시보드 오늘 데이터 실시간 반영 + 새로고침 버튼 추가](https://github.com/Team-likelion-2nd-Project/likelion-devops-7th-team03/pull/153)
> 관련 파일: `StatsController.java`, `StatsService.java`, `LinkStats.jsx`

## 1. 개요

Snipy 대시보드의 링크별 통계 화면(`LinkStats.jsx`)에서 쓰는 3개 API를 담당했다.

- **기간별 클릭/방문자 수 분포** — 지정 기간 내 하루 단위 클릭 수 / 순 방문자(UV) 수
- **링크별 클릭/방문자 수 비교** — 여러 링크를 골라 기간 합계로 비교
- **유입 경로 분석** — Referer 기반으로 어디서 유입됐는지 카테고리별 분포

이 통계는 전부 **배치(Athena→RDS)로 확정된 값**을 기본으로 쓰는데, 배치가 "어제까지"만 채우기 때문에 "오늘" 값이 항상 0으로 보이는 문제가 있었다. 이걸 프론트 새로고침 버튼 + 오늘 하루만 Redis 실시간 값으로 대체하는 방식으로 고친 게 PR #153이다.

## 2. 흐름 (다이어그램/시퀀스)

```
사용자 (LinkStats.jsx)
   │  GET /api/links/{linkId}/stats/daily?from&to
   │  GET /api/links/stats/compare?linkIds&from&to
   │  GET /api/links/{linkId}/stats/referrers?from&to
   ▼
StatsController → StatsService
   │
   ├─ link_daily_stats / link_daily_dimension_stats (RDS, Athena 배치가 새벽에 채움 — 어제까지만 확정)
   │
   └─ (daily API만) 오늘 날짜 한 줄은 RDS 대신 Redis에서 실시간으로 대체
        stats:{today}:link:{linkId}:clicks   (INCR)
        stats:{today}:link:{linkId}:uv       (HyperLogLog, PFADD)
   ▼
JSON 응답 → Recharts로 그래프 렌더링
```

## 3. 도메인 모델

### link_daily_stats (기존 테이블, 담당 API가 조회)

| 컬럼 | 타입 | 비고 |
|---|---|---|
| id | BIGINT | 집계 row PK |
| link_id | BIGINT | `links.id` FK |
| stat_date | DATE | 집계 기준일 |
| click_count | INT | 해당일 클릭 수 |
| visitor_count | INT | 해당일 순 방문자 수(UV) |

`UNIQUE(link_id, stat_date)` — 배치가 같은 날짜를 재집계해도 UPSERT로 덮어씀.

### link_daily_dimension_stats (유입경로/디바이스/지역 공용 테이블)

| 컬럼 | 타입 | 비고 |
|---|---|---|
| link_id | BIGINT | `links.id` FK |
| stat_date | DATE | 집계 기준일(KST) |
| dimension_type | VARCHAR(20) | `REFERRER` / `DEVICE` / `REGION` |
| dimension_value | VARCHAR(100) | 값 자체가 NULL이면 `UNKNOWN`, REGION은 상위 N개 외 `ETC` |
| click_count | INT | 해당 차원 값의 클릭 수 |

세 종류(유입경로/디바이스/지역)가 스키마가 완전히 동일해서 테이블 하나로 합치고 `dimension_type`으로 구분한다 — 유입경로 API(`/stats/referrers`)는 이 테이블에서 `dimension_type='REFERRER'`만 걸러서 쓴다.

## 4. API 엔드포인트

### 4-1. 기간별 클릭/방문자 수

`GET /api/links/{linkId}/stats/daily?from=YYYY-MM-DD&to=YYYY-MM-DD` — 인증 필요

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

### 4-2. 링크별 클릭/방문자 수 비교

`GET /api/links/stats/compare?linkIds=<id1>,<id2>&from=...&to=...` — 인증 필요

```json
[
  { "linkId": "550e8400-...", "slug": "my-link", "title": "블로그", "totalClicks": 3420, "sumOfDailyVisitors": 2810, "peakDailyClicks": 340 }
]
```

### 4-3. 유입 경로 분석

`GET /api/links/{linkId}/stats/referrers?from=...&to=...` — 인증 필요

```json
[
  { "referrerCategory": "INSTAGRAM", "clickCount": 1200, "percentage": 35.1 }
]
```

### 공통 에러

| 상황 | HTTP Status | 비고 |
|---|---|---|
| 토큰 없음/만료 | 401 | `UNAUTHORIZED` |
| 존재하지 않거나 본인 소유 아닌 링크 | 400 | `INVALID_REQUEST` (403이 아니라 400 — 존재 여부와 소유권 여부를 구분해서 노출하지 않음) |

## 5. 완료 조건 검증

- ✅ 기간(from/to) 지정해서 하루 단위 클릭/UV 추이 조회 가능
- ✅ 여러 링크 동시 비교 가능 (요청 1회로 처리, N+1 안 남)
- ✅ 유입경로 카테고리(인스타/네이버/구글/직접유입/기타)별 분포 조회 가능
- ✅ (PR #153) "오늘" 클릭 수가 0으로 안 보이고 실시간 값으로 대체됨
- ✅ (PR #153) 새로고침 버튼으로 전체 페이지 리로드 없이 최신화 가능

## 6. 설계 결정 & 트레이드오프

### 왜 날짜 범위를 path가 아닌 query parameter로 뒀나

프론트가 7일/14일/30일 버튼으로 범위를 자유롭게 바꾸는데, path variable로 고정하면 라우팅 조합이 불필요하게 늘어난다. `from`/`to`를 `LocalDate`로 직접 바인딩(`@DateTimeFormat(iso = DATE)`)해서 컨트롤러 레벨 검증 로직을 없앴다.

### 왜 링크 비교를 `linkIds` 리스트 하나로 받았나

링크 N개 비교 시 요청을 N번 보내는 대신 한 번으로 처리한다. 클라이언트 병렬 요청보다 서버에서 `IN` 절 하나로 묶는 게 DB 커넥션 풀 부담도 적다.

### 왜 원본 Referer URL 대신 카테고리로 저장했나  

원본 Referer는 쿼리스트링까지 포함해 카디널리티가 무한대로 늘어나 GROUP BY 비용이 커지고, URL 안에 개인정보(로그인 세션 등)가 섞여 들어올 위험도 있다. 클릭이 들어오는 시점에 `DIRECT`/`INSTAGRAM`/`NAVER`/`GOOGLE`/`ETC`로 정규화해서 그 카테고리만 저장하는 게 저장/집계 양쪽에 안전하다.

### 오늘 하루만 Redis로 대체한 이유 (배치를 하루 더 당기지 않은 이유)

배치를 "오늘까지" 포함해서 돌리면(=하루 중간에 재집계) 완결되지 않은 하루를 부분 집계한 값이 확정 데이터인 것처럼 저장돼버린다. 그날이 끝나기 전까지는 Redis(빠르고 근사치인 실시간 값)로만 보여주고, 확정 값은 다음날 새벽 배치가 그 날짜를 통째로 재집계해서 채우는 쪽이 "확정 데이터의 정확성"과 "오늘 값이 0으로 안 보이는 것" 둘 다 만족시킨다.

## 7. 트러블슈팅

### 디바이스/지역 분포가 전부 UNKNOWN + 봇 클릭이 실시간 통계에 섞임

- **증상**: `/stats/breakdown?type=DEVICE`, `type=REGION` 결과가 실제 브라우저로 클릭해도 항상 `UNKNOWN` 100%로만 나옴. 동시에 "오늘"(Redis 실시간) 클릭 수가 봇/미리보기 트래픽까지 포함해서 배치(Athena, 어제 이전) 값보다 과하게 잡히는 현상도 함께 확인됨.
- **원인 1 (근본 원인)**: `infra/terraform/modules/edge/main.tf`의 CloudFront `forwarded_values.headers`에 `User-Agent`, `Accept-Language`가 빠져있어 redirect-service 입장에서 이 두 헤더가 항상 `null`로 도착. 디바이스 판별(`UserAgentResolver`)과 지역 근사(`Accept-Language` 국가 서브태그 파싱)가 둘 다 원천적으로 불가능한 상태였음.
- **원인 2**: `RealtimeStatsRecorder`(Redis 실시간 카운터)에 `is_bot` 필터가 없어서, 설령 User-Agent가 정상 도달해도 봇 클릭이 "오늘" 통계엔 그대로 잡힘. Athena 배치(`AthenaQueries.java`)는 이미 `is_bot = false` 필터가 있어 실시간(오늘)과 배치(어제 이전) 집계 기준이 서로 달랐음.
- **해결**: (1) CloudFront `headers` 목록에 `User-Agent`, `Accept-Language` 추가, (2) `RealtimeStatsRecorder.onClick()`에 `clickEvent.isBot()` 체크 추가해서 배치와 집계 기준 통일. 두 수정은 순서 의존적 — CloudFront 수정이 먼저 배포돼야 봇 필터도 실질적으로 동작함 (그 전까진 `isBot(null)`이 항상 `false`).
- **담당**: CloudFront(hansol-01), Redis 실시간 필터(joon2730). 이슈로 등록해 전달함.


### Athena CronJob의 IAM 역할/워크그룹이 base에 하드코딩 (PR #130)

- **증상**: kubistar의 PR #130(`infra/k8s/base/athena-batch-sa.yaml`, `athena-batch-configmap.yaml`) 리뷰 중, IAM 역할(`cronjob-role`)과 Athena 워크그룹 이름이 dev/prod 구분 없이 **base 파일에 그대로 하드코딩**돼있는 걸 발견.
- **문제**: dev/prod는 서로 다른 IAM 역할·워크그룹을 써야 하는데, kustomize의 base/overlays 분리 원칙과 어긋남 — prod 배포 시 dev 값을 그대로 쓰게 될 위험.
- **해결**: `overlays/dev/patch-athena-sa.yaml`, `overlays/dev/patch-athena-configmap.yaml`(prod도 동일 패턴)로 환경별 값을 분리하도록 전달, 이후 실제로 두 patch 파일이 추가되어 반영된 것을 GitHub에서 확인.

### Athena SCHEMA_NOT_FOUND — QueryExecutionContext 누락 발견 및 전달

- **증상**: 로컬에서 Athena 배치를 직접 실행해서 검증하던 중 `SCHEMA_NOT_FOUND: Schema 'default' does not exist` 에러 확인.
- **원인**: `AthenaQueryExecutor.startQuery()`가 `StartQueryExecutionRequest`를 만들 때 `QueryExecutionContext.database(...)`를 지정하지 않아, Athena가 기본값 `default` 스키마를 찾다가 실패하는 것으로 추적.
- **전달**: 원인을 승미님께 전달했고, 이후 PR #162(`Fix/athena query missing database context`)로 정식 반영됨
- **로컬 재검증**: PR 머지 후 실제로 `database=snipy_click_logs`가 로그에 찍히고 `SCHEMA_NOT_FOUND` 없이 배치가 정상 실행되는 것까지 직접 확인.

### 카카오 로그인 KOE006 — Redirect URI 미등록

- **증상**: `https://app.dev.snipy.life/`에서 카카오 로그인 시도 시 카카오 자체 에러 화면(`앱 관리자 설정 오류 (KOE006)`) 발생 — "snipy 서비스 설정에 오류가 있어 이용할 수 없습니다."
- **원인**: KOE006은 카카오 개발자 콘솔에 **등록된 Redirect URI 목록에 실제 요청 URL이 없을 때** 나는 에러. 즉 앱 코드(ConfigMap의 `KAKAO_REDIRECT_URI`) 문제가 아니라, 카카오 개발자 콘솔 쪽에 `https://app.dev.snipy.life/...` 콜백 URL 자체가 등록 안 돼있던 것.
- **해결**: 카카오 개발자 콘솔 관리자에게 해당 Redirect URI 추가 요청.
 
  

## 8. 배포 전 체크리스트

- [x] 로컬에서 `getDailyStats`/`compareLinks`/`getReferrerStats` 응답 형태 확인
- [x] 오늘 날짜 실시간 대체 로직(`StatsService.toDailyStat()`) 단위 테스트 추가 (`StatsServiceTest.java` — `@Nested class DailyStats`)
- [x] API 명세서(Notion) 갱신 — 갱신 완료

## 9. 참고

- `src/management-service/src/main/java/com/example/management/stats/controller/StatsController.java`
- `src/management-service/src/main/java/com/example/management/stats/service/StatsService.java`
- `src/management-service/src/main/java/com/example/management/stats/dto/StatsResponses.java`
- `src/frontend/src/pages/LinkStats.jsx`
- `src/db/V1__init_schema.sql` (link_daily_stats / link_daily_dimension_stats 스키마)