# CI/CD 파이프라인

> 담당자가 채워주세요.

## CI

- 트리거:
- 서비스별 워크플로: `.github/workflows/ci-management.yml`, `ci-redirect.yml` (예정)
- 검증 항목: (compile / test / lint 등)
## 1. 개요 및 파이프라인 구성

## 1. 개요 및 파이프라인 구성
 
본 프로젝트는 모노레포 구조에서 변경된 경로(paths)에 따라 필요한 빌드·테스트 및 배포 작업만 독립적으로 수행하도록 GitHub Actions 워크플로우가 구성되어 있습니다.
 
```
[PR / Push (develop, main)]
  ├─ Global      ── Secret Scan (민감 .env 커밋 차단)
  ├─ Backend     ── Redirect / Management Service CI
  │                    └─ [Test] DB 마이그레이션 & 단위/통합 테스트 (Service Container 활용)
  │                    └─ [Build & Push (Push Only)] 멀티스테이지 Docker 빌드 → AWS ECR → Kustomize 태그 갱신 (GitOps)
  └─ Frontend    ── Frontend CI
                       └─ [Build] Node.js 빌드 및 Artifact 업로드
                       └─ [Deploy (Push Only)] S3 정적 호스팅 업로드 & CloudFront 캐시 무효화
```
 
## 2. 워크플로우별 상세 명세
 
### ① 공통 보안 검사 (CI)
 
- **파일 경로**: `.github/workflows/ci.yml` (또는 통합 파일)
- **트리거**: `main`, `develop` 대상 Push 및 PR
- **주요 역할**: 로컬 환경 변수 파일(`.env`, `.env.local`, `.env.production` 등)이 실수로 Git에 커밋되었는지 검사하고, 발견 시 즉시 작업을 중단(`exit 1`)시킵니다.
### ② 백엔드 서비스 (Redirect Service CI / Management Service CI)
 
두 백엔드 서비스는 동일한 CI/CD 아키텍처 패턴을 공유합니다.
 
**감지 경로:**
- Redirect: `src/redirect-service/**`, `.github/workflows/redirect-ci.yml`
- Management: `src/management-service/**`, `.github/workflows/management-ci.yml`
**Jobs & 프로세스:**
 
**`test` Job (PR & Push 공통)**
- Service Containers: 테스트 전용 독립 MySQL 8.0 및 Redis 7 컨테이너 기동 (Health check 포함)
- 마이그레이션: `src/db/run-migration.sh --allow-non-utc`를 실행하여 스키마 사전 구성
- 테스트 실행: `./gradlew test` 수행 (빌드는 Dockerfile 멀티스테이지에 위임하여 중복 컴파일 방지)
- 리포트 보관: 테스트 실패 시 원인 파악을 위해 `upload-artifact`로 테스트 리포트 5일간 보관
**`build-and-push` Job (Push 이벤트만 실행)**
- AWS OIDC 인증: IAM Role(`arn:aws:iam::834922934330:role/snipy-github-actions-ci`)을 통한 비정적 키 기반 인증
- Docker Build & Push: 멀티스테이지 빌드로 생성된 이미지를 Amazon ECR에 `github.sha` 및 `latest` 태그로 푸시
- GitOps 연동: Kustomize(`infra/k8s/base/kustomization.yaml`)의 이미지 태그를 갱신하고 커밋/푸시하여 ArgoCD 자동 배포 트리거
### ③ 프론트엔드 (Frontend CI)
 
- **감지 경로**: `src/frontend/**`, `.github/workflows/frontend-ci.yml`
**Jobs & 프로세스:**
 
**`build` Job (PR & Push 공통)**
- Node.js 20 환경에서 `npm ci` 후 `npm run build` 실행
- 빌드 산출물(`dist/`)을 Artifact로 업로드 (보관 기간: 1일)
**`deploy` Job (Push 이벤트만 실행)**
- **S3 정적 배포**:
  - 해시된 정적 자산(JS/CSS): `max-age=31536000, immutable` 장기 캐시 적용
  - `index.html`: 최신 배포 반영을 위해 `no-cache, no-store` 캐시 방지 정책 적용
- **CloudFront**: `/*` 경로에 대해 즉시 캐시 무효화(Invalidation) 실행
## 3. 필수 GitHub Secrets & Variables
 
파이프라인 정상 동작을 위해 GitHub Repository의 `Secrets and variables > Actions`에 등록되어야 하는 항목입니다.
 
| 구분 | 이름 | 설명 | 사용 워크플로우 |
|---|---|---|---|
| Secret | `BOT_PUSH_TOKEN` | Kustomize 태그 갱신 커밋을 Push하기 위한 GitHub PAT | Redirect / Management CI |
| Secret | `API_BASE_URL` | 프론트엔드 API 엔드포인트 URL (`VITE_API_BASE_URL`) | Frontend CI |
| Secret | `KAKAO_CLIENT_ID` | 카카오 OAuth Client ID (`VITE_KAKAO_CLIENT_ID`) | Frontend CI |
| Secret | `KAKAO_REDIRECT_URI` | 카카오 OAuth Redirect URI (`VITE_KAKAO_REDIRECT_URI`) | Frontend CI |
| Secret | `FRONTEND_S3_BUCKET` | 프론트엔드 빌드 정적 파일이 업로드될 AWS S3 버킷명 | Frontend CI |
| Secret | `CLOUDFRONT_DISTRIBUTION_ID` | 캐시 무효화를 수행할 CloudFront Distribution ID | Frontend CI |
 
## 4. 유지보수 및 참고사항
 
- **AWS 인증**: 정적 IAM Key 대신 GitHub OIDC 방식을 사용하므로 장기 자격증명 교체 작업이 불필요합니다.
- **타임존 검증 우회**: GitHub Actions의 MySQL Service Container 제약으로 인해 CI 환경에서는 마이그레이션 시 `--allow-non-utc` 플래그를 사용하여 실행됩니다 (실제 운영 환경은 UTC 고정).
- **동시성 충돌 방지**: GitOps 이미지 태그 갱신 스텝에는 동시 커밋 충돌을 대비한 지연 재시도(Retry Loop, 최대 5회) 로직이 포함되어 있습니다.
 

## CD

- 배포 대상: (EKS)
- 배포 방식: (ArgoCD? GitHub Actions?)
- 환경 구분: (dev / staging / prod)

## 참고

- PR 머지 조건: 1 approval + CI 통과 (`main`은 2 approval + CODEOWNERS)
