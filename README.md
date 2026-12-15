---
license: apache-2.0
title: SZL SDA — Folded
emoji: 🛰️
colorFrom: blue
colorTo: gray
sdk: docker
app_port: 7860
pinned: false
short_description: Historical SDA surface; canonical engine authority is khipu-sda-core.
tags:
  - anomaly-detection
  - sensor-fusion
  - domain-awareness
  - receipts
  - governance
  - szl-holdings
---

<!-- szl:header v1 -->
[![org: szl-holdings](https://img.shields.io/badge/org-szl--holdings-black)](https://github.com/szl-holdings)
[![doctrine](https://img.shields.io/badge/doctrine-control%20before%20action%20%C2%B7%20evidence%20after-blue)](https://a-11-oy.com)

**Control before action. Evidence after.**

Part of the [szl-holdings](https://github.com/szl-holdings) estate ·
Product: [a-11-oy.com](https://a-11-oy.com) ·
Proof: [a11oy.net](https://a11oy.net)
<!-- /szl:header -->


<!-- Native identity: szl-brand@4309f6fce89179331b0b3ed8c99494e76c5be256; Orbit v2 icon sha256 6e2b7d72a3af3d9602b79de41df0194ede6496a9661f057108ec224c0efc92e6. -->
<p><a href="https://github.com/szl-holdings"><img src="https://raw.githubusercontent.com/szl-holdings/szl-brand/4309f6fce89179331b0b3ed8c99494e76c5be256/kit/logos/orbit-v2/suite/szl-icon-32.svg" alt="SZL Holdings — Orbit v2" width="32" height="32" /></a></p>

# SDA

**FOLDED / ARCHIVE-BOUND / NOT CANONICAL**

This repository preserves the historical investor-facing SDA surface and its
source evidence. It is no longer a standalone publication authority.

**Canonical engine:** [szl-holdings/khipu-sda-core](https://github.com/szl-holdings/khipu-sda-core)

## Mission brief

A read-only operating picture for noisy sensor tracks, graph relationships,
policy-aware advisory verdicts, and receipt context.

**Detect → Fuse → Govern → Verify**

- Detect illustrative point and relational anomalies.
- Fuse observations into a common operating picture.
- Keep Λ advisory; a separately named policy gate owns control.
- Carry evidence fields downstream for independent verification.

## Scope and data boundary

This repository preserves a historical, read-only SDA surface for noisy sensor tracks, graph relationships, policy-aware advisory verdicts, and receipt context. Packaged tracks and anomaly baselines are demonstration data, not operational-accuracy evidence. Historical source can be inspected locally without publishing it, and optional browser reads may reach external APIs. A non-clinical or synthetic-only boundary is not stated; clinical use and patient-data or PHI handling are UNKNOWN.

## Current authority and evidence

- **CANONICAL:** `khipu-sda-core` owns current SDA engine authority.
- **NO STANDALONE PUBLICATION:** `FOLD.md` disables standalone Hugging Face
  publication, including from alternate source directories.
- **NO STANDALONE RUNTIME QUALIFICATION:** the standalone drift verifier fails
  closed while folded. The historical Space id was absent on the Hub
  (September 29, 2026); tooling never creates or revives it, and the local
  server reports `NOT_DEPLOYED`.
- **HISTORICAL SNAPSHOT:** `SPACE_PROVENANCE.json` preserves the July 30, 2026
  observation; its fields must not be promoted as current state.
- **MODELED:** packaged tracks and anomaly baselines are demonstration data.
- **CONJECTURE / ROADMAP:** Λ remains Conjecture 1 and advisory. Effectors are
  simulated.

Receipt verification establishes integrity only within its stated scope. It
does not establish prediction accuracy, operational readiness, or real-world
effectiveness.

## Run locally

Requires Python 3.12. Local inspection publishes nothing.

```bash
git clone https://github.com/szl-holdings/sda.git
cd sda
python server.py
curl http://127.0.0.1:7860/livez
```

Local `/readyz` stays fail-closed without an exact `SOURCE_BINDING.json`.

## Verify the repository

```bash
python -m pip install "pytest==9.0.2" "huggingface_hub==0.36.0"
python -m compileall -q server.py szl_source_attestation.py scripts tests
python -m pytest -q
```

The suite checks health boundaries, source attestation, folded
publication/verification denial, and workflow source binding. The repository
has no application database or write API, and source binding does not claim
reproducible builds or serving-process identity.

## Project routes

- [Fold record](FOLD.md) · [Historical Space provenance](SPACE_PROVENANCE.json) · [Canonical engine](https://github.com/szl-holdings/khipu-sda-core)
- [Security policy](https://github.com/szl-holdings/.github/security/policy) · [Apache-2.0 license](LICENSE)

Clean-room implementation informed by public descriptions and permissively
licensed research. SZL Holdings is not affiliated with True Anomaly.

## What this is NOT

- Not canonical, standalone-publishable, or runtime-qualified (see above).
- Not a current deployment or current provenance.
- Not operational-accuracy evidence or proof of effectiveness.
- Not an autonomous controller: a separately named policy gate owns control.
- Not a deployment or promotion claim when run locally.
