# FoodTracker MVP implementation timeline

Prepared: 21 November 2026.

Scope: all 13 features in **section 1, “Make logging faster”**, and **section 3, “Turn tracking into useful guidance”**, of [FEATURE_IDEAS.md](FEATURE_IDEAS.md). This narrower MVP scope takes precedence over that document’s broader suggested build order.

The product goal is straightforward: **make food easy to log, then turn those logs into useful guidance**. Barcode work has already started and remains the first delivery priority.

## Planning assumptions

- One developer, provisionally spending **20 focused hours per week**, using the existing application and managed services where appropriate.
- **22 implementation and validation weeks, plus 2 contingency weeks: approximately 480 hours in total.** These are initial planning allowances, not measured estimates or delivery promises.
- Week 1 means the next development week. Calendar dates are intentionally omitted until capacity, holidays, and the remaining barcode work are confirmed.
- Each phase includes its own schema changes, interface work, focused tests, and relevant checks. The final validation phase adds end-to-end evaluation rather than postponing all testing until release.
- Photo, label, and voice features use existing recognition services with an editable confirmation step; training custom models is outside this estimate.
- Adaptive targets require evaluation against agreed criteria. Reaching a scheduled week does not establish that the model is ready.

The estimate should be revised after weeks 2 and 8 using actual delivery pace. AI assistance may shorten implementation, but mobile testing, integration failures, and collecting useful evaluation data still need time.

## Starting point: barcode is in progress

The repository currently contains manual barcode entry, a lookup action, Open Food Facts integration, and a path into serving selection. The most recent commit is `e1b321e` (“Add manual barcode product lookup”). Camera capture is not present in the inspected barcode component. This is source inspection, not confirmation that the complete flow works on a deployed device.

Treat the existing lookup as completed groundwork. Spend week 1 on the remaining scanner flow and verification, then finish the unknown-product creation path in week 2.

## Timeline at a glance

| Week | Work | Feature IDs | Deliverable |
| --- | --- | --- | --- |
| 1 | Finish barcode scanning around the existing lookup | #1 | Camera scan and manual fallback lead into the existing serving picker; errors preserve input. |
| 2 | Custom foods and quick add; connect unknown barcodes | #4, finish #1 | A missing product no longer blocks logging; a private food can be reused by barcode. |
| 3 | Recents, favourites, usual meals | #2 | Repeat foods and saved meal combinations can be added without repeating a search. |
| 4 | Copy meals, selected foods, and days | #3 | Copy into an editable draft, confirm portions/date, and save atomically. |
| 5 | Diary completeness | #14 | Complete, partial, unlogged, and intentional zero-intake days have distinct meanings in reports. |
| 6 | Weight history and trends | #13 | Dated, editable weigh-ins and an understandable trend replace reliance on a single profile weight. |
| 7 | Flexible targets and maintenance | #18 | Manual targets, day-specific plans, a weekly planning summary, maintenance range, and target history. |
| 8 | Daily-use beta and foundation fixes | #1–4, #13–14, #18 | First release milestone: dependable daily logging and progress foundations. |
| 9 | Weekly check-in | #16 | An in-app review explains the week’s data and offers one actionable next step. |
| 10 | “What could I eat next?” | #17 | Explainable suggestions from known foods and usual meals; preview before logging. |
| 11–12 | Nutrition-label reader | #5 | A label photo becomes a reviewed custom-food draft with correct quantities and units. |
| 13–14 | Natural-language and voice logging | #6 | Typed or spoken descriptions become editable food-and-portion drafts. |
| 15–17 | Adaptive-target model and preview mode | #15 | Implement and evaluate the model, then generate opt-in previews without changing targets. |
| 18–20 | Meal-photo assistant; continue model observation | #7, observe #15 | Food-photo suggestions become editable drafts while the fixed model accumulates evaluation evidence. |
| 21–22 | Validate adaptive guidance and the complete MVP | #15, all selected features | Accept/decline/pause controls, model review, and complete user-journey checks. |
| 23–24 | Contingency and release fixes | All selected features | Resolve integration, browser, data-quality, and usability issues found during delivery. |

Model observation in weeks 18–20 is primarily elapsed data collection, not a second full development stream. If it requires substantial model changes, use contingency or revise the forecast rather than assuming two features can be developed at full speed at once.

## Milestone 1: usable daily tracker — end of week 8

### Weeks 1–2: finish barcode and remove dead ends

