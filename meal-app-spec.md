# Budget Meal-Planning App — Product Spec (v1)

*Working title: TBD (see Naming Log below)*

## 1. Core Problem & Value Prop

Three problems this app solves, in priority order:

1. **Decision fatigue** — most people don't cook not because they can't, but because deciding what to make, what to buy, and how feels like a chore.
2. **Perceived cost of cooking for one** — "it's cheaper to just get takeout than buy groceries for one meal" is a real, common objection. The fix isn't cheaper groceries, it's reframing the purchase: one shopping trip funds *three dinners* (plus optional leftovers), not one.
3. **Food waste** — partial ingredients bought for a single recipe often go bad unused. Planning across 3 dinners from one purchase uses ingredients fully.

**Core mechanic:** One protein purchase → three different dinners across the week, each with a different starch, veggie, and flavor profile, so nothing repeats and nothing goes to waste.

**Positioning:** Not a budget app, not a recipe app — a decision-removal tool that happens to save money and cut waste as a side effect of good default planning.

## 2. Target Users

Three segments identified, not all equally reachable via marketing:
- **Budget-tight** — money is the blocker. Responds to savings framing.
- **Busy** — time/energy is the blocker, not money. Responds to "zero decisions" framing.
- **Intimidated non-cook** — confidence is the blocker. Least likely to self-select into finding the app (avoidance is the symptom) — best reached via word-of-mouth/referral, not direct acquisition.

**Chosen initial hook (works for both reachable segments without forcing a choice):**
> "Tonight's dinner, already decided — built around whatever's cheapest near you right now."

## 3. Onboarding Questionnaire ("Power of 3")

Design rule: **never show more than 3 choices at once.** Selections can branch to reveal more options, but the screen itself never overwhelms.

Flow (in order):

1. **Diet type** — Omnivore / Vegetarian / Vegan (filters what appears in later steps)
2. **Household size + leftovers** — determines purchase quantity (see Section 5)
3. **Protein picks** — tap all you eat, from 3 anchors with branching
4. **Starch picks** — tap all you eat, from 3 anchors with branching
5. **Veggie picks** — tap all you eat, from 3 anchors with branching
6. **Allergies/restrictions** — single toggle overlay (gluten-free, dairy-free, nut allergy), not a separate question screen — it's an exclusion filter applied across the whole flow.

Output: a **recommendation pool**, scaled to household size, ranked by price trend.

### Anchor + Branch Structure (per category)

Each category shows 3 anchor items. Selecting an anchor optionally reveals 2 similar "branch" items (single tap to add, not mandatory).

**Protein**
- Chicken → branches: Turkey, Duck
- Beef → branches: Pork, Lamb
- Plant-based → branches: Tofu, Beans/Lentils

**Starch**
- Rice → branches: Quinoa, Couscous
- Pasta → branches: Egg noodles, Orzo
- Potato → branches: Sweet potato, Butternut squash

**Veggie**
- Broccoli → branches: Cauliflower, Brussels sprouts
- Carrots → branches: Parsnips, Beets
- Spinach → branches: Kale, Cabbage

**Data note:** anchor items are far more likely to have direct price-tracking coverage (BLS/USDA) than branch items. Branch items should inherit their parent anchor's price trend rather than needing their own data line, or be excluded from price-based recommendations and used for recipe variety only.

## 4. Pricing Data Approach

**Decision: use free historical/aggregate government data, not live retailer scraping.**

Live multi-retailer scraping was evaluated and rejected: legally gray (ToS violations), technically fragile, and store/zip-code specific pricing makes "the cheapest price on the web" a meaningless claim at national scale.

**Chosen data sources (all free, no scraping):**
- **BLS Average Price Data** — ~70 food items, monthly, national + 4 census regions, history back to 1980.
- **USDA ERS** — Fruit and Vegetable Prices (150+ items), Meat Price Spreads.
- **USDA AMS Market News** — aggregated weekly ad-flyer data nationally.

**What this enables:** trend-based signals ("ground beef is currently 8% below its 6-month average"), not live per-store deal-hunting. This is an honest trade-off given the free-data constraint, and it's sufficient — the product doesn't need to name a specific retailer or price, per the original scope decision.

## 5. Household Size & Leftover Scaling

