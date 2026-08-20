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

## 테이블 명세

*(작성 예정)*

## 최근 변경사항 (반영 대기)

- `refresh_tokens` 테이블 신규 추가 (카카오 로그인/JWT 구현, V6 마이그레이션) — `id`, `user_id`(FK), `token_hash`, `expires_at`, `created_at`
- `click_events` 테이블 삭제됨 (V5 마이그레이션) — 클릭 로그 파이프라인이 DB를 거치지 않고 `redirect-service → Kinesis → Firehose → S3 → Athena 배치` 구조로 변경
