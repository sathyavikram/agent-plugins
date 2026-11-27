---
name: air-robot-docs
description: Bootstrap, author, style, validate, and connect standalone Air Robotics robot documentation repositories using Astro, Starlight, and @air-robotics/docs-theme so they run independently and aggregate automatically into air-robotics.ai.
---

# Skill: Air Robotics Robot Documentation (`air-robot-docs`)

Use this skill whenever creating, updating, or troubleshooting documentation inside an individual **Air Robotics** robot repository (e.g. `fabrica`).

Every robot repository must:
1. Run and build cleanly **standalone** (`pnpm --dir docs dev`, `pnpm --dir docs build`) with the exact Air Robotics look and feel via `@air-robotics/docs-theme`.
2. Be **fully responsive** across mobile, tablet, and desktop screen sizes with zero horizontal overflow.
3. Aggregate cleanly into `aiandrobotics/air-robotics-website` at `/docs/<slug>/` via `robots.yaml` and trigger automatic `dev.air-robotics.ai` rebuilds via `repository_dispatch`.

---

## Required Tech Stack

- **Node.js**: 22 LTS
- **Package Manager**: `pnpm` 10+
- **Framework**: `astro` (`^7.4.13`) + `@astrojs/starlight` (`^0.43.2`)
- **Type Checking**: `@astrojs/check` (`^0.9.12`) + `typescript` (`^5.8.2`, strict mode)
- **Shared Theme**: `@air-robotics/docs-theme` installed via `pnpm` git-subpath dependency:
  ```json
  "@air-robotics/docs-theme": "github:aiandrobotics/air-robotics-website#main&path:packages/theme"
  ```

---

## Standard Directory Layout

Follow this exact directory layout so `air-robotics-website`'s `robots.yaml` defaults (`docsPath: docs/src/content/docs`, `assetsPath: docs/public`) work without custom overrides:

```text
<robot-repo>/
├── .github/
│   └── workflows/
│       └── docs.yml                 # PR validation + repository_dispatch on push to main
└── docs/
    ├── package.json
    ├── astro.config.mjs
    ├── tsconfig.json
    ├── public/                      # Static assets (STL, schematics, downloadable files)
    └── src/
        ├── content.config.ts        # Astro content collection for Starlight
        └── content/
            └── docs/
                ├── index.mdx        # Required entrypoint (becomes /docs/<slug>/)
                └── ...              # Additional .md / .mdx guides & subdirectories
```

---

## Required Bootstrap Files

### 1. `docs/package.json`

```json
{
  "name": "<slug>-docs",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "astro dev",
    "build": "astro build",
    "preview": "astro preview",
    "check": "astro check && tsc --noEmit"
  },
  "dependencies": {
    "@air-robotics/docs-theme": "github:aiandrobotics/air-robotics-website#main&path:packages/theme",
    "@astrojs/starlight": "^0.43.2",
    "astro": "^7.4.13"
  },
  "devDependencies": {
    "@astrojs/check": "^0.9.12",
    "typescript": "^5.8.2"
  }
}
```

### 2. `docs/astro.config.mjs`

Always use `createAirStarlightConfig()` from `@air-robotics/docs-theme`.

> **Important (Starlight >= 0.39)**: Never put `autogenerate` and `label` in the same object. Wrap `autogenerate` inside `items: [{ autogenerate: { directory: '.' } }]`.

```js
import { createAirStarlightConfig } from '@air-robotics/docs-theme';
import starlight from '@astrojs/starlight';
import { defineConfig } from 'astro/config';

export default defineConfig({
  output: 'static',
  integrations: [
    starlight(
      createAirStarlightConfig({
        title: '<Robot Name> Docs',
        description: '<Short robot docs description>',
        githubUrl: 'https://github.com/aiandrobotics/<slug>',
        sidebar: [
          {
            label: '<Robot Name>',
            items: [{ autogenerate: { directory: '.' } }],
          },
        ],
      }),
    ),
  ],
});
```

### 3. `docs/tsconfig.json`

```json
{
  "extends": "astro/tsconfigs/strict",
  "include": [".astro/types.d.ts", "**/*"],
  "exclude": ["dist"]
}
```

### 4. `docs/src/content.config.ts`

```ts
import { defineCollection } from 'astro:content';
import { docsLoader } from '@astrojs/starlight/loaders';
import { docsSchema } from '@astrojs/starlight/schema';

export const collections = {
  docs: defineCollection({
    loader: docsLoader(),
    schema: docsSchema(),
  }),
};
```

### 5. `docs/src/content/docs/index.mdx` (Required Entrypoint)

