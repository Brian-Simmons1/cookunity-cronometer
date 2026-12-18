# CookUnity → Cronometer

**Do you eat CookUnity meals and track them in Cronometer?** This is a [Claude Code](https://claude.com/claude-code) skill that adds each CookUnity meal to Cronometer as a custom food with its **full nutrition label**, so logging a meal takes one tap.

![Claude creating a CookUnity meal as a Cronometer custom food, one field at a time](docs/demo.gif)

You say *"sync my CookUnity meals to Cronometer"*, and Claude:

1. finds your recent CookUnity orders in Gmail (or uses the meals you name)
2. reads each meal's full nutrition label from your CookUnity account
3. creates any meal Cronometer doesn't have yet as `CookUnity, <meal name>`, with 1 serving = the whole meal, and reads back every field to check it before saving
4. for meals you already have, compares this week's label with the custom food. CookUnity often changes a recipe under the same name, so if anything differs, it updates the food **without changing your past diary entries**, which keep the nutrition you actually ate
5. reports what it created, what it updated (each `old → new`), what was unchanged and anything that failed

Nutrients included: calories, fat, saturated fat, trans fat, cholesterol, sodium, carbs, fiber, sugars, added sugars, protein, vitamin D, calcium, iron and potassium.

## What you need

- [Claude Code](https://claude.com/claude-code)
- [Claude in Chrome](https://claude.com/chrome), the browser extension, connected to Claude Code
- In that Chrome: signed in to subscription.cookunity.com and cronometer.com (and Gmail, if you want Claude to find your orders)

Neither CookUnity nor Cronometer has a public API for this, so Claude works in your own signed-in browser, the same way you would. It never asks for or types passwords.

## Install

As a plugin, in Claude Code:

```
/plugin marketplace add Brian-Simmons1/cookunity-cronometer
/plugin install cookunity-cronometer@cookunity-cronometer
```

Or as a plain skill: copy `skills/cookunity-cronometer/` into `~/.claude/skills/`.

## Use

In Claude Code:

> add my new CookUnity meals to Cronometer

or name the meals:

> add the CookUnity <meal name> I ordered this week to Cronometer

It works one meal at a time and checks each one, so expect a minute or two per meal.

## Safety

- It only creates and renames custom foods. It never deletes foods or diary entries without asking you about each one.
- It never reports a food as done unless it reopened the food after saving and checked the values.
- Everything happens in your own browser. The pages Claude reads (order emails, nutrition labels, Cronometer forms) go to Claude as part of your conversation, the same as anything else Claude in Chrome does. This tool sends them nowhere else.

## Why it's careful

Cronometer's web form has a few traps, all handled in [`SKILL.md`](skills/cookunity-cronometer/SKILL.md):

- Saving a food that's already in your diary opens a hidden "Update old entries?" dialog, and nothing is saved until it's answered.
- Pressing Enter in a nutrient field moves focus into that row's %DV box, so values end up in the wrong fields.
- Vitamin D has to be entered in IU (1 mcg = 40 IU).

## Not affiliated

Not affiliated with, endorsed by or sponsored by CookUnity or Cronometer. The names are used only to say what the tool works with. Web pages change: if a step breaks, open an issue.

## License

MIT
