---
name: cookunity-cronometer
description: Add CookUnity meals to Cronometer as custom foods with each meal's full nutrition label, by driving the user's Chrome with Claude in Chrome. Use when the user asks to add, import or sync CookUnity meals into Cronometer, or to log a CookUnity meal that Cronometer doesn't have yet.
---

# CookUnity meals → Cronometer custom foods

Goal: every CookUnity meal the user orders exists in Cronometer as a custom food named
`CookUnity, <full meal name>`, where **1 serving = "meal" = the label's total grams** and every nutrient
on the label is filled in. Then logging a meal takes one tap.

CookUnity and Cronometer have no public APIs for this, so the skill drives the user's own Chrome, where
they are already signed in. Load the `chrome-browser` skill first and work in a new tab.

## Before starting

The user must be signed in to:
- Gmail (only to find recent orders; skip if the user names the meals)
- subscription.cookunity.com
- cronometer.com

Never enter or ask for passwords. If a site shows a login page, stop and ask the user to sign in.

## 1. Find which meals to add

- Orders: search Gmail for `from:info@r.cookunity.com "Your order has been processed"`. Each email lists the
  meal names. It has no nutrition data.
- In Cronometer, open **Foods → Custom Foods** (`https://cronometer.com/#custom-foods`) and list the
  existing `CookUnity, …` foods. Compare names after NFC normalization (é, ñ, curly quotes).
- Report which meals are new and which already exist. Point out likely duplicates (the same meal under two
  names) and let the user decide. Don't merge or delete them yourself.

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
6. Save. If an **"Update old entries?"** dialog appears, answer it (see gotchas). Then reload, reopen the
   food and confirm the `Food #` and the values.

## Renaming an existing food to the standard name

Focus the name input with JS, type the new name, press Tab, click **SAVE CHANGES**, and answer the
"Update old entries?" dialog (Yes, so past diary entries show the new name). Reload and confirm that the
same `Food #` shows the new name.

## Cronometer gotchas (it's a GWT app)

- **Saving a food that's already in the diary opens an "Update old entries?" dialog.** Nothing is saved
  until it's answered. Missing this dialog silently loses saves.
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
- Report each meal as **created and verified**, **skipped (already exists)** or **failed (and why)**.
  Never call a food done if you haven't read it back after saving.
