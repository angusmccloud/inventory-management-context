# Feature Specification: Recipes

**Feature Branch**: `018-recipes`

**Created**: 2026-12-29

**Status**: Draft

**Input**: User description: "Add recipes (ingredients with type and quantity, directions, number of people served). Logged-in users can view a recipe and easily halve, double or otherwise scale it. They can share a link that anyone can open, with or without an account, with the same easy-to-follow design. When getting ready to shop, they can pull up a recipe's ingredients, all checked, uncheck what they already have, and add the rest to the shopping list. Explore cheap or free AI to turn a chunk of pasted text into a recipe."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Add and view a recipe (Priority: P1)

A family member enters a recipe with a title, how many people it serves, its ingredients and its directions. Anyone in the family can then find it in a recipe list and open it in a clean layout that is easy to follow while cooking.

**Why this priority**: Every other story needs a saved recipe.

**Independent Test**: Enter "Black Pepper Tempeh" from the sample recipes by hand, save it, sign in as another family member, and confirm it reads correctly.

**Acceptance Scenarios**:

1. **Given** a member who can manage recipes, **When** they save a recipe with a title, at least one ingredient and at least one step, **Then** it appears in the family's recipe list
2. **Given** an ingredient, **When** it is entered, **Then** the amount, unit, name and preparation note ("thinly sliced") are recorded separately, and only the name is required
3. **Given** a recipe with parts such as "For the Tofu" and "For the Sauce", **When** it is saved, **Then** its ingredients stay grouped under those headings
4. **Given** a saved recipe, **When** a family member opens it, **Then** they see the title, servings, grouped ingredients and numbered steps in the original order
5. **Given** a saved recipe, **When** a member who can manage recipes edits or deletes it, **Then** the change shows for the whole family, and deleting asks for confirmation first
6. **Given** another family's recipe, **When** a user who is not in that family tries to open it without a share link, **Then** access is denied

---

### User Story 2 - Scale a recipe (Priority: P1)

A user opens a recipe written for 2 and wants to cook for 4 or 6. They change the number of people, or tap half or double, and every ingredient amount updates at once in amounts a cook would use.

**Why this priority**: This is a main reason to keep recipes in the app rather than in a document.

**Independent Test**: Open a recipe that serves 2, change it to 6, and confirm that ¼ cup becomes ¾ cup and 1 tsp becomes 1 tbsp or 3 tsp.

**Acceptance Scenarios**:

1. **Given** a recipe that serves 2, **When** the user sets it to 6 people, **Then** every measured amount is tripled
2. **Given** any recipe, **When** the user taps half or double, **Then** the amounts change without a page reload
3. **Given** a scaled amount, **When** it is shown, **Then** it appears as a kitchen fraction or whole number (¾ cup, not 0.75 cup)
4. **Given** a range such as "2-3 green onions", **When** the recipe is doubled, **Then** it shows "4-6"
5. **Given** an ingredient with no amount, such as "salt and pepper", **When** the recipe is scaled, **Then** it is unchanged
6. **Given** a recipe with no serving count, **When** the user opens it, **Then** they can still scale by multiples (½×, 2×, 3×)
7. **Given** a scaled recipe, **When** the user views the directions, **Then** a short note says that amounts and times written in the directions are for the original size
8. **Given** a scaled recipe, **When** the user leaves and comes back, **Then** the saved recipe still has its original amounts

---

### User Story 3 - Add ingredients to the shopping list (Priority: P1)

Before going to the store, a user opens a recipe and chooses to shop for it. All its ingredients appear, already checked and at the current scale. They uncheck what they have at home, such as salt and pepper, and add the rest to the family shopping list in one step.

**Why this priority**: This connects recipes to what the app already does.

**Independent Test**: Scale a recipe to 4, choose to shop for it, uncheck two ingredients, confirm, and check that only the others are on the shopping list with the scaled amounts.

**Acceptance Scenarios**:

1. **Given** a recipe at any scale, **When** the user chooses to shop for it, **Then** every ingredient is listed and checked, with amounts at that scale
2. **Given** the ingredient list, **When** the user unchecks items and confirms, **Then** only the checked items are added
3. **Given** an ingredient used in two parts of a recipe, such as soy sauce in the tofu and the sauce, **When** the list is shown, **Then** it appears once with a combined amount if the units can be added, and otherwise once with both amounts
4. **Given** 1 bell pepper is on the shopping list from one recipe, **When** the user adds a second recipe that needs 2, **Then** the review list shows a badge with the 1 already on the list, the ingredient stays checked, and after confirming the shopping list has one entry for 3 bell peppers
5. **Given** amounts such as ½ cup or 1¼ tsp, **When** they are added, **Then** the shopping list shows them as fractions
6. **Given** items added from one or more recipes, **When** the user views the shopping list, **Then** each item shows every recipe it is for
7. **Given** every ingredient is unchecked, **When** the user looks at the confirm action, **Then** it is unavailable
8. **Given** some items fail to be added, **When** the action finishes, **Then** the user is told which ones and can retry only those
9. **Given** an ingredient on the shopping list in a unit that cannot be added to the new one (1 bunch and ½ cup of parsley), **When** the user confirms, **Then** both amounts are kept and neither is lost
10. **Given** an ingredient that matches an item in stock in the inventory, **When** the list is shown, **Then** it has a small "in inventory" badge and stays checked
11. **Given** a suggester viewing a recipe, **When** they look at its actions, **Then** they can scale and share it but are not offered adding to the shopping list

