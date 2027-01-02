# Presencis

**Presencis Global API Platform · Applied R&D · Operating Globally**

[![PyPI presencis](https://img.shields.io/pypi/v/presencis?label=pip%20presencis)](https://pypi.org/project/presencis/)
[![npm @presencis/mcp](https://img.shields.io/npm/v/@presencis/mcp?label=%40presencis%2Fmcp)](https://www.npmjs.com/package/@presencis/mcp)
[![npm @presencis/verify](https://img.shields.io/npm/v/@presencis/verify?label=%40presencis%2Fverify)](https://www.npmjs.com/package/@presencis/verify)
[![npm @presencis/audit](https://img.shields.io/npm/v/@presencis/audit?label=%40presencis%2Faudit)](https://www.npmjs.com/package/@presencis/audit)
[![npm @presencis/agent-guard](https://img.shields.io/npm/v/@presencis/agent-guard?label=%40presencis%2Fagent-guard)](https://www.npmjs.com/package/@presencis/agent-guard)
[![npm @presencis/shadow](https://img.shields.io/npm/v/@presencis/shadow?label=%40presencis%2Fshadow)](https://www.npmjs.com/package/@presencis/shadow)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Presencis-com/presencis-python/blob/main/notebooks/quickstart_offline_receipts.ipynb)

Presencis builds the **Presencis Global API Platform** — deterministic enterprise & agent APIs, solvers, AI guardrails, proof-carrying APIs, MCP tools (`npx -y @presencis/mcp`), EU and US sovereign custody ledgers, and zero-lock-in offline **`Ed25519 + ML-DSA-65`** receipt verification (`128 KB` WebAssembly) — alongside machine-checked formal proofs, open assurance standards, and zero-egress developer security tooling governed by our public [Good Actor Charter](https://presencis.dev/charter/).

This GitHub organisation hosts our open **Apache-2.0** (and MIT starter) specifications, JSON Schemas, offline cryptographic verifiers, GitHub App, CI Actions, local pre-commit hooks, Python & TypeScript SDKs, interactive security X-Rays, machine-checked Lean proofs, and open benchmarks.

---

## Install in 10 Seconds

```bash
# Python SDK (98 operations, 5 native agent connectors, bundled offline WASM verifier)
pip install presencis

# MCP server & headless CLI (public keyless sandbox works out of the box)
npx -y @presencis/mcp

# Local zero-egress PQC, IAM, firewall, SBOM & secret auditor
npx @presencis/audit

# Offline 128 KB WASM Ed25519 + ML-DSA-65 verifier, agent guardrails & shadow-mode comparator
npm i @presencis/verify @presencis/agent-guard @presencis/shadow
```

Or drop local zero-network security checks straight into `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/Presencis-com/pre-commit-hooks
    rev: v1.0.0
    hooks:
      - id: presencis-unicode-bidi
      - id: presencis-mcp-pin
      - id: presencis-model-header
```

---

## GitHub App, CI Actions & Local Pre-Commit Gates

| Tool | Type | Purpose |
| --- | --- | --- |
| [`presencis-assurance`](https://github.com/Presencis-com/presencis-assurance) | GitHub App | Zero-YAML PR checks for covert Unicode/BiDi, MCP tool pinning, EU CRA SBOM & PQC CBOM, and AI model header gates ([`github-app.presencis.dev`](https://github-app.presencis.dev/)) |
| [`pre-commit-hooks`](https://github.com/Presencis-com/pre-commit-hooks) | Local Pre-Commit | Zero-dependency Python hooks for covert Unicode/BiDi (Trojan Source), MCP tool manifest drift pinning, and SafeTensors/GGUF header integrity |
| [`audit-action`](https://github.com/Presencis-com/audit-action) | GitHub Action | Zero-egress local PQC, IAM, firewall, SBOM & secret audit emitting canonical JSON, SARIF 2.1.0, and Markdown |
| [`mcp-pin-action`](https://github.com/Presencis-com/mcp-pin-action) | GitHub Action | Block MCP tool-description rug-pulls, covert Unicode prompt injections & policy regressions in CI |
| [`eu-cra-sbom-action`](https://github.com/Presencis-com/eu-cra-sbom-action) | GitHub Action | Deterministic EU CRA SBOM rubric, NIST FIPS 203/204/205 PQC CBOM & VSBOM ratchet gate |
| [`model-gate-action`](https://github.com/Presencis-com/model-gate-action) | GitHub Action | Deterministic GGUF, SafeTensors & chat-template CI gate with offline `Ed25519 + ML-DSA-65` receipts |
| [`proof-receipt-action`](https://github.com/Presencis-com/proof-receipt-action) | GitHub Action | Seal release artifacts with offline-verifiable `Ed25519 + ML-DSA-65` receipts & provenance chains |
| [`verify-action`](https://github.com/Presencis-com/verify-action) | GitHub Action | Zero-egress validator for Open Verification Suite BOM/receipt schemas, CRA Reality Check & offline `TFPAK001` verification |

---

## Interactive Security X-Rays, Benchmarks & Colab Notebooks

- **[Model X-Ray](https://huggingface.co/spaces/presencis/model-xray)** ([GitHub](https://github.com/Presencis-com/model-xray)) — Zero-download `128 KB` HTTP Range inspection of SafeTensors & GGUF headers with offline WASM verification
- **[Deterministic vs. Probabilistic Guardrails](https://huggingface.co/spaces/presencis/deterministic-vs-probabilistic-guardrails)** ([GitHub](https://github.com/Presencis-com/deterministic-vs-probabilistic-guardrails) · [HF Dataset](https://huggingface.co/datasets/presencis/guardrail-benchmark-v1) · [Open in Colab](https://colab.research.google.com/github/Presencis-com/deterministic-vs-probabilistic-guardrails/blob/main/notebooks/guardrail_benchmark_eval.ipynb)) — 1,000-case synthetic guardrail benchmark across 5 domains (`500` hazards + `500` adversarial benign controls, seed `20261230`)
- **[Trojan Text X-Ray](https://huggingface.co/spaces/presencis/trojan-text-xray)** ([GitHub](https://github.com/Presencis-com/trojan-text-xray)) — Interactive covert Unicode Tag, BiDi override, homoglyph & PII inspection lab
- **[PQC Countdown X-Ray](https://huggingface.co/spaces/presencis/pqc-countdown-xray)** ([GitHub](https://github.com/Presencis-com/pqc-countdown-xray)) — Interactive Mosca HNDL post-quantum timeline & CycloneDX 1.6 CBOM builder
- **[Posture Receipt Inspector](https://huggingface.co/spaces/presencis/posture-receipt-inspector)** & **[Health Data Access Explorer](https://huggingface.co/spaces/presencis/health-data-access-explorer)** — Zero-egress receipt verifier & 11-gateway health-data secondary-use atlas ([GitHub](https://github.com/Presencis-com/health-data-access-atlas))
- **Curated Hugging Face Collections:** [Interactive AI & Security X-Rays](https://huggingface.co/collections/presencis/interactive-ai-and-security-x-rays-6b38b9d275c9ae5662572652) · [Open Guardrail Benchmarks, Schemas & Proofs](https://huggingface.co/collections/presencis/open-guardrail-benchmarks-schemas-and-proofs-6b38b9d3801a117668c691cf)

---

## SDKs, Starters, Open Schemas & Formal Proofs

| Repository | Ecosystem | Purpose |
| --- | --- | --- |
| [`presencis-python`](https://github.com/Presencis-com/presencis-python) | Python / PyPI | Official Python SDK (`pip install presencis`), 5 native agent connectors (`langgraph`, `crewai`, `pydantic_ai`, `openai_agents`, `strands`), offline WASM verifier & [Colab Quickstart](https://colab.research.google.com/github/Presencis-com/presencis-python/blob/main/notebooks/quickstart_offline_receipts.ipynb) |
| [`presencis-mcp`](https://github.com/Presencis-com/presencis-mcp) | Node / npm / MCP | Official MCP server & headless CLI (`npx -y @presencis/mcp`) with offline `Ed25519 + ML-DSA-65` receipt verification |
| [`agentic-trust-starter`](https://github.com/Presencis-com/agentic-trust-starter) | MIT Starter | 60-second Node/TS guarded AI agent starter using `@presencis/agent-guard` and `@presencis/mcp` |
| [`guardrail-shadow-trial`](https://github.com/Presencis-com/guardrail-shadow-trial) | MIT Starter | 40-line `@presencis/shadow` 14-day zero-risk incumbent comparator with signed board report |
| [`x402-remote-mcp-agent`](https://github.com/Presencis-com/x402-remote-mcp-agent) | MIT Starter | A2A discovery + Remote Streamable HTTP `/mcp` + HTTP 402 (`x402`) settlement hook |
| [`dora-release-gate-template`](https://github.com/Presencis-com/dora-release-gate-template) | GitHub Template | SHA-pinned Presencis Audit DORA/CRA release gate & SARIF 2.1.0 code scanning template |
| [`bom-schemas`](https://github.com/Presencis-com/bom-schemas) | SchemaStore `#7009` | Seven Draft 2020-12 JSON Schemas + Zod validators (`AI-BOM`, `CBOM`, `VSBOM`, `Living VSBOM`, `BOM Composition`, `LIP-COMPUTE`, `Metered Receipt`) |
| [`halo-verify`](https://github.com/Presencis-com/halo-verify) | Node / npm | Offline `Ed25519` + FIPS 204 `ML-DSA-65` hybrid receipt and chained evidence verifier |
| [`formal-proofs`](https://github.com/Presencis-com/formal-proofs) | Lean | Machine-checked Lean proofs & disproofs of open mathematical conjectures (`0 sorry`, `0 native_decide`, standard axioms only) |

*(Earlier regulatory crosswalk and static endpoint-scanning prototypes remain archived in read-only Apache-2.0 repositories for historical reproducibility.)*

---

## Canonical Platform Surfaces & Archival DOIs (Zenodo)

- **Global API Platform & Agent Discovery:** [presencis.dev](https://presencis.dev/) · [API Catalog](https://presencis.dev/apis/) · [Developer Console](https://console.presencis.dev/login) · [Live Status](https://status.presencis.dev/) · [OpenAPI 3.1](https://api.presencis.dev/v1/openapi.json) · [RFC 9727 API Catalog](https://api.presencis.dev/.well-known/api-catalog) · [`/llms.txt`](https://presencis.dev/llms.txt)
- **Hard-Problem Commissions:** [Commissions Hub](https://presencis.dev/commissions/) · [Discovery & Optimization](https://presencis.dev/commissions/discovery/) · [Compilers & Runtimes](https://presencis.dev/commissions/compilers-runtimes/) · [Formal Verification & PQC](https://presencis.dev/commissions/formal-verification/) · [Creative Pipelines](https://presencis.dev/commissions/creative-pipelines/)
- **Open Specifications & DOIs:**
  - **LIVING-VSBOM 1.0:** [spec](https://presencis.dev/specs/living-vsbom/) · DOI [`10.5281/zenodo.25585310`](https://doi.org/10.5281/zenodo.25585310)
  - **LIP-COMPUTE 1.0:** [spec](https://presencis.dev/specs/lip-compute/) · DOI [`10.5281/zenodo.25585394`](https://doi.org/10.5281/zenodo.25585394)
  - **PRESENCIS-METERED-RECEIPT 1.0:** [spec](https://presencis.dev/specs/metered-receipt/) · DOI [`10.5281/zenodo.25585412`](https://doi.org/10.5281/zenodo.25585412)
  - **LIP-MANIFEST 1.0:** [spec](https://presencis.dev/specs/lip/) · DOI [`10.5281/zenodo.25573462`](https://doi.org/10.5281/zenodo.25573462)
  - **DECISION-GATE 1.0:** [spec](https://presencis.dev/specs/decision-gate/)
  - **`@presencis/verify` Offline WASM Verifier:** [docs](https://presencis.dev/verify/) · DOI [`10.5281/zenodo.25585459`](https://doi.org/10.5281/zenodo.25585459)
- **Proof Ledger & Papers:** [Proof Ledger](https://presencis.dev/proofs/) · [`ledger.json`](https://presencis.dev/ledger.json) · [Technical Papers](https://presencis.dev/papers/)
- **Registries:** [PyPI (`presencis`)](https://pypi.org/project/presencis/) · [npm (`@presencis`)](https://www.npmjs.com/org/presencis) · [Hugging Face (`huggingface.co/presencis`)](https://huggingface.co/presencis)

---

## Security, Honesty Boundary & Licensing

Open repositories and datasets listed above are released under **Apache License 2.0** (with starter templates under MIT where noted). Public sandbox API calls return `production_audit_eligible: false`; technical verdicts do not by themselves establish legal compliance. Presencis Ltd (`SC892833`) does not claim SOC 2 Type II or ISO/IEC 27001 certification today.

Report security vulnerabilities via [SECURITY.md](https://github.com/Presencis-com/.github/blob/main/SECURITY.md).
