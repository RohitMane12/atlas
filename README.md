# Atlas: a production-style AWS platform, built and operated in public

Atlas runs the [OpenTelemetry Demo](https://opentelemetry.io/docs/demo/), a ~15-service online shop,
the way a platform / SRE team would: built with Terraform, deployed through pipelines with quality gates,
monitored with SLOs, operated with on-call runbooks and game days, and assisted by Ops Copilot,
an AI assistant that investigates alerts and drafts incident RCAs.

## Roadmap
- [ ] Module 1: Run and debug the shop locally (Linux, networking, Bash)
- [ ] Module 2: AWS landing zone (single account, documented multi-account design)
- [ ] Module 3: CI/CD with quality gates
- [ ] Module 4: Enterprise identity (Entra ID SSO, PowerShell JML automation)
- [ ] Module 5: Kubernetes platform (EKS, Helm, Argo CD)
- [ ] Module 6: Observability and SLOs
- [ ] Module 7: Operations (on-call, runbooks, game days, postmortems)
- [ ] Module 8: Ops Copilot (Amazon Bedrock, MCP)
- [ ] Module 9: Cost and security

## Repo layout
| Folder | Purpose |
|---|---|
| `infra/` | Terraform |
| `deploy/` | Helm values, Argo CD apps |
| `identity/` | Entra ID and PowerShell |
| `observability/` | Dashboards, alerts, SLOs |
| `ops/` | Runbooks, SOPs, on-call, postmortems |
| `copilot/` | Ops Copilot service and MCP server |
| `scripts/` | Bash and Python ops tooling |
| `docs/` | Architecture and decision records |

## Progress log
- Week 1: repo created, plan published.