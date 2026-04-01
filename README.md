# BCOS v2 — GitHub Action

A reusable GitHub Action that runs [BCOS v2](https://rustchain.org/bcos) (Beacon Certified Open Source) verification on any repository.

## What It Does

- Runs the BCOS verification engine on your repo
- Posts a PR comment with trust score badge and detailed breakdown
- On merge (when tier is met), anchors attestation to RustChain
- Outputs `trust_score`, `cert_id`, and `tier_met` for use in other workflow steps

## Usage

### Basic (PR Verification)

```yaml
name: BCOS Verify
on:
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  bcos:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: Scottcjn/bcos-action@v1
        with:
          tier: L1
```

### Full (PR + Merge Anchoring)

```yaml
name: BCOS Verify & Anchor
on:
  pull_request:
    types: [opened, synchronize, reopened]
  push:
    branches: [main]

jobs:
  bcos:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: Scottcjn/bcos-action@v1
        with:
          tier: L2
          reviewer: '@maintainer-handle'
          node-url: 'https://rustchain.org'
```

### Using Outputs

```yaml
- uses: Scottcjn/bcos-action@v1
  id: bcos
  with:
    tier: L1

- name: Gate on Trust Score
  if: steps.bcos.outputs.tier_met != 'true'
  run: echo "::error::BCOS tier not met. Score: ${{ steps.bcos.outputs.trust_score }}"
```

## Inputs

| Input | Description | Default |
|-------|-------------|---------|
| `tier` | Certification tier: `L0`, `L1`, or `L2` | `L1` |
| `reviewer` | Human reviewer handle (required for L2) | _(empty)_ |
| `node-url` | RustChain node URL for anchoring | `https://rustchain.org` |
| `github-token` | GitHub token for PR comments | `${{ github.token }}` |
| `bcos-version` | BCOS engine version/ref | `main` |

## Outputs

| Output | Description |
|--------|-------------|
| `trust_score` | Trust score (0-100) |
| `cert_id` | Certificate ID for verification |
| `tier_met` | Whether the claimed tier was met (`true`/`false`) |

## Tier Thresholds

| Tier | Min Score | Requirements |
|------|-----------|--------------|
| L0 | 40 | Automated checks only (lint, tests, license scan, SBOM) |
| L1 | 60 | L0 + 2 agent reviews + security checklist |
| L2 | 80 | L1 + 1 human maintainer approval + review attestation |

## Score Components

| Component | Max Points |
|-----------|------------|
| License Compliance (SPDX + OSI) | 20 |
| Vulnerability Scan (CVE check) | 25 |
| Static Analysis (semgrep) | 20 |
| SBOM Completeness | 10 |
| Dependency Freshness | 5 |
| Test Evidence | 10 |
| Review Attestation | 10 |
| **Total** | **100** |

## License

MIT — same as the [BCOS engine](https://github.com/Scottcjn/Rustchain).
