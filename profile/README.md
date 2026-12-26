# Presencis

**Presencis Global API Platform · Applied R&D · Operating Globally**

Presencis builds the **Presencis Global API Platform** — deterministic enterprise & agent APIs, solvers, AI guardrails, proof-carrying APIs, a deep range of MCP tools (`npx -y @presencis/mcp`), EU-resident and multi-region sovereign custody ledgers (EU live today; US & additional regions via enterprise residency plans), and zero-lock-in offline Ed25519 + ML-DSA-65 receipt verification (128 KB WASM) — alongside machine-checked formal verification systems, open interchange standards, and local-first creative platforms governed by our public [Good Actor Charter](https://presencis.dev/charter/).

This GitHub organisation hosts our open **Apache-2.0** specifications, JSON Schemas, offline cryptographic verifiers, zero-egress CI tooling, machine-checked Lean proofs, and primary-source-cited research datasets.

## Canonical Surfaces

- **R&D, Global API Platform & Agent Discovery:** https://presencis.dev/ (`Accept: text/markdown`, compact [`/llms.txt`](https://presencis.dev/llms.txt) + domain shards [`llms-apis-agents.txt`](https://presencis.dev/llms-apis-agents.txt), [`llms-apis-security.txt`](https://presencis.dev/llms-apis-security.txt), [`llms-apis-compliance.txt`](https://presencis.dev/llms-apis-compliance.txt), [`llms-apis-clinical.txt`](https://presencis.dev/llms-apis-clinical.txt), [`llms-commissions.txt`](https://presencis.dev/llms-commissions.txt), and [`api.presencis.dev/llms.txt`](https://api.presencis.dev/llms.txt))
- **Hard-Problem Commissions (`from $10k (£8k / €9k)` Feasibility Sprints):**
  - [Commissions Hub](https://presencis.dev/commissions/)
  - [01 · Discovery & Combinatorial Optimization](https://presencis.dev/commissions/discovery/)
  - [02 · Custom Compilers, Runtimes & Native Systems](https://presencis.dev/commissions/compilers-runtimes/)
  - [03 · Formal Verification, PQC & AI Assurance](https://presencis.dev/commissions/formal-verification/)
  - [04 · Studio Pipelines, 3D Bridges & Interactive Worlds](https://presencis.dev/commissions/creative-pipelines/)
- **Presencis Global API Platform & MCP:** [Global API Platform (Deterministic Solvers, Guardrails, Proof-Carrying APIs & Live Playground)](https://presencis.dev/apis/) · [Developer Console](https://console.presencis.dev/login) · [`@presencis/mcp` (MCP Server & Headless CLI)](https://www.npmjs.com/package/@presencis/mcp) · [OpenAPI 3.1](https://api.presencis.dev/v1/openapi.json) · [RFC 9727 API Catalog](https://api.presencis.dev/.well-known/api-catalog)
- **Open Verification Suite & Schemas:** [Open Specifications](https://presencis.dev/specs/) · [7 BOM & Receipt JSON Schemas (SchemaStore `#7009`)](https://presencis.dev/schemas/) · [Offline WASM Verifier](https://presencis.dev/verify/) · [TFPAK001 Pack Contract](https://presencis.dev/cartridges/)
- **Verified Proof Ledger & Technical Papers:** [Proof Ledger](https://presencis.dev/proofs/) · [`ledger.json`](https://presencis.dev/ledger.json) · [Private Corpus Commitment](https://presencis.dev/corpus-anchor.json) · [Technical Papers](https://presencis.dev/papers/)
- **OS Platforms:** [Presencis Creative OS](https://presencis.com/) · [Creative OS Live 2.75D Showroom & Apps](https://presencis.app/) · [Presencis Workspace OS](https://presencis.dev/workspace-os/) *(white-label sovereign office platform; private licensing)* · [Presencis Commerce OS](https://presencis.dev/commerce-os/) *(white-label commerce platform; private licensing)* · [Presencis Agent OS](https://presencis.dev/agent-os/) *(governed multi-agent platform; private licensing)* · [Presencis Clinical OS](https://presencis.dev/clinical-os/) *(synthetic-hospital demonstrator; not approved for live clinical production)*
- **Licensing, Charter & Legal:** [Enterprise Licensing](https://presencis.dev/licensing/) · [Good Actor Charter](https://presencis.dev/charter/) · [About](https://presencis.dev/about/) · [Legal (`Presencis Ltd · SC892833`)](https://presencis.com/legal/)
- **Registries:** [Hugging Face (`huggingface.co/presencis`)](https://huggingface.co/presencis) · [npm (`@presencis`)](https://www.npmjs.com/org/presencis)

## Active Open Standards, Tooling & Research Repositories

| Asset | Platform | Location | Purpose |
| --- | --- | --- | --- |
| `presencis-mcp` (`@presencis/mcp`) | GitHub / npm / MCP | https://github.com/Presencis-com/presencis-mcp | Official MCP server & headless CLI for the Presencis Global API Platform with offline Ed25519 + ML-DSA-65 WASM receipt verification |
| `verify-action` | GitHub Actions | https://github.com/Presencis-com/verify-action | Zero-egress CI Action for Presencis BOM/receipt schemas, CycloneDX/SPDX CRA Reality Check, and offline `TFPAK001` verification |
| `bom-schemas` (`@presencis/bom-schemas`) | GitHub / npm / SchemaStore | https://github.com/Presencis-com/bom-schemas | Seven Draft 2020-12 JSON Schemas + Zod validators (`AI-BOM`, `CBOM`, `VSBOM`, `Living VSBOM`, `BOM Composition`, `LIP-COMPUTE`, `Metered Receipt`) |
| `halo-verify` (`@presencis/halo-verify`) | GitHub / npm | https://github.com/Presencis-com/halo-verify | Zero-egress offline `Ed25519` + FIPS 204 `ML-DSA-65` dual-signature receipt and evidence verifier |
| `formal-proofs` | GitHub / Lean | https://github.com/Presencis-com/formal-proofs | Machine-checked Lean proofs & disproofs of open mathematical conjectures (`0 sorry`, `0 native_decide`, standard axioms only) |
| `health-data-access-atlas` | GitHub / Hugging Face | https://github.com/Presencis-com/health-data-access-atlas | Primary-source-cited atlas of 11 global health-data secondary-use AI gateways + synthetic inclusivity schema (zero patient data) |
| `verified-proof-ledger` | Hugging Face Dataset | https://huggingface.co/datasets/presencis/verified-proof-ledger | Machine-checked Proof Ledger dataset, Zenodo DOIs, and verification schema references |
| `open-verification-schemas` | Hugging Face Dataset | https://huggingface.co/datasets/presencis/open-verification-schemas | All 7 SchemaStore `#7009` Open Verification Suite Draft 2020-12 JSON Schemas + `schemas.jsonl` |
| `posture-receipt-inspector` | Hugging Face Space | https://huggingface.co/spaces/presencis/posture-receipt-inspector | Zero-egress browser verifier for BOM manifests and signed receipts |
| `health-data-access-explorer` | Hugging Face Space | https://huggingface.co/spaces/presencis/health-data-access-explorer | Static browser explorer for the 11-gateway health-data access atlas |

*(Earlier regulatory crosswalk and static endpoint-scanning prototypes remain archived in read-only Apache-2.0 repositories for historical reproducibility.)*

## Open Specifications & Archival DOIs (Zenodo)

- **LIVING-VSBOM 1.0:** https://presencis.dev/specs/living-vsbom/ · DOI [`10.5281/zenodo.25585310`](https://doi.org/10.5281/zenodo.25585310)
- **LIP-COMPUTE 1.0:** https://presencis.dev/specs/lip-compute/ · DOI [`10.5281/zenodo.25585394`](https://doi.org/10.5281/zenodo.25585394)
- **PRESENCIS-METERED-RECEIPT 1.0:** https://presencis.dev/specs/metered-receipt/ · DOI [`10.5281/zenodo.25585412`](https://doi.org/10.5281/zenodo.25585412)
- **LIP-MANIFEST 1.0:** https://presencis.dev/specs/lip/ · DOI [`10.5281/zenodo.25573462`](https://doi.org/10.5281/zenodo.25573462)
- **DECISION-GATE 1.0:** https://presencis.dev/specs/decision-gate/ *(open deterministic decision-gate specification with 200 pinned formally verified integer-and-boolean rules and fail-closed `refuse_out_of_domain` semantics)*
- **`@presencis/verify` Offline WASM Verifier:** https://presencis.dev/verify/ · DOI [`10.5281/zenodo.25585459`](https://doi.org/10.5281/zenodo.25585459)

## Install & Headless Agent Access

[![npm @presencis/mcp](https://img.shields.io/npm/v/@presencis/mcp?label=%40presencis%2Fmcp)](https://www.npmjs.com/package/@presencis/mcp)
[![npm @presencis/verify](https://img.shields.io/npm/v/@presencis/verify?label=%40presencis%2Fverify)](https://www.npmjs.com/package/@presencis/verify)
[![npm @presencis/bom-schemas](https://img.shields.io/npm/v/@presencis/bom-schemas?label=%40presencis%2Fbom-schemas)](https://www.npmjs.com/package/@presencis/bom-schemas)
[![npm @presencis/halo-verify](https://img.shields.io/npm/v/@presencis/halo-verify?label=%40presencis%2Fhalo-verify)](https://www.npmjs.com/package/@presencis/halo-verify)

```bash
npx -y @presencis/mcp          # Presencis Global API Platform MCP server & headless CLI (offline receipt checks)
npm i @presencis/verify        # 128 KB zero-import WASM Ed25519 + ML-DSA-65 offline verifier
npm i @presencis/bom-schemas   # 7 Draft 2020-12 BOM & receipt JSON Schemas + Zod validators
npm i @presencis/halo-verify   # offline Ed25519 + FIPS 204 ML-DSA-65 receipt & chain verifier
```

## Security & Licensing

All open repositories and datasets listed above are released under the **Apache License 2.0**. Report security vulnerabilities to **security@presencis.com** — see [SECURITY.md](https://github.com/Presencis-com/.github/blob/main/SECURITY.md).

## Links

[presencis.dev](https://presencis.dev/) · [Commissions](https://presencis.dev/commissions/) · [APIs](https://presencis.dev/apis/) · [Proof Ledger](https://presencis.dev/proofs/) · [Creative OS](https://presencis.com/) · [Good Actor Charter](https://presencis.dev/charter/) · [Hugging Face](https://huggingface.co/presencis) · [npm](https://www.npmjs.com/org/presencis)
