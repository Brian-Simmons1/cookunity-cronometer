---
name: cookunity-cronometer
description: Add CookUnity meals to Cronometer as custom foods with each meal's full nutrition label, and update existing ones when CookUnity changes a recipe, by driving the user's Chrome with Claude in Chrome. Use when the user asks to add, import, sync or update CookUnity meals in Cronometer, or to log a CookUnity meal that Cronometer doesn't have yet.
---

# CookUnity meals → Cronometer custom foods

Goal: every CookUnity meal the user orders exists in Cronometer as a custom food named
`CookUnity, <full meal name>`, where **1 serving = "meal" = the label's total grams** and every nutrient
on the label is filled in. Then logging a meal takes one tap.

CookUnity often changes a meal's nutrition from week to week under the same name. So each sync makes the
custom food match **this week's** label, while past diary entries keep the nutrition they were logged with.

CookUnity and Cronometer have no public APIs for this, so the skill drives the user's own Chrome, where
they are already signed in. Load the `chrome-browser` skill first and work in a new tab.

## Before starting

The user must be signed in to:
- Gmail (only to find recent orders; skip if the user names the meals)
- subscription.cookunity.com
- cronometer.com

Never enter or ask for passwords. If a site shows a login page, stop and ask the user to sign in.

## 1. Find this week's meals

- Orders: search Gmail for `from:info@r.cookunity.com "Your order has been processed"`. Each email lists the
  meal names. It has no nutrition data.
- In Cronometer, open **Foods → Custom Foods** (`https://cronometer.com/#custom-foods`) and list the
  existing `CookUnity, …` foods. Compare names after NFC normalization (é, ñ, curly quotes).
- Sort the meals into **new** (create, step 3) and **existing** (compare and maybe update, step 4).
  Point out likely duplicates (the same meal under two names) and let the user decide. Don't merge or
  delete them yourself. If a meal has duplicates, ask which one to keep current before updating either.

Get the label for **every** meal in the order (step 2), existing ones included: that is how a changed
recipe is caught.

## 2. Get each meal's nutrition label

subscription.cookunity.com → past order card → receipt → the `1 x <meal>` button → `/products/<id>` →
**See Nutrition Facts for Full Meal**.

Read the label as text with `document.body.innerText`, taking everything after the last
`"Nutrition Facts\n"`. Record: serving grams, calories, fat, saturated fat, trans fat, cholesterol,
sodium, carbs, fiber, total sugars, added sugars, protein, vitamin D, calcium, iron, potassium.

Use the **full meal** label, not a per-serving one.

## 3. Create the custom food in Cronometer

For each new meal:

1. **Reload first:** `https://cronometer.com/?r=<random>#custom-foods`. "Back to foods list" → "Create food"
   can reuse the previous form's state, even the last food's name.
2. Create food. Name: `CookUnity, <full meal name>`, exactly as CookUnity writes it.
3. Serving: one serving named `meal` = the label's grams.
4. Enter the nutrients **one field at a time**: open the row, confirm the input has focus, type the value,
   then **read that one field back** before going to the next.
   A reliable way to do this:
   - Find the row with JS: a `tr` whose `cells[0]` text is the nutrient name, inside a table that has an
     "Amount" header (the nutrition-label preview has rows with the same names: skip those).
     Nutrient names on the form: Energy, Total Carbs, Fiber, Sugars, Added Sugars, Fat, Saturated,
     Trans-Fats, Cholesterol, Protein, Vitamin D, Calcium, Iron, Potassium, Sodium.
   - Open it by scrolling the row into view (`behavior: 'instant'`) and dispatching
     mousedown/mouseup/click on `cells[1]`. Check that `document.activeElement` is an INPUT inside that row.
   - Type the value with a real keystroke `type` action.
   - Commit with `document.activeElement.blur()` (not Enter), wait ~500 ms, and read `cells[1]` back.
5. Before saving, check every field against the label again.
6. Save. A brand-new food isn't in the diary, so no "Update old entries?" dialog should appear. If one
   does, answer it the way step 4 does (keep past entries). Then reload, reopen the food and confirm the
   `Food #` and the values.

