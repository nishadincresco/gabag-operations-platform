---
name: project-scaffolding
description: Use this skill whenever scaffolding a new app, package, or service inside this monorepo. Triggers include: creating a new Next.js app, adding a new package to the workspace, initializing a new service or API route module, or any request to "set up", "create", or "add" a new project unit. Read this before generating any folder structure, config file, or package.json.
---

# Skill: Project Scaffolding

## 1. When to use

Read this skill before acting on any of the following requests:

- "Add a new app" / "Create a new Next.js app"
- "Add a new package" / "Create a shared library"
- "Set up a new service" / "Add a new module"
- Creating any `package.json`, `tsconfig.json`, or `eslint.config.*` from scratch
- Adding a new route group, API module, or feature slice that requires its own package boundary

Do not use this skill for adding features inside an existing app or package — that is in-place development, not scaffolding.

---

## 2. Monorepo conventions

### Workspace layout

```
.
├── apps/
│   └── web/                  # Next.js 16 SSR app — the only deployed frontend
├── packages/
│   ├── db/                   # Prisma client singleton + schema + migrations
│   ├── types/                # Shared TypeScript types and Zod schemas (compiled)
│   ├── ui/                   # Shared React primitives (shadcn/ui base)
│   ├── logger/               # Structured JSON logger (@repo/logger)
│   ├── eslint-config/        # Shared ESLint flat configs
│   └── typescript-config/    # Shared tsconfig base files
└── turbo.json
```

**Rule:** All deployable applications go under `apps/`. All internal shared libraries go under `packages/`. No other top-level workspace directories exist — do not create `services/`, `libs/`, or `shared/`.

### Naming

| Location | `name` field in `package.json` | Example |
|----------|-------------------------------|---------|
| `apps/*` | Short unscoped name | `"web"` |
| `packages/*` | `@repo/<slug>` | `"@repo/logger"` |

Use lowercase kebab-case for both directory names and slugs. The `@repo` scope is fixed — do not use `@app`, `@monorepo`, or any other scope.

### Referencing internal packages

Always use the workspace protocol. Source-exported packages (no build step):

```json
"@repo/logger": "workspace:*"
```

Build-output packages (compiled to `dist/`):

```json
"@repo/types": "*"
```

`workspace:*` is a Bun workspace specifier that resolves at install time. Use it for packages whose `exports` point directly at `./src/*.ts`. Use `"*"` for packages that emit a `dist/` (so Turbo can cache the build output).

---

## 3. Required files per unit

### New Next.js app under `apps/<name>/`

```
apps/<name>/
├── app/
│   ├── globals.css          # Tailwind 4 CSS-first import (@import "tailwindcss")
│   ├── layout.tsx           # Root layout with font + ThemeProvider wiring
│   └── page.tsx             # Landing page
├── components/
│   └── ui/                  # shadcn/ui components (managed, do not hand-edit)
├── lib/
│   └── utils.ts             # cn() helper from clsx + tailwind-merge
├── eslint.config.js         # Re-exports @repo/eslint-config/next
├── next.config.js           # serverExternalPackages for Prisma
├── package.json             # name = unscoped short name, private = true
├── postcss.config.mjs       # @tailwindcss/postcss plugin
└── tsconfig.json            # extends @repo/typescript-config/nextjs.json
```

### New internal package under `packages/<name>/`

```
packages/<name>/
├── src/
│   └── index.ts             # Single public entry point; named exports only
├── package.json             # name = @repo/<name>, private = true, type = "module"
└── tsconfig.json            # extends @repo/typescript-config/base.json
```

Add `eslint.config.mjs` only if the package contains React components (extend `@repo/eslint-config/react-internal`). Pure Node/TypeScript packages do not need an ESLint config.

Add `tsconfig.build.json` only if the package compiles to `dist/` (i.e., it is consumed by other packages via build output, like `@repo/types`). Source-exported packages (`exports` point at `./src/*.ts`) do not need a build tsconfig.

---

## 4. Config standards

### TypeScript — which base to extend

| Package type | Extends |
|---|---|
| Next.js app | `@repo/typescript-config/nextjs.json` |
| React component library | `@repo/typescript-config/react-library.json` |
| Pure Node / TypeScript package | `@repo/typescript-config/base.json` |

The base configs are in `packages/typescript-config/`. Never copy their options inline — always extend.

**Next.js app `tsconfig.json` additions** (the only local overrides allowed):

```json
{
  "extends": "@repo/typescript-config/nextjs.json",
  "compilerOptions": {
    "plugins": [{ "name": "next" }],
    "baseUrl": ".",
    "paths": { "@/*": ["./*"] }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules", ".next"]
}
```

**Node package `tsconfig.json`** (add `outDir` only if emitting):

```json
{
  "extends": "@repo/typescript-config/base.json",
  "compilerOptions": { "outDir": "dist" },
  "include": ["src/**/*.ts"],
  "exclude": ["node_modules", "dist"]
}
```

### ESLint — flat config format (ESLint 9)

All ESLint configs use the flat config format. Never use `.eslintrc.*` or `eslint.config.cjs`.

**Next.js app** (`eslint.config.js`):

```js
import { nextJsConfig } from "@repo/eslint-config/next";
export default nextJsConfig;
```

**React component library** (`eslint.config.mjs`):

```js
import { config } from "@repo/eslint-config/react-internal";
export default config;
```

Do not add rule overrides in app-level configs. Propose changes to `packages/eslint-config/` instead.

### Prettier

