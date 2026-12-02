# TESTOR

**Recover What You Thought Was Lost.**

TESTOR is a privacy-first, GPU-accelerated cryptocurrency wallet recovery platform. It helps people recover access to their own wallets when portions of their recovery information have been lost or forgotten, by first evaluating whether recovery is reasonably feasible, and only then considering compute work.

Live website: https://testorlabs.vercel.app

> This repository is a project overview only. The source code is private and is not published here.

## What TESTOR does

- **Recovery assessment** — a multi-step assessment that collects only non-sensitive wallet metadata (wallet type, blockchain network, wallet software, optional public address) and non-sensitive facts about the recovery situation, then returns a feasibility report: Likely Feasible, Requires More Information, or Not Recommended.
- **Automated feasibility analysis** — wallet compatibility, information completeness, scenario evaluation, computational complexity estimation, GPU resource estimation, and a feasibility decision, fully automated with no manual handling of recovery material.
- **GPU-accelerated research** — TESTOR plans to leverage Lium.io GPU infrastructure for computational workloads, benchmarking, and accelerated recovery research, subject to infrastructure availability and access approval. This is a planned integration, not an active partnership, and no GPU model, speed, capacity, or availability is claimed.
- **Application dashboard** — assessments, recovery history, infrastructure status, and privacy status in one workspace.

## Privacy commitments

These are binding commitments of the TESTOR architecture:

- No permanent secret storage. Secrets needed for a computation exist only for the session that needs them, then are discarded.
- Private, isolated processing sessions with strict access controls.
- Encrypted communication using modern transport encryption.
- No secret logging. Recovery secrets never enter application logs, analytics, monitoring systems, or error reports.
- Full automation, no manual handling of secrets, and explicit user authorization at every paid step.
- Transparent architecture, published for independent security review.

Independent security review is the next step before any live recovery service launches. Nothing here claims that data processed on third-party GPU infrastructure cannot technically be accessed by anyone.

TESTOR never asks for a mnemonic, seed phrase, private key, or wallet password. If any site claiming to be TESTOR asks for these, do not provide them.

## Pricing

Success-based only. A service fee of up to 20% may apply to successfully recovered assets. No fee is charged when recovery is unsuccessful, no assets are transferred automatically, and all fee payments require separate user authorization.

Illustrative example: recovered asset value $1,000, maximum service fee $200, remaining value for the wallet owner $800.

## Status

Frontend product preview. The website demonstrates the landing page, assessment wizard, dashboard, security page, infrastructure page, pricing calculator, and documentation with simulated demo results. Backend services, real recovery computation, and blockchain integrations are built separately.

## Contact

- Support: testorter725@gmail.com
- X: https://x.com/testorlabs
