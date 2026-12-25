# Architecture

This is the shape of the codebase and the rules that keep it that way. ESLint enforces the import rules in the web app, so a violation fails `pnpm lint` and CI.

## The repository

Quietly is one pnpm workspace. The web app and the contracts live together so a change to a split, contribution or refund rule lands in the contract, its tests and the screen that shows it in one pull request.

```
quietly/
├── apps/
│   └── web/                Next.js app users open
├── packages/
│   └── contracts/          Solidity contracts, tests and deploy tasks (with the first contract change)
├── docs/                   architecture, standards, ADRs, plans, release notes
├── scripts/                repository checks: comments, copy, preflight
└── .github/                CI, Dependabot, issue and pull request templates
```

| Package              | Name                 | Holds                                            |
| -------------------- | -------------------- | ------------------------------------------------ |
| `apps/web`           | `@quietly/web`       | The app. Reads and writes through hooks.         |
| `packages/contracts` | `@quietly/contracts` | The group split contract, its tests and deploys. |

The web app depends on the contracts package for contract ABIs and deployed addresses. The contracts package depends on nothing in the web app. A `packages/<domain>` package for pure logic shared by the app and tests is added only when a second package needs that logic.

## How the pieces talk

```
 User's browser                                     BNB Smart Chain testnet
┌─────────────────────────────────────────┐        ┌──────────────────────────────┐
│ apps/web                                │        │ packages/contracts           │
│                                         │  read  │                              │
│  feature hook ──► wagmi + TanStack Query├───────►│  group splits                │
│      │                                  │  write │  secret limits               │
│      │          Zama SDK (in browser)   ├───────►│  fair split                  │
│      │            encrypt amounts       │        │  refunds                     │
│      │            reveal own balances   │ events │  events per change           │
│      ▼                                  │◄───────┤                              │
│  component renders hook result          │        └──────────────┬───────────────┘
└─────────────────────────────────────────┘                       │
                    ▲                                             ▼
                    │ decrypt own balances               ┌──────────────────────┐
                    └────────────────────────────────────┤ Zama relayer and KMS │
                                                         └──────────────────────┘
```

