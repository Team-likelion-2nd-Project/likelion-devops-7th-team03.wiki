# 링크 단축 서비스 — AWS 아키텍처 설명 (v13)

- 리전: `ap-southeast-1`
- 배포 성격: 2주 한시 데모 배포 (상시 운영 아님)

## 1. 전체 구성 요약

| 계층 | 구성 요소 |
| --- | --- |
| 엣지/CDN | Route 53 → CloudFront(+WAF Web ACL) |
| 진입점 | Internet Gateway → ALB (Multi-AZ, HTTPS:443) |
| 컴퓨트 | EKS Managed Node Group (Worker Node ×2, AZ당 1개) — management-service / redirect-service Deployment + HPA, 통계 집계·Redis→Firehose 릴레이 CronJob |
| 캐시 | ElastiCache Redis Replication Group (Primary / Replica) |
| DB | RDS MySQL Multi-AZ (Primary / Standby, 동기 복제) |
| 클릭 이벤트 파이프라인 | Redis Stream(원본 클릭 로그 버퍼) → 워커 Pod(EKS CronJob, Direct PUT) → Kinesis Data Firehose → S3 → (EKS CronJob 트리거) Athena + Glue Data Catalog → RDS UPSERT |
| 관측성 | CloudWatch Logs/Metrics, CloudTrail, VPC Flow Logs, ALB 액세스 로그 |
| 보안/비밀 관리 | Secrets Manager, ACM(us-east-1 CloudFront용 / ap-southeast-1 ALB용), WAF Web ACL |

## 2. 요청 흐름

### 동기 흐름 (1-7)
1. 사용자 → Route 53 DNS 조회
2. Route 53 → CloudFront Alias 레코드
3. CloudFront → IGW (캐시 미스 시 오리진 요청, `X-Origin-Verify` 커스텀 헤더 부착)
4. IGW → ALB, HTTPS:443 유입
5. ALB → EKS Worker Node(AZ-A/AZ-B), :8080 (ALB Target Type: IP, Pod 직접 라우팅)
6. Worker Node → ElastiCache 캐시 조회
   - AZ-A: 조회 + 클릭 카운터 증가(Redis INCR) + 클릭 로그 스트림 적재(Redis XADD)를 Primary에서 함께 처리
   - AZ-B: 6a) 로컬 Replica에서 조회 / 6b) 카운터 증가(INCR) + 스트림 적재(XADD)는 Primary로 원격 기록
7. 캐시 미스 시 RDS Primary로 직접 조회

### 비동기 — 실시간 수집 (8-10)
8. 워커 Pod(EKS CronJob) → ElastiCache Redis Stream 읽기 (XREADGROUP, 주기적 폴링)
9. 워커 Pod → Kinesis Data Firehose PutRecordBatch 전송 (Direct PUT, NAT 경유)
10. Firehose → S3 적재 (버퍼링 기준 배치)

### 비동기 — 배치 집계 (11-14, 별도 주기)
11. EKS CronJob → Athena 쿼리 실행 요청 (NAT 경유)
12. Athena → (a) Glue Data Catalog 조회 / (b) S3 데이터 스캔
13. Athena → EKS로 쿼리 결과 반환
14. EKS → RDS Primary UPSERT (직접 연결)

### 백업/복제 (상시)
- RDS Primary ↔ Standby: 동기 복제 (Multi-AZ)
- ElastiCache Primary ↔ Replica: 비동기 복제 (Replication Group)
- RDS → S3: 자동 스냅샷

## 3. 네트워크 & 보안 그룹 체이닝

- ALB-SG: 인바운드 TCP 443 — CloudFront 프리픽스 리스트(`pl-cloudfront`)만 허용
- `ALB-SG → app-sg:8080 → db-sg:3306(RDS 직접) / cache-sg:6379`
- `eks-sg → db-sg:3306(RDS 직접)` — EKS CronJob의 배치 UPSERT 경로
- Private Subnet 아웃바운드는 NAT Gateway만 허용 (AWS 관리형 서비스 접근도 NAT 경유, PrivateLink 미사용)
- 관리 접근: SSM Session Manager (Bastion 없음)
- DB 자격증명: Secrets Manager 관리(자동 교체)
- ALB 오리진 보호: CloudFront 프리픽스 리스트(SG) + `X-Origin-Verify` 커스텀 헤더 검증(ALB 리스너 규칙)

## 4. 오토스케일링

확인 필요

## 5. TLS 인증서

- CloudFront용: ACM (**us-east-1** 고정 — CloudFront 리전 제약)
- ALB용: ACM (**ap-southeast-1**, 서비스 리전)

## 6. DR 전략 (로드맵 — 현재 미적용)

- RDS 자동 백업 스냅샷 → 2차 리전(ap-northeast-1) 복사
- S3 Cross-Region Replication (스냅샷/로그)
- Route 53 Health Check 기반 Failover 라우팅 (2차 리전 스탠바이 구성 후 적용)
- RTO/RPO 목표치는 추후 정의 예정

 
[link_shortener_aws_architecture_v13.drawio](https://github.com/user-attachments/files/31020898/link_shortener_aws_architecture_v13.drawio)

[AWS_아키텍처.md](https://github.com/user-attachments/files/31020902/AWS_.md)