**Formula:** ~0.35 lb raw protein per serving (accounts for cook loss).
**Total purchase = 3 dinners × servings-per-night × 0.35 lb**

Servings-per-night = household size + leftover portions (if any).

| Household + leftovers | Servings/night | ~Total purchase (3 nights) |
|---|---|---|
| Solo, no leftovers | 1 | ~1 lb |
| Solo, lunch for 1 | 2 | ~2 lbs |
| Couple, no leftovers | 2 | ~2 lbs |
| Couple, lunch for 1-2 | 3-4 | ~3-4 lbs |
| Small family (4), no leftovers | 4 | ~4 lbs |
| Small family (4), lunch for 2 | 6 | ~6 lbs |
| Large family (6), no leftovers | 6 | ~6 lbs |

Note: recipe cards use a servings control that rescales all ingredient amounts automatically — this formula sets the *default*, not a rebuild of the recipes.

## 6. Recipe Formula

**Dinner = Pool item (protein + starch + veggie) + Flavor profile (1 of 3 presets) + Pantry staples (assumed on hand, never shopped for)**

Pantry staples (salt, pepper, oils) are a one-time onboarding question, not a per-recipe one — same power-of-3 pattern, but asked once:
- Salt: table, kosher, sea
- Pepper: black, red pepper flakes, cayenne
- Oils: olive, vegetable, sesame

### Flavor Profiles

**Italian**
- Core staples: Protein — chicken, beef, Italian sausage. Starch — pasta, rice, potato. Veggie — broccoli, spinach, tomatoes.
- Tier 1 (non-negotiable, day one): Olive oil, garlic, dried oregano/basil
- Tier 2 (spice it up): Parmesan, canned San Marzano tomatoes, balsamic vinegar
- Tier 3 (streak-unlocked): Capers, anchovies, chili flakes (peperoncino)
- Compatibility: strong with potato/pasta, workable with rice; strong with broccoli/spinach, workable with carrots

**Southwest** *(an American regional hybrid — not a stand-in for "Mexican" or "Hispanic" cuisine)*
- Core staples: Protein — chicken, ground beef, pork. Starch — rice, corn tortillas. Veggie — bundled into the flavor kit (see below).
- Tier 1 (non-negotiable): Chili powder, cumin, salsa
- Tier 2 (spice it up): Cotija/queso fresco, cilantro, lime
- Tier 3 (streak-unlocked): Chipotle in adobo, smoked paprika, dried Hatch/ancho chilies
- Compatibility: strong with rice, workable with potato. **No natural pairing with the standard veggie anchors (broccoli/carrots/spinach)** — fix: bundle black beans + corn into the Southwest flavor kit itself rather than pulling from the veggie pool.

**Asian-inspired** *(broad umbrella across several East/Southeast Asian cuisines — soy sauce + sesame oil are common enough to be defensible as "inspired by")*
- Core staples: Protein — chicken, beef, tofu. Starch — rice, noodles. Veggie — broccoli, carrots, bok choy/spinach.
- Tier 1 (non-negotiable): Soy sauce, sesame oil, garlic + ginger (one bundled line item)
- Tier 2 (spice it up): Rice vinegar, sriracha/chili oil, hoisin sauce
- Tier 3 (streak-unlocked): Oyster sauce, Shaoxing wine, gochujang
- Compatibility: strong with rice, weak with potato/pasta; strong with all three veggie anchors

**Key mechanic:** flavor-profile ingredients are shelf-stable condiments. Once bought, they become owned pantry items — the "3 shopped ingredients" cost shrinks after week one, since repeat weeks only need protein/starch/veggie, not the flavor kit again.

### Tier 3 unlock — gamification

- **Mechanic: cumulative usage (any 3 weeks of use), not a consecutive-day/week streak.** A strict streak was considered and rejected — it risks punishing real-life interruptions (travel, a missed week) in an app whose whole premise is removing guilt and friction around cooking. Cumulative usage keeps the reward loop without the anxiety.
- Optional future addition: a "streak freeze" mechanic if a sharper habit-loop is wanted later.

## 7. In-Store Dynamic Protein Swap

**Feature:** a single "Swap protein" button available any time, not a pre-shopping decision tree.

