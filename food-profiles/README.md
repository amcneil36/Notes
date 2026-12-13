# Food profiles

Plain-text files to paste into a new AI chat so it doesn't have to research your foods again. They open in any text editor.

## What's here

| File | What it holds | When to paste it |
|---|---|---|
| [about_me.yaml](about_me.yaml) | Your stats, goals, limits, daily menu, daily totals, and decisions so far | Every time |
| [reference_values.yaml](reference_values.yaml) | Which nutrient targets to use for you, FDA label Daily Values, kidney-stone guidance | When asking about amounts, gaps or excess |
| [food_template.yaml](food_template.yaml) | Blank profile with every field | When adding a new food |
| [foods/](foods/) | One profile per food you eat now | The foods you're asking about |
| [inactive-foods/](inactive-foods/) | Same format, for foods you're not eating now | When you're thinking of adding one back |

### Current foods

| Food | File |
|---|---|
| Navel oranges | [navel-oranges.yaml](foods/navel-oranges.yaml) |
| Great Value Vanilla Light Nonfat Greek Yogurt | [greek-yogurt-vanilla-light.yaml](foods/greek-yogurt-vanilla-light.yaml) |
| Marketside Roasted Red Pepper Hummus | [hummus-roasted-red-pepper.yaml](foods/hummus-roasted-red-pepper.yaml) |
| Great Value California Style Vegetable Mix | [california-vegetable-mix.yaml](foods/california-vegetable-mix.yaml) |
| Great Value Wild Blueberries | [wild-blueberries.yaml](foods/wild-blueberries.yaml) |
| Bob's Red Mill Organic Pearled Farro | [farro-pearled.yaml](foods/farro-pearled.yaml) |
| Great Value Bite Size Shredded Wheat | [shredded-wheat.yaml](foods/shredded-wheat.yaml) |
| Freshness Guaranteed Chicken Breasts | [chicken-breast.yaml](foods/chicken-breast.yaml) |
| Great Value Dry Roasted Peanuts | [dry-roasted-peanuts.yaml](foods/dry-roasted-peanuts.yaml) |
| Equate One Daily Men's Multivitamin | [multivitamin-mens.yaml](foods/multivitamin-mens.yaml) |
| Nature's Bounty Fish Oil 1200 mg | [fish-oil.yaml](foods/fish-oil.yaml) |
| Morton Lite Salt | [lite-salt.yaml](foods/lite-salt.yaml) |

### Inactive foods

| Food | File |
|---|---|
| Rolled oats | [oats-rolled.yaml](inactive-foods/oats-rolled.yaml) |
| Great Value Sugar Snap Pea Stir-Fry | [sugar-snap-pea-stir-fry.yaml](inactive-foods/sugar-snap-pea-stir-fry.yaml) |
| Red rice | [red-rice.yaml](inactive-foods/red-rice.yaml) |
| Brown rice | [brown-rice.yaml](inactive-foods/brown-rice.yaml) |
| Regular blueberries | [blueberries-regular.yaml](inactive-foods/blueberries-regular.yaml) |
| Plain nonfat Greek yogurt | [greek-yogurt-plain-nonfat.yaml](inactive-foods/greek-yogurt-plain-nonfat.yaml) |
| Extra virgin olive oil | [olive-oil-extra-virgin.yaml](inactive-foods/olive-oil-extra-virgin.yaml) |
| Almonds | [almonds.yaml](inactive-foods/almonds.yaml) |
| Raspberries | [raspberries.yaml](inactive-foods/raspberries.yaml) |
| Sunflower seeds | [sunflower-seeds.yaml](inactive-foods/sunflower-seeds.yaml) |
| Soy nuts | [soy-nuts.yaml](inactive-foods/soy-nuts.yaml) |
| Broccoli | [broccoli.yaml](inactive-foods/broccoli.yaml) |
| Cauliflower | [cauliflower.yaml](inactive-foods/cauliflower.yaml) |
| Carrots | [carrots.yaml](inactive-foods/carrots.yaml) |
| Eggs | [eggs.yaml](inactive-foods/eggs.yaml) |
| Strawberries | [strawberries.yaml](inactive-foods/strawberries.yaml) |
| Bananas | [bananas.yaml](inactive-foods/bananas.yaml) |
| Whey protein | [whey-protein.yaml](inactive-foods/whey-protein.yaml) |
| Guacamole | [guacamole.yaml](inactive-foods/guacamole.yaml) |
| Yukon Gold potatoes | [yukon-gold-potatoes.yaml](inactive-foods/yukon-gold-potatoes.yaml) |
| Pecans | [pecans.yaml](inactive-foods/pecans.yaml) |
| Great Value hash browns (Southern or Shredded) | [hash-browns-great-value.yaml](inactive-foods/hash-browns-great-value.yaml) |

## How to use it

1. Paste `about_me.yaml`, `reference_values.yaml` and the food files you're asking about. To copy everything at once on a Mac, run this in Terminal, then paste into the chat:

   ```
   cd ~/Downloads/food-profiles
   cat README.md about_me.yaml reference_values.yaml foods/*.yaml | pbcopy
   ```

2. Start the chat with something like:

   > These files are my verified food database. Treat the values as correct unless they're marked unknown or low confidence. Use reference_values.yaml for my targets, not label % Daily Values. Only research what my question needs that's listed under still_unknown, and give a source and date for anything new. At the end, give me updated YAML for any food you changed.

3. Check any new sources, replace the old file, and update `last_updated`.

To add a food, copy `food_template.yaml` into `foods/`, fill in the label first, and add the food to `about_me.yaml`.

When you stop eating a food, move its file to `inactive-foods/`, change `status` to `inactive`, and take it off the menu in `about_me.yaml`. To bring one back, do the reverse. To include inactive foods when you paste, add `inactive-foods/*.yaml` to the command above.

## Rules the files follow

- **Basis:** amounts are per 100 g as purchased (the form you weigh: raw, dry or frozen) unless a key says otherwise. Label values are copied as printed, per serving.
- **Status:** `current` files live in `foods/`; `inactive` files live in `inactive-foods/`. Inactive files are plain food profiles; `role_in_diet` compares the food with what you eat now.
- **Missing data:** `unknown` means not looked up yet; `0` means a source says zero. Each food lists what's still missing under `still_unknown`.
- **Sources:** each block says where its numbers came from (`label`, `usda:<id>`, `proxy:<similar food>`, `study:<PMID>`, `list:<name>`, `estimate:<method>`) and how much to trust them (`high`, `medium`, `low`).
- **Fullness scores** use the 1995 satiety-index scale (white bread = 100). Measured scores come from that study (Holt 1995, PMID 7498104). Estimated scores use 352 − 43 × ln(calories per 100 g as eaten) + 0.74 × protein % of calories. The typical error is about ±45, so treat gaps under about 40 as a toss-up.
- **Oxalate** values differ a lot between sources, so each one names its source. Ratings (very high to low) come from the Harvard/UChicago oxalate list, which rates per serving.
- **% Daily Values** use FDA label values. Your personal targets are in `reference_values.yaml`.
- **Dates:** everything was gathered on 2026-12-12 unless a field says otherwise. Recopy labels when packaging changes.
