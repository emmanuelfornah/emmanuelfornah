# Emmanuel Fornah

**Cloud and Security Engineer** · Azure · AWS · Terraform · Identity and Zero Trust · Applied AI · Healthcare and regulated operations

I build cloud platforms the way hospital labs run: governed, audited, and designed to keep working when something fails.

## Current build

| Project | What it shows | Links |
| --- | --- | --- |
| **Hybrid DR platform** (in progress) | On-prem Proxmox built as code and a governed Azure landing zone with policy guardrails at management group scope. Identity hardening and failover in progress. | [Case study](https://emmanuelfornah.com/projects/hybrid-to-cloud/) |

## AWS builds (live)

| Project | What it shows | Platform and controls | Links |
| --- | --- | --- | --- |
| **HealthLab Portal** | AI-driven identity verification and document extraction for healthcare intake, with a STRIDE threat model mapped to HIPAA safeguards | Rekognition, Textract, Step Functions orchestration, Cognito authentication, infrastructure as code with SAM | [Live](https://healthlabportal.com) · [Code](https://github.com/emmanuelfornah/healthlab-portal) |
| **Deployment Evolution** | Took an appointment app through three architectures, each in Terraform: EKS, then Multi-AZ Graviton EC2 with blue/green releases and automated rollback (about 40 percent lower shared-core cost than EKS), then a right-sized single Graviton instance at about $11 a month at list price, about 90 percent below the Multi-AZ tier's full bill. The HA tier stays in Terraform and can be redeployed on demand. | Terraform, EKS, Graviton EC2, CodeDeploy blue/green, ALB, Auto Scaling, RDS Multi-AZ (HA tier) | [Live](https://appointments.emmanuelfornah.com) · [Code](https://github.com/emmanuelfornah/deployment-evolution) |
| **PedalWorks** | Least-privilege serverless architecture: one scoped role per service, and CI/CD that authenticates through OIDC, so no cloud keys are stored anywhere | IAM, GitHub Actions OIDC, API Gateway, Lambda, SAM | [Live](https://pedalworks.emmanuelfornah.com) · [Code](https://github.com/emmanuelfornah/pedalworks) |

## Credentials

M.S. Cloud Computing Systems, University of Maryland Global Campus (4.0, President's List) · Graduate Certificate, Cloud Computing and Networking, UMGC · AWS Cloud Institute, Cloud Application Developer · AWS Solutions Architect Associate · AWS Developer Associate · HashiCorp Terraform Associate

## More

[DevOps builds on GitLab](https://gitlab.com/emmanuelfornah/infrastructure-portfolio) · [Website](https://emmanuelfornah.com) · [LinkedIn](https://www.linkedin.com/in/emmanuel-fornah-60988418a/)
