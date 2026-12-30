# AGENTS.md

This file provides guidance to agents when working with code in this repository.

## Repository Type

This is a **SpecKit context repository** containing commands, templates, and scripts for AI-assisted development. It is NOT the application codebase itself.

## Authoritative Source

The constitution at `.specify/memory/constitution.md` is the **NON-NEGOTIABLE** authority for all development decisions. Always consult it first.

## NON-NEGOTIABLE Principles

1. **TypeScript 5 with strict mode** - No implicit `any` types allowed
2. **Test-first development** - 80% coverage required for critical paths
3. **Jest and React Testing Library** - Mandatory testing frameworks
4. **Infrastructure as Code** - ALWAYS use template.yaml for AWS configuration (see docs/INFRASTRUCTURE-AS-CODE-BEST-PRACTICES.md)

## Technology Stack (for actual codebase)

- Next.js 16 with App Router
- TypeScript 5 strict mode
- Node.js 24.x (frontend); backend Lambda 26.x
- React 19
- AWS SAM for deployment
- DynamoDB (single-table design)

## Feature Branch Convention

Feature branches MUST follow pattern: `###-feature-name` (e.g., `001-user-auth`)

## SpecKit Workflow

SpecKit commands are available for multiple AI assistants:
- **GitHub Copilot**: `.github/prompts/` and `.github/agents/`
- **Claude**: `.claude/skills/` (invoked as `/speckit-specify`, `/speckit-plan`, ...)

Available commands:
- `speckit.constitution` - Create/update project constitution
- `speckit.specify` - Create feature specification
- `speckit.clarify` - Resolve spec ambiguities
- `speckit.plan` - Generate implementation plan
- `speckit.tasks` - Generate task breakdown
- `speckit.checklist` - Generate quality checklists
- `speckit.analyze` - Cross-artifact consistency analysis
- `speckit.implement` - Execute implementation tasks
- `speckit.converge` - Assess the codebase and append remaining work as tasks (Claude and Copilot)
- `speckit.taskstoissues` - Convert tasks to issues

Claude and Copilot are managed by the `specify` CLI (`specify integration upgrade <key>`).

## Critical Gotchas

1. The active feature is recorded in `.specify/feature.json` (per checkout, not committed); override it with `SPECIFY_FEATURE_DIRECTORY`
2. Checklists validate **requirements**, NOT implementation
3. Task format: `- [ ] [TaskID] [P?] [Story?] Description with file path`
4. Templates are in `.specify/templates/`
5. Scripts are in `.specify/scripts/bash/`
6. **ALWAYS use template.yaml for AWS configurations** - Manual console operations only for SES domain verification and third-party DNS (see docs/INFRASTRUCTURE-AS-CODE-BEST-PRACTICES.md)

## Agent Context Synchronization

When adding shared context that should apply to all AI agents:

1. **Edit the shared source**: `.specify/memory/agent-shared-context.md`
2. **Run the sync script**: `.specify/scripts/bash/sync-agent-contexts.sh`

This ensures GitHub Copilot and Claude both receive the same guidelines.

**Quick Reference**: See `.specify/AGENT-SYNC-QUICK-REFERENCE.md`
**Full Documentation**: See `.specify/docs/agent-context-sync.md`

# IMPORTANT: Multi-folder workspace

This VS Code workspace has 3 folders and they are ONE project:

- inventory-management-context (specs)
- inventory-management-backend (implementation)
- inventory-management-frontend (implementation)

When answering or making changes:
- ALWAYS search/read across ALL THREE folders
- You MAY edit files in backend and frontend without asking
- Context defines the contract; backend/frontend must conform
- Do not assume the current folder is the whole project

## Active Technologies
- TypeScript 5 (strict) with Node.js 20 Lambda runtimes + Next.js 16 App Router, AWS Lambda handlers, DynamoDB Document Client, SES/email service, background job scheduler (CloudWatch Events + Lambda) (001-notification-preferences)
- DynamoDB single-table design (Member + Notification entities) (001-notification-preferences)
- TypeScript 5.x (strict) targeting Node.js 20.x Lambda runtimes and Next.js 16 App Router + Next.js 16 + React 18, AWS Lambda + API Gateway, AWS SDK v3 DynamoDB Document Client, Cognito user pools, Zod validation, shared UI component library (Dialog, List, Button) (001-pending-invite-join)
- DynamoDB single-table (Family, Member, Invitation, InviteDecisionLog records share table) (001-pending-invite-join)
- TypeScript 5.x (strict), React 18, Node.js 20 Lambda runtimes (015-user-settings)
- DynamoDB single-table design (FAMILY#/MEMBER# records for profile + ownership data) with encrypted backups governed by GDPR retention rules (015-user-settings)

## Recent Changes
- 001-notification-preferences: Added TypeScript 5 (strict) with Node.js 20 Lambda runtimes + Next.js 16 App Router, AWS Lambda handlers, DynamoDB Document Client, SES/email service, background job scheduler (CloudWatch Events + Lambda)
