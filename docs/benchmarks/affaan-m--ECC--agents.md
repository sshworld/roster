# Benchmark — affaan-m/ECC:agents

- **Repo**: [affaan-m/ECC:agents](https://github.com/affaan-m/ECC)
- **Pinned SHA**: `58749dcbb288910eafe63fe521fe4180beb05596`
- **Generated**: 2026-12-21

## Summary

- Agents scanned: **72**
- Top overlap pair (of top 15): **swift-build-resolver <-> swift-reviewer (0.732)**
- No-harness agents (no tool restriction / wildcard tools): **0** (0.0% of roster)
- Roster fixed cost estimate: **~3782 tokens/turn**
- Total findings: **209**

## Top 15 overlapping pairs

| Agent A | Agent B | Similarity |
| --- | --- | --- |
| swift-build-resolver | swift-reviewer | 0.732 |
| react-build-resolver | react-reviewer | 0.675 |
| java-build-resolver | java-reviewer | 0.647 |
| go-build-resolver | go-reviewer | 0.628 |
| csharp-reviewer | fsharp-reviewer | 0.611 |
| react-reviewer | typescript-reviewer | 0.576 |
| rust-build-resolver | rust-reviewer | 0.535 |
| opensource-forker | opensource-sanitizer | 0.517 |
| code-reviewer | typescript-reviewer | 0.514 |
| gan-evaluator | gan-generator | 0.509 |
| django-build-resolver | django-reviewer | 0.497 |
| django-reviewer | python-reviewer | 0.441 |
| homelab-architect | network-architect | 0.441 |
| build-error-resolver | cpp-build-resolver | 0.440 |
| csharp-reviewer | python-reviewer | 0.428 |

## Reproduce

```sh
npm run build
node dist/cli.js audit --repo affaan-m/ECC@58749dcbb288910eafe63fe521fe4180beb05596:agents --no-fail --top 15 --json
node dist/cli.js audit --repo affaan-m/ECC@58749dcbb288910eafe63fe521fe4180beb05596:agents --no-fail --top 15
```

## CLI output

```
Roster Audit Report
Agents scanned: 72
Sources: github:affaan-m/ECC@58749dcbb288910eafe63fe521fe4180beb05596:agents

Top overlapping pairs (15):
  0.732  swift-build-resolver <-> swift-reviewer
  0.675  react-build-resolver <-> react-reviewer
  0.647  java-build-resolver <-> java-reviewer
  0.628  go-build-resolver <-> go-reviewer
  0.611  csharp-reviewer <-> fsharp-reviewer
  0.576  react-reviewer <-> typescript-reviewer
  0.535  rust-build-resolver <-> rust-reviewer
  0.517  opensource-forker <-> opensource-sanitizer
  0.514  code-reviewer <-> typescript-reviewer
  0.509  gan-evaluator <-> gan-generator
  0.497  django-build-resolver <-> django-reviewer
  0.441  django-reviewer <-> python-reviewer
  0.441  homelab-architect <-> network-architect
  0.440  build-error-resolver <-> cpp-build-resolver
  0.428  csharp-reviewer <-> python-reviewer

Findings: 209 total (0 critical, 0 warning)
```

