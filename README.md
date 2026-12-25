# Quietly

**Split a cost by what each person can afford.**

Everyone privately enters the most they can pay. Quietly works out a fair split, and nobody, not even the organizer, sees who paid what.

Quietly is for groups sharing a cost: a trip, a gift, rent or a family event. Instead of "it's $100 each", each member privately enters the most they can comfortably pay and locks it. The contract works out a split that is as equal as possible but never above anyone's limit, while every number stays encrypted.

| Step                | What happens                                                                  |
| ------------------- | ----------------------------------------------------------------------------- |
| **Create**          | The organizer names the cost, the total and a deadline, then shares a link    |
| **Join**            | Each member privately enters the most they can pay, and that amount is locked |
| **Split**           | The contract works out each share on the encrypted limits                     |
| **Covered**         | Everyone sees Covered and only their own share; any extra goes back to them   |
| **Not covered yet** | Nobody is charged, and anyone can quietly raise their limit                   |

> This project is not audited, endorsed or operated by Zama. Use at your own risk.
>
> It runs on a test network with test tokens that have no money value.

## Status

The repository foundation is in place. The contracts and the app screens arrive feature by feature; see [`docs/plans/`](docs/plans/) and [`docs/release-notes/`](docs/release-notes/).

## Quick start

```bash
pnpm install
pnpm dev
```

Open http://localhost:3000.

## Read next

| Document                                                         | For                                              |
| ---------------------------------------------------------------- | ------------------------------------------------ |
| [`CONTRIBUTING.md`](CONTRIBUTING.md)                             | Setup, scripts, branches, commits, pull requests |
| [`docs/engineering-standards.md`](docs/engineering-standards.md) | The coding bar                                   |
| [`docs/architecture.md`](docs/architecture.md)                   | Packages, layers and import rules                |
| [`AGENTS.md`](AGENTS.md)                                         | Rules for AI coding agents                       |
| [`docs/adr/`](docs/adr/)                                         | Architectural decisions                          |
| [`SECURITY.md`](SECURITY.md)                                     | Reporting a vulnerability                        |

## Stack

| Concern         | Choice                                                        |
| --------------- | ------------------------------------------------------------- |
| Framework       | Next.js 16.5, App Router, React 19.3 with the React Compiler  |
| Language        | TypeScript, strict                                            |
| Styling         | Tailwind CSS v4, shadcn/ui                                    |
| Confidentiality | Zama Protocol (FHEVM), ERC-7984 confidential tokens           |
| Network         | BNB Smart Chain testnet (chain id 97)                         |
| Tests           | Vitest, Testing Library; Hardhat with the FHEVM mock          |
| Quality         | ESLint with architecture boundaries, Prettier, knip, gitleaks |
| Git hooks       | Lefthook, commitlint                                          |
| Hosting         | Vercel                                                        |
| Package manager | pnpm                                                          |
