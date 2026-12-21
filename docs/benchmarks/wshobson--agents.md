# Benchmark — wshobson/agents

- **Repo**: [wshobson/agents](https://github.com/wshobson/agents)
- **Pinned SHA**: `ec7a90c03fcb6a453bf79e14de611b23d04c1c53`
- **Generated**: 2026-12-21

## Summary

- Agents scanned: **199**
- Top overlap pair (of top 15): **agent-orchestration-context-manager <-> context-management-context-manager (1.000)**
- No-harness agents (no tool restriction / wildcard tools): **187** (94.0% of roster)
- Roster fixed cost estimate: **~14063 tokens/turn**
- Total findings: **794**

## Top 15 overlapping pairs

| Agent A | Agent B | Similarity |
| --- | --- | --- |
| agent-orchestration-context-manager | context-management-context-manager | 1.000 |
| api-scaffolding-django-pro | python-development-django-pro | 1.000 |
| cicd-automation-deployment-engineer | cloud-infrastructure-deployment-engineer | 1.000 |
| cicd-automation-deployment-engineer | deployment-strategies-deployment-engineer | 1.000 |
| cicd-automation-deployment-engineer | full-stack-orchestration-deployment-engineer | 1.000 |
| cicd-automation-devops-troubleshooter | distributed-debugging-devops-troubleshooter | 1.000 |
| cicd-automation-devops-troubleshooter | incident-response-devops-troubleshooter | 1.000 |
| cloud-infrastructure-deployment-engineer | deployment-strategies-deployment-engineer | 1.000 |
| cloud-infrastructure-deployment-engineer | full-stack-orchestration-deployment-engineer | 1.000 |
| cloud-infrastructure-network-engineer | observability-monitoring-network-engineer | 1.000 |
| code-documentation-code-reviewer | code-refactoring-code-reviewer | 1.000 |
| code-documentation-code-reviewer | codebase-cleanup-code-reviewer | 1.000 |
| code-documentation-code-reviewer | comprehensive-review-code-reviewer | 1.000 |
| code-documentation-code-reviewer | git-pr-workflows-code-reviewer | 1.000 |
| code-documentation-code-reviewer | tdd-workflows-code-reviewer | 1.000 |

## Reproduce

```sh
npm run build
node dist/cli.js audit --repo wshobson/agents@ec7a90c03fcb6a453bf79e14de611b23d04c1c53 --no-fail --top 15 --json
node dist/cli.js audit --repo wshobson/agents@ec7a90c03fcb6a453bf79e14de611b23d04c1c53 --no-fail --top 15
```

## CLI output

```
Roster Audit Report
Agents scanned: 199
Sources: github:wshobson/agents@ec7a90c03fcb6a453bf79e14de611b23d04c1c53

Top overlapping pairs (15):
  1.000  agent-orchestration-context-manager <-> context-management-context-manager
  1.000  api-scaffolding-django-pro <-> python-development-django-pro
  1.000  cicd-automation-deployment-engineer <-> cloud-infrastructure-deployment-engineer
  1.000  cicd-automation-deployment-engineer <-> deployment-strategies-deployment-engineer
  1.000  cicd-automation-deployment-engineer <-> full-stack-orchestration-deployment-engineer
  1.000  cicd-automation-devops-troubleshooter <-> distributed-debugging-devops-troubleshooter
  1.000  cicd-automation-devops-troubleshooter <-> incident-response-devops-troubleshooter
  1.000  cloud-infrastructure-deployment-engineer <-> deployment-strategies-deployment-engineer
  1.000  cloud-infrastructure-deployment-engineer <-> full-stack-orchestration-deployment-engineer
  1.000  cloud-infrastructure-network-engineer <-> observability-monitoring-network-engineer
  1.000  code-documentation-code-reviewer <-> code-refactoring-code-reviewer
  1.000  code-documentation-code-reviewer <-> codebase-cleanup-code-reviewer
  1.000  code-documentation-code-reviewer <-> comprehensive-review-code-reviewer
  1.000  code-documentation-code-reviewer <-> git-pr-workflows-code-reviewer
  1.000  code-documentation-code-reviewer <-> tdd-workflows-code-reviewer

Findings: 794 total (0 critical, 187 warning)
```

