# ERD

> ⚠️ 이 문서는 뼈대만 생성된 상태입니다. 최근 변경사항(카카오 로그인 구현으로 추가된 `refresh_tokens` 테이블 등)을 담당자에게 전달 후 상세 내용을 작성할 예정입니다.

## 데이터베이스 구성

### 데이터베이스 구성
- **MySQL**: 영구 데이터 저장 (사용자, 링크, 통계 집계 결과)
- **Redis**: 임시 데이터 및 캐시 (슬러그→원본 URL 캐시, 실시간 클릭 카운터, Rate Limit)
- **S3 + Kinesis + Athena**: 클릭 원본 로그 수집·보관·집계
- **RDS**: 영구 데이터 저장(배포)
- - **S3 + Kinesis + Athena**: 클릭 원본 로그 수집·보관·집계*

## ERD 다이어그램

## 🔗 전체 ERD
 
```mermaid
erDiagram
    users ||--o{ links : "생성"
    users ||--o{ refresh_tokens : "발급"
    links ||--o{ link_daily_stats : "집계"
    links ||--o{ link_daily_dimension_stats : "집계"
 
    users {
        BIGINT id PK
        VARCHAR user_id
        BIGINT kakao_id
        VARCHAR nickname
        VARCHAR email
        VARCHAR status
    }
    refresh_tokens {
        BIGINT id PK
        BIGINT user_id FK
        VARCHAR token_hash
        DATETIME expires_at
        DATETIME created_at
    }
    links {
        BIGINT id PK
        VARCHAR link_id
        BIGINT user_id FK
        VARCHAR slug
        VARCHAR original_url
        BOOLEAN is_visible
        DATETIME expires_at
    }
    link_daily_stats {
        BIGINT id PK
        BIGINT link_id FK
        DATE stat_date
        INT click_count
        INT visitor_count
    }
    link_daily_dimension_stats {
        BIGINT id PK
        BIGINT link_id FK
        DATE stat_date
        VARCHAR dimension_type
        VARCHAR dimension_value
        INT click_count
    }
```
 
> 클릭 원본 로그(구 `click_events`)는 더 이상 MySQL 테이블이 아니라 S3에 쌓인다. 아래 "클릭 로그 파이프라인" 섹션 참조.
 
---
 
## 🗄️ MySQL 테이블 설계
 
### 1. users (사용자)
카카오 소셜 로그인 기반 사용자 정보를 관리하는 테이블
 
| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
|---|---|---|---|---|
| id | BIGINT | PRIMARY KEY AUTO_INCREMENT | - | 내부 식별자(조인용) |
| user_id | VARCHAR(36) | NOT NULL, UNIQUE | - | 외부 노출용 식별자(UUID) |
| kakao_id | BIGINT | NOT NULL, UNIQUE | - | 카카오 고유 회원번호 |
| nickname | VARCHAR(50) | NULL | NULL | 카카오 닉네임(선택 동의항목) |
| profile_image_url | VARCHAR(500) | NULL | NULL | 카카오 프로필 이미지(선택 동의항목) |
| email | VARCHAR(100) | NULL | NULL | 카카오 이메일(선택 동의항목) |
| status | VARCHAR(20) | NOT NULL | 'ACTIVE' | 계정 상태 |
| created_at | DATETIME | NOT NULL | CURRENT_TIMESTAMP | 가입일시 |
| updated_at | DATETIME | NOT NULL | CURRENT_TIMESTAMP ON UPDATE | 수정일시 |
 
#### DDL
```sql
CREATE TABLE users (
    id                BIGINT AUTO_INCREMENT PRIMARY KEY COMMENT '내부 식별자 (조인용)',
    user_id           VARCHAR(36)  NOT NULL UNIQUE COMMENT '외부 노출용 사용자 식별자 (UUID)',
    kakao_id          BIGINT       NOT NULL UNIQUE COMMENT '카카오 고유 회원번호',
    nickname          VARCHAR(50)  NULL COMMENT '카카오 닉네임 (선택 동의항목, NULL 가능)',
    profile_image_url VARCHAR(500) NULL COMMENT '카카오 프로필 이미지 URL (선택 동의항목)',
    email             VARCHAR(100) NULL COMMENT '카카오 이메일 (선택 동의항목, NULL 가능)',
    status            VARCHAR(20)  NOT NULL DEFAULT 'ACTIVE' COMMENT '계정 상태 (ACTIVE/WITHDRAWN)',
    created_at        DATETIME     DEFAULT CURRENT_TIMESTAMP COMMENT '가입(최초 로그인) 일시',
    updated_at        DATETIME     DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '정보 수정 일시'
) COMMENT '사용자 기본 정보 테이블';
```
 
