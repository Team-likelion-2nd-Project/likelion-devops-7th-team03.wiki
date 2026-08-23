# CI/CD 파이프라인 (GitHub Actions / ArgoCD GitOps)

> 관련 이슈: #130, #132, #133, #136, #140, #152, #155, #172, #173, #176, #183, #185, #187, #188 외 다수
> 관련 경로: `.github/workflows/*`, `infra/argocd/*`, `infra/k8s/{base,overlays}`

## 1. 개요

GitHub Actions가 CI(빌드/테스트/이미지 푸시)를, ArgoCD가 CD(클러스터 반영)를 담당하며 둘은 Kustomize 이미지 태그 갱신 커밋을 매개로 연결된다. dev는 `develop` 브랜치를, prod는 `main` 브랜치를 각각 추적하고, 두 환경 사이의 승격은 GitHub PR로만 이루어진다.

- 백엔드(management-service, redirect-service): `test` → `build-and-push`(ECR, OIDC) → Kustomize 이미지 태그 커밋 → ArgoCD selfHeal
- 프론트엔드: `build`(Vite) → `deploy`(S3 sync + CloudFront invalidation), ArgoCD 관여 없음(정적 파일이라 GitOps 동기화 대상이 아님)
- 시크릿 주입: Secrets Manager → External Secrets Operator → K8s Secret (애플리케이션 코드/AWS 콘솔 값을 코드 커밋 없이 실시간 반영)

## 2. CI/CD 흐름

```
[PR/Push]
  ├─ Secret Scan (전역)
  ├─ management-ci.yml / redirect-ci.yml
  │    test job (PR+Push): MySQL/Redis 서비스 컨테이너 + 마이그레이션 + 단위테스트
  │    build-and-push job (Push만): OIDC로 ECR push → kustomization.yaml 이미지 태그 갱신 커밋(재시도 루프)
  └─ frontend-ci.yml
       build job (PR+Push): Vite 빌드 → Artifact 업로드
       deploy job (Push만): S3 sync + CloudFront invalidation

[develop push] → ArgoCD(dev, root-app-dev.yaml) 자동 sync → dev 클러스터 반영
[main push]    → ArgoCD(prod, root-app-prod.yaml) 자동 sync → prod 클러스터 반영
```

develop → main 승격은 PR로만 가능하며(브랜치 보호), squash merge만 허용되는 저장소 설정이라 승격할 때마다 커밋 히스토리 연결이 끊기고 대규모 diff가 발생한다 (5.6 참고).

## 3. 구성 요소

### 3.1 GitOps 구조

```
infra/argocd/
├── root-app-dev.yaml   (targetRevision: develop, path: infra/argocd/dev)
├── root-app-prod.yaml  (targetRevision: main,    path: infra/argocd/prod)
├── dev/    snipy-dev.yaml, observability.yaml
└── prod/   snipy-prod.yaml, observability.yaml

infra/k8s/
├── base/                  (Deployment/Service/Ingress/HPA/CronJob/ServiceMonitor 등 공통)
└── overlays/{dev,prod}/   (kustomization.yaml + patch-*.yaml + external-secrets.yaml)
```

dev/prod는 App-of-Apps 루트를 별도 파일로 분리한다 (5.3 사고 이후 확정된 구조). base는 원칙적으로 prod 값을 기준으로 작성하고, dev는 필요한 항목만 patch로 오버라이드하는 게 목표였으나, 실제로는 파일마다 어느 쪽 값이 base에 들어있는지가 일관되지 않아 신규 환경을 만들 때마다 dev/prod overlay 디렉토리를 나란히 비교해 빠진 patch를 확인해야 했다 (5.4 참고).

### 3.2 시크릿 관리 (ESO)

```
Secrets Manager (${cluster_name}/rds/*, ${cluster_name}/app/*, ${cluster_name}/cloudfront/*)
    → ClusterSecretStore(aws-secrets-manager, IRSA)
    → ExternalSecret(management-service-secrets, redirect-service-secrets, grafana-admin-credentials)
    → K8s Secret → Pod envFrom / Helm existingSecret
```

### 3.3 GitHub Actions Secrets

