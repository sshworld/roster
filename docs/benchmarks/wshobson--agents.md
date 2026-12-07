# Benchmark — wshobson/agents

- **Repo**: [wshobson/agents](https://github.com/wshobson/agents)
- **Pinned SHA**: `e66c24f24d475dff3d34cc3042038b4003ced44e`
- **Generated**: 2026-12-07

## Summary

- Agents scanned: **199**
- Top overlap pair (of top 15): **api-scaffolding-backend-architect <-> backend-api-security-backend-architect (1.000)**
- No-harness agents (no tool restriction / wildcard tools): **187** (94.0% of roster)
- Roster fixed cost estimate: **~14063 tokens/turn**
- Total findings: **794**

## Top 15 overlapping pairs

| Agent A | Agent B | Similarity |
| --- | --- | --- |
| api-scaffolding-backend-architect | backend-api-security-backend-architect | 1.000 |
| api-scaffolding-backend-architect | backend-development-backend-architect | 1.000 |
| api-scaffolding-backend-architect | data-engineering-backend-architect | 1.000 |
| api-scaffolding-backend-architect | database-cloud-optimization-backend-architect | 1.000 |
| api-scaffolding-backend-architect | multi-platform-apps-backend-architect | 1.000 |
| api-scaffolding-fastapi-pro | python-development-fastapi-pro | 1.000 |
| backend-api-security-backend-architect | backend-development-backend-architect | 1.000 |
| backend-api-security-backend-architect | data-engineering-backend-architect | 1.000 |
| backend-api-security-backend-architect | database-cloud-optimization-backend-architect | 1.000 |
| backend-api-security-backend-architect | multi-platform-apps-backend-architect | 1.000 |
| backend-development-backend-architect | data-engineering-backend-architect | 1.000 |
| backend-development-backend-architect | database-cloud-optimization-backend-architect | 1.000 |
| backend-development-backend-architect | multi-platform-apps-backend-architect | 1.000 |
| cicd-automation-devops-troubleshooter | distributed-debugging-devops-troubleshooter | 1.000 |
| cicd-automation-devops-troubleshooter | incident-response-devops-troubleshooter | 1.000 |

## Reproduce

```sh
npm run build
node dist/cli.js audit --repo wshobson/agents@e66c24f24d475dff3d34cc3042038b4003ced44e --no-fail --top 15 --json
node dist/cli.js audit --repo wshobson/agents@e66c24f24d475dff3d34cc3042038b4003ced44e --no-fail --top 15
```

## CLI output

```
Roster Audit Report
Agents scanned: 199
Sources: github:wshobson/agents@e66c24f24d475dff3d34cc3042038b4003ced44e

Top overlapping pairs (15):
  1.000  api-scaffolding-backend-architect <-> backend-api-security-backend-architect
  1.000  api-scaffolding-backend-architect <-> backend-development-backend-architect
  1.000  api-scaffolding-backend-architect <-> data-engineering-backend-architect
  1.000  api-scaffolding-backend-architect <-> database-cloud-optimization-backend-architect
  1.000  api-scaffolding-backend-architect <-> multi-platform-apps-backend-architect
  1.000  api-scaffolding-fastapi-pro <-> python-development-fastapi-pro
  1.000  backend-api-security-backend-architect <-> backend-development-backend-architect
  1.000  backend-api-security-backend-architect <-> data-engineering-backend-architect
  1.000  backend-api-security-backend-architect <-> database-cloud-optimization-backend-architect
  1.000  backend-api-security-backend-architect <-> multi-platform-apps-backend-architect
  1.000  backend-development-backend-architect <-> data-engineering-backend-architect
  1.000  backend-development-backend-architect <-> database-cloud-optimization-backend-architect
  1.000  backend-development-backend-architect <-> multi-platform-apps-backend-architect
  1.000  cicd-automation-devops-troubleshooter <-> distributed-debugging-devops-troubleshooter
  1.000  cicd-automation-devops-troubleshooter <-> incident-response-devops-troubleshooter

Findings: 794 total (0 critical, 187 warning)
```

