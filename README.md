<div style="text-align:center" align="center">
    <a href="https://chain.link" target="_blank">
        <img src="https://raw.githubusercontent.com/smartcontractkit/chainlink/develop/docs/logo-chainlink-blue.svg" width="225" alt="Chainlink logo">
    </a>

[![License](https://img.shields.io/badge/license-MIT-blue)](https://github.com/smartcontractkit/cre-templates/blob/main/LICENSE)
[![CRE Home](https://img.shields.io/static/v1?label=CRE&message=Home&color=blue)](https://chain.link/chainlink-runtime-environment)
[![CRE Documentation](https://img.shields.io/static/v1?label=CRE&message=Docs&color=blue)](https://docs.chain.link/cre)

</div>

# CRE Templates

A curated set of ready-to-run examples for the **Chainlink Runtime Environment (CRE)**:

- **Building Blocks** – tiny, focused workflows that teach one concept at a time (on-chain reads, off-chain calls, secrets, scheduling, etc.).
- **Starter Templates** – opinionated, end-to-end workflows that combine multiple capabilities and look closer to real-world use cases.

Use these as references or starting points to compose your own production workflows.

---

## Table of Contents

- [Repository Structure](#repository-structure)
- [When to Use Which](#when-to-use-which)
- [Contributing](#contributing)
- [License](#license)

---

## Repository Structure

### Building Blocks
Small, focused examples. Each directory includes its own README.

- **`building-blocks/kv-store`** – Read/modify/write a value in **AWS S3** using SigV4-signed HTTP requests, CRE secrets, and a **consensus read → single write** flow.
- **`building-blocks/read-data-feeds`** – Read `decimals()` and `latestAnswer()` from **Chainlink Data Feeds** on a schedule; includes ABI/bindings and RPC config examples.
- **`building-blocks/solana-read-write`** – Write a key/value report to a **Solana** program via the keystone forwarder, then read it back directly, on a cron schedule; includes an Anchor receiver program and deploy instructions.
- **`building-blocks/compression-utils`** – Compress and decompress data with **fflate**, since the TypeScript SDK runs on QuickJS and has no Node.js `zlib`.
- **`building-blocks/indexer-block-trigger`** – Process new blocks and transactions from **block-triggered webhooks** (Alchemy Notify).
- **`building-blocks/indexer-data-fetch`** – Pull data from **The Graph** on a cron schedule.
- **`building-blocks/xml-utils`** – Parse, validate and build **XML** with **fast-xml-parser**.

### Starter Templates
More complex, end-to-end workflows. Each directory includes its own README (some marked **WIP**).

- **`starter-templates/custom-data-feed`** – Fetch off-chain data (HTTP) and **push updates on-chain**; shows cron scheduling, secrets, bindings, and chain writes.
- **`starter-templates/bring-your-own-data`** – NAV (Net Asset Value) & PoR (Proof of Reserve) templates for publishing your own data on-chain.
- **`starter-templates/multi-chain-token-manager`** – Orchestrate token operations and state across **multiple chains**.
- **`starter-templates/sports-resolution`** – Resolve sports game outcomes on-chain with an event-driven workflow, HTTP data sources, aggregation, and signed reports.
- **`starter-templates/automation-migration`** – Move existing **Chainlink Automation** upkeeps to CRE.
- **`starter-templates/circuit-breaker`** – Monitor on-chain events for anomalies and **pause contracts** when thresholds are breached.
- **`starter-templates/confidential-workflows`** – Starter templates for building **confidential workflows**.
- **`starter-templates/event-reactor`** – Listen for on-chain events, fetch off-chain context, and respond on-chain.
- **`starter-templates/hello-confidential-workflows`** – Quickstart that runs a handler's callback inside a **secure enclave**.
- **`starter-templates/keeper-bot`** – Cron-based contract maintenance: read state, check a condition, execute if needed.
- **`starter-templates/prediction-market`** – Create, resolve, and dispute **binary markets** using Chainlink Data Feeds.
- **`starter-templates/stablecoin-ace-ccip`** – Demo stablecoin issuance with **Proof of Reserve**, **ACE** and **CCIP**.
- **`starter-templates/tokenized-asset-servicing`** – Off-chain data orchestration for **tokenized assets** with log triggers and HTTP.
- **`starter-templates/vault-harvester`** – Check if vault yield is profitable, then harvest and compound.
- **`starter-templates/verifiable-build`** – **Reproducible Docker-based builds** for CRE TypeScript workflows, so others can verify a deployed workflow.

---

## When to Use Which

* **Building Blocks**
  Use these when you want to learn a **single concept quickly** (e.g., secrets + HTTP signing, reading a data feed, cron triggers). Great for copy/paste into your project.

* **Starter Templates**
  Choose these when you want a **runnable reference architecture** that strings together multiple steps (off-chain + on-chain), includes contracts/bindings, and mirrors real workflows.

---

## Contributing

We welcome contributions of new CRE workflow templates! If you have a useful workflow that others could benefit from, here's how to contribute:

1. **Fork the repository** and create a new branch for your template.
2. **Add your workflow template** in the appropriate directory:
   - `building-blocks/` – for small, focused examples that teach a single concept
   - `starter-templates/` – for more complete, end-to-end workflows
3. **Include a README** in your template directory explaining:
   - What the workflow does
   - Prerequisites and setup instructions
   - How to run and test it
4. **Submit a Pull Request** with a clear description of your template and its use case.

Our team will review your PR and provide feedback. Once approved, we'll merge it into the main branch.

---

## License

MIT — see the repository's [LICENSE](https://github.com/smartcontractkit/cre-templates/blob/main/LICENSE).
