# FoodTracker: competitive feature ideas

Research date: 21 November 2026.

This is a proposed feature backlog, informed by the current repository and official competitor pages. It is not an implementation commitment. The project already targets UK adults building sustainable nutrition habits, so the strongest direction is **fast UK food logging, transparent nutrition data, and practical support for staying consistent**.

MVP scope selected on 21 November 2026: sections **1 and 3**, with barcode work already underway. See [MVP_IMPLEMENTATION_TIMELINE.md](MVP_IMPLEMENTATION_TIMELINE.md) for the implementation sequence; it takes precedence over the broader build order below.

## What the project already has

Based on source inspection, rather than a live product test:

- Account registration, sign-in, onboarding, and personalised calorie and macro estimates.
- Food search through All The Nutrients, serving selection, and meal creation, editing, and deletion.
- A dashboard with intake summaries and reporting periods.
- Nutrition reports covering selected vitamins, minerals, fibre, sugars, and fats, including trends and top contributing foods.
- Goal review, unit and theme preferences, notification preference fields, and an account deletion flow.

Important distinctions: barcode now has manual entry and Open Food Facts lookup, with camera scanning still to be added; current weight is a profile field rather than a dated weigh-in history; stored notification preferences do not establish that reminders are delivered. The recommendations below add to or extend these foundations.

Repository evidence: [product audience and UX](UX-CONTRACT.md), [design principles](DESIGN.md), [food and meal data](db/food-schema.ts), [profile data](db/profile-schema.ts), [barcode entry](app/features/meals/components/BarcodeForm.tsx), [food provider interface](app/features/food/providers/types.ts), [nutrition reporting](app/features/nutrition/report.ts), and [current goal calculation](app/features/onboarding/nutrition-plan.ts).

## What competitors establish as the benchmark

These are selected capabilities, not an exhaustive comparison or an assessment of which app performs best. Availability can depend on subscription, region, and platform; no prices are assumed here.

