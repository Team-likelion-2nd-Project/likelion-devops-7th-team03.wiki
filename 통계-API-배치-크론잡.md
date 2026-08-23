# 통계 API & 배치 크론잡

> 관련 이슈: (링크 채워넣기)
> 관련 PR: (브랜치명/PR 링크 채워넣기)

## 1. 개요

Snipy 통계 기능은 실시간성이 필요한 지표와, 과거 시계열/집계가 필요한 지표를 서로 다른 경로로 제공한다.

- **실시간 접속자 수**: Redis 기반 (KST 키 HyperLogLog + 클릭 카운터), 근사치·잠정 데이터
- **디바이스/지역/유입경로 분포, 일별 증감률**: S3 → Athena → MySQL 배치 파이프라인을 거친 집계 데이터, 공식 통계의 단일 소스(source of truth)

## 2. 흐름

**실시간 경로**

```
[클릭 이벤트] → redirect-service
                    │
                    ▼
        Redis (KST 키 HyperLogLog + 클릭 카운터)
                    │
                    ▼
        [실시간 접속자 수 API] ── Redis 직접 조회
```

**배치 경로**

```
[클릭 이벤트] → Firehose (Direct PUT) → S3 (파티션: year/month/day)
                                          │
                                          ▼
                    Athena 쿼리 (K8s CronJob에서 실행, 전일 파티션 대상)
                    - is_bot = false 공통 필터
                    - link_daily_stats용: click_count, visitor_count (COUNT DISTINCT visitor_id)
                    - link_daily_dimension_stats용: referrer / device / region 각각 GROUP BY
                                          │
                                          ▼
                     AthenaBatchRunner / AthenaQueryExecutor
                                          │
                                          ▼
      DailyStatsUpsertRepository.upsertAll() → MySQL UPSERT
      (link_daily_stats, link_daily_dimension_stats — UNIQUE KEY로 재실행 시 덮어쓰기)
                                          │
                                          ▼
        [디바이스/지역/유입경로 분포 API] ── MySQL 조회
        [일별 증감률 API] ── MySQL에서 당일 row와 전일 row를 API 서빙 시점에 비교 계산
```

> 증감률은 배치에서 계산하지 않는다. CronJob은 하루치 집계값만 `link_daily_stats`에 저장하고, 증감률은 API 서빙 시점에 전일 대비 계산한다.

**시퀀스 다이어그램 — 배치 흐름**

```mermaid
sequenceDiagram
    participant CJ as K8s CronJob
    participant Runner as AthenaBatchRunner
    participant Athena as Athena
    participant S3 as S3 (click_events)
    participant Repo as DailyStatsUpsertRepository
    participant DB as MySQL

    CJ->>Runner: 배치 Job 트리거 (KST 기준 매일)
    Runner->>Athena: 쿼리 실행 (전일 파티션, is_bot=false)
    Athena->>S3: 파티션 데이터 스캔
    S3-->>Athena: 결과 반환
    Athena-->>Runner: Paginator로 결과 스트리밍

    loop 청크 단위 (예: 500~1000건)
        Runner->>Repo: upsertAll(chunk)
        Repo->>DB: executeBatch (ON DUPLICATE KEY UPDATE)
        alt 정상
            DB-->>Repo: 성공
        else 실패 (재시도 가능한 오류)
            Repo->>DB: 재시도 (최대 3회)
            DB-->>Repo: 여전히 실패
            Repo->>Repo: bisect로 chunk 재분할
            Repo->>DB: 재분할된 chunk 재시도
        else FK 위반 (link_id 없음)
            Repo->>Repo: dead-letter 격리 (재시도 없이 skip)
        end
    end

    Repo-->>Runner: 배치 완료 보고
    Runner-->>CJ: Job 종료 (성공/일부 dead-letter)
```

**시퀀스 다이어그램 — API 조회 흐름**

