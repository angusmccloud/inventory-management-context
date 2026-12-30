# Data Model: Recipes

## Recipe
`PK = FAMILY#{familyId}`, `SK = RECIPE#{recipeId}`

| Field | Type | Rules |
|---|---|---|
| recipeId, familyId | uuid | |
| title | string | 1-150 |
| description | string or null | up to 1000 |
| servings | integer or null | 1-1000 |
| ingredients | Ingredient[] | 1-100, in order |
| steps | Step[] | 1-60, in order |
| categoryId | uuid or null | id of a category in Recipe labels |
| tagIds | uuid[] | ids of tags in Recipe labels, no repeats |
| shareId | string or null | set while shared |
| version | integer | goes up on each edit; edits must send the version they started from |
| createdBy, updatedBy | memberId | |
| createdAt, updatedAt | ISO date | |

**Ingredient**: `name` (1-200), `amounts` (0-3), `note` (up to 300, or null), `group` (up to 100, or null)

**Amount**: `quantity` (above 0), `quantityMax` (above quantity, or null), `unit` (up to 50, or null)

**Step**: `text` (1-3000), `heading` (up to 150, or null)

## Recipe labels
`PK = FAMILY#{familyId}`, `SK = RECIPE_LABELS`. One item per family, so that names stay unique when two people save at once.

- `categories`, `tags`: `{ labelId, name }[]`, up to 100 each. Name is 1-50 characters, unique within its list ignoring capitals
- `version`: goes up on each change

Recipes store ids, so a rename shows everywhere. Deleting a label leaves its id on recipes until they are next saved, and readers ignore ids they don't know.

## Recipe share
`PK = SK = RECIPE_SHARE#{shareId}`. Fields: shareId, familyId, recipeId, createdBy, createdAt.
Created, turned off and deleted in the same transaction as the recipe change.

## Shopping list item (changed)
- `quantity`: any number above 0 (was a whole number)
- `recipes`: optional list of `{ recipeId, title }`
- `appliedRequests`: optional, last 10 request ids, for safe retries. Internal, never returned