| 이름 | 설명 |
| --- | --- |
| `BOT_PUSH_TOKEN` | Kustomize 태그 갱신 커밋을 push하기 위한 GitHub PAT |
| `API_BASE_URL` / `PROD_API_BASE_URL` | 프론트엔드 API 엔드포인트 |
| `KAKAO_CLIENT_ID` | 카카오 OAuth Client ID (dev/prod 공용, 같은 Kakao 앱 사용) |
| `KAKAO_REDIRECT_URI` / `PROD_KAKAO_REDIRECT_URI` | 카카오 OAuth Redirect URI |
| `FRONTEND_S3_BUCKET` / `PROD_FRONTEND_S3_BUCKET` | 프론트 정적 파일 업로드 대상 S3 버킷 |
| `CLOUDFRONT_DISTRIBUTION_ID` / `PROD_CLOUDFRONT_DISTRIBUTION_ID` | 캐시 무효화 대상 CloudFront 배포 ID |

dev/prod 값이 다른 항목만 `PROD_` 접두사로 분리하고, 워크플로우 안에서 `github.ref_name == 'main'` 조건식으로 분기한다 (4.1 참고).

## 4. 설계 결정 & 트레이드오프

### 4.1 GitHub Actions ↔ AWS 인증: OIDC + 브랜치 조건식

정적 IAM 키 대신 GitHub OIDC로 `sts:AssumeRoleWithWebIdentity`를 사용한다. IAM Role의 trust policy는 `sub` claim을 `repo:ORG/REPO:ref:refs/heads/{develop,main}`으로 제한한다.

dev/prod 환경별로 다른 값(S3 버킷, API URL 등)을 프론트 빌드에 주입해야 했는데, 두 가지 방식을 검토했다.

| 방식 | 장점 | 단점 |
| --- | --- | --- |
| GitHub Environments(`environment:` 키) | GitHub 네이티브 기능(승인 게이트 등) 사용 가능 | OIDC sub claim이 `environment:{name}` 형식으로 바뀌어 기존 trust policy와 충돌 (5.5 참고) |
| **`github.ref_name` 조건식(채택)** | trust policy 변경 불필요, 워크플로우 파일 하나로 유지 | GitHub Environments의 승인 게이트 등 부가 기능은 못 씀 |

이미 한 번 trust policy 문제를 겪은 뒤라, 안정성을 우선해 조건식 방식을 택했다.

### 4.2 App-of-Apps 루트를 환경별로 분리

ArgoCD의 App-of-Apps 패턴에서 루트 Application을 단일 파일로 공유할지, 환경별로 나눌지 검토했다. 처음엔 단일 파일로 시작했으나, dev 전용으로 하드코딩된 루트를 prod에 그대로 적용했다가 dev 리소스가 prod 클러스터에 생성될 뻔한 사고를 겪은 뒤(5.3 참고) 환경별 분리를 표준으로 확정했다.

## 5. 트러블슈팅

### 5.1 ESO ExternalSecret CRD 버전 불일치

- **증상**: `failed to discover server resources for group version external-secrets.io/v1beta1`.
- **원인**: 설치된 ESO 버전의 CRD가 `v1beta1: served=false`, `v1`만 서빙.
- **해결**: `ClusterSecretStore`/`ExternalSecret` 매니페스트의 `apiVersion`을 `v1beta1` → `v1`로 전면 수정.

### 5.2 kube-prometheus-stack CRD 수동 부트스트랩 누락

- **증상**: observability Application 배포 시 `failed to discover server resources for group version monitoring.coreos.com/v1`로 계속 실패.
- **원인**: Helm 값에 `crds.enabled: false`로 설정되어 있음 (Prometheus/Alertmanager CRD가 커서 ArgoCD sync 결과가 etcd 메시지 크기 2MB를 넘어 상태 기록 자체가 실패하는 걸 피하려는 의도적 설계) — CRD는 차트 밖에서 별도로 먼저 설치해야 하는데, 이 수동 단계가 문서화되어 있지 않아 신규 환경에서 매번 누락됨.
- **부수적으로 함께 겪은 문제**: `monitoring` 네임스페이스가 없는 상태에서 Helm PreSync 훅(ServiceAccount/Role 등)이 먼저 실행되려다 실패 — `CreateNamespace=true` 옵션이 있어도 훅 실행 시점보다 네임스페이스 생성이 늦어질 수 있었음.
- **해결**: 차트가 고정한 버전에 대응하는 공식 CRD 원본을 미리 `kubectl apply --server-side`로 설치하고, 네임스페이스도 선제적으로 생성하는 절차를 신규 환경 부트스트랩에 포함.

### 5.3 ArgoCD root-app이 dev 전용으로 하드코딩되어 prod에 적용 시 dev 리소스를 관리하려 함

