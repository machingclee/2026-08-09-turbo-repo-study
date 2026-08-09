# 2026-08-09 Turbo Repo Study

Yarn workspaces + Turborepo monorepo for studying how package managers and Turbo fit together.

## Mental model

| Tool | Job |
|------|-----|
| **Yarn** | Install deps, declare workspaces, link local packages |
| **Turborepo** | Run `build` / `dev` / `lint` across packages with caching & dependency order |

They solve **different** problems and are used **together**.

## Structure

```text
.
├── apps/
│   ├── web/                 # Next.js app (port 3000)
│   └── docs/                # Next.js app (port 3001)
├── packages/
│   ├── ui/                  # @repo/ui — shared React components
│   ├── eslint-config/       # @repo/eslint-config
│   └── typescript-config/   # @repo/typescript-config
├── package.json             # workspaces + root scripts
├── turbo.json               # task pipeline / cache rules
└── yarn.lock
```

- **`apps/*`** — deployable applications
- **`packages/*`** — shared libraries and tooling configs
- Only folders with a `package.json` are packages

## How Yarn workspaces work here

Root `package.json`:

```json
"workspaces": ["apps/*", "packages/*"]
```

Internal deps use a version of `"*"` (Yarn classic style in this starter), e.g. in `apps/web`:

```json
"@repo/ui": "*"
```

Yarn installs once at the root and links workspace packages into each other’s `node_modules`.

### Useful Yarn commands

```bash
# install everything from repo root
yarn install

# run a root script (those call turbo)
yarn build
yarn dev
yarn lint
yarn check-types

# run a script in one workspace only
yarn workspace web dev
yarn workspace docs build

# add a dependency to one package
yarn workspace web add lodash
yarn workspace @repo/ui add clsx

# add a root-only dev dependency
yarn add -W -D prettier
```

## How Turborepo works here

`turbo.json` defines the task graph:

- **`build`**: `dependsOn: ["^build"]` → build dependencies first
- **`dev`**: `cache: false`, `persistent: true` → long-running, not cached
- **`lint` / `check-types`**: run in dependency-aware order

Root scripts:

```json
"build": "turbo run build",
"dev": "turbo run dev",
"lint": "turbo run lint",
"check-types": "turbo run check-types"
```

Each package still owns its **real** scripts (`next build`, `tsc`, `eslint`, …). Turbo only **orchestrates** them.

### Useful Turbo commands

```bash
# all packages
yarn build
yarn dev
yarn lint

# filter to one package (or package and its deps)
yarn turbo run build --filter=web
yarn turbo run build --filter=docs...
yarn turbo run dev --filter=web

# see why cache hit/miss
yarn turbo run build --summarize
```

Run `yarn build` twice: the second run should mostly be **cache hits**.

## Study checklist

1. Open `turbo.json` and map each task’s `dependsOn` / `outputs`.
2. Open `apps/web/package.json` and see `@repo/ui` as a workspace dependency.
3. Open `packages/ui/src/button.tsx` and find where `web` / `docs` import it.
4. Run `yarn build` twice and notice Turbo cache behavior.
5. Change a file in `@repo/ui`, rebuild, and see which apps re-run.
6. Use `yarn workspace web add <pkg>` vs `yarn add -W <pkg>` and inspect lockfile / package.json diffs.

## Getting started

```bash
cd /Users/chingcheonglee/Repos/Javascript/2026-08-09-turbo-repo-study
yarn install
yarn dev          # starts web + docs
yarn build        # production builds (cached)
```

- Web: http://localhost:3000
- Docs: http://localhost:3001

## Stack (from create-turbo)

- Turborepo 2.x
- Yarn 1.x workspaces
- Next.js (two apps)
- Shared UI + ESLint + TypeScript configs under `packages/`
