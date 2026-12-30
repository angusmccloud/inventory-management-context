# Tasks: Recipes

BE = `inventory-management-backend`, FE = `inventory-management-frontend`. Tests are written with or before each piece.

## Phase 1: Foundations
- [x] T001 BE Recipe types and schemas, `src/types/recipe.ts`
- [x] T002 BE Keys and queries, `src/types/entities.ts`
- [x] T003 BE Units, combining and name matching with tests, `src/lib/measure.ts`
- [x] T004 FE Recipe types and quantity parse/scale/format with tests, `types/recipe.ts`, `lib/quantity.ts`

## Phase 2: US1 Add and view
- [x] T005 BE Model and service with tests
- [x] T006 BE Signed-in handler with permission tests
- [x] T007 BE Template and warmup registry
- [x] T008 FE API client, navigation, list, view, add, edit and delete

## Phase 3: US2 Scale
- [x] T009 FE Scale control in the recipe view with tests

## Phase 4: US3 Shopping
- [x] T010 BE Fractional quantities and recipe references on shopping items
- [x] T011 BE Review and add service with merge, retry and conflict tests
- [x] T012 FE Review popup with tests
- [x] T013 FE Shopping list shows and accepts fractions, and shows recipe names

## Phase 5: US4 Sharing
- [x] T014 BE Share, stop sharing and public endpoint with tests
- [x] T015 FE Share popup and public page

## Phase 6: Checks
- [x] T016 BE Type check, tests, template validation, end-to-end run against DynamoDB Local
- [x] T017 FE Type check, tests, build, browser check
- [x] T018 Help page entry: not needed, the help page only holds contact, privacy and terms

## Phase 7: US5 Import
- [x] T019 Test the model against the 10 sample recipes
- [x] T020 BE Import endpoint with per-user and per-family limits
- [x] T021 FE Paste and review

## Phase 8: US6 Categories and tags
- [x] T022 BE Labels model, service and endpoints, and category and tags on recipes, with tests
- [x] T023 FE Settings tabs, recipe form, badges and list filters, with tests
