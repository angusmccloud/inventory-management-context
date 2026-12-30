# Research: Recipes

## Storing amounts
**Decision**: Numbers (1/3 is stored as 0.333...), formatted to kitchen fractions when shown. An ingredient holds a list of up to 3 amounts, each with quantity, optional upper end and unit.
**Rationale**: Covers "2-3", "¼ cup + 2 tablespoons" and "salt and pepper" (empty list). Matches the shopping list's numeric field.
**Alternatives**: Text only (cannot scale); numerator/denominator pairs (would force a migration of the shopping list).

## Showing scaled amounts
**Decision**: Show an exact kitchen fraction when there is one. If not, move cups to tablespoons to teaspoons when that is exact. Otherwise show the nearest fraction with "about". Metric and other decimals show at most one decimal place. Counted items show the exact fraction (⅙ egg).

## Entering amounts
**Decision**: One text box per ingredient amount ("1 1/2 cups", "2-3", "1/4 cup + 2 tbsp"), parsed as it is typed into quantity and unit.
**Rationale**: Faster than separate boxes, and the same parser serves the shopping list forms.

## Where merging happens
**Decision**: On the server. The review list comes from the server and the confirm call sends only the chosen rows, scale and recipe version.
**Rationale**: One implementation of the rules, and it works against current data.

## Merge rules
- Names match when equal after lowercasing, removing punctuation and making words singular. No fuzzy matching, so "pepper" never merges into "bell pepper"
- Teaspoons/tablespoons/cups combine, as do oz/lb, g/kg and ml/l. Other units combine only with themselves
- Amounts that cannot combine become separate entries, so nothing is lost
- For a range, the upper end is bought
- A list entry with no amount takes on the recipe's amount
- Purchased entries are ignored
- New entries use the matching inventory item's preferred store, but are not linked to the item

## Retrying safely
**Decision**: Each review has a request id, stored on the entries it changes. Repeating a request skips entries that already have it.
**Rationale**: A dropped connection must not turn 3 peppers into 6.

## Inventory badge
**Decision**: Match on equal names, or when all words of the shorter name (2+ words) are in the longer one and the last word is the same ("olive oil", "extra-virgin olive oil"). In-stock, active items only. Hint only.

## Share links
**Decision**: `/r/{22 random base62 characters}`, stored as its own item that points to the recipe.
**Rationale**: Direct lookup without the family id in the address, unlike dashboard links. Turning sharing off deletes the item, so an old link can never work again.

## Import model (phase 2)
Claude Haiku 5.5 on Amazon Bedrock is preferred: estimated $1-2 per 1,000 recipes, inside the existing AWS account. To be confirmed against the sample recipes once access is active.
