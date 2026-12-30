# Shared Agent Context

This file is the **single source of truth** for manual additions to all AI agent context files.

Any content added here will be synchronized to:
- `AGENTS.md`
- `.github/agents/copilot-instructions.md` (GitHub Copilot)
- `.claude/config.md` (Claude)

`CLAUDE.md` imports this file directly, so Claude always sees the current version.

## Manual Additions

<!-- Add your shared context below this line -->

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

