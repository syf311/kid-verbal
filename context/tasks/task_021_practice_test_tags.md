# Task 021: Practice Test (CogAT/i-Ready style) Tags and Kid Filter

**Status:** Done

## Objective

Same as learning plan tags (task_020), for the CogAT-style / i-Ready-style practice tests (`qb_test`): the kid dashboard lists ~270 pending practice tests with no way to filter. Practice tests get tags and the kid can filter by them.

## Decisions (2026-11-27)

| # | Decision |
|---|----------|
| D1 | Same tag rules as plans (free-form, normalized, max 10 × 40 chars). Suggestions come from practice test tags and plan tags together. |
| D2 | Existing tests are not tagged automatically (no tags from track/grade); the parent or muse tags them. |
| D3 | Parent edits tags on the parent home Practice tab: per test ("Tags" opens an inline editor, each change saves) and in batch (tick tests or "Select all pending", type a tag, Add tag / Remove tag). No tag box on the Create Practice Test page (API create accepts tags). |
| D4 | Kid filter (tag row: All tags / each tag / Untagged, with counts) on the dashboard Practice Tests section (pending tests only, no status filter) and the Practice History page (combined with its track tabs). |

## Data model

`qb_test.tags` TEXT NOT NULL DEFAULT `'[]'` (JSON list).

## API (parent session or API token)

- `POST /api/qb-tests` accepts optional `tags`.
- `PUT /api/qb-tests/<id>` `{"tags": [...]}` replaces the tags; any other field → 400; unknown id → 404.
- `POST /api/qb-tests/tags` `{"test_ids": [...], "add": [...], "remove": [...]}` — all or nothing: unknown ids → 404 with `missing`, a test going over 10 tags → 400 with `test_ids`.
- `GET /api/qb-test-tags` — practice test tags in use with counts.
- Test GET, history and list APIs include `tags` (list).
