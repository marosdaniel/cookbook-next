<div align="center">

# 🍳 Cookbook Next

**A modern recipe sharing platform built with Next.js, Apollo Server, and Neon (Serverless Postgres)**

[![Next.js](https://img.shields.io/badge/Next.js-16.4.0-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.3.0-61DAFB?style=for-the-badge&logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-7.0.2-3178C6?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

[🚀 Live Demo](https://cookbook-next.vercel.app) • [📊 Coverage Report](https://marosdaniel.github.io/cookbook-next/) • [📝 Changelog](./CHANGELOG.md)

### SonarCloud Quality

| Metric           | Badge                                                                                                                                                                                                              |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Quality Gate     | [![Quality gate status](https://sonarcloud.io/api/project_badges/measure?project=marosdaniel_cookbook-next&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=marosdaniel_cookbook-next)              |
| Bugs             | [![Bugs](https://sonarcloud.io/api/project_badges/measure?project=marosdaniel_cookbook-next&metric=bugs)](https://sonarcloud.io/summary/new_code?id=marosdaniel_cookbook-next)                                     |
| Code Smells      | [![Code Smells](https://sonarcloud.io/api/project_badges/measure?project=marosdaniel_cookbook-next&metric=code_smells)](https://sonarcloud.io/summary/new_code?id=marosdaniel_cookbook-next)                       |
| Coverage         | [![Coverage](https://sonarcloud.io/api/project_badges/measure?project=marosdaniel_cookbook-next&metric=coverage)](https://sonarcloud.io/summary/new_code?id=marosdaniel_cookbook-next)                             |
| Duplicated Lines | [![Duplicated Lines (%)](https://sonarcloud.io/api/project_badges/measure?project=marosdaniel_cookbook-next&metric=duplicated_lines_density)](https://sonarcloud.io/summary/new_code?id=marosdaniel_cookbook-next) |
| Lines of Code    | [![Lines of Code](https://sonarcloud.io/api/project_badges/measure?project=marosdaniel_cookbook-next&metric=ncloc)](https://sonarcloud.io/summary/new_code?id=marosdaniel_cookbook-next)                           |
| Reliability      | [![Reliability Rating](https://sonarcloud.io/api/project_badges/measure?project=marosdaniel_cookbook-next&metric=reliability_rating)](https://sonarcloud.io/summary/new_code?id=marosdaniel_cookbook-next)         |
| Security         | [![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=marosdaniel_cookbook-next&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=marosdaniel_cookbook-next)               |
| Technical Debt   | [![Technical Debt](https://sonarcloud.io/api/project_badges/measure?project=marosdaniel_cookbook-next&metric=sqale_index)](https://sonarcloud.io/summary/new_code?id=marosdaniel_cookbook-next)                    |
| Maintainability  | [![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=marosdaniel_cookbook-next&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=marosdaniel_cookbook-next)           |
| Vulnerabilities  | [![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=marosdaniel_cookbook-next&metric=vulnerabilities)](https://sonarcloud.io/summary/new_code?id=marosdaniel_cookbook-next)               |

</div>

---

## ✨ Features

- 🔐 **Secure authentication** - NextAuth v5 credential flow with JWT sessions, Argon2id hashing, and legacy bcrypt fallback
- 🌍 **Internationalization** - English, Hungarian, and German locales via next-intl
- 🎨 **Modern UI** - Mantine-based interface with dark/light theme support and motion-enhanced page transitions
- 📱 **Responsive design** - Mobile-first layouts for browsing, auth, and recipe creation flows
- 🔍 **GraphQL API** - Apollo Server 5 with a modular schema, DataLoader batching, and graphql-armor hardening
- 🗄️ **Database** - Neon serverless Postgres with Prisma 7, connection pooling, and migrations
- 🧑‍🍳 **Recipe management** - Multi-step recipe composer with local draft saving, slug-based SEO routes, favorites, ratings, and follow relationships
- 🛠️ **Admin panel** - Role-protected metadata management with create, edit, activation, ordering, and audit logging
- 🧭 **Responsive footer** - Recipe-sharing CTA, Explore and Legal links, localized content, and normal-flow placement after page content
- ⚡ **Caching & rate limiting** - Upstash Redis caching with fallback behavior and sliding-window rate limiting on sensitive operations
- 🛡️ **Security hardening** - Zod validation, HTML sanitization, and strict security headers
- 🔎 **SEO** - Dynamic recipe metadata with Open Graph, Twitter cards, canonical URLs, and localized fallbacks
- ✅ **Type safety** - TypeScript across application, API, and validation code, with Zod schemas for validated inputs
- 🧪 **Testing** - Unit/integration tests with Vitest and end-to-end coverage with Playwright
- 📊 **State management** - Redux Toolkit for metadata and global app state
- 🎯 **Developer experience** - Biome, Turbopack, pnpm, and GitHub Actions automation

---

## 🛠️ Tech Stack

### Frontend

- **Framework:** Next.js 16.4.0 (App Router, Turbopack)
- **Language:** TypeScript 7.0.2
- **UI Library:** Mantine 9.7.2 (core, form, hooks, notifications, modals, spotlight, carousel)
- **Animation:** Motion ^14.1.0 for page, list, and interaction animations
- **State Management:** Redux Toolkit ^2.13.0
- **Forms:** Mantine Form + `mantine-form-zod-resolver` (Zod validation)
- **Data fetching:** Apollo Client ^4.3.3 (custom error-handling link with localized notifications)
- **Icons:** Tabler Icons React
- **i18n:** next-intl ^4.14.9 (English, Hungarian, German)

### Backend

- **API:** Apollo Server ^5.5.1 + GraphQL 17.0.2 (`@as-integrations/next`), modular schema (user/recipe/metadata), `graphql-armor` hardening, DataLoader batching
- **Database:** Serverless Postgres via Neon (`@neondatabase/serverless` + `@prisma/adapter-neon`, connection pooling)
- **ORM:** Prisma 7.10.0 (`@prisma/client` and Neon adapter)
- **Authentication:** NextAuth 5.0.0-beta.32 with JWT session strategy
- **Password hashing:** Argon2id (primary) with legacy bcryptjs fallback
- **Caching:** Upstash Redis ^1.39.0 (TTL-based query caching with fallback behavior)
- **Rate limiting:** Upstash Ratelimit ^2.2.0 (sliding window) on auth & mutation-heavy operations
- **Validation & sanitization:** Zod ^4.6.7 + sanitize-html ^2.18.0

### DevOps & Tools

- **Build Tool:** Turbopack
- **Testing:** Vitest ^5.0.4 + Testing Library + Happy DOM (unit/integration), Playwright ^1.64.0 (E2E)
- **Code Quality:** Biome 2.5.15
- **Package Manager:** pnpm 12.11.2
- **Deployment:** Vercel
- **CI/CD:** GitHub Actions + Semantic Release

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** 26.13+
- **pnpm** 12.11.2
- **Postgres / Neon** (Postgres-compatible, e.g. Neon serverless)

### Installation

```bash
# Clone the repository
git clone https://github.com/marosdaniel/cookbook-next.git
cd cookbook-next

# Install dependencies
pnpm install

# Copy environment variables
cp .env.example .env.local

# Set up your environment variables in .env.local
# - DATABASE_URL
# - NEXTAUTH_SECRET
# - NEXTAUTH_URL
# - SONAR_TOKEN (optional; only needed to fetch SonarCloud issues)
```

### Environment Variables

Create a `.env.local` file with the variables this app actually uses:

```env
# Database (Postgres / Neon)
DATABASE_URL=postgresql://username:password@db-host:5432/cookbook

# NextAuth (NEXTAUTH_SECRET must be at least 32 characters)
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=replace-with-at-least-32-character-secret-value

# Public canonical URL for SEO metadata and Open Graph URLs
NEXT_PUBLIC_SITE_URL=http://localhost:3000

# Optional GraphQL / Rate Limit / Redis toggles
GRAPHQL_ALLOWLIST_ENFORCE=false
UPSTASH_RATELIMIT_ANALYTICS=false
REDIS_BREAKER_THRESHOLD=3
RATE_LIMIT_TIMEOUT_MS=750

# Optional email delivery (used by password reset / welcome emails)
EMAIL_HOST=smtp.example.com
EMAIL_PORT=587
EMAIL_SECURE=false
EMAIL_USER=your-email-user
EMAIL_PASSWORD=your-email-password
EMAIL_FROM=hello@example.com
EMAIL_FROM_NAME=Cookbook

# Optional Redis / Upstash caching
UPSTASH_REDIS_REST_URL=https://your-upstash-url.upstash.io
UPSTASH_REDIS_REST_TOKEN=your-upstash-token

# Node Environment
NODE_ENV=development

# Optional: SonarCloud issue retrieval (see the SonarCloud section)
SONAR_TOKEN=your-sonarcloud-token
```

### Development

```bash
# Run development server (with Turbopack)
pnpm dev

# Run type checking
pnpm typecheck

# Run tests
pnpm test:unit
pnpm test:coverage
```

Open [http://localhost:3000](http://localhost:3000) to view the app.

### GraphQL Code Generation

This project uses **GraphQL Code Generator** (`@graphql-codegen/client-preset`) to generate TypeScript artifacts from the GraphQL schema and client documents. `pnpm codegen:check` verifies those generated files remain synchronized. Current Apollo operations still use hand-maintained interfaces and typed-document casts in `src/lib/graphql/queries.ts`; generated operation types are not yet the runtime source of truth.

#### Quick Start

```bash
# Generate types from schema + client documents
pnpm codegen

# Verify types are up-to-date (run before committing)
pnpm codegen:check

# Watch mode (optional, during development)
pnpm codegen --watch
```

#### What Gets Generated

- **Input types** – `RecipeCreateInput`, `IngredientInput`, `PasswordEditInput`, etc.
- **Operation result types** – `GetRecipeByIdQuery`, `CreateRecipeMutation`, etc.
- **Typed operation artifacts** – generated operation result and variable types; existing Apollo operation documents still have separately maintained client interfaces

#### Adding a Query or Mutation

1. **Add to `.graphql` file** → `src/lib/graphql/typeDefs/recipe.graphql`
2. **Create resolver** → `src/lib/graphql/resolvers/recipe/queries/`
3. **Add operation document** → `src/lib/graphql/queries.ts` or `mutations.ts`
4. **Run `pnpm codegen`** → Types are auto-generated

#### CI Integration

The deployment pipeline runs `pnpm codegen:check` to verify schema and client documents stay synchronized. Failures indicate missing code generation after schema changes.

**For more details**, see [📖 GraphQL Documentation](./docs/GRAPHQL.md) – covers schema structure, security (persisted queries, field-level auth), and best practices.

### Building for Production

```bash
# Generate Prisma client and build
pnpm build

# Start production server
pnpm start
```

---

## 📁 Project Structure

```
cookbook-next/
├── src/
│   ├── app/                    # Next.js App Router pages and route groups
│   │   ├── (auth)/            # Authentication pages (login, signup, reset password)
│   │   ├── api/               # API routes, including GraphQL
│   │   │   └── graphql/       # Apollo Server endpoint
│   │   ├── me/                # User account pages (profile, recipes, favorites, following)
│   │   ├── recipes/           # Recipe listing and detail pages
│   │   ├── layout.tsx         # Root layout and global metadata
│   │   └── page.tsx           # Home page
│   ├── components/            # Reusable UI components
│   │   ├── buttons/           # Favorite, follow, auth action buttons
│   │   ├── Footer/            # Footer UI
│   │   ├── HeaderSearch/      # Search UI
│   │   ├── Navbar/            # Main navigation
│   │   ├── Recipe/            # Recipe cards, forms, rating, carousel
│   │   └── Shell/             # App shell layout
│   ├── lib/                   # Core application logic
│   │   ├── apollo/            # Apollo client setup
│   │   ├── auth/              # NextAuth config and password helpers
│   │   ├── email/             # Nodemailer and email templates
│   │   ├── graphql/           # GraphQL schema, resolvers, queries, mutations
│   │   ├── prisma/            # Prisma client and related helpers
│   │   ├── redis/             # Upstash Redis client and circuit breaker
│   │   ├── services/          # Recipe/User service layer
│   │   ├── store/             # Redux Toolkit slices and hooks
│   │   └── validation/        # Zod validation helpers
│   ├── locales/               # Translation JSON files
│   ├── providers/             # Mantine, Apollo, and session providers
│   └── types/                 # Shared TypeScript types
├── prisma/
│   └── schema.prisma          # Database schema and models
├── scripts/                   # Project utility scripts
├── public/                    # Static assets and manifest files
├── e2e/                       # Playwright end-to-end tests
├── docs/                      # Project documentation
├── .github/                   # GitHub Actions workflows
└── coverage/                  # Test coverage artifacts
```

---

## 🧪 Testing

This project maintains high code quality with comprehensive test coverage.

```bash
# Run all unit tests
pnpm test:unit

# Run tests with coverage report
pnpm test:coverage

# View coverage report
open coverage/index.html
```

**Latest Coverage:** [View Full Report](https://marosdaniel.github.io/cookbook-next/)

### End-to-end (E2E) tests

This repository uses Playwright for end-to-end tests. E2E tests are placed under the `e2e/` folder and are split into reusable "test-cases" and higher-level "suites". See the dedicated documentation for details and examples: [E2E Test Documentation](docs/E2E.md).

Quick commands:

```bash
# Install Playwright browsers (first time or CI)
pnpm exec playwright install --with-deps chromium

# Run E2E headless
pnpm test:e2e

# Run Playwright UI runner
pnpm test:e2e:ui

# Run E2E in CI-clean mode (forces fresh webserver)
CI=1 pnpm test:e2e
```

Where reports and artifacts are written:

- `playwright-report/` — HTML report (local)
- `test-results/` — raw results and traces/videos (CI artifact)
- On CI the reports are uploaded and published to GitHub Pages under the project (see `.github/workflows/deploy.yml`).

---

## 🔎 SonarCloud

SonarCloud analyzes this project in CI after the coverage report is generated. The workflow uploads the analysis using the `SONAR_TOKEN` GitHub Actions secret; the badges above show selected project metrics, and the [SonarCloud project dashboard](https://sonarcloud.io/project/overview?id=marosdaniel_cookbook-next) shows the analysis results.

### Fetch issues locally

The `sonar:issues` script reads existing issue data from SonarCloud; it does **not** start a new analysis. It fetches all unresolved issues for project key `marosdaniel_cookbook-next`, follows the API pagination, and prints a table with the issue key, severity, type, status, rule, file, line, and message.

1. Create a token in SonarCloud under **My Account → Access Tokens**. The account associated with the token must be able to browse this project.
2. Add it to the project-root `.env.local` file:

   ```env
   SONAR_TOKEN=your-sonarcloud-token
   ```

3. Run the script to print the issue table in the terminal:

   ```bash
   pnpm sonar:issues
   ```

   To also save the full issue records and metadata as JSON:

   ```bash
   pnpm sonar:issues --output sonar-issues.json
   ```

The script reads `.env.local` directly; this file is excluded from Git. Keep the token private and do not share it in logs. The JSON file is written to the current directory when `--output` is used.

---

## 📊 GraphQL API

The application uses Apollo Server with a type-safe GraphQL API.

### Endpoint

```
POST /api/graphql
```

### Key Operations

**User queries/mutations:**

- `getUserById`, `getFavoriteRecipes`, `getFollowing` - profile-related data access
- `createUser`, `updateUser`, `changePassword`, `resetPassword`, `setNewPassword` - account lifecycle and password flows
- `addToFavoriteRecipes`, `removeFromFavoriteRecipes`, `followUser`, `unfollowUser` - social interactions

**Recipe queries/mutations:**

- `getRecipes` and `getRecipeById` - recipe listing and detail retrieval
- `createRecipe`, `editRecipe`, `deleteRecipe` - recipe lifecycle
- `rateRecipe`, `deleteRating` - recipe rating flows

**Metadata queries:**

- `getAllMetadata`, `getMetadataByType`, `getMetadataByKey` - database-backed reference data for categories, labels, units, difficulty, cuisines, dietary flags, allergens, and equipment; admins manage entries in the protected admin panel

### Authentication & Protection

GraphQL operations are protected based on user roles (public / authenticated user / blogger / admin) via an operation-permission plugin, and additionally hardened with:

- **graphql-armor** (depth/complexity/amount limiting)
- **Role-based operation authorization** and field-level access checks
- **Rate limiting** (sliding window via Upstash) on sensitive recipe, password, and admin metadata operations
- **Query result limits** (max 100 items per request)

---

## 🔐 Authentication Flow

1. **Registration:** User signs up with email/password (Zod-validated, sanitized input)
2. **Login:** Credentials verified with Argon2id (legacy accounts fall back to bcrypt)
3. **JWT Token:** Generated via NextAuth v5, enriched with user data (id, role, username, locale)
4. **Session:** Stored in secure HTTP-only cookie
5. **Remember Me:** Extended session (14 days vs 2 hours)
6. **Password Reset:** Token-based email recovery
7. **Route protection:** Middleware (`src/proxy.ts`) guards authenticated areas (`/me/*`), redirecting to `/login` with a callback URL

---

## 🌍 Internationalization

Supported languages:

- 🇬🇧 English (en-gb)
- 🇭🇺 Hungarian (hu)
- 🇩🇪 German (de)

Language files are located in `src/locales/`.

---

## 🎨 Theming

The app supports **dark** and **light** themes using Mantine's theming system.

Theme configurations:

- `src/providers/mantine/lightTheme.ts`
- `src/providers/mantine/darkTheme.ts`

---

## 📦 Database Schema

The Prisma schema is located at `prisma/schema.prisma`, running on Neon (serverless Postgres) with connection pooling (`@prisma/adapter-neon`, max 10 connections, 1 use per connection).

**Models:**

- **User** - profile, unique email/username, locale, `role` (`ADMIN` / `USER` / `BLOGGER`), reset-password token/expiry
- **Recipe** - title/description, unique+indexed `slug`, author (FK), JSON metadata fields (category, labels, difficulty, cuisine, cost level, dietary flags, allergens, equipment), SEO fields (`seoTitle`, `seoDescription`, `socialImage`), time-tracking fields (prep/cook/rest/total minutes), `favoritedBy` (M2M with User)
- **Ingredient** / **PreparationStep** - recipe sub-entities with cascading delete on recipe removal
- **Rating** - one rating per user per recipe (composite unique index), aggregated via DataLoader
- **Follow** - explicit join table modeling a user-follows-user graph

```prisma
model User {
   id                   String   @id @default(uuid())
   firstName            String
   lastName             String
   userName             String   @unique
   email                String   @unique
   password             String
   locale               String   @default("en-gb")
   role                 UserRole @default(USER)
   resetPasswordToken   String?
   resetPasswordExpires DateTime?
   createdAt            DateTime @default(now())
   updatedAt            DateTime @updatedAt
}

enum UserRole {
   ADMIN
   USER
   BLOGGER
}
```

---

## 🔧 Scripts

| Script                        | Description                                                                                        |
| ----------------------------- | -------------------------------------------------------------------------------------------------- |
| `pnpm dev`                    | Start the Next.js development server with Turbopack                                                |
| `pnpm build`                  | Generate Prisma client and build the production app                                                |
| `pnpm start`                  | Start the production server                                                                        |
| `pnpm postinstall`            | Generate the Prisma client after dependency installation                                           |
| `pnpm typecheck`              | Run Prisma generation and TypeScript type checking                                                 |
| `pnpm test:unit`              | Run unit and integration tests with Vitest                                                         |
| `pnpm test:coverage`          | Run tests and generate coverage reports                                                            |
| `pnpm test:e2e`               | Run Playwright end-to-end tests                                                                    |
| `pnpm test:e2e:ui`            | Launch the Playwright UI runner                                                                    |
| `pnpm test:integration`       | Run the integration test suite with Vitest                                                         |
| `pnpm lint`                   | Lint the codebase with Biome                                                                       |
| `pnpm lint:fix`               | Auto-fix Biome issues                                                                              |
| `pnpm format`                 | Format code with Biome                                                                             |
| `pnpm format:fix`             | Auto-format code with Biome                                                                        |
| `pnpm deps:update`            | Refresh dependency versions with npm-check-updates                                                 |
| `pnpm deps:update:without-ts` | Refresh dependencies while keeping TypeScript pinned                                               |
| `pnpm analyze`                | Build the app with the Next.js bundle analyzer                                                     |
| `pnpm audit:fix`              | Apply available pnpm audit fixes                                                                   |
| `pnpm codegen`                | Generate TypeScript types from the GraphQL schema                                                  |
| `pnpm codegen:check`          | Verify generated GraphQL types are up to date                                                      |
| `pnpm sonar:issues`           | Display unresolved SonarCloud issues in a table (optional full JSON output with `--output <file>`) |

---

## 🚢 Deployment

This project is deployed on **Vercel** and uses a GitHub Actions workflow for CI/CD.

### Automatic Deployments

- **Production:** pushes to the `main` branch
- **Preview:** pull requests targeting `main`

### Manual Deployment

```bash
vercel --prod
```

### Environment Variables for Deployment

Set application runtime variables in Vercel project settings:

- `DATABASE_URL`
- `NEXTAUTH_SECRET`
- `NEXTAUTH_URL`

Set these as GitHub Actions secrets for CI and deployment:

- `DATABASE_URL`
- `DIRECT_URL` (optional; defaults to `DATABASE_URL`)
- `VERCEL_TOKEN`
- `VERCEL_ORG_ID`
- `VERCEL_PROJECT_ID`
- `SONAR_TOKEN`

### CI/CD Pipeline

The workflow in [.github/workflows/deploy.yml](.github/workflows/deploy.yml) runs the following stages:

1. **Quality checks**
   - Biome linting
   - GraphQL generated type verification
   - TypeScript type checking
   - Vitest test suite

2. **E2E tests**
   - Playwright browser install and test execution

3. **Coverage and reports**
   - Vitest coverage generation
   - GitHub Pages publication for coverage and Playwright reports

4. **SonarCloud analysis**
   - Code quality and coverage analysis after the coverage report is generated

5. **Deployment**
   - Vercel production deploy from `main`
   - semantic-release versioning and changelog generation

#### 🏷️ Commit Message Conventions

Use clear conventional commits for consistency:

```bash
git commit -m "feat(auth): add password reset flow"
git commit -m "fix(navbar): correct mobile menu alignment"
git commit -m "docs: update README"
```

Useful prefixes:

- `feat:` - new feature
- `fix:` - bug fix
- `docs:` - documentation only
- `style:` - formatting / style changes
- `refactor:` - refactoring
- `test:` - test updates
- `chore:` - maintenance
- `perf:` - performance improvement
- `ci:` - CI/CD changes

If you need to skip CI for a docs-only change, you can use:

```bash
git commit -m "docs: update README [skip ci]"
```

---

## 🤝 Contributing

Contributions are welcome. A typical workflow:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes and add or update tests where relevant
4. Run the relevant checks (`pnpm lint`, `pnpm typecheck`, `pnpm test:unit`)
5. Commit your changes and open a pull request

### Code Style

- Use **Biome** for linting and formatting
- Follow **TypeScript** best practices
- Write **tests** for new features and bug fixes
- Keep commits **atomic** and **semantic**

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Daniel Maros**

- GitHub: [@marosdaniel](https://github.com/marosdaniel)
- Repository: [cookbook-next](https://github.com/marosdaniel/cookbook-next)

---

## 🙏 Acknowledgments

- [Next.js](https://nextjs.org/) - The React Framework
- [Mantine](https://mantine.dev/) - React Components Library
- [Apollo GraphQL](https://www.apollographql.com/) - GraphQL Implementation
- [Prisma](https://www.prisma.io/) - Next-generation ORM
- [NextAuth.js](https://next-auth.js.org/) - Authentication for Next.js
- [Vercel](https://vercel.com/) - Deployment Platform

---

<div align="center">

Made with ❤️ by Daniel Maros

⭐ Star this repo if you find it useful!

</div>
