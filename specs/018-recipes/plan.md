# Implementation Plan: Recipes

**Branch**: `018-recipes` (same name in all three repos) | **Date**: 2026-12-29 | **Spec**: [spec.md](./spec.md)

## Summary

Add family recipes that scale, can be shared by public link, and feed the shopping list. Two new Lambdas (one signed-in, one public) store recipes in the existing table. The backend owns combining and merging shopping amounts; the frontend owns display scaling and kitchen fractions. AI import (User Story 5) is phase 2, waiting on Bedrock model access.

## Technical Context

**Language/Version**: TypeScript 5.9 strict. Node.js 26 (Lambda), Node.js 24 (frontend)

**Primary Dependencies**: AWS SAM, AWS SDK v3, Zod 3; Next.js 16 App Router, React 19, Tailwind 3. No new packages for phase 1

**Storage**: Existing DynamoDB single table. No new index

**Testing**: Jest 29, React Testing Library

**Target Platform**: AWS Lambda behind API Gateway; AWS Amplify Hosting

**Project Type**: Web application, separate backend and frontend repos

**Performance Goals**: Scaling is instant (client only). Shared page visible within 3 s on a phone

**Constraints**: Shopping list quantities become fractional without breaking existing whole-number items

**Scale/Scope**: Hundreds of recipes per family, up to 100 ingredients and 60 steps each

## Constitution Check

| Principle | Status |
|---|---|
| I. Type safety | Pass. Types in `types/recipe.ts` in both repos |
| II. Serverless | Pass. Lambda + SAM. Adding to the shopping list is safe to retry (request id) |
| III. Testing | Pass. Tests for quantity maths, merging, permissions, sharing and UI |
| IV. AWS | Pass. Queries only, `KeyBuilder`, warmup guard and registry, shared response helpers |
| V. Security | Pass. Role checks on the server, unguessable links, field allowlist on the public response |
| VI. Performance | Pass. List returns summaries only |
| VIII. Component library | Pass. Built from `components/common` |

**Deviation**: error responses use the nested helpers in `lib/response.ts` (`notFoundResponse`, `forbiddenResponse`...) rather than `errorResponse`, because the frontend client reads `error.message` and only the nested shape supplies it.

## Project Structure

```text
inventory-management-backend/
├── src/types/recipe.ts                     # schemas and types
├── src/types/entities.ts                   # KeyBuilder, QueryPatterns
├── src/types/shoppingList.ts               # fractional quantity, recipe references
├── src/lib/measure.ts                      # units, combining, name matching
├── src/lib/shareId.ts
├── src/models/recipe.ts
├── src/services/recipeService.ts
├── src/services/recipeShoppingService.ts
├── src/handlers/recipes/recipeHandler.ts         # signed-in routes
├── src/handlers/recipes/recipeAccessHandler.ts   # public route
└── template.yaml

inventory-management-frontend/
├── types/recipe.ts
├── lib/quantity.ts                         # parse, scale, format
├── lib/api/recipes.ts
├── components/recipes/                     # RecipeView, ScaleControl, RecipeForm, ShopRecipeModal, ShareRecipeModal
├── app/(dashboard)/recipes/                # list, new, view, edit
└── app/r/[shareId]/                        # public page
```

## Phases

1. Stories 1-4. No dependency on AI
2. Story 5: import. Model, prompt and limits are chosen after testing against the sample recipes
