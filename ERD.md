# ERD

> ⚠️ 이 문서는 뼈대만 생성된 상태입니다. 최근 변경사항(카카오 로그인 구현으로 추가된 `refresh_tokens` 테이블 등)을 담당자에게 전달 후 상세 내용을 작성할 예정입니다.

## 데이터베이스 구성

- **MySQL**: 영구 데이터 저장(로컬 개발)
- **Redis**: 임시 데이터 및 캐시
- **RDS**: 영구 데이터 저장(배포)
- **S3**: 리다이렉트 로그데이터

## ERD 다이어그램

*(작성 예정)*

## 테이블 명세

*(작성 예정)*

## 최근 변경사항 (반영 대기)

- `refresh_tokens` 테이블 신규 추가 (카카오 로그인/JWT 구현, V6 마이그레이션) — `id`, `user_id`(FK), `token_hash`, `expires_at`, `created_at`
- `click_events` 테이블 삭제됨 (V5 마이그레이션) — 클릭 로그 파이프라인이 DB를 거치지 않고 `redirect-service → Kinesis → Firehose → S3 → Athena 배치` 구조로 변경
