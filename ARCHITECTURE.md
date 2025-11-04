# Project Architecture & Structure

## Overview

This is a **Turborepo monorepo** that powers Storybook's main website and documentation. It's built with Next.js 14, React 18, TypeScript, and Tailwind CSS, following a modular architecture with shared packages and applications.

## Monorepo Structure

The project is organized into two main directories:

- **`apps/`** - Applications (Next.js apps)
- **`packages/`** - Shared packages (libraries, configs, utilities)

## Applications

### `apps/frontpage`
The main website and documentation application for Storybook.

**Key Features:**
- Next.js 14 App Router
- MDX-based documentation system
- Content stored in `content/` directory (docs and snippets)
- Integrated with Algolia for search
- Supports Storybook for component development
- Uses GraphQL for data fetching
- Includes analytics (Plausible) and monitoring (Sentry)

**Port:** 3000 (default)

**Structure:**
- `app/` - Next.js app directory with routes and layouts
- `components/` - React components (283 files)
- `content/` - MDX documentation files
- `lib/` - Utility functions and data fetching logic
- `scripts/` - Build and data processing scripts
- `redirects/` - Redirect configuration

### `apps/addon-catalog`
A catalog application for browsing Storybook addons.

**Key Features:**
- Next.js 14 App Router
- GraphQL integration for fetching addon data
- Search and filtering capabilities
- Tag-based organization
- MDX support for addon descriptions

**Port:** 3001

**Structure:**
- `app/` - Next.js routes with dynamic `[...addonName]` routes
- `components/` - UI components (addon display, search, tags)
- `lib/` - Data fetching functions (GraphQL queries)
- `themes/` - Code syntax highlighting themes

## Shared Packages

### `packages/ui`
Shared React component library used across applications.

**Features:**
- Tailwind CSS-based styling
- Radix UI primitives for accessible components
- Storybook integration for component development
- MDX components for documentation rendering
- Includes: headers, footers, navigation, search, forms, code snippets

**Exports:**
- Default export: `./src/main.ts` - Component exports
- Styles: `./styles.css` - Compiled Tailwind CSS

### `packages/utils`
Shared utility functions and helpers.

**Features:**
- GraphQL request utilities
- Response validation helpers
- Data fetching utilities (GitHub, Discord, npm, YouTube APIs)
- Type definitions for docs (languages, package managers, renderers, versions)
- Utility functions (`cn`, `get-version`)

### `packages/eslint-config`
Shared ESLint configurations for:
- Library packages
- Next.js applications
- React components
- Storybook

### `packages/tailwind-config`
Shared Tailwind CSS configuration extended across apps.

### `packages/typescript-config`
Shared TypeScript configurations:
- `base.json` - Base configuration
- `nextjs.json` - Next.js-specific config
- `react-library.json` - React library config

## Technology Stack

### Core Technologies
- **Next.js 14** - React framework with App Router
- **React 18** - UI library
- **TypeScript** - Type safety
- **Tailwind CSS** - Utility-first CSS framework
- **Turborepo** - Monorepo build system

### Key Dependencies
- **MDX** - Markdown with JSX support for documentation
- **GraphQL** - Data fetching via `graphql-request`
- **Radix UI** - Accessible component primitives
- **Framer Motion** - Animation library
- **Rehype/Remark** - Markdown processing plugins
- **Storybook** - Component development environment
- **Vitest** - Testing framework (frontpage)

### Build & Development Tools
- **Turbo** - Task orchestration and caching
- **Prettier** - Code formatting
- **ESLint** - Linting
- **tsx** - TypeScript execution

## Build System

### Turborepo Tasks

The project uses Turborepo for task orchestration with the following key tasks:

- **`dev`** - Run development servers (persistent, no cache)
- **`build`** - Build all apps (depends on `fetch-docs` and `generate-redirects`)
- **`lint`** - Lint all packages/apps
- **`typecheck`** - TypeScript type checking
- **`test`** - Run tests
- **`storybook`** - Start Storybook dev servers
- **`fetch-docs`** - Fetch documentation from external sources
- **`generate-redirects`** - Generate redirect configuration files
- **`clean`** - Clean build artifacts

### Build Dependencies

Tasks have explicit dependencies:
- `build` depends on `fetch-docs`, `generate-redirects`, and upstream builds (`^build`)
- `lint` and `typecheck` depend on upstream tasks (`^lint`, `^typecheck`)

## Data Flow

### Frontpage
1. Documentation content is fetched via `fetch-docs` script
2. Content is processed from MDX files in `content/` directory
3. GraphQL queries fetch external data (GitHub, npm stats, etc.)
4. Data is rendered through Next.js App Router pages

### Addon Catalog
1. GraphQL queries fetch addon data from external API
2. Data is paginated and cached
3. Components render addon listings, details, and search results

## Content Management

- **Documentation:** MDX files in `apps/frontpage/content/docs/`
- **Code Snippets:** MDX files in `apps/frontpage/content/snippets/`
- **Assets:** Static assets in `apps/frontpage/public/docs-assets/`

## Development Workflow

1. **Install dependencies:** `npm install`
2. **Fetch docs:** `npm run fetch-docs` (or via turbo)
3. **Run dev servers:** `npm run dev` (runs all apps)
4. **Build:** `npm run build` (builds all apps with dependencies)

## Environment Variables

Global environment variables configured in `turbo.json`:
- `ALGOLIA_API_KEY` - Search functionality
- `NEXT_PUBLIC_ALGOLIA_API_KEY` - Client-side search
- `SENTRY_KEY` - Error monitoring
- `GITHUB_STORYBOOK_BOT_PAT` - GitHub API access
- `GCP_CREDENTIALS` - Google Cloud services
- And others for deployment context

## Package Manager

- **npm** (v10.8.0) - Used via workspaces
- **Node.js** >= 18 required

## Key Architectural Decisions

1. **Monorepo:** Enables code sharing and consistent tooling across apps
2. **Turborepo:** Provides efficient task orchestration and caching
3. **Shared UI Package:** Ensures consistent design system across applications
4. **MDX:** Allows rich, interactive documentation
5. **App Router:** Next.js 14 App Router for modern routing and layouts
6. **TypeScript:** Type safety across the entire codebase
7. **Component-Driven Development:** Storybook integration for isolated component development
