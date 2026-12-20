# Orbit 비용봇

AWS 비용과 인프라 상태를 Discord 로 알리는 봇입니다. 차량 OTA 팀 프로젝트 [Orbit](https://github.com/ORBIT-CLOUD-LABS)의 AWS 계정을 보려고 만든 개인 작업입니다.

## 알려 주는 것

- 어제 서비스별 사용량과 이번 달 누적 (Cost Explorer)
- **현재 지출 속도**: 지금 켜진 리소스에 시간당 단가를 곱한 값. 비용 집계가 늦게 나오는 것을 보완합니다
- VPN 터널 상태, Vault 백업이 26시간 넘게 멈췄는지, 퍼블릭 RDS 가 있는지

```
EventBridge (하루 5회) → Lambda → Cost Explorer · Price List · EC2 · RDS · S3 조회 → Discord
```

## Terraform

```
cd aws/terraform
cp terraform.tfvars.example terraform.tfvars   # 값을 채운다
terraform init
terraform plan
```

- `terraform.tfvars` 와 state 파일에는 비밀값이 들어 있어 커밋하지 않습니다.
- 콘솔에서 먼저 만든 리소스라 `imports_finops.tf` 로 연결합니다.
- 팀 리소스는 조회만 하고 바꾸지 않습니다.
