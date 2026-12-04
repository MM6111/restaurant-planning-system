# Restaurant Planning System

One restaurant, solved in two paradigms: a Prolog program that schedules reservations under real constraints, and a Haskell program that plans ingredient orders and expenses. A two-milestone team project for CSEN 403 (Concepts of Programming Languages) at the German University in Cairo, Spring 2026.

**[Case study](https://mm6111.github.io/projects/restaurant-planner/) · [Try the live demo](https://mm6111.github.io/projects/restaurant-planner/demo/)**

Prolog · Haskell · Logic programming · Functional programming

The original submissions are kept unchanged as [`prolog/48.pl`](https://github.com/MM6111/restaurant-planning-system/blob/main/prolog/48.pl) and [`haskell/48.hs`](https://github.com/MM6111/restaurant-planning-system/blob/main/haskell/48.hs).

## Prolog: reservations and ingredients

The first milestone models the restaurant as a knowledge base of groups, staff, tables, recipes and orders. The scheduler uses unification, recursion and backtracking to find reservations where:

- every table can seat its whole group,
- each group is seated at its preferred time, morning or evening,
- no table is booked twice on the same date and time,
- occupied tables never outnumber the staff on shift.

When no schedule is given, the scheduler builds one; when one is given, it checks it against the same rules. Other predicates expand ordered dishes into ingredients, group them by date, and export the schedule and the shopping list as CSV.

Key predicates: `check_staff/3`, `schedule_all_reservations/2`, `group_ingredients/2`, `needed_ingredients/2`, `write_reservations_to_csv/2`, `write_ingredients_to_csv/2`.

## Haskell: supplies and expenses

The second milestone is built on recursive algebraic data types: a recipe can contain other recipes, and an expense category can contain other categories.

```haskell
data Ingredient = SimpleIngredient String | Recipe String [Ingredient]
data Expense    = Item String Price Date | Category String [Expense]
```

The planner flattens nested recipes, subtracts each supplier's lead time from the date an ingredient is needed, merges repeated supplies, and sorts the plan by date and ingredient. It also turns deliveries into expenses, finds the most-ordered dishes, totals an expense tree, and counts the items under any category.

Key functions: `calculateDeliveryDates`, `summarizeAllDeliveries`, `getDeliveryExpenses`, `mostPopularDish`, `calculateTotalExpenses`, `countCategoryItems`.

## The live demo

The [demo](https://mm6111.github.io/projects/restaurant-planner/demo/) (source in [`demo/`](https://github.com/MM6111/restaurant-planning-system/tree/main/demo)) runs the unchanged `48.pl` in the browser through SWI-Prolog compiled to WebAssembly. Edit groups, tables and staff, generate a schedule, then send its shopping list to the supplies tab. That tab is a JavaScript adaptation of the Haskell functions, labelled as such; it does not run `48.hs`. The demo interface was built by my teammate Adam Ibrahim.

## Run the originals

**Prolog.** Install [SWI-Prolog](https://www.swi-prolog.org/Download.html), then from `prolog/`:

```sh
swipl 48.pl sample_KB.pl
```

```prolog
?- schedule_all_reservations([day(15,2),day(17,2)], Schedule).
?- group_ingredients(b, Ingredients).
```

Load one knowledge base at a time; `public_kb.pl` is a larger example.

**Haskell.** Install [GHC](https://www.haskell.org/ghcup/), then from `haskell/`:

```sh
ghci 48.hs
```

```haskell
> summarizeAllDeliveries [(15,Feb,2026),(17,Feb,2026)]
> mostPopularDish ["rice","soup","cake","rice"]
```

## Tests

With Node.js: `npm ci` then `npm test` runs the JavaScript and Prolog checks. With GHC and Python: `python tests/check-haskell.py` runs the Haskell reference checks against the original submission. GitHub Actions runs both. The course's public test spreadsheets are kept in [`tests/`](https://github.com/MM6111/restaurant-planning-system/tree/main/tests) for reference.

## Credits

Project briefs, starter types, example knowledge bases and test data are credited to the German University in Cairo, Dr. Yomna Hassan and Dr. Mary Guindy: [Prolog brief](https://github.com/MM6111/restaurant-planning-system/blob/main/docs/prolog-brief.pdf) · [Haskell brief](https://github.com/MM6111/restaurant-planning-system/blob/main/docs/haskell-brief.pdf). The browser runtime is [SWI-Prolog WebAssembly](https://github.com/SWI-Prolog/npm-swipl-wasm) 8.1.4; see the [third-party notices](https://github.com/MM6111/restaurant-planning-system/blob/main/THIRD_PARTY_NOTICES.md).

## About this fork

This is my copy of the team repository, [Adam-Ahmed1/restaurant-planning-system](https://github.com/Adam-Ahmed1/restaurant-planning-system), and it stays in sync with it automatically.

Mohamed Mostafa Hassan · [Portfolio](https://mm6111.github.io) · [LinkedIn](https://www.linkedin.com/in/mm611)
