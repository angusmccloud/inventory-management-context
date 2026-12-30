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

## Public

`GET /r/{shareId}` returns `{ title, description, servings, ingredients, steps }` and nothing else. 404 when unknown, turned off or deleted.
