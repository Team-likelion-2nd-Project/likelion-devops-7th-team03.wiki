# CI/CD 파이프라인

> 담당자가 채워주세요.

## CI

- 트리거:
- 서비스별 워크플로: `.github/workflows/ci-management.yml`, `ci-redirect.yml` (예정)
- 검증 항목: (compile / test / lint 등)

## CD

- 배포 대상: (EKS)
- 배포 방식: (ArgoCD? GitHub Actions?)
- 환경 구분: (dev / staging / prod)

## 참고

- PR 머지 조건: 1 approval + CI 통과 (`main`은 2 approval + CODEOWNERS)