---

### User Story 4 - Share a recipe by link (Priority: P2)

A user shares a recipe with a friend by sending a link. The friend opens it on any device, with no account, and sees the same clear layout with the same scaling controls.

**Why this priority**: Valuable, but the family gets full use of recipes without it.

**Independent Test**: Create a share link, open it in a private browser window, scale the recipe, and confirm nothing else about the family is visible.

**Acceptance Scenarios**:

1. **Given** a saved recipe, **When** an admin or suggester chooses to share it, **Then** they get a link they can copy or send using their device's share options
2. **Given** a share link, **When** someone without an account opens it, **Then** they see the recipe in the same layout and can scale it
3. **Given** someone viewing a shared recipe, **When** they look at the page, **Then** they see no family name, member names, inventory or shopping list, and no edit controls
4. **Given** a recipe is edited after it is shared, **When** the link is opened, **Then** it shows the current version
5. **Given** a shared recipe, **When** a member who can manage recipes turns off sharing, or the recipe is deleted, **Then** the old link shows a "not available" page and never works again
6. **Given** a link is pasted into a messaging app, **When** a preview is shown, **Then** it includes the recipe title

---

### User Story 5 - Create a recipe from pasted text (Priority: P3)

A user has a recipe in a document, email or web page. They paste the whole text, and the app fills in the recipe form. They check it, fix anything that is wrong, and save.

**Why this priority**: It removes most of the typing, but recipes can be entered without it.

**Independent Test**: Paste the text of each of the 10 sample recipes and compare the filled-in form with the original.

**Acceptance Scenarios**:

1. **Given** pasted recipe text, **When** the user chooses to import it, **Then** the title, servings, grouped ingredients and steps are filled in for review, and nothing is saved until the user confirms
2. **Given** text with no serving count, **When** it is imported, **Then** servings is left empty rather than guessed
3. **Given** text whose directions mention something missing from the ingredients, **When** it is imported, **Then** the original wording is kept and no ingredient is added or changed
4. **Given** text that is not a recipe, **When** it is imported, **Then** the user is told no recipe was found and their text is kept
5. **Given** the import service is slow or unavailable, **When** the user imports, **Then** they see a clear message, keep their text, and can enter the recipe by hand
6. **Given** a user or family that has reached the import limit, **When** they try again, **Then** they are told when they can import again

---

### User Story 6 - Organize recipes with categories and tags (Priority: P2)

An admin sets up the family's own recipe categories (breakfast, dinner, cocktails) and tags (one-pan, fast, vegetarian) in Settings, next to stores and storage locations. Each recipe can have one category or none, and any number of tags. The family uses them to find a recipe.

**Why this priority**: A long recipe list is hard to use without it, but recipes work on their own.

**Independent Test**: Add a category and two tags in Settings, set them on a recipe, and find that recipe by filtering the list.

**Acceptance Scenarios**:

1. **Given** an admin in Settings, **When** they add, rename or delete a category or tag, **Then** the change shows on every recipe that uses it
2. **Given** a recipe being added or edited, **When** the admin sets its category and tags, **Then** it has at most one category and any number of tags
3. **Given** a category or tag in use, **When** an admin deletes it, **Then** they are asked to confirm, and the recipes stay without it
4. **Given** a name already used by another category, **When** an admin adds it again with different capitals, **Then** it is refused with an explanation. The same name may be both a category and a tag
5. **Given** recipes with categories and tags, **When** a family member filters by a category and two tags, **Then** only recipes with that category and both tags are listed
6. **Given** a shared recipe link, **When** anyone opens it, **Then** its category and tags are not shown

### Edge Cases

- Amounts such as "¼ cup + 2 tablespoons" scale as a whole and keep both units
- Package amounts such as "2 (3-ounce) packages" scale the number of packages, not the package size
- Alternatives such as "tamari or soy sauce" stay a single ingredient
- Countable items that scale to a fraction (half an egg) show the exact fraction and are not rounded silently
- Amounts too small to measure when halved show the nearest common kitchen fraction, marked as approximate
- An ingredient name too long for the shopping list is shortened there, not in the recipe
- Two members editing the same recipe: the second to save is warned rather than overwriting
- A shared recipe containing web links or code in its text shows them as plain text

## Requirements *(mandatory)*

### Functional Requirements

**Recipes**