## 4. Update an existing food when the label changed

For each existing meal:

1. Reload, open the food from the custom foods list, and read its current serving grams and all 15
   nutrient amounts (`cells[1]` of the rows in the "Amount" table, plus the `meal` serving's grams).
2. Compare with this week's label. Foods the user made by hand often have only calories and macros, with
   the other nutrients blank (`-`), and a serving that isn't `meal` (e.g. `340 g` or `container`). Blank
   fields count as a difference only if the user wants them filled; ask once per sync. Never restructure
   an existing serving: past entries are logged against it. Treat Cronometer's two-decimal display as equal to the label's value
   (`26.40` = `26.4`). Vitamin D: compare in IU.
3. **All equal:** change nothing. Report it as **unchanged**.
4. **Anything differs:** edit only the fields that differ, one at a time, exactly as in step 3.4
   (open, confirm focus, type, blur, read back). That includes the `meal` serving's grams if the weight
   changed. Don't touch the name in the same save (see Renaming).
5. Before saving, read back every field against this week's label.
6. Click **SAVE CHANGES**. The food is already in the diary, so the **"Update old entries?"** dialog
   appears. It reads: *"This item is used in the following places: N servings in the diary. Would you
   like to update past entries with the changes you have made?"* with **NO** and **YES** buttons.
   **Click NO**: past days were eaten with the old recipe and must keep its numbers. If the wording is
   ever different and doesn't make clear which button keeps old entries unchanged, stop and ask the
   user. Never guess on this dialog.
7. Reload and reopen the food. **Answering NO gives the food a new `Food #`** (Cronometer keeps the old
   version, hidden, for the past diary entries). So confirm instead that the list still shows the name
   **once** and that the reopened food has the new values.
8. The first time this skill updates a food for a user, also check one past diary day that logged it
   (if there is one in the last few weeks): its calories for that entry must still be the old ones. If
   they changed, stop and tell the user.
9. Report it as **updated**, listing each changed field as `old → new` (e.g. `Sodium 1092 → 1150 mg`).

## Renaming an existing food to the standard name

Rename in its **own** save, with no nutrient changes pending: focus the name input with JS, type the new
name, press Tab, click **SAVE CHANGES**, and answer the "Update old entries?" dialog **Yes**, so past
diary entries show the new name. Answering Yes also pushes any pending nutrient edits onto past entries,
which is why a rename never shares a save with nutrition changes. Reload and confirm that the same
`Food #` shows the new name. Then do any nutrition update as a separate save (step 4).

## Cronometer gotchas (it's a GWT app)

- **Saving a food that's already in the diary opens an "Update old entries?" dialog.** Nothing is saved
  until it's answered. Missing this dialog silently loses saves. Nutrition updates answer it so past
  entries stay as they were; renames answer Yes (see step 4 and Renaming).
- **Enter in a nutrient amount moves focus to that row's %DV box, and then on to other fields.** Stray
  keystrokes land in the wrong fields (a sodium value of 710 once ended up as cholesterol %DV,
  i.e. 2130 mg). Escape does not undo it. Never send "Enter" and "Escape" together in one key action.
- **Screenshot coordinates may not be page coordinates.** If the screenshot frame is narrower than
  `window.innerWidth`, multiply `getBoundingClientRect()` values by `screenshotWidth / innerWidth` before
  clicking. Otherwise clicks land a few rows off, in the wrong nutrient.
- In the serving row, Tab from Measure skips Grams. Click the Grams cell directly.
- "Protein" is both a section header row and a nutrient row. Match the row where cell[1] != "Amount".
- Vitamin D is entered in **IU**: 1 mcg = 40 IU.
- After a full reload, the entries in the custom foods list are plain divs. Match them by NFC-normalized text.
- The custom foods list can be stale right after edits. Reload before deciding that something is missing.

## Rules

- Never delete foods or diary entries without the user's explicit approval for each item.
- Never change past diary entries' nutrition. Updates apply to the food from now on only.
- Report each meal as **created and verified**, **updated** (with each `old → new`), **unchanged** or
  **failed (and why)**. Never call a food done if you haven't read it back after saving.