```mermaid
sequenceDiagram
    participant Client as 클라이언트
    participant Ctrl as StatsController
    participant Svc as StatsService
    participant Redis as Redis
    participant DB as MySQL

    alt 실시간 접속자 수 (/realtime)
        Client->>Ctrl: GET /{linkId}/stats/realtime
        Ctrl->>Svc: getRealtimeStats(userId, linkId)
        Svc->>Redis: 클릭 카운터 + HyperLogLog(UV) 조회
        Redis-->>Svc: 잠정 클릭수 / UV 근사치
        Svc-->>Ctrl: RealtimeStats
        Ctrl-->>Client: 200 OK
    else 일별 증감률 (/daily-change)
        Client->>Ctrl: GET /{linkId}/stats/daily-change
        Ctrl->>Svc: getDailyChange(userId, linkId, baseDate)
        Svc->>DB: 당일 row 조회 (link_daily_stats)
        Svc->>DB: 전일 row 조회 (link_daily_stats)
        DB-->>Svc: 당일/전일 값
        Svc->>Svc: 증감률 계산 (서빙 시점)
        Svc-->>Ctrl: DailyChangeResponse
        Ctrl-->>Client: 200 OK
    else 기타 분포 (/breakdown)
        Client->>Ctrl: GET /{linkId}/stats/breakdown?type=DEVICE
        Ctrl->>Ctrl: type → DimensionType enum 변환
        Ctrl->>Svc: getBreakdown(userId, linkId, type, from, to)
        Svc->>DB: link_daily_dimension_stats 조회
        DB-->>Svc: 분포 데이터
        Svc-->>Ctrl: DimensionBreakdownResponse
        Ctrl-->>Client: 200 OK
    end
```

## 3. 도메인 모델

### link_daily_stats — 일별 통계 집계

클릭 로그 파이프라인(Athena 집계 결과)을 일 단위로 저장하는 테이블. 기간별 조회, 일별 증감률, 링크별 비교 API는 모두 이 테이블만으로 처리하고 대용량 원본 로그(click_events)는 직접 조회하지 않는다.

| 컬럼명 | 타입 | 제약조건 | 기본값 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | PK AUTO_INCREMENT | - | 집계 row ID |
| link_id | BIGINT | NOT NULL, FK(links.id) | - | 집계 대상 링크 |
| stat_date | DATE | NOT NULL | - | 집계 기준일 |
| click_count | INT | NOT NULL | 0 | 해당일 클릭 수 |
| visitor_count | INT | NOT NULL | 0 | 해당일 순 방문자 수(UV) |

- `UNIQUE KEY uq_link_date (link_id, stat_date)` — 재실행 시 UPSERT 대상 키
- `CHECK (click_count >= 0)`, `CHECK (visitor_count >= 0)`
- `INDEX idx_daily_stats_link_date (link_id, stat_date)`

### link_daily_dimension_stats — 일별 차원 통계 집계

유입경로/디바이스/지역처럼 하루에 여러 값이 나오는 통계를 일 단위로 집계.

| 컬럼명 | 타입 | 제약조건 | 기본값 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | PK AUTO_INCREMENT | - | 집계 row ID |
| link_id | BIGINT | NOT NULL, FK(links.id) | - | 집계 대상 링크 |
| stat_date | DATE | NOT NULL | - | 집계 기준일 |
| dimension_type | VARCHAR(20) | NOT NULL | - | referrer / device / region |
| dimension_value | VARCHAR(100) | NOT NULL | - | 예: instagram, mobile, seoul |
| click_count | INT | NOT NULL | 0 | 해당일·해당 값의 클릭 수 |

- `UNIQUE KEY uq_dim (link_id, stat_date, dimension_type, dimension_value)`
- `CHECK (click_count >= 0)`

## 4. API 엔드포인트

베이스 경로: `/api/links` (전 엔드포인트 `@CurrentUser` 인증 필요)

