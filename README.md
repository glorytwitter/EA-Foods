# EA-Foods
EA foods Take Home 
# Tiny Services — AWS DevOps Take-home

A two-service AWS environment built with ECS Fargate, private RDS MySQL, an HTTPS Application Load Balancer, ECR, Terraform and **GitHub Actions**. GitHub is the source repository and pipeline orchestrator. GitHub Actions authenticates to AWS with environment-scoped IAM access keys stored as encrypted GitHub Environment secrets.

## Architecture

```mermaid
flowchart TB
  U[Internet client] -->|HTTPS 443| ALB[Public ALB / ACM]
  ALB -->|/orders*| O[ECS Fargate: orders-api]
  ALB -->|/notify*| N[ECS Fargate: notify-svc]
  O -->|3306| DB[(Private RDS MySQL)]
  O --> SM[AWS Secrets Manager]
  O --> CW[CloudWatch Logs / Alarms]
  N --> CW
  subgraph VPC[Two-AZ VPC]
    ALB
    subgraph Private app subnets
      O
      N
    end
    subgraph Isolated DB subnets
      DB
    end
  end
  GH[GitHub Actions + AWS secrets] --> ECR[Amazon ECR]
  ECR --> O
  ECR --> N
```

- ALB is internet-facing in two public subnets. Only HTTPS is exposed; attach an ACM certificate for the chosen hostname.
- Fargate tasks run without public IPs in private application subnets. Security groups allow app ports only from the ALB.
- RDS is in dedicated private DB subnets, encrypted at rest, not publicly accessible, and accepts MySQL only from the orders service security group.
- Two NAT gateways provide outbound access from private app subnets. This improves AZ independence but is a material cost driver.
- Secrets Manager injects database credentials into the orders task at runtime. No credentials are committed to Git.
- ECR repositories use immutable tags and scan images on push. ECS deployment circuit breakers enable automatic rollback on failed deployments.

## Repository layout

```text
apps/orders-api/       Python service, Dockerfile and tests
apps/notify-svc/       Node.js service, Dockerfile and tests
infra/                 Terraform infrastructure and staging/production tfvars
.github/workflows/ci-cd.yml  GitHub Actions pipeline
RUNBOOK.md             Release rollback and point-in-time database recovery
INTERVIEW_NOTES.md     Architecture decisions and interview preparation
```

## Run locally

Requirements: Docker Engine and Docker Compose v2.

```bash
docker compose up --build
curl -i http://localhost:8080/health
curl -i http://localhost:8080/orders
curl -i http://localhost:3000/health
curl -i http://localhost:3000/notify
```

The compose file uses disposable local-only credentials. Never reuse them in AWS. MySQL is initialized with one sample order. Stop with `docker compose down`; add `-v` to delete the local database volume.

## GitHub repository and AWS prerequisites

1. Push this repository to a GitHub repository with a `main` branch. Protect `main` with pull-request review and required status checks.
2. Create a dedicated, least-privilege IAM principal for CI/CD in AWS. Do not use root credentials. Create an access key for that principal and restrict its permissions to the resources this stack manages. Prefer separate principals and access keys for staging and production.
3. Store each environment's `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` as encrypted GitHub Environment secrets. Never commit credentials, print them in workflow logs or expose them to pull-request jobs. Rotate the keys periodically and immediately if exposed.
4. Create GitHub Environments named `staging` and `production` under **Settings → Environments**. Add required reviewers and deployment branch restrictions to `production`.
5. In each GitHub Environment, configure the following variables and secrets. Environment-scoped values keep staging and production settings separate.

| Name | Type | Purpose |
|---|---|---|
| `TF_STATE_BUCKET` | Variable | Existing encrypted, versioned Terraform state bucket |
| `TF_LOCK_TABLE` | Variable | Existing DynamoDB state lock table |
| `ACM_CERTIFICATE_ARN` | Variable | ACM certificate ARN in `eu-central-1` |
| `ORDERS_ECR_REPOSITORY` | Variable | Full ECR URI for `tiny-services-<environment>/orders-api` |
| `NOTIFY_ECR_REPOSITORY` | Variable | Full ECR URI for `tiny-services-<environment>/notify-svc` |
| `AWS_ACCESS_KEY_ID` | Secret | Access key ID for the environment-specific CI/CD IAM principal |
| `AWS_SECRET_ACCESS_KEY` | Secret | Secret access key for the environment-specific CI/CD IAM principal |

Example ECR URIs:
`123456789012.dkr.ecr.eu-central-1.amazonaws.com/tiny-services-staging/orders-api`
and
`123456789012.dkr.ecr.eu-central-1.amazonaws.com/tiny-services-staging/notify-svc`.
Use the corresponding `tiny-services-production/...` paths in the production environment. The registry hostname must identify the AWS account and region used by the CI/CD IAM principal.

The S3 bucket and DynamoDB lock table must exist before the first workflow run. Enable bucket versioning and encryption, block public access, and restrict access to the CI/CD IAM principals. Create the ACM certificate in `eu-central-1` for the application hostname.

## GitHub Actions workflow behavior

