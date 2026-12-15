# synapse-gitops

> **AWS 운영 중단 중** · 2026-12-15에 Synapse 전용 배포 자원을 정리했다.
> [운영 인계서](docs/superpowers/HANDOFF_2026-12-16.md)에서 복구 가능 범위와 재개 순서를 먼저 확인한다.
> 중단 기간에는 [로컬 Kubernetes](local-k8s/README.md)를 사용한다.

Argo CD ApplicationSet과 Kustomize로 백엔드 5개, 프론트엔드, Gateway의 배포 구성을 관리한다.

## 디렉토리

```
synapse-gitops/
├── apps/                          # Kustomize manifest (5개 svc × base + overlays/{dev,staging,prod})
├── argocd/                        # ArgoCD AppProject + ApplicationSet + bootstrap
│   ├── projects.yaml
│   ├── applicationset.yaml
│   └── bootstrap/
├── infra/aws/dev/                 # dev 환경 Terraform (EKS + VPC + RDS + ArgoCD)
├── scripts/
│   ├── bootstrap-argocd.sh        # ArgoCD 1회 부트스트랩 (admin 회전 + ApplicationSet 적용)
│   └── setup-branch-protection.sh # main 브랜치 보호 룰 적용
├── .github/workflows/             # CI (validate-manifests, parse-workflow)
└── docs/                          # 가이드 + project-management
```

## 재구축 시 적용할 환경 구성

| 환경 | 외부 노출 | TLS | 자동 sync |
|---|---|---|---|
| dev | ALB → Gateway | ACM 인증서 필요 | 자동 |
| staging | ALB → 서비스별 호스트 | ACM 인증서 필요 | 자동 |
| prod | 진입 경로 미정 | 미정 | 수동 |

도메인 + ACM 적용은 [docs/argocd-tls-migration.md](docs/argocd-tls-migration.md) 참조.

## 신규 환경 부트스트랩 (1회 실행)

아래는 과거 실행 예시다. [재구축 전 점검](docs/runbooks/troubleshooting-infra.md#10-장기-중단-후-재구축)을 마치기 전에는 실행하지 않는다. 원격 상태 저장소도 삭제됐다.

```bash
# 1) AWS 크레덴셜
aws configure  # region: ap-northeast-2

# 2) 인프라 생성
cd infra/aws/dev
cp terraform.tfvars.example terraform.tfvars  # 변수 채우기
terraform init && terraform apply
cd ../../..

# 3) kubeconfig
aws eks update-kubeconfig --name synapse-dev --region ap-northeast-2

# 4) ArgoCD 부트스트랩
bash scripts/bootstrap-argocd.sh

# 5) 브랜치 보호
REVIEWS=0 bash scripts/setup-branch-protection.sh
```

자세한 절차/검증은 [scripts/bootstrap-argocd.sh](scripts/bootstrap-argocd.sh)의 8단계 로그 참조.

## CI 검증

PR이 올라오면 `.github/workflows/validate-manifests.yml`이 자동 실행:
1. **yamllint** (`.yamllint` 룰)
2. **kustomize build** — 모든 `apps/*/overlays/*/kustomization.yaml` 빌드
3. **kubeconform** — 빌드 결과를 Kubernetes 스키마(+ CRD 카탈로그)로 검증

Phase D 릴리즈 하드닝 계약은 로컬에서 먼저 확인할 수 있다:
```powershell
.\scripts\verify-phase-d-release-hardening.ps1
```

로컬 재현: [CONTRIBUTING.md](CONTRIBUTING.md#로컬-검증-pr-올리기-전-필수) 참조.

main은 보호되어 있어 CI 통과 + 리뷰 후에만 머지된다. (`scripts/setup-branch-protection.sh`)

## 새 앱 추가

[argocd/README.md](argocd/README.md#새-앱-추가-절차) 참조.

## ArgoCD 접속

```powershell
# SSM 포트 포워딩으로 ArgoCD UI 접근 (EKS private endpoint)
$env:PATH += ";C:\Program Files\Amazon\SessionManagerPlugin\bin"
aws ssm start-session --target i-08399527c6f112cee --region ap-northeast-2 `
  --document-name AWS-StartPortForwardingSessionToRemoteHost `
  --parameters '{"host":["localhost"],"portNumber":["8080"],"localPortNumber":["9090"]}'
# → http://localhost:9090 (admin / kubectl get secret 으로 확인)
```

```bash
# admin 비번 조회 (bastion 내에서)
kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath='{.data.password}' | base64 -d
```

## 문서

### 시작하기

- **[로컬 MSA 세팅 가이드 (HTML)](docs/local-msa-setup.html)** — 신규 팀원용 단계별 로컬 개발환경 세팅 (초보~준시니어, AWS 제외)
- **[Synapse Developer Guide](docs/synapse-developer-guide.md)** — 올인원 개발자 가이드 (프로젝트 개요 → 로컬 개발 → 배포 → 트러블슈팅)
- **[Bastion SSM 접근](docs/runbooks/bastion-ssm-access.md)** — EKS kubectl 접근 방법 (SSM Session Manager)

### Runbook (작업 단계별)
- **[dev-machine-setup.md](docs/runbooks/dev-machine-setup.md)** — 새 PC/환경에서 작업 이어받기 (도구 설치 + 인증 + 시크릿 인계)
- [w1-argocd-bootstrap-runbook.md](docs/runbooks/w1-argocd-bootstrap-runbook.md) — W1 EKS 부트스트랩 메인 흐름
- [aws-account-setup.md](docs/runbooks/aws-account-setup.md) — Step 1 AWS 계정/IAM/CLI 셋업
- [terraform-tfvars-setup.md](docs/runbooks/terraform-tfvars-setup.md) — Step 2 변수 파일 + 시크릿 생성
- [terraform-apply-step3.md](docs/runbooks/terraform-apply-step3.md) — Step 3 init/plan/apply + 트러블슈팅 14건
- [kind-local-bootstrap.md](docs/runbooks/kind-local-bootstrap.md) — kind 로컬 클러스터 대체 path (비용 0)

### 참고
- [Project Management](docs/project-management/) — KICKOFF, PRD, TASK, WORKFLOW, HISTORY
- [argocd/README.md](argocd/README.md) — ApplicationSet 구조 + 트러블슈팅
- [CONTRIBUTING.md](CONTRIBUTING.md) — 브랜치/커밋/PR 절차
- [docs/argocd-tls-migration.md](docs/argocd-tls-migration.md) — 도메인 확보 후 TLS 전환
- [docs/aws-infra-provisioning-workflow-guide.md](docs/aws-infra-provisioning-workflow-guide.md)
- [docs/docker-compose-workflow-guide.md](docs/docker-compose-workflow-guide.md)