| Method | URI | 설명 | 파라미터 | 데이터 소스 |
| --- | --- | --- | --- | --- |
| GET | `/{linkId}/stats/daily` | 기간별 일별 클릭/UV 조회 | `from`, `to` (ISO DATE) | `link_daily_stats` |
| GET | `/stats/compare` | 여러 링크 통계 비교 | `linkIds`(다중), `from`, `to` | `link_daily_stats` |
| GET | `/{linkId}/stats/referrers` | 유입경로별 기간 통계 | `from`, `to` | `link_daily_dimension_stats` (referrer) |
| GET | `/{linkId}/stats/daily-change` | 일별 증감률 (FR-004-2) | `baseDate` (선택, 미지정 시 전일=KST 기준) | `link_daily_stats`, API 서빙 시점 계산 |
| GET | `/{linkId}/stats/breakdown` | 기타 분포 — 디바이스/지역 (FR-004-5) | `type`(`DEVICE`\|`REGION`), `from`, `to` | `link_daily_dimension_stats` |
| GET | `/{linkId}/stats/realtime` | 오늘(KST) 잠정 클릭/UV | - | Redis (UV는 HyperLogLog 근사치) |

- `breakdown`의 `type`은 컨트롤러에서 `String` → `LinkDailyDimensionStat.DimensionType` enum으로 변환(`valueOf(type.toUpperCase())`). 잘못된 값이 들어오면 `IllegalArgumentException` → 별도 예외 처리 여부 확인 필요.
- `realtime`은 DB를 전혀 타지 않고 Redis만 조회 — 응답에 "잠정치"임을 명시(`realtimeUniqueVisitorCount`는 HLL 근사치).

## 5. 완료 조건 검증

- ✅ 일별 통계(`/stats/daily`) 기간(`from`~`to`) 조회 정상 확인
- ✅ 링크 비교(`/stats/compare`) 여러 링크 동시 조회 정상 확인
- ✅ 유입경로 조회(`/stats/referrers`) 정상 확인
- ✅ **일별 증감률 (FR-004-2)** — `baseDate` 미지정 시 전일(KST) 기준 자동 계산 포함 정상 확인
- ✅ **기타 분포 — 디바이스/지역 (FR-004-5)** — `type=DEVICE|REGION` 정상 확인.
- ✅ 실시간 접속자 수(`/stats/realtime`) 정상 확인
- ⚠️ **공통** — 인증된 사용자 소유 링크만 조회 가능

배치(K8s CronJob) → MySQL 적재 → API 조회까지 엔드투엔드로 정상 동작 확인 완료 

## 6. 설계 결정 & 트레이드오프

### K8s CronJob vs Spring Batch 프레임워크

| 비교 항목 | 현재 방식 (K8s CronJob + 경량 커스텀) | Spring Batch 프레임워크 도입 시 |
| --- | --- | --- |
| 인프라 의존성 | 없음 (MySQL에 애플리케이션 테이블만 필요) | 높음 (메타 테이블 8~9개 생성 및 DDL 관리 필수) |
| 컨테이너 기동 시간 | 빠름 (1~2초 내 기동) | Job/Step 빈 등록·메타테이블 스키마 검증까지 얹히면 체감 지연 발생 |
| 멱등성 / 재시도 | K8s 레벨 제어 (실패 시 Pod 재시작 + `ON DUPLICATE KEY UPDATE`) | 프레임워크 레벨 제어 (JobExecution 재실행 상태 관리) |
| 유지보수 / 코드 복잡도 | 단순함 (Runner, Executor, Repo 3개로 흐름 한눈에 파악) | 높음 (Reader/Processor/Writer/JobConfig 등 보일러플레이트 급증) |

프로젝트 규모(단일 배치 흐름, 팀 인원 4명, 스프린트 기한)에서 Spring Batch 메타인프라 관리 비용이 얻는 이득(재시작 상태 관리, 표준화)보다 크다고 판단해 경량 커스텀 구조를 채택.

