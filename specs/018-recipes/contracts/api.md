# API: Recipes

Success bodies are `{ data }`. Errors are `{ error: { code, message } }`.

## Signed in: `/families/{familyId}/recipes`

| Method and path | Who | Result |
|---|---|---|
| `GET /` | member | `{ recipes: RecipeSummary[] }` sorted by title |
| `POST /` | admin | 201 Recipe |
| `GET /{recipeId}` | member | Recipe |
| `PUT /{recipeId}` | admin | Recipe. Body includes `version`; 409 if out of date |
| `DELETE /{recipeId}` | admin | 204. Also removes the share link |
| `POST /{recipeId}/share` | member | `{ shareId }`. Returns the existing link if already shared |
| `DELETE /{recipeId}/share` | admin | 204 |
| `GET /{recipeId}/shopping?scale=2` | admin | ShoppingReview |
| `POST /{recipeId}/shopping` | admin | ShoppingResult |

**ShoppingReview**: `{ recipeVersion, rows: [{ key, name, amounts, onList, inInventory }] }`
- `amounts`: `[{ quantity, unit }]`, already scaled and combined
- `onList`: null, or `{ amounts }` for what is already there
- `inInventory`: boolean

**POST shopping body**: `{ scale, recipeVersion, requestId, keys: string[] }`. 409 if the recipe changed since the review.

**ShoppingResult**: `{ added: string[], failed: string[] }` (row keys). Retry with the same `requestId` and only the failed keys.

`scale` is above 0 and at most 100.

**POST /families/{familyId}/recipes/import** (admin): `{ text }`, up to 15,000 characters. Returns `{ recipe }`, or `{ recipe: null }` when the text has no recipe. Saves nothing. `amount` is text such as `1/4 cup + 2 tbsp`. 429 with `details.resetsAt` at the daily limit (20 per person, 50 per family). 503 when the AI service is off or fails.

## Categories and tags: `/families/{familyId}/recipe-labels`

| Method and path | Who | Result |
|---|---|---|
| `GET /` | member | `{ categories, tags }`, each `{ labelId, name }[]` sorted by name |
| `POST /` | admin | 201 label. Body `{ kind: "category" or "tag", name }`. 409 if the name is taken or the list is full |
| `PUT /{labelId}` | admin | Label. Body `{ name }`. 409 if the name is taken |
| `DELETE /{labelId}` | admin | 204 |

Recipes and recipe summaries include `categoryId` and `tagIds`. Create and update accept both, and drop ids that no longer exist.

## Public

`GET /r/{shareId}` returns `{ title, description, servings, ingredients, steps }` and nothing else. 404 when unknown, turned off or deleted.
