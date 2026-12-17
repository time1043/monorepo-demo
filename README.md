# Reference

- [pnpm workspaces](https://pnpm.io/workspaces)
- [pnpm catalogs](https://pnpm.io/catalogs)
- [workspace protocol](https://pnpm.io/workspaces#workspace-protocol-workspace)
- [pnpm filtering](https://pnpm.io/filtering)
- [pnpm recursive run](https://pnpm.io/cli/recursive)
- [package exports](https://nodejs.org/api/packages.html)
- [peerDependencies](https://docs.npmjs.com/cli/v11/configuring-npm/package-json#peerdependencies)
- [Tailwind `@source`](https://tailwindcss.com/docs/detecting-classes-in-source-files#explicitly-registering-sources)
- [daisyUI + Vite](https://daisyui.com/docs/install/vite/)
- [tsconfig reference](https://www.typescriptlang.org/tsconfig)
- [Oxlint](https://oxc.rs/docs/guide/usage/linter)
- [Oxfmt](https://oxc.rs/docs/guide/usage/formatter)

# Project Structure

```
monorepo-demo
├── apps
│   └── web
├── packages
│   └── ui
├── package.json
├── pnpm-lock.yaml
└── pnpm-workspace.yaml
```

## Workspaces & SSOT

- `pnpm-workspace.yaml`

```yaml
packages:
  - apps/*
  - packages/*

catalog:
  react: ^19.3.1
  react-dom: ^19.3.1
  tailwindcss: ^4.3.3
  daisyui: ^5.7.50
  typescript: ~7.0.2
  '@types/react': ^19.3.4
  '@types/react-dom': ^19.3.0
```

- `package.json`

```json
{
  "scripts": {
    "typecheck": "pnpm -r typecheck",
    "web:build": "pnpm --filter @monorepo-demo/web build",
    "web:dev": "pnpm --filter @monorepo-demo/web dev"
  }
}
```

## Add inner dependency

- `packages/ui/package.json`

```json
{
  "name": "@monorepo-demo/ui",
  "private": true,
  "type": "module",
  "exports": {
    ".": "./src/index.ts",
    "./styles.css": "./src/styles.css"
  }
}
```

```sh
# "@monorepo-demo/ui": "workspace:*"
# pnpm --filter web add @monorepo-demo/ui --workspace
pnpm --filter @monorepo-demo/web add @monorepo-demo/ui --workspace
```

## `peerDependencies` & `devDependencies`

- `packages/ui/package.json`

```json
{
  "devDependencies": {
    "@types/react": "catalog:",
    "@types/react-dom": "catalog:",
    "typescript": "catalog:"
  },
  "peerDependencies": {
    "daisyui": "catalog:",
    "react": "catalog:",
    "react-dom": "catalog:",
    "tailwindcss": "catalog:"
  }
}
```

## Styles

- `packages/ui/src/styles.css`

```css
@import 'tailwindcss';
@source './';
@plugin "daisyui" {
  themes:
    light --default,
    dark --prefersdark;
}
```

- `apps/web/src/index.css`

```css
@import '@monorepo-demo/ui/styles.css';
```

## Typecheck

- `packages/ui/tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "es2023",
    "lib": ["ES2023", "DOM"],
    "module": "esnext",
    "skipLibCheck": true,

    /* Bundler mode */
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "verbatimModuleSyntax": true,
    "moduleDetection": "force",
    "noEmit": true,
    "jsx": "react-jsx",

    /* Linting */
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "erasableSyntaxOnly": true,
    "noFallthroughCasesInSwitch": true
  },
  "include": ["src"]
}
```

```jsonc
// packages/ui/package.json
"scripts": { "typecheck": "tsc --noEmit" }

// apps/web/package.json
"scripts": { "typecheck": "tsc -b" }
```

## Tooling at root

```sh
# `.oxlintrc.json`, `.oxfmtrc.json` at root
pnpm add -D oxfmt oxlint -w
```