The workflow is `.github/workflows/ci-cd.yml`:

1. **Pull requests to `main`:** run Python lint/tests, Node tests, Terraform formatting/validation and Docker image build checks. No AWS credentials are issued to pull-request jobs.
2. **Push to `main`:** after validation, the deploy job targets the `staging` GitHub Environment, authenticates using staging-scoped AWS access-key secrets, builds and pushes immutable commit-SHA images, applies the staging Terraform configuration and waits for both ECS services to stabilize.
3. **Production:** run the workflow manually with `workflow_dispatch`, select `production`, and approve the deployment through the protected `production` GitHub Environment. The job uses production-scoped variables and AWS access-key secrets.

The workflow uses GitHub-hosted Ubuntu runners, so Docker-in-Docker and privileged self-hosted runners are not required. Validate the workflow syntax and configure branch protection, environment reviewers, environment variables/secrets and least-privilege AWS IAM permissions before the first deployment.

## Terraform validation / plan (no AWS spend)

The assignment explicitly permits `terraform validate` and `terraform plan` without applying resources. From `infra/`:

```bash
terraform fmt -recursive
terraform init -backend=false
terraform validate
```

A remote plan requires the pre-created backend and AWS credentials with read-only access to the state backend and resources queried by Terraform. It does not create billable resources:

```bash
terraform init \
  -backend-config="bucket=YOUR_EXISTING_STATE_BUCKET" \
  -backend-config="key=staging/tiny-services.tfstate" \
  -backend-config="region=eu-central-1" \
  -backend-config="encrypt=true" \
  -backend-config="dynamodb_table=YOUR_LOCK_TABLE"
terraform plan -var-file=env/staging.tfvars \
  -var='environment=staging' \
  -var='certificate_arn=arn:aws:acm:eu-central-1:123456789012:certificate/REPLACE-ME' \
  -var='orders_image=123456789012.dkr.ecr.eu-central-1.amazonaws.com/tiny-services-staging/orders-api:plan-placeholder' \
  -var='notify_image=123456789012.dkr.ecr.eu-central-1.amazonaws.com/tiny-services-staging/notify-svc:plan-placeholder'
```

Use separate state keys for staging and production. Never run `terraform apply` during the assessment unless explicitly requested and cost-approved.

## Rollback

- ECS deployment circuit breakers roll back a failed deployment to the last known healthy task set.
- For a deliberate rollback, deploy the previous immutable image tag (commit SHA) through the corresponding GitHub Actions environment deployment, or restore the recorded previous ECS task-definition revision. See `RUNBOOK.md`.
- Keep the failed release and logs for post-incident analysis. Do not rebuild an old commit and assume it is identical; retain the original image digest/tag.

## Monitoring and recovery

- Application stdout/stderr is sent to separate CloudWatch log groups with 30-day retention.
- Alarms cover target 5xx percentage, unhealthy targets for both services, ECS service CPU and RDS CPU.
- ECS container health checks and ALB target health checks remove unhealthy tasks from service.
- RDS automated backups retain 7 days by default (configurable). Production enables Multi-AZ and deletion protection.
- Point-in-time restore: in RDS console choose the DB instance → Actions → Restore to point in time; restore to a new DB identifier. Update the application secret/DB endpoint, test the restored DB, then cut traffic.

See [RUNBOOK.md](RUNBOOK.md) for operational steps.

## Trade-offs and production improvements

- ECS Fargate is intentionally chosen over EKS: fewer moving parts for two small services. EKS would make sense if the organization already operates Kubernetes and needs its ecosystem or portability.
- Two NAT gateways improve AZ independence but add fixed hourly and data-processing cost. For a cost-focused non-production environment, one NAT gateway or VPC endpoints can reduce spend at the expense of resilience/complexity.
- The sample app uses a simple query and a single DB credential to keep the exercise compact; production should provision a separate least-privilege application DB user, use schema migrations, rotate credentials, add connection pooling, and avoid exposing raw database errors.
- Add WAF, centralized security/audit logging, GuardDuty, Config, CloudTrail retention, ECR lifecycle policies, vulnerability gates, SBOM/signing, and a private VPC endpoint strategy.
- Add autoscaling based on CPU/request count, ECS deployment alarms, synthetic checks, distributed tracing, SLOs, and dashboards. Consider blue/green deployments for higher-risk releases.
- Protect the GitHub default branch, enforce CODEOWNERS and review rules, enable secret/dependency scanning, pin CI images by digest for a hardened production pipeline, and keep any planning credentials read-only.

## Estimated monthly AWS cost (illustrative)

For `eu-central-1`, 730 hours/month, 2 NAT gateways, 2 small Fargate tasks (0.25 vCPU / 0.5 GB each), one small Single-AZ staging RDS instance, ALB, ECR, CloudWatch and modest traffic, budget roughly **€150–€250/month for staging**. Production with Multi-AZ RDS, higher task count, backups and traffic can be materially higher (roughly **€250–€450+/month**). These are planning estimates, not quotes; actual pricing depends on region, data transfer, storage, log volume, NAT processing and DB class. Use the AWS Pricing Calculator before any apply.