Rejected approach: asking users to pre-plan branching logic ("if ground beef is on sale, do X; if chicken, do Y") — this reintroduces the exact cognitive load the app is designed to remove.

Chosen approach: the default plan is always a single, clear, ready-to-follow plan. If a shopper spots an unexpected deal in-store, tapping "swap protein" re-runs the existing starch/veggie/flavor-profile compatibility logic with the new protein and instantly returns a valid 3-dinner plan. No new infrastructure — reuses the compatibility rules already defined in Section 6.

## 8. Monetization

- **Subscription** — save favorite meal combos to return to.
- **Affiliate marketing** — tiered cooking-technique/tool upsells surfaced through the "spice it up" flow (e.g., "here's what a splash of fish sauce does, available here"). This is the same tiered structure as the pantry tiers (Section 6), applied to tools/techniques instead of ingredients.

## 9. MVP Validation Plan (before building the real app)

Goal: test the hook and psychology angle cheaply before building any pricing/recipe infrastructure.

1. Build a one-page landing site (good first Claude Code project — see Section 11).
2. Free no-code email capture (Google Forms/Tally/Formspree) — no backend needed yet.
3. Deploy free (Netlify/Vercel/GitHub Pages).
4. Add UTM source tracking per distribution channel.
5. Post genuinely (not cold) in 3-4 relevant communities (budget-cooking subreddit, parenting groups, personal network).
6. Target: 15-20 signups within 2 weeks, decided in advance.
7. Follow up personally with signups to learn which framing (money vs. time) actually converted.
8. In parallel: manually track prices weekly for 5-6 core ingredients in one metro area (no scraping) to build a small real dataset.
9. Hand-write 3-5 recipes against that data to prove the recipe-matching concept before automating anything.

### Current Landing Page Copy

**Headline:** "Three dinners. One trip. Zero waste."
**Subhead:** "Buy once, cook three ways — sized to your household." *(updated from an earlier fixed-weight version once household scaling was introduced — a single fixed weight like "2-3 lbs" no longer applies universally)*
**Bullets:**
- One purchase, three different dinners
- Built around this week's cheapest protein
- Nothing sits in the fridge going bad

**CTA:** "Get this week's 3 dinners"
**Form microcopy:** "Just your email — we'll let you know the second this is ready."

## 10. Naming Log (rejected — for reference, do not reuse without re-checking)

| Name | Status | Reason |
|---|---|---|
| Suppr | Rejected | Multiple existing apps with this exact name |
| Decided | Rejected | Crowded conceptual space ("Sorted — Dinner, decided," "Mise," etc.) |
| Savr | Rejected | Near-identical direct competitor (savr.app) |
| Yield | Rejected | Domain/name owned by an established fintech company |
| Groceroo | Rejected | Multiple existing apps, including a near-identical concept |
| Cheffle | Rejected | Existing food-decision app at cheffle.app |

**Conclusion:** single dictionary/invented words in this space are heavily saturated. Next attempt should go compound/two-word, or defer naming until after MVP validation — a placeholder name is fine for the landing-page test.

## 11. Suggested Build Order (next session)

1. Set up this project folder with git, initialize repo.
2. Build the MVP landing page in Claude Code (Section 9) — first real hands-on build.
3. Run the validation test (2 weeks).
4. Based on signal, build the manual/hand-curated recipe-matching prototype (no live pricing infra yet).
5. Only after concept is validated: connect free pricing data sources (Section 4) and automate.

## 12. Sample Recipes Built This Session

Three recipes demonstrating the full formula (one protein purchase → three dinners, tier-1 pantry items only):

1. **Night 1 — Italian-style chicken and rice:** chicken thighs, rice, broccoli, olive oil, garlic, oregano, basil
2. **Night 2 — Southwest chicken and rice bowl:** chicken thighs, rice, black beans, corn, chili powder, cumin, salsa
3. **Night 3 — Asian-inspired chicken and rice:** chicken thighs, rice, carrots, broccoli, soy sauce, sesame oil, garlic, ginger

*(Full ingredient lists and steps were generated as interactive recipe cards in the originating chat session; rebuild as needed in-app.)*

---
*Document generated from a product-planning conversation. Treat as a living spec — update as decisions change during the build.*