#### 인덱스
```sql
CREATE INDEX idx_users_created_at ON users(created_at);
```
> `kakao_id`는 `UNIQUE` 제약으로 이미 자동 인덱스가 생성되므로, 별도의 `idx_users_kakao_id`는 두지 않는다(동일 컬럼에 인덱스 중복 생성 시 조회 이득 없이 쓰기 비용만 증가).
 
---
 
### 2. refresh_tokens (리프레시 토큰)
JWT 재발급(로그아웃 시 폐기 포함)에 쓰이는 리프레시 토큰 저장 테이블
 
| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
|---|---|---|---|---|
| id | BIGINT | PRIMARY KEY AUTO_INCREMENT | - | 내부 식별자 |
| user_id | BIGINT | NOT NULL, FK | - | 토큰 소유자 (users.id) |
| token_hash | VARCHAR(255) | NOT NULL, UNIQUE | - | 리프레시 토큰 해시값 |
| expires_at | DATETIME | NOT NULL | - | 토큰 만료 일시 |
| created_at | DATETIME | NOT NULL | CURRENT_TIMESTAMP | 토큰 발급 일시 |
 
#### DDL
```sql
CREATE TABLE refresh_tokens (
    id         BIGINT       AUTO_INCREMENT PRIMARY KEY COMMENT '내부 식별자',
    user_id    BIGINT       NOT NULL COMMENT '토큰 소유자 사용자 ID (users.id, 내부 FK)',
    token_hash VARCHAR(255) NOT NULL COMMENT '리프레시 토큰 해시값 (원본 토큰은 저장하지 않음)',
    expires_at DATETIME     NOT NULL COMMENT '토큰 만료 일시',
    created_at DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '토큰 발급 일시',
 
    FOREIGN KEY (user_id) REFERENCES users(id),
    CONSTRAINT uk_refresh_tokens_token_hash UNIQUE (token_hash)
) ENGINE=InnoDB COMMENT '리프레시 토큰 저장 테이블';
```
 
#### 인덱스
```sql
CREATE INDEX idx_refresh_tokens_user_id ON refresh_tokens(user_id);
```

---
 
### 3. links (링크)
단축 링크 정보를 관리하는 테이블
 
| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
|---|---|---|---|---|
| id | BIGINT | PRIMARY KEY AUTO_INCREMENT | - | 내부 식별자 |
| link_id | VARCHAR(36) | NOT NULL, UNIQUE | - | 외부 노출용 식별자(UUID) |
| user_id | BIGINT | NOT NULL, FK | - | 소유자 (users.id) |
| slug | VARCHAR(20) | NOT NULL, UNIQUE | - | 리다이렉트 경로 |
| original_url | VARCHAR(2048) | NOT NULL | - | 원본 URL |
| is_visible | BOOLEAN | NOT NULL | TRUE | 노출 여부(soft-delete 플래그) |
| expires_at | DATETIME | NULL | NULL | 만료일시 |
| created_at | DATETIME | NOT NULL | CURRENT_TIMESTAMP | 생성일시 |
| updated_at | DATETIME | NOT NULL | CURRENT_TIMESTAMP ON UPDATE | 수정일시 |
 
#### DDL
```sql
CREATE TABLE links (
    id            BIGINT AUTO_INCREMENT PRIMARY KEY COMMENT '내부 식별자',
    link_id       VARCHAR(36)   NOT NULL UNIQUE COMMENT '외부 노출용 링크 식별자 (UUID)',
    user_id       BIGINT        NOT NULL COMMENT '소유자 사용자 ID (내부 FK)',
    slug          VARCHAR(20)   CHARACTER SET ascii COLLATE ascii_bin NOT NULL UNIQUE COMMENT '단축 슬러그 (리다이렉트 경로, 대소문자 구분)',
    original_url  VARCHAR(2048) NOT NULL COMMENT '원본 URL',
    is_visible    BOOLEAN       NOT NULL DEFAULT TRUE COMMENT '노출 여부 (soft-delete 플래그)',
    expires_at    DATETIME      NULL COMMENT '만료일시 (NULL이면 무기한)',
    created_at    DATETIME      DEFAULT CURRENT_TIMESTAMP COMMENT '링크 생성일시',
    updated_at    DATETIME      DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '링크 수정일시',
 
    FOREIGN KEY (user_id) REFERENCES users(id),
    CONSTRAINT chk_slug_length CHECK (CHAR_LENGTH(slug) BETWEEN 4 AND 20)
) COMMENT '단축 링크 정보 테이블';
```
 
#### 인덱스
```sql
CREATE INDEX idx_links_user_visible ON links(user_id, is_visible);
CREATE INDEX idx_links_slug_visible ON links(slug, is_visible);
CREATE INDEX idx_links_expires_at ON links(expires_at);
```
 