Build on the manual lookup already present. Add camera capture with manual entry available when access is denied, scanning fails, or the browser cannot support the chosen scanning approach. Confirm the provider’s values and serving flow work together.

Add private custom foods and quick add next. Unknown barcodes should open a prefilled creation draft; saving should associate the barcode with that user’s food. Quick add can record calories and optional macros without inventing micronutrient values.

**Exit criteria:**

- A known barcode can be scanned or typed, reviewed, portioned, saved, and reopened with the same nutrition values.
- An unknown barcode can create a private food and find that food on a later lookup.
- Invalid codes, provider outages, camera denial, and missing product data have clear recovery paths.
- Private foods cannot be read or edited by another account.

### Weeks 3–4: make repeat logging fast

Add recents and favourites, then named “usual meals” composed of existing foods and portions. Follow with copying a meal, selected entries, or a day into an editable draft.

**Exit criteria:**

- A usual meal can be added without a food search, with portions adjustable before saving.
- Favourites and usual meals belong to the current account and can be updated or removed.
- Copying preserves food identity and portions, uses the selected destination date, and does not modify the original.
- Failed or repeated save requests cannot leave a partially copied meal or create accidental duplicates.

### Weeks 5–7: collect the right progress data

Introduce diary completeness before generating any coaching. Add weigh-in history next, then target history, manual calorie/macro settings, day-specific goals, and maintenance mode.

Use this phase to start optional beta data collection. Keep onboarding weight distinguishable from a measurement taken later; do not manufacture a historical weigh-in date. Explain how edits affect the current profile and trend.

**Exit criteria:**

- Reports distinguish a partial diary from a complete low-intake day and an unlogged day from an intentional zero-intake day.
- Users can amend completeness after editing a day; changed food entries trigger review of a previous completion declaration.
- Weigh-ins support create, edit, delete, unit conversion, and user-local dates; sparse data produces a clear insufficient-data state.
- Goals have effective dates. Changing today’s target does not rewrite previous target comparisons.
- Manual goals and maintenance settings remain user-controlled; weekly planning does not prescribe compensatory restriction after a higher-intake day.

### Week 8: use it as a daily tracker

Run a small beta with people who log a mixture of packaged foods, repeated meals, and foods absent from the provider. Observe real phone use and fix the largest logging obstacles before adding more input methods.

**Release gate:** the selected logging and progress flows work across the target mobile browsers, failed saves retain the draft, account ownership checks hold, and the diary’s nutrient totals agree with confirmed portions.

This is an early usable release, not completion of the full selected MVP.

## Milestone 2: useful guidance — end of week 10

### Week 9: weekly check-in

Build an in-app summary from completeness, intake, weigh-ins, and chosen nutrition priorities. Start with deterministic rules and a small set of reviewed messages; a conversational AI coach is not required.

Offer one next action with supporting evidence. If the diary or a nutrient’s food data is incomplete, explain the limitation and avoid presenting a precise conclusion.

**Exit criteria:** a week with complete data, a week with partial data, and an empty week each produce appropriate summaries. Every numeric claim can be traced to the relevant records and date range.

### Week 10: next-meal suggestions

Suggest familiar foods and saved usual meals using remaining goals and lightweight preferences. Allow optional ingredient and preparation-time filters entered directly by the user.

**MVP boundary:** no full pantry inventory, live supermarket pricing, recipe builder, or shopping planner. Those belong to later sections of the feature list. Suggestions can work with the foods and meal combinations already available.

**Exit criteria:** users can see why a suggestion was selected, preview its nutrition contribution, change the portion, and confirm it into the diary. Empty results offer a useful fallback. Unknown nutrient values are not used as evidence that a candidate meets a target.

At this point, the app supports both daily logging and practical guidance while the remaining selected features are still being developed.

## Milestone 3: more convenient input — end of week 14

### Weeks 11–12: label-photo reader

Use the private custom-food form as the review destination. Extract the label into a draft rather than creating a separate food-saving system.

**Exit criteria:** per-100g and per-serving labels are distinguished; decimal values and units are editable; salt and sodium retain their source meaning; unreadable fields remain unconfirmed; no food is saved without review.

### Weeks 13–14: typed descriptions and voice

Implement typed descriptions first, then send voice transcription through the same food-matching and portion-confirmation flow. Preserve explicit amounts and ask the user to resolve meaningful ambiguities.

**Exit criteria:** multi-food descriptions can be reviewed item by item, uncertain matches can be replaced, and microphone or transcription failures leave text entry available. Recording is user-initiated and can be cancelled.