- **증상**: prod 클러스터에 root-app을 적용했더니 dev용 Application들이 떠버림. selfHeal이 걸려있어 방치 시 prod 클러스터 안에 dev 리소스가 실제로 생성될 뻔함.
- **원인**: App-of-Apps 루트 파일이 `path`/`targetRevision` 모두 dev 값으로 하드코딩된 단일 파일이었음 — 처음부터 dev 전용으로만 작성되고 prod용으로 일반화되지 않았음.
- **해결**: selfHeal 발동 전 긴급 제거 후, 루트를 환경별 파일로 분리해 각각 올바른 `path`/`targetRevision` 지정 (4.2 참고).

### 5.4 base 매니페스트가 환경마다 다른 쪽 값을 하드코딩하고 있어 patch 필요 여부가 파일마다 다름

- **증상**: prod 최초 배포 시 Ingress가 dev의 ACM 인증서/보안그룹을 참조하려 함. 반대로 일부 ServiceAccount 매니페스트는 이미 prod 값이 base에 들어있어 dev만 patch가 필요했음.
- **원인**: base 매니페스트가 작성 시점/작성자에 따라 dev 값과 prod 값이 섞여서 하드코딩됨 — 일관된 규칙이 없었음.
- **해결**: 파일별로 실제 값을 하나하나 확인해 필요한 patch만 작성. dev/prod overlay 디렉토리를 나란히 비교하는 방식이 빠진 파일을 찾는 가장 확실한 방법이었다.

### 5.5 GitHub Actions `environment:` 사용 시 OIDC trust policy 불일치

- **증상**: 프론트 배포 job에서 `Could not assume role with OIDC: Not authorized`.
- **원인**: job에 `environment: production`이 지정되면 OIDC 토큰의 `sub` claim이 `ref:refs/heads/...` 대신 `environment:production` 형식으로 바뀌는데, IAM Role의 trust policy는 `ref:` 형식만 허용하고 있었음.
- **해결**: `environment:` 키 제거하고 `github.ref_name` 조건식으로 대체 (4.1 참고).

### 5.6 develop→main 승격 시 squash merge로 인한 히스토리 단절 및 대규모 충돌

- **증상**: 작은 변경 하나 승격인데 GitHub이 수십 개 커밋/수백 개 파일 변경으로 표시하고 자동 병합이 안 됨.
- **원인**: 이전 승격이 squash merge로 처리되어, main의 새 커밋이 develop의 커밋 그래프와 부모-자식 관계로 연결되지 않음 — 이후 비교마다 git이 진짜 공통 조상(최초 커밋)까지 거슬러 올라가 전체를 다시 diff함.
- **실제 충돌 지점은 항상 두 가지 패턴으로 좁혀졌다**:
  1. Kustomize 이미지 태그 — merge 완료 직후 main push가 CI를 재트리거해 최신 태그로 다시 자동 갱신되므로 main 쪽 값을 선택해도 안전함.
  2. 새로 추가한 리소스/patch 한 줄 — 이건 develop 쪽 값을 선택해야 승격하려던 변경사항이 실제로 반영됨.
- **해결**: 충돌 해결 커밋은 반드시 새 브랜치로 분리해서 처리 — 그 자리에서 develop 브랜치에 직접 커밋하는 옵션을 선택하면, 충돌 해결 내용(예: main의 옛날 이미지 태그)이 develop에 역으로 반영되어 dev 환경이 구버전으로 롤백되는 부작용이 생긴다.
- **회귀 방지**: 이 저장소는 squash merge만 허용하도록 설정되어 있어 근본 해결은 안 됨

### 5.7 prod 애플리케이션 파드 CreateContainerConfigError

- **증상**: 배포 직후 파드가 `CreateContainerConfigError`로 기동 실패.
- **원인**: 애플리케이션이 참조하는 K8s Secret 자체가 존재하지 않았음 — 이를 생성하는 `ExternalSecret` 매니페스트가 애초에 prod overlay에 없었음 (5.4와 같은 근본 원인).
- **부수 문제**: `ExternalSecret`을 추가한 뒤에도 일부 시크릿은 동기화 에러 — Secrets Manager에 컨테이너만 만들어지고 실제 값(버전)이 한 번도 채워지지 않은 상태였음.
- **해결**: 누락된 `external-secrets.yaml` 작성. dev와 동일한 외부 서비스(카카오 앱)를 쓰는 시크릿은 dev의 실제 값을 그대로 prod로 복사.

## 6. 완료 조건 검증 / 체크리스트

- ✅ CI(OIDC)→ECR→ArgoCD selfHeal까지 이미지 배포 파이프라인 end-to-end 검증
- ✅ dev/prod 각각 ArgoCD·ESO·kube-prometheus-stack 정상 구축, App-of-Apps 환경별 분리 완료
- ✅ 프론트엔드 dev/prod 시크릿 분기 배포 검증
