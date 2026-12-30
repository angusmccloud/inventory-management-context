# inventory-management-context Development Guidelines

Auto-generated from all feature plans. Last updated: 2025-12-08

## Active Technologies
- TypeScript 5.x with strict mode enabled + Next.js 16 (App Router), React 19, Tailwind CSS 3.x, existing theme system (`lib/theme.ts`) (008-common-components)
- N/A (frontend-only feature, no data persistence) (008-common-components)
- TypeScript 5.x with strict mode (frontend & backend) (006-nfc-inventory-tap)
- Amazon DynamoDB (single-table design, extends existing InventoryManagement table) (006-nfc-inventory-tap)
- Amazon DynamoDB (single-table design pattern, extends existing table from 001) (004-suggester-workflow)
- TypeScript 5 (strict mode) + Next.js 16 App Router, Tailwind CSS 3.4, React 18 (009-theme-color-update)
- N/A (frontend-only changes) (009-theme-color-update)
- TypeScript 5 with strict mode + Next.js 16 App Router, React 19, AWS SDK v3 (010-streamline-quantity-controls)
- Amazon DynamoDB (existing inventory items) (010-streamline-quantity-controls)
- TypeScript 5 with strict mode + Next.js 16 (App Router), React 18, Tailwind CSS 3.x (011-mobile-responsive-ui)
- TypeScript 5 (strict mode), Node.js 24.x LTS + Next.js 16 App Router, React 18 (013-url-path-cleanup)
- N/A (frontend-only routing changes) (013-url-path-cleanup)
- TypeScript 5 (strict), React 18, Next.js 16 App Router + Tailwind CSS (existing), Next.js viewport metadata API, CSS `env(safe-area-inset-*)`, pointer events API (no new npm packages) (017-ios-pwa-enhancements)
- N/A — no new data stored; pull-to-refresh reuses existing API fetch functions (017-ios-pwa-enhancements)

- TypeScript 5 with strict mode enabled (001-family-inventory-mvp)

## Project Structure

```text
src/
tests/
```

## Commands

npm test && npm run lint

## Code Style

TypeScript 5 with strict mode enabled: Follow standard conventions

## Recent Changes
- 017-ios-pwa-enhancements: Added TypeScript 5 (strict), React 18, Next.js 16 App Router + Tailwind CSS (existing), Next.js viewport metadata API, CSS `env(safe-area-inset-*)`, pointer events API (no new npm packages)
- 013-url-path-cleanup: Added TypeScript 5 (strict mode), Node.js 24.x LTS + Next.js 16 App Router, React 18
- 011-mobile-responsive-ui: Added TypeScript 5 with strict mode + Next.js 16 (App Router), React 18, Tailwind CSS 3.x


<!-- MANUAL ADDITIONS START -->

## Build Tool & Deployment

- **Frontend Build Tool**: Next.js built-in bundler (there is no Vite in this project)
- **Frontend Deployment**: AWS Amplify Hosting, running the Next.js server on Node 24. The app has server-rendered routes and API routes, so it is NOT a static S3 export
- **Build Command**: `npm run build` (`next build`, outputs to `.next/`)
- **Node.js**: frontend 24.x, backend Lambda 26.x (`Runtime` in `template.yaml`)

## Project-Specific Guidelines

- Always use Zod for input validation at API boundaries
- Follow the constitution at `.specify/memory/constitution.md`
- DynamoDB queries MUST use indexes (no table scans allowed)
- All code MUST be TypeScript 5 with strict mode enabled

## Common Patterns

### Frontend Development
- Run `npm run dev` (`next dev`)
- Configure path aliases in `tsconfig.json` (and mirror them in `jest.config.ts`)
- Client-side environment variables must be prefixed with `NEXT_PUBLIC_`

### Authentication
- All API endpoints require JWT Bearer token from AWS Cognito
- Family context (`familyId`) is extracted from JWT `custom:familyId` claim
- Role-based access control: `admin` (full access) or `suggester` (read + suggest)
- Lambda authorizer validates JWT and injects context

### DynamoDB Access
- Use single-table design pattern
- All queries filter by `familyId` for family isolation
- Use GSI2 for low-stock queries and shopping list filtering
- Never use table scans (always query with proper indexes)

### Error Handling
- Use structured error responses with Zod validation errors
- Include correlation IDs in all errors for tracing
- Log errors with CloudWatch structured JSON format
- Return appropriate HTTP status codes (400, 401, 403, 404, 500)

### Deployment
- Frontend: AWS Amplify Hosting
- Backend: Deploy via AWS SAM (`sam deploy`)
- Always run tests before deployment
- Use environment-specific configurations (dev, staging, prod)
<!-- MANUAL ADDITIONS END -->