- **FR-001**: Members who can manage recipes MUST be able to create, edit and delete recipes with a title, optional description, optional serving count, ingredients and directions
- **FR-002**: Each ingredient MUST have a name and MAY have an amount (single value, range or combination of units), a unit, a preparation note and a group heading
- **FR-003**: Ingredients and steps MUST keep the order in which they were entered, and users MUST be able to reorder them
- **FR-004**: All family members MUST be able to browse and search their family's recipes by title
- **FR-005**: Recipes MUST be visible only to the family that owns them, except through an active share link
- **FR-006**: Admins MUST be able to manage recipes, import them and add their ingredients to the shopping list. Suggesters MUST be able to view, scale and share recipes, and MUST NOT be offered the admin-only actions

**Scaling**

- **FR-007**: Anyone viewing a recipe MUST be able to scale it by half, double and custom multiples, and by number of people when a serving count exists
- **FR-008**: Scaled amounts MUST be shown as common kitchen fractions
- **FR-009**: Scaling MUST NOT change the saved recipe

**Shopping**

- **FR-010**: Users MUST be able to review a recipe's ingredients at the current scale, all checked by default, and add the checked ones to the shopping list in one action
- **FR-011**: The shopping list MUST accept and display fractional amounts wherever amounts are entered or shown
- **FR-012**: Items added from recipes MUST show every recipe they came from
- **FR-013**: The review list MUST combine repeated ingredients and show a small badge on those already on the shopping list, with the amount already there. Adding them MUST increase that amount, not replace or skip it
- **FR-014**: The review list MUST show a small badge on ingredients that appear to match an item in stock in the family's inventory. The badge is only a hint: the ingredient stays checked and its amount is unchanged

**Sharing**

- **FR-015**: Users MUST be able to create a share link that opens the recipe without an account
- **FR-016**: Share links MUST be impractical to guess, MUST NOT reveal any family identifier, and MUST NOT be listed by search engines
- **FR-017**: Shared pages MUST show only the recipe's own content
- **FR-018**: Members who can manage recipes MUST be able to turn off a share link permanently; sharing again creates a new link

**Import**

- **FR-019**: Users who can create recipes MUST be able to paste text and receive a filled-in recipe to review before saving
- **FR-020**: Import MUST NOT invent ingredients, amounts or serving counts that are not in the text
- **FR-021**: Import MUST be limited per user and per family so that its cost stays predictable
- **FR-022**: Pasted text MUST NOT be used to train third-party AI models, and users MUST be told that it is processed by an AI service

**Categories and tags**

- **FR-023**: Admins MUST be able to add, rename and delete their family's recipe categories and tags in Settings
- **FR-024**: A recipe MUST have at most one category and MAY have any number of tags, all from the family's own lists
- **FR-025**: Names MUST be unique within a family's categories and within its tags, ignoring capitals
- **FR-026**: All family members MUST see a recipe's category and tags, and MUST be able to filter the recipe list by them
- **FR-027**: Shared pages MUST NOT show categories or tags

### Key Entities

- **Recipe**: Belongs to one family. Title, description, serving count, ordered ingredients, ordered steps, who created it and when it last changed
- **Recipe Category / Recipe Tag**: A name in the family's own list. Deleting one never deletes a recipe
- **Recipe Ingredient**: Part of a recipe. Name, amount, unit, preparation note, group heading, position
- **Recipe Share Link**: Gives public, read-only access to one recipe. Active or turned off
- **Shopping List Item** (existing): Gains fractional amounts and references to the recipes it was added for

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A user can type in a 10-ingredient recipe in under 5 minutes, or import and check one in under 1 minute
- **SC-002**: A user can resize a recipe in 2 taps or fewer, and amounts update with no noticeable delay
- **SC-003**: A user can go from an open recipe to its ingredients being on the shopping list in under 30 seconds
- **SC-004**: Someone without an account can open a shared link and see the recipe within 3 seconds on a typical phone connection
- **SC-005**: Across the 10 sample recipes, import gets at least 95% of ingredient lines fully right (amount, unit and name) and adds no ingredient that is not in the source
- **SC-006**: Import results appear within 15 seconds for at least 95% of recipes
- **SC-007**: Import costs less than $5 per month at 200 imports, well above expected household use

## Assumptions

- Import accepts pasted text only. Photos, web addresses and file uploads can come later
- Recipe photos, meal planning, nutrition, ratings and comments are out of scope
- Import does not suggest a category or tags, and no starter categories or tags are created
- Amounts within the same kind of measure (teaspoons, tablespoons, cups) can be combined. Converting between volume and weight is out of scope
- Amounts and times inside the directions are not rewritten when scaling
- Anyone with a share link can forward it. Saving a shared recipe into another family's account is out of scope
- Adding recipe ingredients does not change inventory
- Matching ingredients to inventory and the shopping list is by name and will sometimes miss or mismatch, so a match never unchecks or removes anything
- An item already marked as purchased does not count as being on the list
- The 10 sample recipes are the reference set for import quality. Several come from published sources, so they stay out of the repositories
- Half of the samples have no serving count, so it must stay optional
