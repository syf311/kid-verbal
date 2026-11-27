# Task 020: Learning Plan Tags and Kid Plan Filter

**Status:** Done

## Objective

The kid's dashboard lists every learning plan (200+ for one child), and since task_019 a kid only sees "Learning Plan #<id>" titles, so there was no way to find a kind of plan. Plans get tags (e.g. `word-learning`, `cogat-grade4-verbal`, `iready-grade4-verbal`) and the kid's plan list can be filtered by status and tag.

## Decisions (2026-11-27)

| # | Decision |
|---|----------|
| D1 | Free-form tags, several per plan, typed by the parent; existing tags are offered as suggestions. Normalized: lowercase, spaces/underscores → hyphen, characters other than letters/digits/`_`/`-` dropped, duplicates dropped. Max 10 tags, 40 characters each. |
| D2 | Existing plans are not tagged automatically; the parent or muse tags them via the page or API. Plans without tags show under "Untagged". |
| D3 | Kid dashboard plan list: status filter In progress (default) / Completed (completed + reviewed) / All, and tag filter All tags / each tag / Untagged (tag row only when some plan has a tag). Counts follow the other filter. Not remembered between visits. |
| D4 | Tags are shown to the kid as they are (no checks). The tag editor tells the parent not to put a year or contest source in a tag. |

## Data model

`learning_plan.tags` TEXT NOT NULL DEFAULT `'[]'` (JSON list of normalized tags).

## API

- `POST /api/learning-plans` accepts optional `tags` (list of strings).
- `PUT /api/learning-plans/<id>` (parent) accepts `title` and/or `tags`; anything else → 400; bad tags → 400; unknown id → 404. Returns `{id, title, tags}`. `PUT /api/math-bank-tests/<id>` stays title-only.
- `GET /api/learning-plan-tags` (parent): tags in use with counts, most used first.
- Plan GET, dashboard summary and the kid dashboard include `tags` (list).

## UI

- Plan create / manage page: tag editor (Enter or comma adds, × or Backspace removes, click a suggestion to add); on the manage page each change saves at once ("Tags saved").
- Parent Plans tab: tag chips next to plan titles.
- Kid dashboard (also when the parent opens it): filter chips plus tag chips on each plan card.