Every robot docs repo **must** have `docs/src/content/docs/index.mdx` (or `index.md`) with valid Starlight frontmatter (`title` and `description`):

```mdx
---
title: <Robot Name> Overview
description: <One-sentence description of the robot>
---

Welcome to the **<Robot Name>** documentation.
```

### 6. `.github/workflows/docs.yml`

Validates standalone docs on PRs and triggers an automatic `dev.air-robotics.ai` rebuild on push to `main`:

```yaml
name: Robot Docs

on:
  pull_request:
    paths:
      - 'docs/**'
      - '.github/workflows/docs.yml'
  push:
    branches:
      - main
    paths:
      - 'docs/**'

permissions:
  contents: read

jobs:
  validate:
    name: Validate & Build Standalone Docs
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
        with:
          version: 10
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: pnpm
          cache-dependency-path: docs/pnpm-lock.yaml
      - name: Install dependencies
        working-directory: docs
        run: pnpm install
      - name: Typecheck and build standalone docs
        working-directory: docs
        run: pnpm check && pnpm build

  notify-main-website:
    name: Trigger air-robotics-website Dev Rebuild
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    needs: validate
    runs-on: ubuntu-latest
    steps:
      - name: Dispatch robot-docs-updated event
        env:
          DISPATCH_TOKEN: ${{ secrets.AIR_WEBSITE_DISPATCH_TOKEN }}
        run: |
          if [ -z "${DISPATCH_TOKEN}" ]; then
            echo "::notice::Skipping dispatch because AIR_WEBSITE_DISPATCH_TOKEN is not configured."
            exit 0
          fi
          curl -fsSL -X POST \
            -H "Accept: application/vnd.github+json" \
            -H "Authorization: Bearer ${DISPATCH_TOKEN}" \
            -H "X-GitHub-Api-Version: 2022-11-28" \
            https://api.github.com/repos/aiandrobotics/air-robotics-website/dispatches \
            -d "{\"event_type\":\"robot-docs-updated\",\"client_payload\":{\"repo\":\"${GITHUB_REPOSITORY}\",\"sha\":\"${GITHUB_SHA}\"}}"
```

---

## Authoring, Links & Responsive Design Rules

1. **Relative Internal Links**: Always link between doc pages using relative links (e.g., `./getting-started/` or `../assembly/`)—never hardcode root `/` doc paths—so links work identically both standalone (`/getting-started/`) and aggregated (`/docs/<slug>/getting-started/`).
2. **Images & Assets**:
   - Prefer colocated images inside `docs/src/content/docs/...` referenced via relative paths (`./images/frame.png`) so Astro optimizes them in both standalone and aggregated builds.
   - Put raw downloads (STL files, PDFs, firmware binaries) in `docs/public/`. Note that in the aggregated site they are served under `/robots/<slug>/...`.
3. **Responsive Across All Devices**:
   - `@air-robotics/docs-theme/starlight.css` automatically enforces fluid images/videos/SVGs (`max-inline-size: 100%; height: auto`), scrollable wide tables, and word wrapping.
   - Never hardcode fixed pixel widths (`width="900px"`) on custom HTML, embeds, or diagrams.
   - Keep table columns concise and always provide meaningful `alt` text on images.
4. **Ignore Build Artifacts**: Ensure the robot repo's `.gitignore` ignores `docs/node_modules/`, `docs/dist/`, and `docs/.astro/`.

---

## Registering in `air-robotics-website`

1. In the robot repo, add repository secret `AIR_WEBSITE_DISPATCH_TOKEN` (fine-grained PAT with `Contents: Read and write` on `aiandrobotics/air-robotics-website`).
2. If the robot repo is private, ensure `air-robotics-website` has repository secret `ROBOTS_READ_TOKEN` (`Contents: Read` on the robot repo).
3. Add or update the robot's entry in `air-robotics-website/robots.yaml`:
   ```yaml
   - slug: <slug>
     name: <Robot Name>
     status: Active
     tagline: <One-line tagline>
     summary: <Short catalog summary>
     repo: https://github.com/aiandrobotics/<slug>
     ref: main
     docsPath: docs/src/content/docs
     assetsPath: docs/public
     syncEnabled: true
     highlights:
       - <Highlight 1>
       - <Highlight 2>
   ```

---

## Verification Checklist

Before committing or pushing robot docs:
1. `pnpm --dir docs install` succeeds cleanly.
2. `pnpm --dir docs check` exits with `0` (zero Astro/TypeScript errors).
3. `pnpm --dir docs build` exits with `0` and produces `docs/dist/index.html`.
4. Preview locally (`pnpm --dir docs dev`) on mobile and desktop viewports to confirm zero horizontal overflow, clean light/dark contrast, and working relative links.
