# Benchmark — wshobson/agents

- **Repo**: [wshobson/agents](https://github.com/wshobson/agents)
- **Pinned SHA**: `6bd882757248cbe78282d8625b61fec169bf3045`
- **Generated**: 2026-12-28

## Summary

- Agents scanned: **199**
- Top overlap pair (of top 15): **agent-orchestration-context-manager <-> context-management-context-manager (1.000)**
- No-harness agents (no tool restriction / wildcard tools): **187** (94.0% of roster)
- Roster fixed cost estimate: **~14061 tokens/turn**
- Total findings: **794**

## Top 15 overlapping pairs

| Agent A | Agent B | Similarity |
| --- | --- | --- |
| agent-orchestration-context-manager | context-management-context-manager | 1.000 |
| api-scaffolding-django-pro | python-development-django-pro | 1.000 |
| api-scaffolding-fastapi-pro | python-development-fastapi-pro | 1.000 |
| cicd-automation-cloud-architect | cloud-infrastructure-cloud-architect | 1.000 |
| cicd-automation-cloud-architect | database-cloud-optimization-cloud-architect | 1.000 |
| cicd-automation-cloud-architect | deployment-validation-cloud-architect | 1.000 |
| cicd-automation-kubernetes-architect | cloud-infrastructure-kubernetes-architect | 1.000 |
| cicd-automation-kubernetes-architect | kubernetes-operations-kubernetes-architect | 1.000 |
| cicd-automation-terraform-specialist | cloud-infrastructure-terraform-specialist | 1.000 |
| cicd-automation-terraform-specialist | deployment-strategies-terraform-specialist | 1.000 |
| cloud-infrastructure-cloud-architect | database-cloud-optimization-cloud-architect | 1.000 |
| cloud-infrastructure-cloud-architect | deployment-validation-cloud-architect | 1.000 |
| cloud-infrastructure-kubernetes-architect | kubernetes-operations-kubernetes-architect | 1.000 |
| cloud-infrastructure-terraform-specialist | deployment-strategies-terraform-specialist | 1.000 |
| comprehensive-review-security-auditor | full-stack-orchestration-security-auditor | 1.000 |

## Reproduce

```sh
npm run build
node dist/cli.js audit --repo wshobson/agents@6bd882757248cbe78282d8625b61fec169bf3045 --no-fail --top 15 --json
node dist/cli.js audit --repo wshobson/agents@6bd882757248cbe78282d8625b61fec169bf3045 --no-fail --top 15
```

## CLI output

```
Roster Audit Report
Agents scanned: 199
Sources: github:wshobson/agents@6bd882757248cbe78282d8625b61fec169bf3045

Top overlapping pairs (15):
  1.000  agent-orchestration-context-manager <-> context-management-context-manager
  1.000  api-scaffolding-django-pro <-> python-development-django-pro
  1.000  api-scaffolding-fastapi-pro <-> python-development-fastapi-pro
  1.000  cicd-automation-cloud-architect <-> cloud-infrastructure-cloud-architect
  1.000  cicd-automation-cloud-architect <-> database-cloud-optimization-cloud-architect
  1.000  cicd-automation-cloud-architect <-> deployment-validation-cloud-architect
  1.000  cicd-automation-kubernetes-architect <-> cloud-infrastructure-kubernetes-architect
  1.000  cicd-automation-kubernetes-architect <-> kubernetes-operations-kubernetes-architect
  1.000  cicd-automation-terraform-specialist <-> cloud-infrastructure-terraform-specialist
  1.000  cicd-automation-terraform-specialist <-> deployment-strategies-terraform-specialist
  1.000  cloud-infrastructure-cloud-architect <-> database-cloud-optimization-cloud-architect
  1.000  cloud-infrastructure-cloud-architect <-> deployment-validation-cloud-architect
  1.000  cloud-infrastructure-kubernetes-architect <-> kubernetes-operations-kubernetes-architect
  1.000  cloud-infrastructure-terraform-specialist <-> deployment-strategies-terraform-specialist
  1.000  comprehensive-review-security-auditor <-> full-stack-orchestration-security-auditor

Findings: 794 total (0 critical, 187 warning)
```

