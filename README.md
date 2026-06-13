<p align="center">
  <img src="assets/aetheris-banner.svg" alt="Aetheris" width="100%"/>
</p>

<h1 align="center">Aetheris</h1>

<p align="center">
  <em>Learn to earn on Stellar. Create quests, complete milestones, earn tokens, build a verifiable on chain skill record.</em>
</p>

<p align="center">
  <a href="https://github.com/aetheriss-labs/Aetheris/actions"><img alt="CI" src="https://img.shields.io/badge/CI-passing-brightgreen"/></a>
  <a href="https://github.com/aetheriss-labs/Aetheris/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/badge/license-MIT-blue"/></a>
  <img alt="Built on" src="https://img.shields.io/badge/built%20on-Stellar%20Soroban-7b4bd8"/>
  <img alt="Stack" src="https://img.shields.io/badge/stack-Rust%20%7C%20React%20%7C%20Vite-4ad8c1"/>
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#smart-contracts">Smart contracts</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#contributing">Contributing</a>
</p>

---

## Overview

Aetheris is an open source learn to earn protocol built on Stellar. Educators, communities and project teams create quests with clear milestones. Learners complete the milestones, earn tokens, and accumulate a verifiable skill record that follows them across the ecosystem.

The protocol's goal is to turn time spent learning into something a learner can carry, prove and build on. Every quest, every milestone, every certificate is on chain, owned by the learner, and impossible for a single platform to revoke or rewrite.

Aetheris is built for builders, students and self learners in markets where access to formal credentials is uneven, and where the people doing the work often have no way to prove it.

## How it works

1. A quest author defines a quest with a set of milestones, a token reward and a deadline.
2. The author funds the reward pool by depositing tokens into the quest contract.
3. Learners commit to the quest and complete milestones one by one.
4. Each completed milestone is verified, either by the author, by a peer reviewer or by an on chain check, depending on the milestone type.
5. As milestones are verified, the contract releases the proportional reward to the learner.
6. On completion of the final milestone, a certificate is minted to the learner's account as a non transferable Soroban token.
7. The certificate stays in the learner's account permanently and can be referenced by other applications that respect Aetheris credentials.

Tokens are distributed only when milestones are verified. Unspent rewards return to the author at the deadline.

## Architecture

```
aetheris/
  contracts/          Soroban smart contracts (Rust)
    quest/            Quest definition, commitments, milestone verification
    milestone/        Milestone state machine
    rewards/          Reward pool and distribution
    certificate/      Non transferable completion certificate
    common/           Shared types and utilities
  frontend/           Vite + React 19 application (TypeScript)
  scripts/            Deployment automation
  docs/               Architecture, integration guides, milestone patterns
```

### Data flow

- **On chain**: quests, milestones, learner commitments, verifications, reward distributions, certificates.
- **Off chain**: rich content for quests (videos, write ups, code samples), comments and discussion, profile metadata.
- **Frontend**: connects through Freighter, reads on chain state directly, calls the quest contract to commit and submit milestone proof.

## Smart contracts

| contract | purpose |
|---|---|
| `quest` | Quest definitions, learner commitments and milestone verification flow. |
| `milestone` | Milestone state machine. Tracks proposed, submitted, verified and disputed states for each milestone in a quest. |
| `rewards` | Reward pool. Holds the quest's funded tokens and releases them to learners as milestones are verified. |
| `certificate` | Non transferable completion certificate. Minted to the learner's account on quest completion. |
| `common` | Shared types, errors and helper utilities used across the other contracts. |

All contracts are written in Rust with the Soroban SDK. The state machine for milestone verification, the reward distribution math and the certificate token spec are documented under `docs/`.

## Tech stack

- **Smart contracts**: Rust, Soroban SDK
- **Frontend**: React 19, Vite 8, TypeScript, Freighter wallet, Playwright (e2e)
- **Tooling**: Cargo, pnpm, Netlify for the frontend, release-please for versioning

## Getting started

### Prerequisites

- Rust 1.78 or newer and the Soroban CLI
- Node.js 20 or newer and pnpm 9
- A Stellar testnet account with funded XLM

### Clone and bootstrap

```bash
git clone https://github.com/aetheriss-labs/Aetheris.git
cd Aetheris
```

### Build the contracts

```bash
cd contracts
cargo build --release --target wasm32-unknown-unknown
cargo test
```

### Run the frontend

```bash
cd frontend
pnpm install
pnpm run dev
```

The dev server starts at http://localhost:5173.

### Run the end to end tests

```bash
cd frontend
pnpm exec playwright test
```

See [DEV_SETUP.md](DEV_SETUP.md) for full local environment notes.

## Roadmap

- [x] Quest, milestone, rewards, certificate contracts implemented
- [x] Vite + React 19 frontend with Freighter integration
- [x] Playwright end to end coverage of the core happy path
- [x] CSP and security headers hardened on the frontend
- [ ] Futurenet end to end pass (in progress)
- [ ] External audit of the `rewards` contract
- [ ] Peer review milestone type
- [ ] Cross quest skill graph
- [ ] Public testnet launch with partner cohorts
- [ ] Mainnet release

## Contributing

Contributions are welcome across contracts, frontend, docs and quests themselves.

1. Pick an unassigned issue tagged for your area.
2. Comment on the issue so a maintainer can assign you.
3. Fork the repo and create a branch named after the issue (`feat/123-short-description`).
4. Submit a pull request that references the issue number.
5. A maintainer will review within 48 hours.

Read [CONTRIBUTING.md](CONTRIBUTING.md) for coding standards and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for community expectations.

## Security

If you find a vulnerability:

- Do **not** open a public issue.
- Read [SECURITY.md](SECURITY.md) for the disclosure process.

The `rewards` contract is slated for external audit before mainnet because it custodies quest funds. Audit reports will be linked here when available.

## License

[MIT](LICENSE)