- **Reads** go through TanStack Query (via wagmi), so every screen shares one cache.
- **Live updates** come from contract events. A feature hook watches the events it cares about and writes the new state into the cache. A slow poll stays on as a safety net.
- **Writes** go through one shared action status model (see [Action status](engineering-standards.md#action-status-and-feedback)), so every button, toast and screen reports progress the same way.
- **Hidden amounts** (confidential balances, limits and offers) are encrypted in the browser and stay encrypted onchain. Only the account they belong to can reveal them, through the Zama SDK.

## Layers in the web app

The web app uses the **feature-based architecture with one-way layers** from New Markets and Busted, the structure popularised by [Bulletproof React](https://github.com/alan2207/bulletproof-react). Code is grouped by what it does for the user (a feature), not by its technical kind. Every import points down the diagram, and features never import each other.

Two rules on top:

1. **Features have a public entry point.** Outside code imports a feature only through its `index.ts`. Everything else in the folder is private and free to change.
2. **The lint policy is default-deny.** An import is allowed only if a policy names it. A new folder under `src/` that fits no layer fails lint until this document says where it belongs.

```
            ┌────────────────────────────┐
            │  app/   routes, layouts,   │
            │         providers          │
            └─────────────┬──────────────┘
                          │
            ┌─────────────▼──────────────┐
            │  components/layout/        │
            │  app shell                 │
            └─────────────┬──────────────┘
                          │  (features via index.ts only)
            ┌─────────────▼──────────────┐
            │  features/<name>/          │
            │  one folder per user       │
            │  area, never cross-import  │
            └─────────────┬──────────────┘
                          │
            ┌─────────────▼──────────────┐
            │  components/shared/        │
            │  reusable composites       │
            └─────────────┬──────────────┘
                          │
       ┌──────────────────┼──────────────────┐
       ▼                  ▼                  │
┌──────────────┐   ┌──────────────┐          │
│ components/  │──▶│   hooks/     │          │
│ ui/          │   │ cross-cutting│          │
└──────┬───────┘   └──────┬───────┘          │
       └────────┬─────────┘                  │
                ▼                            ▼
         ┌──────────────┐            ┌──────────────┐
         │    lib/      │───────────▶│   config/    │
         │ pure utils   │            │ static config│
         └──────────────┘            └──────────────┘
```

| Layer                | Holds                                                                                            | May import                                                        |
| -------------------- | ------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------- |
| `app/`               | Routes, layouts, metadata files and the client providers. Composes features, owns no logic.      | everything below; features through `index.ts` only                |
| `components/layout/` | The app shell: header, navigation, footer.                                                       | `shared`, `ui`, `hooks`, `lib`, `config`; features via `index.ts` |
| `features/<name>/`   | Everything one user area needs: components, hooks, queries, wording, types.                      | its own files, `shared`, `ui`, `hooks`, `lib`, `config`           |
| `components/shared/` | Reusable composites two or more features need: token amount, hidden balance, share link.         | `shared`, `ui`, `hooks`, `lib`, `config`                          |
| `components/ui/`     | Design system primitives from shadcn. Know nothing about Quietly.                                | `ui`, `hooks`, `lib`                                              |
| `hooks/`             | Hooks needed by two or more features, such as the action status hook.                            | `hooks`, `lib`, `config`                                          |
| `lib/`               | Framework-free code needed by two or more features: formatting, error translation, query client. | `lib`, `config`                                                   |
| `config/`            | Static configuration: site name, chain, contract addresses.                                      | `config`                                                          |

### `ui` and `shared`

- `components/ui/` is the design system: `Button`, `Dialog`, `Card`, `Skeleton`. A primitive would work unchanged in any app.
- `components/shared/` is built from primitives and knows Quietly's conventions, but not any one feature: `TokenAmount`, `HiddenBalance`, `ActionButton`, `ShareLink`.

When a component inside a feature is needed by a second feature, it moves to `components/shared/` in the same change. It never gets imported across features.

## Inside a feature

Create only the folders a feature needs. An empty folder is noise.

```
src/features/<name>/
├── components/      UI for this feature only
├── hooks/           stateful logic for this feature (custom hooks)
├── lib/             pure logic and mappers for this feature, with tests
├── queries.ts       TanStack Query options factories, keys start with the feature name
├── copy.ts          every user-facing string this feature shows
├── types.ts         the feature's domain types
└── index.ts         public API for the rest of the app
```

The planned features:

| Feature        | User area                                                   |
| -------------- | ----------------------------------------------------------- |
| `landing`      | The front page that explains Quietly                        |
| `account`      | Connecting a wallet and switching to BSC testnet            |
| `create-split` | Naming the cost, the total, the members and the deadline    |
| `join`         | Entering a private limit and locking it                     |
| `split-status` | Covered or not covered yet, the member's own share, refunds |
| `my-splits`    | Open and past splits for the connected wallet               |
| `how-it-works` | What stays hidden, what stays public, and how to check it   |

A feature folder is created by the change that first needs it.

## Where does this go?

| You are adding                               | Put it in                                                |
| -------------------------------------------- | -------------------------------------------------------- |
| A page                                       | `src/app/`, as thin as possible, delegating to a feature |
| UI used by one feature                       | that feature's `components/`, even if it looks generic   |
| UI two or more features need                 | `src/components/shared/`                                 |
| A primitive that knows nothing about Quietly | `src/components/ui/`, via `pnpm dlx shadcn add`          |
| Stateful logic used by one feature           | that feature's `hooks/`                                  |
| A hook two or more features need             | `src/hooks/`                                             |
| A pure function two or more features need    | `src/lib/`                                               |
| A contract read or write                     | a feature hook, built on that feature's `queries.ts`     |
| Text a user reads                            | the feature's `copy.ts`                                  |
| A contract address or chain setting          | `src/config/`, from `@quietly/contracts`                 |
| A rule that must be enforced                 | `packages/contracts/contracts/`, never only in the app   |

When two features keep needing each other, they are one feature. Merge them; do not open a path between them. When one feature must show another's UI, the route composes them and passes a slot.

## Server and client

- Components are Server Components by default. Add `"use client"` only to the smallest component that needs state, effects, event handlers or browser APIs.
- The wallet, wagmi, TanStack Query and Zama SDK providers live in one `"use client"` file, `app/providers.tsx`, used only by the layouts of routes that need a wallet. The landing page and the learn pages do not load them.
- The Zama SDK runs only in the browser (it uses WASM and IndexedDB). Nothing that imports it is evaluated on the server.
- Secrets never reach the client. A value that would need a `NEXT_PUBLIC_` prefix to work is not a secret by definition.

## Rendering and caching

Contract data does not use server caching: it is read in the browser and cached by TanStack Query. Pages with no request-time data are prerendered at build time. Cache Components are not used; turning them on is a decision for its own ADR.

## Deployment

- **Web app:** [Vercel](https://vercel.com), with `apps/web` as the project root. `main` deploys production, `staging` deploys to the staging URL, and every pull request gets a preview link.
- **Contracts:** BNB Smart Chain testnet (chain id 97). Quietly uses TintSwap's confidential tokens on BSC testnet as the money being split.