> **설계 노트**: 삭제는 hard-delete가 아닌 `is_visible = false` 처리로 이루어진다. 목록 조회·리다이렉트 등 모든 조회 쿼리는 `WHERE is_visible = true` 조건을 반드시 포함해야 하며, 삭제되어도 하위 통계 테이블(FK)은 CASCADE 없이 그대로 유지된다.
> **slug 콜레이션 노트**: 테이블 기본 콜레이션(대소문자 무시)을 그대로 두면 `Ab3f2Xz`와 `ab3f2xz`가 같은 값으로 취급되어 UNIQUE 충돌이 잦아지고, Base62 슬러그의 실질 조합 수가 대폭 줄어든다(대소문자 미구분 시 약 44.9배 감소). 그래서 `slug`만 `ascii_bin`(대소문자 구분) 콜레이션을 명시했다.

---
 
### 4. 클릭 로그 파이프라인 (S3 기반, MySQL 테이블 아님)
 
```
[Redirect 요청]
      │
      ├──► Redis (실시간 집계, 즉시 반영 — "오늘 하루치" 조회 전용)
      │      stats:{date}:link:{id}:clicks   (String, INCR)
      │      stats:{date}:link:{id}:uv       (HyperLogLog, PFADD)
      │
      └──► Data Firehose ──► S3 (원본 클릭 로그 저장, Glue Catalog: click_events)
                                    │
                                    ▼
                          K8s CronJob (주기 실행)
                                    │
                                    ▼
                      AWS Athena (S3 데이터 집계 쿼리)
                                    │
                                    ▼
                   MySQL 적재 (link_daily_stats, link_daily_dimension_stats)
```
 
**메인 DB와 리다이렉터 분리**: 리다이렉트를 처리하는 서버(redirector)는 클릭 발생 시 MySQL을 전혀 거치지 않고, Redis(실시간)와 Firehose(원본 저장)로만 이벤트를 흘려보낸다. 
 
**두 개의 통계 소스와 역할 분담**:
- **Redis**: "오늘 하루치" 실시간 수치 조회 전용. 즉시 반영되지만 `is_bot` 필터링이 적용되지 않은 잠정치.
- **Athena → MySQL**: 확정 통계(정산/공식 통계)의 유일한 소스. 원본 로그(S3) 기반이라 `is_bot` 필터링이 가능하고, `link_daily_stats`/`link_daily_dimension_stats`에 적재되는 값이 최종적으로 신뢰하는 값이다.
#### Athena 테이블 정의 (Glue Catalog)
 
Terraform에 `aws_glue_catalog_table.click_events`로 정의되어 있으며, Athena 쿼리에서는 아래 이름을 그대로 사용한다.
 
```
DB명:    snipy_click_logs
테이블명: click_events
```
 
**파티션은 projection이 적용되어 있어 `MSCK REPAIR`나 `ADD PARTITION`이 불필요하다** — 새 파티션(날짜)이 생겨도 자동으로 인식된다:
```
projection.enabled        = true
storage.location.template = "s3://<click_logs 버킷>/year=${year}/month=${month}/day=${day}/"
```
 
**컬럼 정의:**
 
| 컬럼명 | 타입 | 비고 |
|---|---|---|
| event_id | string | 이벤트 고유 id |
| schema_version | int | 로그 스키마 버전|
| link_id | bigint | `links.id`(내부 PK)|
| clicked_at | string | 클릭 발생 시각 |
| visitor_id | string | 방문자 식별 쿠키 UUID|
| language | string | 클라이언트 언어 |
| user_agent | string | User-Agent 원문 |
| device_type | string | 기기 유형 |
| operating_system | string | OS |
| browser | string | 브라우저 |
| referrer | string | 유입 경로 원문 |
| referrer_category | string | 유입 경로 분류값|
| is_bot | boolean | 봇/크롤러 여부|
 
> 개인정보 처리(원본 IP 비저장, `visitor_id` 쿠키 방식, `referrer_category`/`is_bot` 분류)는 redirector 단계에서 이미 가공되어 이 스키마로 들어온다 — 즉 "Athena 집계 단계에서 가공"이 아니라 **redirector가 Firehose로 보내기 전에 이미 가공 완료된 값**이 이 컬럼들에 담긴다.

---
 
### 5. link_daily_stats (일별 통계 집계)
클릭 로그 파이프라인(Athena 집계 결과)을 일 단위로 저장한 테이블
 
| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
|---|---|---|---|---|
| id | BIGINT | PRIMARY KEY AUTO_INCREMENT | - | 집계 row ID |
| link_id | BIGINT | NOT NULL, FK | - | 집계 대상 링크 (links.id) |
| stat_date | DATE | NOT NULL | - | 집계 기준일 |
| click_count | INT | NOT NULL | 0 | 해당일 클릭 수 |
| visitor_count | INT | NOT NULL | 0 | 해당일 순 방문자 수(UV) |
 