### 증감률을 배치가 아닌 API 서빙 시점에 계산

배치는 하루치 집계값(click_count, visitor_count)만 `link_daily_stats`에 저장하고, 증감률 자체는 저장하지 않는다. 배치를 멱등하게(재실행해도 같은 결과) 유지하려면 파생값을 저장하지 않는 편이 안전하고, 증감률 계산 로직 변경 시 과거 배치를 재실행할 필요 없이 API 레이어만 고치면 되는 이점이 있다.

### Firehose Direct PUT (Kinesis 대체)
### visitor_id UUID 쿠키 (IP 기반 대체)
### language 필드 country subtag → 지역 임시 프록시

*(위 세 항목은 기존에 결정된 내용 — 필요하면 근거만 요약해서 채우기)*

## 7. 트러블슈팅

### 배치 upsert 시 OOM (Java heap space)

- **증상**: management-service 기동 과정에서 `Application run failed`, `DailyStatsUpsertRepository.upsertAll` 실행 중 `java.lang.OutOfMemoryError: Java heap space` 발생. 스택트레이스상 `NamedParameterJdbcTemplate.batchUpdate` → `JdbcTemplate.batchUpdate` → `executeBatchWithMultiValuesClause` 단계에서 힙 고갈.
- **원인**: Athena 집계 결과(전체 링크 × dimension_type × dimension_value 조합까지 포함하면 row 수가 꽤 늘어남)를 청킹 없이 한 번의 `executeBatch()` 호출로 통째로 밀어넣는 구조였던 것으로 보임. MySQL 커넥터가 멀티밸류 INSERT SQL을 준비하는 과정(`executeBatchWithMultiValuesClause`)에서 배치 전체를 한 번에 문자열/파라미터로 구성하려다 힙을 다 소모.
- **해결**: 배치 upsert를 일정 건수 단위로 나눠서 여러 번 `executeBatch`를 호출하도록 청킹 로직 추가. Runner, Repository 등 배치 관련 파일 전반을 수정.
- **검증 완료**: K8s CronJob 수동 트리거(`kubectl create job --from=cronjob/...`)로 실제 라이브 EKS 클러스터에서 재현 테스트. OOM 재발 없이 정상 완료 확인 .

### 배치 upsert 시 FK 제약조건 위반 (link_id 없음)

- **증상**: 청킹 도입 후 재테스트 중, 일부 chunk에서 `Cannot add or update a child row: a foreign key constraint fails` 발생. 재시도(3회) + bisect(사이즈 2→1)까지 진행됐지만 계속 실패 → dead-letter로 격리 확정.
- **원인**: `click_events`(S3/Athena)에는 클릭 기록이 있지만 `links` 테이블(MySQL)에는 존재하지 않는 `link_id`가 섞여 있었음. Athena 쿼리 결과(182,540건)와 MySQL `links.id` 전체를 `comm`으로 대조해서 확인.
- **평가**: 재시도/bisect 로직 자체는 의도대로 동작 — 일시적 오류가 아닌 FK 위반을 결국 dead-letter로 격리해 배치 전체가 죽지 않고 완료됨. 다만 FK 위반은 재시도한다고 해결되는 문제가 아니라서, 3회 재시도 + bisect(depth10~11)까지 도는 건 불필요한 시간 낭비 — 다음 개선 시 FK 위반(SQLState `23000`)은 재시도 없이 즉시 skip하도록 분기 추가 권장.
- **후속 조치**: dead-letter 대상 link_id를 재시도 로그에 실제 값으로 남기도록 개선 필요 (현재는 원인 파악을 위해 Athena/MySQL을 수동으로 대조해야 했음).
- **검증 완료**: 이 FK 위반 상황에서도 배치가 정상 종료되고 나머지 데이터는 정상 적재됨을 확인.