These input methods should share an editable meal draft and the existing save boundary. Agree provider cost limits, image/audio retention, and user-facing processing information before enabling external recognition.

## Milestone 4: adaptive guidance and meal photos — weeks 15–22

### Weeks 15–17: build adaptive targets in preview mode

Use the data introduced in weeks 5–7. Separate trend estimation, expenditure estimation, and target proposals so each can be evaluated without changing the diary or the user’s active goals.

- Define evaluation cases and release criteria before tuning the model.
- Exercise stable weight, changing weight, incomplete logging, sparse weigh-ins, outliers, changed goals, and resumed tracking after a gap.
- Exclude unreliable days appropriately and show uncertainty rather than interpreting missing intake as zero.
- Start opt-in preview observation once the model passes the initial checks. Store the inputs and model version behind every proposal.

**Exit criteria:** proposals are reproducible and explainable; insufficient evidence produces no update; target changes remain inactive during preview evaluation.

### Weeks 18–20: meal-photo assistant

Reuse the food-matching and draft review built for text/voice. Identify likely foods from an image, then let the user confirm portions and supply information about sauces or cooking fats that the image cannot establish.

**Exit criteria:** photo, text, barcode, and manual entry converge on the same meal editor. Users can remove incorrect suggestions, replace foods, and label estimated portions. No photo estimate is silently saved as a weighed measurement.

Continue observing adaptive proposals during this period. Assess both controlled evaluation cases and suitable opt-in beta data; extra elapsed weeks alone are not sufficient evidence of accuracy.

### Weeks 21–22: enable accepted proposals and validate the MVP

If evaluation supports release, connect adaptive proposals to explicit accept, decline, and pause controls. Keep manual targets usable throughout. Explain what changed, why, which data supported it, and when the new target starts.

Run the complete journeys: scan or describe food → review portions → save → mark diary completeness → log weight → review weekly guidance → preview a suggested meal → accept or decline a target update.

**Release gate:** all 13 selected features meet their acceptance criteria, critical integration and ownership checks pass, and adaptive proposals meet the evaluation criteria agreed earlier. If the adaptive model is not ready, continue the useful beta and revise its date; the full selected MVP remains incomplete.

## Small prerequisites from outside the selected sections

These are enabling pieces, not an expansion into the other feature sections:

| Prerequisite | When | Minimum needed for this MVP |
| --- | --- | --- |
| Unknown nutrient handling and source labels | Weeks 1–2, maintained throughout | Distinguish supplied values from absent values and estimates, especially for quick add and suggestions. No full provenance dashboard. |
| Stable logged food values | Weeks 2–4 | Use immutable food versions or meal-entry snapshots so custom-food and provider changes cannot silently rewrite past intake. No historical recalculation tool. |
| Shared editable drafts | Establish in weeks 1–4; reuse in weeks 11–20 | All input methods feed the same review/save flow. No separate diary implementation for each scanner. |
| Effective-dated goals | Week 7 | Store which target applied to each day and preserve user-accepted changes. |

Retain the feature-first action → service → repository structure and focused files under 300 source lines. Schedule small, coherent implementation commits within each phase.

## What stays outside this MVP

The full versions of sections 2, 4, 5, and 6 remain later work: broad database expansion, community verification, richer nutrient coverage, cooking/recipe tools, shopping and budget tools, habit programmes, notifications, offline sync, health-platform connections, migration imports, and practitioner access.

Weekly check-ins are in-app; reminders and email delivery are not a hidden dependency. Saved usual meals are reusable food combinations, not a cooked-yield recipe system. Next-meal suggestions use current foods and lightweight filters, not a live retailer catalogue.

## Capacity and uncertainty

| Focused development capacity | Rough equivalent for the 480-hour planning allowance |
| --- | --- |
| 10 hours/week | 48 development weeks |
| 20 hours/week | 24 development weeks |
| 35 hours/week | About 14 development weeks |

This is capacity arithmetic, not a guarantee that calendar time scales linearly. Holidays, external service access, real-device issues, and evaluation data collection can extend the schedule. Under a faster implementation pace, continue beta observation long enough to evaluate adaptive guidance.

At the week-2 review, replace the assumed barcode allowance with actual remaining work. At the week-8 review, revise later phases using beta findings and delivery pace. Use weeks 23–24 for discovered problems; do not spend that reserve on extra features before the selected scope is stable.
