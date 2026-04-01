# BCOS v2 GitHub Action

Run [BCOS v2](https://rustchain.org/bcos) certification scans on your repository in CI/CD.

## Quick Start

```yaml
- uses: Scottcjn/bcos-action@v1
  with:
    tier: L0
```

## Inputs

| Input | Description | Default |
|-------|-------------|---------|
| `tier` | Target tier: L0, L1, L2 | `L0` |
| `reviewer` | Reviewer name (for L2 attestation) | - |
| `node-url` | RustChain node URL | `https://rustchain.org` |
| `path` | Path to scan | `.` |

## Outputs

| Output | Description |
|--------|-------------|
| `trust_score` | Trust score (0-100) |
| `cert_id` | Certificate ID (BLAKE2b hash) |
| `tier_met` | Highest tier met |
| `report` | Full JSON report |

## Example Workflow

```yaml
name: BCOS Certification

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  bcos-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Run BCOS scan
        id: bcos
        uses: Scottcjn/bcos-action@v1
        with:
          tier: L0
      
      - name: Check tier
        run: |
          echo "Trust Score: ${{ steps.bcos.outputs.trust_score }}"
          echo "Tier Met: ${{ steps.bcos.outputs.tier_met }}"
          echo "Cert ID: ${{ steps.bcos.outputs.cert_id }}"
```

## Tier Thresholds

| Tier | Score | Requirements |
|------|-------|-------------|
| L0 | ≥ 40 | Basic scan passes |
| L1 | ≥ 60 | Enhanced checks pass |
| L2 | ≥ 80 | Full certification + human review |

## License

MIT
