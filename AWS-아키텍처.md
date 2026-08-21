# 링크 단축 서비스 — AWS 아키텍처 설명 (v14)

- 리전: `ap-southeast-1`
- 배포 성격: 2주 한시 데모 배포 (상시 운영 아님)

> **v14 변경점 (v13 대비)**: 클릭 이벤트 파이프라인 서술이 실제 코드와 달라서 전면 수정. Redis Stream(XADD/XREADGROUP)과 별도 릴레이 워커 Pod/CronJob은 실제로 존재하지 않음 — `redirect-service` 내부의 독립된 비동기 리스너 2개가 각각 Redis 실시간 카운터와 Firehose 전송을 직접 처리함. 노드 수(×2→min3/desired3/max5)와 오토스케일링 섹션도 실제 Terraform/K8s 설정 기준으로 채움. 관측성에 Prometheus/Grafana(kube-prometheus-stack) 추가. 그동안 빠져있던 **프론트엔드(S3+CloudFront 정적 호스팅) 경로를 6번 섹션으로 신규 추가** — v13까지는 백엔드/데이터 파이프라인만 다루고 있었음.

## 1. 전체 구성 요약

| 계층 | 구성 요소 |
| --- | --- |
| 엣지/CDN | Route 53 → CloudFront(+WAF Web ACL) |
| 진입점 | Internet Gateway → ALB (Multi-AZ, HTTPS:443) |
| 컴퓨트 | EKS Managed Node Group (Worker Node, Cluster Autoscaler: min 3 / desired 3 / max 5) — management-service / redirect-service Deployment + HPA, 통계 배치 집계(Athena) CronJob |
| 캐시 | ElastiCache Redis Replication Group (Primary / Replica) |
| DB | RDS MySQL Multi-AZ (Primary / Standby, 동기 복제) |
| 클릭 이벤트 파이프라인 | redirect-service(비동기 이벤트 리스너, 인메모리 큐) → Kinesis Data Firehose PutRecord(단건, Direct PUT) → S3 → (별도 주기, EKS CronJob 트리거) Athena + Glue Data Catalog → RDS UPSERT |
| 관측성 | CloudWatch Logs/Metrics, CloudTrail, VPC Flow Logs, ALB 액세스 로그 + **kube-prometheus-stack(Prometheus/Grafana, EKS 내부 배포, ArgoCD로 Helm 관리)** — ServiceMonitor가 management-service/redirect-service Pod를 스크레이핑, Grafana 어드민 자격증명은 Secrets Manager→ExternalSecret으로 자동 발급 |
| 보안/비밀 관리 | Secrets Manager, ACM(us-east-1 CloudFront용 / ap-southeast-1 ALB용), WAF Web ACL |
| 프론트엔드(별도 경로) | Route 53(`app.snipy.life`) → CloudFront(별도 배포, WAF 미적용) → S3(OAC로 잠금) — 정적 SPA, 서버 없음 |

## 2. 요청 흐름

### 동기 흐름 (1-7)
1. 사용자 → Route 53 DNS 조회
2. Route 53 → CloudFront Alias 레코드
3. CloudFront → IGW (캐시 미스 시 오리진 요청, `X-Origin-Verify` 커스텀 헤더 부착)
4. IGW → ALB, HTTPS:443 유입
5. ALB → EKS Worker Node(AZ-A/AZ-B), :8080 (ALB Target Type: IP, Pod 직접 라우팅)
6. Worker Node(redirect-service) → ElastiCache에서 원본 URL 조회 (짧은 링크 → 원본 URL 캐시 lookup)
7. 캐시 미스 시 RDS Primary로 직접 조회 → 302 응답 즉시 반환 (아래 8-9는 응답과 완전히 분리된 비동기 처리)

### 비동기 — 실시간 수집 (8, 응답 경로와 무관)
8. redirect-service 내부의 **독립된 비동기 리스너 2개**가 클릭 이벤트를 동시에 소비 (Redis Stream 없음, 별도 워커/CronJob 없음 — 같은 Pod 내 스레드풀에서 처리)
   - 8a. `RealtimeStatsRecorder`: 클릭 이벤트를 최대 5초 인메모리 버퍼링 → 5초마다 Redis Lua 스크립트 1회 실행으로 `INCR`(오늘 클릭수) + `PFADD`(HyperLogLog, 오늘 고유방문자) 를 파이프라인 처리
   - 8b. `FirehoseClickEventPublisher`: 클릭 이벤트를 건별로 즉시 `Firehose.putRecord()`로 전송 (단건, 재시도 없음, 실패해도 로깅만 하고 리다이렉트엔 영향 없음)