Prettier is configured at the monorepo root. No per-package `.prettierrc` or `prettier.config.*` files. The root `format` script runs `prettier --write "**/*.{ts,tsx,md}"` across the entire tree.

---

## 5. Package.json rules

### Required shape — Next.js app

```json
{
  "name": "<short-name>",
  "version": "0.1.0",
  "type": "module",
  "private": true,
  "scripts": {
    "dev": "next dev --port 3000",
    "prebuild": "cd ../.. && bun x turbo run build --filter=@repo/types",
    "build": "next build",
    "start": "next start",
    "lint": "eslint --max-warnings 0",
    "check-types": "tsc --noEmit"
  },
  "devDependencies": {
    "@repo/eslint-config": "*",
    "@repo/typescript-config": "*",
    "eslint": "^9.39.1",
    "typescript": "5.9.2"
  }
}
```

`prebuild` is required so `@repo/types` is compiled before Next.js tries to import its `dist/` output.

### Required shape — source-exported package (no build step)

```json
{
  "name": "@repo/<slug>",
  "version": "0.0.0",
  "type": "module",
  "private": true,
  "exports": {
    ".": "./src/index.ts"
  },
  "devDependencies": {
    "@repo/typescript-config": "*",
    "typescript": "5.9.2"
  }
}
```

### Required shape — compiled package (emits `dist/`)

```json
{
  "name": "@repo/<slug>",
  "version": "0.0.0",
  "type": "module",
  "private": true,
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js",
      "default": "./dist/index.js"
    }
  },
  "scripts": {
    "build": "tsc -p tsconfig.build.json",
    "prepare": "bun run build",
    "check-types": "tsc --noEmit"
  },
  "devDependencies": {
    "@repo/typescript-config": "*",
    "typescript": "5.9.2"
  }
}
```

### Pinning rules

- `typescript` is pinned to exactly `5.9.2` everywhere — no `^` or `~`.
- `@types/react` and `@types/react-dom` are pinned to `19.2.2` in any package that uses React.
- Everything else uses `^` (caret) semver ranges.
- The root `package.json` pins `packageManager: "bun@1.3.12"`. Do not change this.

### `private` flag

Every `package.json` in this repo — root, apps, and packages — has `"private": true`. Nothing in this monorepo is published to a registry.

---

## 6. Do not

| Antipattern | Why |
|---|---|
| Install runtime deps at the monorepo root | Root `dependencies` are shared by all workspaces via hoisting — add deps to the package that actually uses them |
| Add `devDependencies` at root except for `turbo`, `typescript`, `prettier`, `prisma` | These are the only true cross-workspace dev tools |
| Create a `tsconfig.json` without extending a `@repo/typescript-config/*` base | Options will drift from the rest of the codebase and silently diverge |
| Use `"type": "commonjs"` or `require()` | Every package in this repo is ESM (`"type": "module"`) |
| Add an `.eslintrc.*` file | This repo uses ESLint 9 flat config — `eslint.config.js` or `.mjs` only |
| Use `npm`, `yarn`, or `pnpm` | Package manager is `bun@1.3.12`. Always `bun install`, never `npm install` |
| Run `bun install` inside a package directory | Always run from the monorepo root; Bun resolves workspaces from the root |
| Add a new top-level workspace directory | Only `apps/*` and `packages/*` are declared in the root `package.json` workspaces |
| Set `noEmit: false` in a Next.js app tsconfig | Next.js handles compilation; `noEmit: true` is inherited from `nextjs.json` |
| Duplicate a turbo task definition in a package's `turbo.json` | Tasks are defined once in the root `turbo.json`; packages opt in via their `scripts` |
| Add a `turbo.json` to an individual package | The root `turbo.json` is the single source of truth for all task pipelines |
| Export from `apps/web` for other packages to import | Apps are consumers only; cross-app shared code belongs in `packages/` |
| Manually edit files in `apps/web/components/ui/` | These are shadcn/ui managed files; add components with `bunx shadcn@latest add <name>` |

---

## 7. Verification checklist

Before considering scaffolding complete, confirm every item:

### For a new app

- [ ] Directory is under `apps/`, not at the monorepo root
- [ ] `package.json` has `"private": true` and `"type": "module"`
- [ ] `tsconfig.json` extends `@repo/typescript-config/nextjs.json`
- [ ] `eslint.config.js` re-exports `@repo/eslint-config/next` only
- [ ] `next.config.js` includes `serverExternalPackages: ["@prisma/client", "@prisma/adapter-pg"]`
- [ ] `bun install` succeeds from the monorepo root with no errors
- [ ] `bun run check-types` passes (from root or the app directory)
- [ ] `bun run lint` passes with `--max-warnings 0`
- [ ] `bun run dev` starts the dev server without errors

### For a new package

- [ ] Directory is under `packages/`, not at the monorepo root
- [ ] `package.json` name is `@repo/<slug>`, `"private": true`, `"type": "module"`
- [ ] `tsconfig.json` extends the correct `@repo/typescript-config/*` base
- [ ] `exports` field points at `./src/index.ts` (source-exported) or `./dist/index.js` (compiled)
- [ ] If compiled: `tsconfig.build.json` exists and `build` script runs `tsc -p tsconfig.build.json`
- [ ] Package is listed as a dependency (`"@repo/<slug>": "workspace:*"` or `"*"`) in every app/package that uses it
- [ ] `bun install` succeeds from the monorepo root
- [ ] `bun run check-types` (from root) passes with the new package included
- [ ] The new package does not reference `../../` paths outside its own directory
