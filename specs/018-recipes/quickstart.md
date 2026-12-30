# Quickstart: Recipes

## Automated checks
- Backend: `npx tsc --noEmit`, `npx jest recipe measure shareId shoppingList warmup`, `sam validate --lint`
- Frontend: `npm run type-check`, `npx jest recipe quantity shopping-list`, `npm run build`

## By hand (needs the backend deployed to dev, then `npm run dev:live`)
1. As an admin, add "Black Pepper Tempeh" (serves 2) with `1/4 cup` maple syrup. It appears under Recipes
2. Set people to 6. Maple syrup shows ¾ cup. Reload: it is back to ¼ cup
3. Put 1 bell pepper on the shopping list. Open a recipe needing 2 and add it. The badge shows 1 on the list, and the list ends with one entry for 3
4. Share the recipe and open the link in a private window. It scales, and shows nothing about the family
5. Stop sharing. The link shows "not available"
6. As a suggester, open a recipe. Scale and Share are there; Edit, Delete and Add to shopping list are not