### 비동기 — S3 적재 & 배치 집계 (9-12, 별도 주기)
9. Kinesis Data Firehose → S3 적재 (버퍼링 기준 배치)
10. EKS CronJob(`athena-batch`) → Athena 쿼리 실행 요청 (NAT 경유)
11. Athena → (a) Glue Data Catalog 조회 / (b) S3 데이터 스캔
12. Athena → EKS로 쿼리 결과 반환 → RDS Primary UPSERT (직접 연결)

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

**노드 레벨 — Cluster Autoscaler**
- EKS Managed Node Group: min 3 / desired 3 / max 5
- 평균 CPU 사용률 기준 스케일아웃/인, 헬스체크 실패 노드 자동 교체

**Pod 레벨 — HPA (서비스별 개별 설정)**

| 서비스 | minReplicas | maxReplicas | 스케일 기준 |
| --- | --- | --- | --- |
| management-service | 2 | 4 | CPU 평균 사용률 70% |
| redirect-service | 2 | 6 | CPU 평균 사용률 70% |

## 5. TLS 인증서

- CloudFront용: ACM (**us-east-1** 고정 — CloudFront 리전 제약)
- ALB용: ACM (**ap-southeast-1**, 서비스 리전)

## 6. 프론트엔드 정적 호스팅 (백엔드와 완전히 분리된 별도 경로)

`snipy.life`(백엔드 API/리다이렉트, 위 1~6번 전부)와 `app.snipy.life`(프론트엔드)는 서로 다른 CloudFront 배포·다른 오리진을 씁니다. ALB/EKS를 전혀 거치지 않습니다.

**요청 흐름**
```
사용자 → Route 53(app.snipy.life) → CloudFront(프론트 전용 배포) → S3(OAC로 잠김)
```
- S3 버킷: `snipy-dev-cluster-frontend-team03` — `block_public_acls/block_public_policy` 전부 true, 버킷 정책으로 **이 CloudFront 배포(OAC)만** `s3:GetObject` 허용
- OAC: `snipy-dev-cluster-frontend-oac` (레거시 OAI 아님)
- ACM 인증서: **us-east-1**, 프론트 전용 — ALB용 `snipy.life` 인증서(modules/edge)와 별개 발급 (같이 쓰면 배포 단위가 얽혀서 분리)
- CloudFront 캐시: 관리형 정책 `Managed-CachingOptimized` 사용. 실제 캐시 기간은 **배포 스크립트가 결정** — 해시 붙은 JS/CSS는 `max-age=31536000, immutable`, `index.html`은 `no-cache, no-store, must-revalidate`로 업로드 시점에 헤더를 직접 지정
- SPA 라우팅: React Router가 클라이언트에서 처리하는 경로는 S3에 실제 파일이 없어 CloudFront가 403(OAC 차단)을 돌려주는데, `custom_error_response`로 403/404를 전부 `200 + /index.html`로 치환해서 새로고침해도 라우팅이 깨지지 않게 함
- **WAF 미적용** — 백엔드 CloudFront(modules/edge)와 달리 이 배포엔 WAF Web ACL이 붙어있지 않음

**CI/CD — GitOps 아님, 단일 워크플로우**
- `.github/workflows/frontend-ci.yml`: `build` job(Vite 빌드) → `deploy` job(push 이벤트에서만, PR은 빌드 검증까지만)
- GitHub OIDC로 `arn:aws:iam::834922934330:role/snipy-github-actions-ci` 역할 assume (장기 액세스 키 없음)
- `aws s3 sync --delete`로 해시 파일 업로드(`--exclude index.html`, 1년 캐시) 후 `index.html`만 별도로 no-cache 업로드
- 이어서 CloudFront invalidation(`/*`) 실행
- ArgoCD가 관여하지 않음 — S3는 k8s 리소스가 아니라 GitOps 동기화 대상이 될 수 없어서, 백엔드(빌드→ECR push→ArgoCD sync 2단계)와 다르게 **빌드+배포가 GitHub Actions 하나로 끝남**

## 7. DR 전략 (로드맵 — 현재 미적용)

- RDS 자동 백업 스냅샷 → 2차 리전(ap-northeast-1) 복사
- S3 Cross-Region Replication (스냅샷/로그)
- Route 53 Health Check 기반 Failover 라우팅 (2차 리전 스탠바이 구성 후 적용)
- RTO/RPO 목표치는 추후 정의 예정


[AWS_v14.md](https://github.com/user-attachments/files/31287488/AWS_v14.md)

[link_shortener_aws_architecture_v14.drawio](https://github.com/user-attachments/files/31287486/link_shortener_aws_architecture_v14.drawio)
