# KTB4-5th-CLOUD

다먹자(KTB 4기 5팀)의 인프라 코드와 문서 저장소입니다.

> **서비스 종료 (2026-12-27)**
> 다먹자 서비스를 종료하면서 AWS의 dev·stage·prod 인프라와 `dameokja.com` 도메인을 모두 삭제했습니다.
> 이 저장소의 CloudFormation 템플릿과 Workflow는 기록으로만 남아 있고, 배포에 쓰던 AWS 역할과 GitHub 시크릿이 지워져서 실행되지 않습니다.

## 종료 시 정리한 것

| 구분 | 내용 |
|---|---|
| 서버 | v3 EKS 클러스터와 노드, prod·stage·dev DB 서버, 관측 서버, v1·v2 잔여 서버 |
| 네트워크 | 공유 VPC(NAT·고정 IP 포함), v1 VPC, 로드밸런서, CloudFront |
| 도메인 | Route53 `dameokja.com` 호스팅 영역과 레코드, 인증서 |
| 설정·권한 | SSM Parameter Store 값, GitHub OIDC 배포 역할, 팀 IAM 사용자, GitHub 저장소 시크릿·변수 |

남겨 둔 것은 prod·stage DB와 관측 데이터의 최종 백업(EBS 스냅샷)과 사진 버킷뿐입니다. 필요하면 CLOUD 담당에게 문의해 주세요.

## 폴더

| 폴더 | 내용 |
|---|---|
| `v1/` | 1단계(EC2 + Docker Compose) 배포 스크립트 |
| `infra/v2/` | 4단계(v2) 공유 VPC·prod 스택과 GitHub OIDC 부트스트랩 |
| `infra/v3/` | 5단계(v3) EKS 기반 스택 ([README](infra/v3/README.md)) |
| `infra/monitoring/`, `infra/discord-alerts/` | 모니터링과 Discord 알림 |
| `v3/` | v3 앱 배포(Argo CD·Helm 차트·환경별 값·플랫폼 구성) |
| `tests/` | 부하 테스트(k6)와 DB 전환·장애 검증 |
| `docs/` | 구현 기록과 관측 문서 ([목차](docs/README.md)) |

설계 문서는 [팀 위키](https://github.com/100-hours-a-week/KTB4-5th-wiki/wiki)에 있습니다.