#### DDL
```sql
CREATE TABLE link_daily_stats (
    id            BIGINT AUTO_INCREMENT PRIMARY KEY COMMENT '집계 row 식별자',
    link_id       BIGINT   NOT NULL COMMENT '집계 대상 링크 ID (내부 FK)',
    stat_date     DATE     NOT NULL COMMENT '집계 기준일',
    click_count   INT      NOT NULL DEFAULT 0 COMMENT '해당일 클릭 수',
    visitor_count INT      NOT NULL DEFAULT 0 COMMENT '해당일 순 방문자 수 (UV)',
 
    FOREIGN KEY (link_id) REFERENCES links(id),
    UNIQUE KEY uq_link_date (link_id, stat_date),
    CONSTRAINT chk_click_count CHECK (click_count >= 0),
    CONSTRAINT chk_visitor_count CHECK (visitor_count >= 0)
) COMMENT '링크별 일별 클릭/방문자 통계 집계 테이블';
```
 
#### 인덱스
```sql
CREATE INDEX idx_daily_stats_link_date ON link_daily_stats(link_id, stat_date);
```
 
> **설계 노트**: 배치/스트리밍 작업이 `click_events`를 주기적으로 집계해 채워 넣는 테이블. 기간별 조회, 일별 증감률, 링크별 비교 API는 모두 이 테이블만으로 처리되어 대용량 원본 로그를 직접 조회하지 않는다. `click_events`와 달리 장기 보관 가능한 경량 테이블.
 
---
 
### 6. link_daily_dimension_stats (일별 차원 통계 집계)
유입 경로 / 디바이스 / 지역처럼 "하루에 여러 값이 나오는" 통계를 일 단위로 집계한 테이블
 
| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
|---|---|---|---|---|
| id | BIGINT | PRIMARY KEY AUTO_INCREMENT | - | 집계 row ID |
| link_id | BIGINT | NOT NULL, FK | - | 집계 대상 링크 (links.id) |
| stat_date | DATE | NOT NULL | - | 집계 기준일 |
| dimension_type | VARCHAR(20) | NOT NULL | - | 통계 종류 (`referrer` / `device` / `region`) |
| dimension_value | VARCHAR(100) | NOT NULL | - | 실제 값 (예: `instagram`, `mobile`, `seoul`) |
| click_count | INT | NOT NULL | 0 | 해당일·해당 값의 클릭 수 |
 
#### DDL
```sql
CREATE TABLE link_daily_dimension_stats (
    id              BIGINT AUTO_INCREMENT PRIMARY KEY COMMENT '집계 row 식별자',
    link_id         BIGINT       NOT NULL COMMENT '집계 대상 링크 ID (내부 FK)',
    stat_date       DATE         NOT NULL COMMENT '집계 기준일',
    dimension_type  VARCHAR(20)  NOT NULL COMMENT '통계 종류: referrer, device, region',
    dimension_value VARCHAR(100) NOT NULL COMMENT '실제 값 (예: instagram, mobile, seoul)',
    click_count     INT          NOT NULL DEFAULT 0 COMMENT '해당일·해당 값의 클릭 수',
 
    FOREIGN KEY (link_id) REFERENCES links(id),
    UNIQUE KEY uq_dim (link_id, stat_date, dimension_type, dimension_value),
    CONSTRAINT chk_dim_click_count CHECK (click_count >= 0)
) COMMENT '링크별 일별 유입경로/디바이스/지역 분포 집계 테이블';
```
 
#### 인덱스
```sql
CREATE INDEX idx_dim_stats_lookup ON link_daily_dimension_stats(link_id, dimension_type, stat_date);
```
 
> **설계 노트**: 유입경로/디바이스/지역은 하루에 링크 하나당 여러 값(예: instagram 50건, kakaotalk 30건)이 나올 수 있어, `link_daily_stats`처럼 컬럼을 늘리는 방식 대신 "종류(`dimension_type`)+값(`dimension_value`)을 row로 표현"하는 구조



## 테이블 명세

*(작성 예정)*

## 최근 변경사항 (반영 대기)

- `refresh_tokens` 테이블 신규 추가 (카카오 로그인/JWT 구현, V6 마이그레이션) — `id`, `user_id`(FK), `token_hash`, `expires_at`, `created_at`
- `click_events` 테이블 삭제됨 (V5 마이그레이션) — 클릭 로그 파이프라인이 DB를 거치지 않고 `redirect-service → Kinesis → Firehose → S3 → Athena 배치` 구조로 변경
