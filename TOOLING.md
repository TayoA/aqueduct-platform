# aqueduct-platform — tooling map (every file → its tool)

| File / folder | What it's for | Primary tool(s) | Step |
|---|---|---|---|
| `README.md` | Repo purpose & boundaries | Markdown | 0 |
| `pipeline-templates/codepipeline-ml.yml` | Reusable ML pipeline definition | AWS CodePipeline (CFN/CDK) | 4 |
| `pipeline-templates/codepipeline-infra.yml` | Reusable infra pipeline | AWS CodePipeline | 5 |
| `pipeline-templates/buildspec-templates/lint-test.yml` | Shared lint+test | CodeBuild | 4 |
| `pipeline-templates/buildspec-templates/security-scan.yml` | Shared security/dep scan | CodeBuild, Trivy, Bandit | 4 |
| `pipeline-templates/buildspec-templates/deploy-bluegreen.yml` | Shared blue/green + rollback | CodeBuild, SageMaker | 4 |
| `governance/model-card-template.md` | Standard model card | Markdown | 8 |
| `governance/data-classification.md` | Data classes + access rules | Markdown | 8 |
| `governance/approval-policy.md` | Mandatory gates & approvers | Markdown | 4/8 |
| `governance/adr/0001-three-repo-split.md` | Why three repos (this decision) | Markdown (ADR) | 0 |
| `policy-as-code/opa/` | Optional OPA/Conftest policies | OPA, Conftest | 8 |
| `policy-as-code/checkov/shared-checkov.yaml` | Shared Checkov config | Checkov | 5/8 |
| `observability/grafana-dashboards/model-health.json` | Model-health dashboard | Grafana | 6 |
| `observability/alert-rules.md` | Alerting philosophy + rules | Markdown, CloudWatch | 6 |
| `docs/onboarding.md` | Paved-path for data scientists | Markdown | 10 |
| `docs/runbook-incident.md` | Incident + RCA runbook | Markdown | 9 |
| `docs/runbook-rollback.md` | Rollback drill | Markdown, boto3 | 9 |

**Why this repo exists at all:** it's the difference between "I deploy models" and "I build the
road other teams deploy on" — the enablement/knowledge-transfer story the JD asks for (Q48, S12).
The runbooks here are your incident-management evidence (Q47, S2, S15, S20).