| App | Verified capabilities worth learning from | Implication for FoodTracker |
| --- | --- | --- |
| Nutracheck | Barcode logging, UK food coverage, recipes, progress measurements, and device connections. Sources: [official website](https://www.nutracheck.co.uk/Home), [publisher’s UK App Store listing](https://apps.apple.com/gb/app/calorie-counter/id444924121). | UK supermarket and restaurant accuracy should be a central product strength. |
| MyFitnessPal | Barcode, photo and voice logging; flexible goals; Premium+ meal planning, grocery lists, and recipe sharing. Source: [official Premium+ guide](https://support.myfitnesspal.com/hc/en-us/articles/34347930588557-Premium). | Compete on the whole journey from choosing food to logging it. |
| Cronometer | Detailed nutrient tracking, multiple logging methods, and food suggestions targeting unmet nutrient goals. Sources: [official website](https://cronometer.com/), [Oracle Food Suggestions](https://support.cronometer.com/hc/en-us/articles/360018348471-Oracle-Food-Suggestions). | Nutrient charts need trustworthy data and useful next actions. |
| MacroFactor | Expenditure estimation from intake and weight trends, weekly coaching adjustments, and nutrition-label scanning improvements. Sources: [expenditure explanation](https://help.macrofactorapp.com/en/articles/20-expenditure), [weekly adjustments](https://help.macrofactorapp.com/en/articles/222-how-does-macrofactor-make-adjustments-for-a-weight-gain-or-weight-loss-goal), [2026 annual report](https://macrofactor.com/annual-report-2026/). | Adaptive guidance and label scanning are established capabilities; differentiation needs to go further. |
| Lifesum | Photo, voice, text and barcode logging, meal plans, and one-tap water, fruit and vegetable tracking. Source: [official website](https://lifesum.com/). | Offer quick habit tracking alongside detailed nutrition. |
| YAZIO | Photo and barcode tracking, recipes, fasting tools, and activity syncing. Source: [official website](https://www.yazio.com/en). | Mobile convenience and food inspiration are part of the competitive baseline. |
| Noom | Behaviour-focused lessons, coaching options, and food, water, weight and step tracking. Source: [official programme overview](https://www.noom.com/lose-weight/?noredirect=en-US). | Support behaviour change as well as measurement. |

The opportunities below are product hypotheses, not claims that competitors lack these features. Validate the most promising combinations with users before building the larger ones.

## Priority and effort guide

- **P1:** build first to make daily tracking dependable or establish the core difference.
- **P2:** build after the logging and data foundations work well.
- **P3:** explore once there is clear user demand.
- **S / M / L / XL:** relative effort, not time estimates. External data rights, native apps, integrations, and algorithm validation can dominate the cost.

## 1. Make logging faster

### 1. Working barcode scanner — P1 · L

- Scan packaging with the camera, with manual barcode entry when camera access fails. If a code is unknown, offer custom-food creation immediately.
- Start with a measured set of common UK supermarket products. Track lookup success and serving accuracy rather than chasing a headline database size.

### 2. Recents, favourites, and “usual meals” — P1 · M

- Surface recently eaten foods, favourite portions, and saved combinations such as “usual breakfast”. Adapt suggestions to the meal being logged.
- This is a strong early improvement because it removes repeated searches for people who eat similar foods regularly.

### 3. Copy a meal or day — P1 · S–M

- Copy yesterday’s breakfast, selected foods, or a complete day to another date. Let the user adjust portions before saving.
- Reuse the existing meal editor and make copying atomic so a failed request cannot leave half a meal behind.

### 4. Private custom foods and quick add — P1 · M

- Create a food from its label, save personal serving sizes, or enter a calorie/macro estimate when a detailed match is unavailable.
- Keep private entries separate from reviewed shared foods. Quick-add entries must retain unknown nutrients as unknown.

### 5. Nutrition-label photo reader — P2 · L

- Turn a photo of a nutrition panel into an editable food draft, including per-100g and per-serving values.
- Require confirmation of units and serving size. Support UK salt labels and sodium conversion, while preserving which value came from the label.

### 6. Natural-language and voice logging — P2 · L

- Accept “two eggs, one slice of toast and a latte” and produce editable food matches and portions.
- Ask about consequential ambiguities such as milk type or oil instead of silently inventing precise values. Never save until the user confirms.

### 7. Meal-photo assistant — P3 · XL

- Suggest visible foods from a photo, then ask the user to confirm portions, sauces, and cooking fats.
- Treat this as assisted estimation. Distinguish estimates from weighed foods and keep editing faster than starting a manual search.

## 2. Make nutrition data trustworthy

### 8. Food provenance and data completeness — P1 · M–L

- Show whether values came from a manufacturer label, a composition database, a personal entry, or an estimate, plus when they were last checked.
- Add a completeness indicator for each nutrient report. Missing iron or vitamin data must not appear as a measured zero or imply a deficiency.

### 9. Better UK and culturally varied food coverage — P1 · L

- Prioritise UK supermarkets, own-brand foods, restaurant portions, and meals actually eaten by the target audience, including varied home-cooking traditions.
- Improve aliases, spelling tolerance, brand filters, and raw/cooked distinctions. Validate provider coverage, licensing, caching rights, and cost before adding sources.

### 10. Food correction and verification workflow — P2 · L

- Let users report an outdated label or incorrect serving with a photo, while saving an immediate private correction for their own use.
- Review shared changes, keep a change history, and distinguish “verified against a label” from “complete micronutrient data”.

### 11. Historical nutrition snapshots — P1 · M–L

- Preserve the food values and serving definition used when a meal was logged, so a later provider update does not silently rewrite past reports.
- Offer an explicit recalculation preview if users choose to apply a correction to historical entries.

### 12. Richer nutrient targets and coverage — P2 · L

- Extend the existing reports with user-selected nutrients and additional supported vitamins, minerals, fatty acids, or other compounds where reliable data exists.
- Explain whether each target is a goal, limit, or reference. Version the reference source, region, and effective date rather than presenting one universal target.

## 3. Turn tracking into useful guidance

### 13. Weight history and trend view — P1 · M

- Add dated weigh-ins, optional notes, editable history, and a trend alongside individual measurements.
- Show the relationship between logged intake and weight trends without treating every daily fluctuation as a meaningful change. This is a prerequisite for adaptive targets.

### 14. Complete, partial, and unlogged days — P1 · M

- Let users mark whether a day’s food diary is complete, partial, or unlogged; record an intentional zero-intake day separately when relevant.
- Use these states in averages and recommendations. A half-logged day should not look like a successful low-intake day or reduce an expenditure estimate.

### 15. Transparent adaptive calorie targets — P2 · XL

- Use sufficient complete intake days and weight history to propose gradual target updates, explaining the data window, uncertainty, and reason for each change.
- Let users accept, decline, or pause suggestions. Build and evaluate a separate deterministic model; establish appropriate target boundaries and validation before release.

### 16. Weekly check-in with one useful action — P2 · M

- Summarise logging coverage, weight trend, and the user’s chosen nutrition priorities, then suggest one manageable action for the next week.
- Example: “Your complete diary days were often below your fibre target. Would you like to try adding a higher-fibre breakfast?” Link the observation to its supporting days.

### 17. “What could I eat next?” — P2 · L

- Suggest foods or saved meals that fit the user’s remaining goals, preferences, available ingredients, and preparation time. Start with rules and known food data.
- Differentiate through familiar UK foods, pantry availability, cost, and a clear explanation of each suggestion. Preview its effect before adding it to the diary.

### 18. Flexible targets and maintenance mode — P2 · M–L

- Allow manual macro targets, different targets by day, and optional weekly planning for social meals. Keep a history of target changes so old reports use the right comparison.
- Provide a maintenance range and a gentle transition from weight change to maintenance. Avoid turning a higher-intake day into instructions to compensate aggressively later.

## 4. Help people plan and cook

### 19. Recipe builder with cooked yield — P1 · L

- Combine ingredients into a recipe, record final cooked weight, and log either grams eaten or a fraction of the batch.
- This makes home cooking easier to track when water is absorbed or lost. Keep recipe versions so editing a recipe does not alter previous meals.

### 20. Recipe import from a URL or pasted text — P2 · L

- Extract ingredients into a draft, match them to foods, and let users review quantities, substitutions, and serving counts before saving.
- Clearly flag unmatched ingredients. Respect source permissions and retain attribution rather than republishing full recipe content by default.

### 21. Batch cooking and household portions — P2 · M–L

- Save a batch, divide it into containers, and log leftovers without rebuilding the recipe. Allow different portion sizes for household members.
- Share the recipe or batch without sharing anyone’s personal calorie targets, body measurements, or diary.

### 22. Weekly meal planner and shopping list — P2 · L

- Schedule saved meals, scale ingredient quantities, combine shopping items, and move planned meals into the diary only after confirmation they were eaten.
- Begin with user-built plans; add automatic suggestions after preferences, recipe quality, and substitutions are reliable.

### 23. Budget-aware meals and supermarket swaps — P2 · L–XL

- Add optional manually entered ingredient prices first, then suggest lower-cost meals or swaps that preserve the user’s chosen nutrition goals.
- This is a promising UK-focused differentiator. Live retailer prices require permission, reliable matching, and visible freshness; do not imply exact current costs from old data.

### 24. Pantry and leftover rescue — P3 · L

- Track a lightweight list of ingredients already at home and suggest recipes that use them, prioritising items the user marks as needing use soon.
- Combine pantry fit, effort, and nutrient goals so “what can I make tonight?” has a useful answer. Keep inventory optional to avoid excessive upkeep.

### 25. Restaurant and meal-deal builder — P2 · L

- Assemble a restaurant order or supermarket meal deal and compare combinations against chosen goals before eating.
- Use published nutrition where available and label estimates clearly. Menu variation, customisation, and portion uncertainty must remain visible.

## 5. Make consistency feel achievable

### 26. Hunger, fullness, energy, and meal context — P2 · M

- Offer optional quick notes alongside meals: hunger, fullness, energy, eating location, or how rushed the meal felt.
- Help users notice recurring patterns over time. Present observations as associations, not proof that a food caused a symptom or mood change.

### 27. Water, plant variety, and chosen habits — P2 · S–M

- Add one-tap water and fruit/vegetable tracking, plus optional weekly plant-variety or regular-meal goals.
- Let users choose what matters to them rather than exposing every tracker at once. Keep habit progress separate from calorie restriction.

### 28. Gentle reminders and return-after-a-break flow — P1 · M

- Turn existing preference fields into working, opt-in reminders with schedules, quiet hours, timezone handling, and a pause control.
- Welcome people back to today’s diary after a gap. Use achievable weekly intentions and recognise returning without requiring broken-streak recovery or backfilling missed meals.

### 29. Nutrition-first view without calorie emphasis — P2 · M

- Let users hide calorie totals, weight charts, or remaining-calorie prompts and focus on meals, protein, fibre, variety, and personally selected goals.
- Make the preference consistent across dashboards, reminders, and reports; it should change the whole experience, not just one widget.

### 30. Small practical learning prompts — P3 · M

- Offer short, optional explanations tied to the user’s questions: reading a label, comparing portions, adding fibre, or understanding weight trends.
- Use reviewed content with sources and a clear editorial owner. Keep education helpful and skippable rather than making it a barrier to logging.

## 6. Make it work wherever people need it

### 31. Installable app and offline diary — P1/P2 · L

- Start with installation support and resilient local meal drafts; follow with offline logging of cached foods and an explicit pending-sync queue.
- Handle retries, duplicate submissions, conflicts, and shared-device sign-out. Show what is saved locally versus confirmed on the server.

### 32. Health platforms, scales, and wearables — P2 · XL

- Explore weight and step imports from selected health platforms or device providers, plus optional nutrition export, with per-data-type controls.
- Choose one integration based on user demand. Apple Health and Android Health Connect require an appropriate mobile integration path; do not assume the current website can access them directly. Prevent duplicate records and double-counted activity adjustments.

### 33. User-owned exports and migration import — P1 export / P2 import · M–L

- Export meals, nutrient values, goals, recipes, and measurements in documented CSV/JSON formats. Add a readable report for personal review or an appointment.
- Later import supported competitor exports with a mapping preview, timezone and unit handling, provenance, and duplicate detection. Clearly show fields that could not be imported.

### 34. Controlled sharing with a coach or dietitian — P3 · L–XL

- Let users share selected reports or grant revocable, time-limited access to chosen diary data. Begin with a report export before building a practitioner portal.
- Keep scope visible and record access. Comments or suggested goals should remain separate from the user’s own records until accepted.

## The five most promising product bets

1. **Trusted UK food diary:** combine barcode scanning, strong local coverage, provenance, and private corrections. Make finding the right food dependable.
2. **Home-cooking tracker:** combine recipe yield, batch portions, and leftovers. Reduce the work involved in tracking food people actually cook.
3. **Practical next-meal assistant:** combine nutrient goals, saved foods, pantry ingredients, and optional cost. Move beyond showing numbers to helping choose dinner.
4. **Transparent progress coaching:** combine complete-day markers, weight history, and explainable check-ins. Introduce adaptive targets only after the data is trustworthy.
5. **Easy return to tracking:** combine usual meals, gentle reminders, resilient drafts, and a welcoming return flow. Extend the project’s existing emphasis on sustainable habits.

These combinations could provide a distinctive experience; individual components already exist in parts of the market.

## Suggested build order

| Stage | Features | What to learn before expanding |
| --- | --- | --- |
| 1. Dependable daily diary | Custom foods (#4), recents/usual meals (#2), copying (#3), barcode scanning (#1), initial UK coverage (#9), provenance (#8), historical snapshots (#11), complete-day markers (#14), basic export (#33). | Can target users find the right food and log repeat meals with little friction? Can reports explain missing data? |
| 2. A reason to choose FoodTracker | Recipe yield (#19), weight history (#13), gentle reminders/return flow (#28), install support and draft resilience (#31), first weekly check-in (#16). | Which feature brings users back voluntarily and makes home cooking or progress review easier? |
| 3. Planning and guidance | Label reader (#5), manual meal planner (#22), next-meal suggestions (#17), flexible goals (#18), chosen habits (#27), nutrition-first view (#29), full offline queue (#31). | Are suggestions accepted and used, and does planning reduce logging effort? |
| 4. Larger investments | Validated adaptive targets (#15), budget tools (#23), a chosen device integration (#32), and other P2/P3 ideas supported by demand. | Does the benefit justify external costs, maintenance, data quality requirements, and platform work? |

Treat this as a sequence of learning milestones, not a dated delivery schedule. P1 marks importance; it does not mean every P1 feature must ship in the same release.

## How to judge whether the features help

- **Logging friction:** time to save a repeat meal; search failures; barcode lookup success; abandoned meal drafts.
- **Data trust:** proportion of foods with known provenance; nutrient completeness; correction turnaround; unexplained historical changes.
- **Continued use:** return after a missed week; voluntary weekly check-ins; use of saved meals and recipes. Define success targets after establishing a baseline.
- **Planning usefulness:** suggestions accepted, meals actually cooked, and shopping-list reuse. Do not treat a generated plan as a successful outcome by itself.
- **Reliability:** lost drafts, duplicate synced meals, failed imports, and successful exports.

Keep the existing feature-first action → service → repository boundaries as these ideas become implementation tasks. Add focused tests around portion calculations, ownership, missing data, historical values, and synchronisation. This document proposes features; it does not change application behaviour.
