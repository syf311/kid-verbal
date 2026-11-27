# Current State

*Last updated: 2026-11-27*

## What's Built and Working

### Vocabulary (Language Arts tab)
- Word management: add manually, paste import (word-definition pairs), auto-fetch definitions
- Word images support
- Flashcard study sessions (parent-created)
- Four test types: definition quiz, reverse quiz, spelling bee, fill-in-blank
- Gamification: points, streaks, levels, badges
- Adaptive difficulty per word
- Word mastery tracking with progress visualization

### Reading Comprehension
- Reading material management: paste text, upload images (OCR), source URLs, PDF content
- Comprehension questions per material
- **AI question generation:** "Generate by AI" button in batch import uses OpenAI to create 10 MCQs from material content/URL, grade-level aware, answers evenly distributed across A/B/C/D
- Article import auto-assigns to currently filtered child
- **Power Words:** Auto-extracted from Science News Explores articles during RSS import. Parent can selectively add to child's vocabulary with source link tracking.
- **Web reading view:** RSS-imported materials with source URL show the original website in a sandboxed proxy iframe (images, formatting preserved). All links disabled, no navigation possible. Questions panel shown by default alongside web content.
- Reading assignments to children
- Child answers with required evidence text ("Why?")
- Unknown word marking (integrates with vocab)
- Parent review of answers (mark correct/incorrect)
- **Attempt tracking:** Materials page shows per-child attempt count, last tried date, and most recent correct ratio (e.g., "Tried 2x — 7/10 (70%)"). Filter buttons: All / New / Needs Review (<80%) / Worth Refreshing (>1 month ago). Only shown when a child filter is active.

### Math
- Math test creation with question PDF + answer PDF
- Answer key parsing: grid OCR (Kangaroo format), manual entry fallback
- Timed tests (stopwatch or countdown)
- Auto-grading against answer key
- Retry wrong questions only
- Score tracking with original vs retry scores
- Auto-save drafts
- **Math Question Bank:** AI-generated or manually added MC questions with concept tags, difficulty (1-5), solution steps, and per-question mastery tracking
- **Math Bank Tests:** Create tests from the question bank with concept/difficulty/mastery filters, auto-graded, solution steps in review
- **Math question pictures & tags** (task_015): optional question picture (text/choices optional then — child picks plain A–E) and solution picture; required origin (`ai_generated`/`human`), optional contest / year / problem #; filter by origin/contest/year on bank page and test builder; tests ordered contest → year → problem #
- **Exam and practice modes** (task_016): parent picks per bank test. Exam = timed (official AMC time via "Full Exam"), results/answers/solutions only after submitting, official AMC 8/10/12 scoring + %. Practice = untimed, each question submitted on its own with immediate answer + solution, first answer counts, ends on the last question. Both resume later (answers saved per question; exam timer pauses on Pause or leaving the page)
- **Practice hides the question source from kids** (task_017): in practice mode the kid sees question pictures without the "YYYY AMC ... Problem N" title line (auto-detected kid copy, original untouched) and no contest/year/number fields; parent review shows a contest + year + #number tag per question
- **Kid view preview + renaming** (task_018): parent "Kid view" switch (`?view=kid`) on the math test page (read-only), review page and question bank shows exactly what the kid sees; `PUT /api/learning-plans/<id>` and `PUT /api/math-bank-tests/<id>` change only the title (parent only)
- **Exam mode hides the question source too** (task_019): kids get title-free pictures and no contest/year/number in exam as well as practice; "Full Exam" fills the neutral title "Full Exam"; kids see exam titles as "Math Exam #<id>" and plan titles as "Learning Plan #<id>"
- **Copy/paste prevention:** Text selection, right-click, and Ctrl+C disabled on test pages to deter cheating

### Writing
- Writing topics management
- Timed writing tests with word count constraints
- Inline text annotations by parent
- Score and feedback
- Send-back-for-revision flow
- Auto-save drafts (client-side localStorage, debounced 3s + periodic 30s)
- **Checkpoint snapshots:** every 5 minutes, a snapshot is saved locally (last 2 kept). Checkpoint bar shows revert buttons with minute mark and word count. Cleared on submit.

### Science (Science Bowl)
- PDF import of Science Bowl format questions
- Question bank with search, inline edit, category filtering
- Flashcard study sessions
- Auto-graded tests (MC + short answer with ACCEPT patterns)
- Per-question mastery tracking with progress page
- Category rollup statistics
- Mastery filters + pagination

### CogAT-style / i-Ready-style Practice (task_014, in progress)
- Shared question bank (not per child) with two separate tracks (`cogat-style`, `iready-style`), grades 4/5/6, sections (9 CogAT-style + vocabulary/reading-comprehension)
- Question types: text choice, figure (inline sanitized SVG in stem/options + optional photo), passage sets (shared passage + sub-questions)
- Parent bank page (`/parent/question-bank`): filters incl. per-child mastery, add/edit modal with SVG preview + image upload, archive/restore, passage editor, JSON export
- Mastery-based test builder (`/parent/qb-tests/new`): new → needs_work → due (7 days) buckets, default 50/30/20 mix, mastered excluded, passage sets picked whole, shortfall reported
- Child test page with immediate per-question feedback (answers recorded server-side, first answer final), review page, practice history
- API token (Settings) for an external assistant: `Authorization: Bearer`, hash stored; `Idempotency-Key` header on creates
- Not in learning plans (v1). Seed import of the 113 existing questions pending source files
- **Tags + kid filter** (task_021): parent tags practice tests one by one or in batch on the parent home Practice tab; kid dashboard Practice Tests and Practice History filter by tag (incl. Untagged); `PUT /api/qb-tests/<id>`, `POST /api/qb-tests/tags` (batch), `GET /api/qb-test-tags`
- Disclaimer on every page: original practice questions, not affiliated with or endorsed by the publishers of CogAT/i-Ready

### Learning Plans
- Bundle activities across subjects into daily plans
- **Tags + kid filter** (task_020): free-form tags per plan (create/manage page, parent Plans tab chips, `PUT /api/learning-plans/<id>` `tags`); kid dashboard filters plans by status (In progress default / Completed / All) and tag (incl. Untagged)
- Supports all activity types: vocab study, vocab test, reading, math test, math bank test, writing test, science study, science test
- Adding reading assignment auto-creates a writing summary assignment (grade-level word limits)
- Adding reading assignment auto-creates power words study session if words are in child's vocab
- Draft → released → completed lifecycle
- Auto-completion detection when all items done
- Parent review tracking per item
- Child view with plan navigation
- Plan badges on dashboard

### Infrastructure
- **Mobile-friendly:** every page renders on phones (phone stylesheet in `base.html`); can be added to the home screen as an app (`/manifest.webmanifest`)
- Account auth (parent + child roles)
- Parent dashboard with tabbed interface (sidebar navigation)
- Child dashboard showing pending work
- Interactive reading sessions via WebSocket (parent-child sync)
- Database backup script
- **Settings page** (`/settings`): OpenAI API key management (stored in DB, masked display) and per-child grade level configuration
- **Site config table** (`site_config`): key-value store for app-wide configuration, reusable across all AI features
- **Child grade levels**: stored on child profile, used by AI for complexity calibration

## Known Issues / Tech Debt

- `app.py` is very large (~5500+ lines) — could benefit from splitting into blueprints
- All CSS is inline in templates — lots of duplication
- No automated tests
- No input validation library — manual validation in each route
- Migrations are try/except ALTER TABLE blocks that accumulate over time
- `database.py` `init_db()` is getting long with migrations
- No error logging framework
- Secret key now uses `SECRET_KEY` env var (falls back to random key per restart)

## Recent Changes (latest commits)

1. **Practice test tags and kid filter** (task_021) — new `qb_test.tags` (JSON list, existing tests untagged). Parent home Practice tab: tag chips, per-test inline tag editor and batch Add/Remove tag on ticked tests (suggestions from practice + plan tags). Kid dashboard Practice Tests and Practice History get a tag filter with counts and tag chips. API (parent or token): `POST /api/qb-tests` accepts `tags`, `PUT /api/qb-tests/<id>` `{tags}`, `POST /api/qb-tests/tags` batch add/remove (all or nothing), `GET /api/qb-test-tags`.
1. **Learning plan tags and kid plan filter** (task_020) — new `learning_plan.tags` (JSON list, existing plans untagged); parent adds/removes tags on the plan create/manage page with suggestions from `GET /api/learning-plan-tags`; `POST`/`PUT /api/learning-plans` accept `tags` (normalized lowercase-hyphen, max 10 × 40 chars). Kid dashboard plan list gets status (In progress / Completed / All) and tag (each tag / Untagged) filters with counts, and tag chips on cards.
1. **Kids see neutral learning plan titles** (task_019) — plan titles can name a contest ("AMC 8 Test Plan"), so a child sees "Learning Plan #<plan id>" on the dashboard, plan page and plan API; stored titles and parent pages unchanged.
1. **Kids see neutral exam titles** (task_019) — exam titles name the contest and year, so a child (and the parent's Kid view) sees "Math Exam #<test id>" on the test page, browser tab, review page, learning plan and test list/summary APIs; stored titles and parent pages unchanged.
1. **Exam mode also hides where a question comes from** (task_019) — `_math_kid_view` no longer checks the mode: in exam and practice a child gets the title-free picture and no contest/year/problem number/source/origin (test page + review); parents unchanged. Builder "Full Exam" now fills the title "Full Exam" instead of "<contest> <year>".
1. **Kid view preview for parents and title renaming** (task_018) — "Kid view" switch (`templates/_kid_view_toggle.html`, `?view=kid`, parents only) on the math test page, review page and question bank: shows what the kid sees (practice: title-free pictures, no contest/year/number, no source tags; exam: originals); read-only on the test page (no answers saved, no timer, no submit). New parent-only `PUT /api/learning-plans/<id>` and `PUT /api/math-bank-tests/<id>` with body `{"title"}` — only the title changes, other fields rejected. Batch rename of practice plans/tests pending the old → new title table.
1. **Practice mode hides where a question comes from** (task_017) — new `math_images.py` detects the blue "YYYY AMC ... Problem N" title + underline at the top of a screenshot (66 px on all 1708 such production pictures; the 500 typeset pictures have none) and saves a cropped kid copy on first use (`math_question.kid_image_path`, `kid_image_checked`). For a child in a practice test the test API and review page use the kid copy and drop contest/year/problem number/source/origin; parents and exam mode see originals as before. Review page shows parents a contest + year + #number tag per question. Kid copy reset when the picture is replaced, deleted with the question.
1. **Math bank tests: exam mode and practice mode, with resume** (task_016) — new `math_bank_test.mode` (`exam`|`practice`; pending tests backfilled timed → exam, untimed → practice) and `elapsed_seconds`; new `math_bank_test_answer` table (saved per question); submission gains `points`/`max_points`/`blank_count` (AMC 10/12: 6 / 1.5 blank / 0, AMC 8: 1). New `POST /api/math-bank-tests/<id>/answer` and `/progress`; test GET no longer sends correct answers/solutions before they may be shown; resubmitting a completed test is rejected. Builder + learning-plan picker choose the mode; builder "Full Exam" button. Exam page: Pause/Resume, time saved every 15 s and on leaving, blanks allowed, auto-submit at 0; practice page: per-question Submit with feedback, auto-finish. Parent Math tab / child plan view show mode, progress and Continue; review shows points and blanks. Phone: timer + pause in a sticky bar under the app bar.
1. **Native-style phone UI** (task_016) — sticky app top bar on phones (‹ Back from the page's own back link, title on scroll, account menu with Home/Logout), 44px tap targets with press feedback, no double-tap zoom delay. Desktop unchanged.
1. **Mobile phone rendering** (task_016) — phone-only stylesheet in `base.html` (`max-width: 640px`, loaded after page CSS so desktop is unchanged): edge-to-edge layout with safe-area insets, 16px inputs (no iOS focus zoom), side-panel toggles in page flow, sticky timers, scrollable tables. "Open PDF full screen" button above PDF iframes on phones. Add-to-Home-Screen support: `/manifest.webmanifest`, icons in `static/`. Per-page fixes: parent dashboard tabs scroll, Words / Materials / Settings rows wrap, live session panels fit, math/science tests scroll with the page. Verified desktop pixel-identical before/after.
1. **Math question pictures and origin/contest tags** (task_015) — upload a question picture (choices may be in the picture; child then picks A–E) and a solution picture in the Add form / Edit modal; new `math_question` columns `origin` (required, existing rows backfilled `ai_generated`), `contest`, `contest_year`, `problem_number`, `solution_image_path`; add/update accept multipart (`payload` JSON + files); Origin/Contest/Year filters on bank page and test builder; picture + tag shown in bank, builder and learning-plan Math Practice picker (tags hidden from kids); solution picture on review page; tests list questions in contest/year/problem order; AI Verify skips picture questions; picture files deleted with the question.
1. **Test builder ignores `?child_id=`** (task_014) — always opens with the first child (pick others in the dropdown); dashboard link no longer passes it. Builder shows an error instead of hanging on "Loading..." if the list request fails.
1. **Faster test builder** (task_014) — rich text is sanitized on write plus a one-time `sanitize_stored` migration, so reads no longer re-parse HTML (~25x less server time); list API `fields=lite` (no options/explanation/passage bodies) used by the builder; large question-bank JSON gzipped; builder loads once instead of twice; attempt history fetched without a large IN-list (old SQLite 999-variable limit).
1. **Hand-picked practice tests with 5 mastery levels and answer history** (task_014) — test builder filters by child/track/grade/section/source/search plus multi-select mastery (New / Needs improvement / Due / Good / Mastered, with counts) and you tick questions (select all shown / random N). Auto assembly removed (API requires `question_ids`). New `qb_question_attempt` history (backfilled from submitted tests); progress gains streak + level with math/science rules; bank + builder show right/wrong dots, totals and last-done date.
1. **Question bank API additions** (task_014, requirements §9.1/9.2) — `GET /api/question-bank/questions` alias for the list, `GET /api/qb-tests` lists tests (filters child_id/track/status), passages list paginated with `page`/`per_page` (plain array kept when omitted). Bank + test builder section dropdowns now include sections found in the DB (e.g. `phonics-word-analysis`).
1. **Question source: AI generated vs human** (task_014) — new required `qb_question.source` (`ai_generated`|`human`); existing rows backfilled `ai_generated`; bank badge + filter + editor field; test builder can build from one source only; `source` filter on list/pool/test-create APIs; hidden from kids.
1. **Fix stacked/overlapping figures in `stem_svg`** (task_014) — `stem_svg` holding several SVGs now lays them out in a row (64px test / 44px bank; single figure 200px / 140px) instead of each taking full width and spilling over the next card.
1. **Smaller practice figures** (task_014) — figure SVGs capped regardless of their own width attr: test page 64px per figure in a row / 200px for a single figure; bank 44px / 140px; photos max 240px tall.
1. **Fix figure questions showing raw SVG code** (task_014) — stem, option text, explanation and passage body are now allow-list sanitized HTML (inline SVG + basic formatting) on write and on read, rendered as HTML; seeded rows with SVG in `stem`/option text display as figures. Plain-string options tolerated.
1. **Fix local login 500** — `start.sh` now uses Python 3.14; the Command Line Tools Python 3.9 (LibreSSL) lacks `hashlib.scrypt` and crashed verifying scrypt password hashes.
1. **CogAT-style / i-Ready-style question bank & tests** (task_014, phases 1–3) — new `qb_*` tables, `qb_engine.py` (validation, SVG sanitizing, mastery, assembly), token-auth API under `/api/question-bank/...` and `/api/qb-tests/...`, parent bank + test builder pages, child test/review/history pages, dashboard + settings integration. Seed import pending.
1. **Age-based RSS feeds** (task_013) — 13 curated RSS feeds (up from 4) with age_min/age_max filtering per child. Lang (age 10) sees 5 age-appropriate feeds, Qian (age 14) sees 9 feeds covering science, technology, engineering, health, business. Per-child "Imported" badge so same article can be imported for both kids with grade-appropriate AI questions. Dynamic source filter dropdown.
1. **Fix verify status parsing** — Parse `Status: CORRECT|WRONG` line explicitly instead of searching for "WRONG" anywhere in AI response text, reducing false positives
1. **Real progress bar & single fix UX** (task_012) — Verify sends questions in batches of 5 with real progress bar (%). Single Fix from verify results removes question from flagged list after save. New verify-batch and unverified-ids endpoints.
1. **Verified tracking & progress bar** (task_012) — Questions marked verified after AI confirms correct or after edit/bulk fix. Verify skips already-verified questions. Bulk fix stays on results panel, removes fixed items. Verified badge on question cards, unverified count on button.
1. **Bulk fix for verified answers** (task_012) — Select multiple flagged questions with checkboxes, Select All toggle, "Bulk Fix Selected" applies AI-suggested answers in one click. Skips items with no valid suggestion.
1. **Fix verify false positives** — Skip flagging questions where AI suggests the same answer that's already selected
1. **Math question edit modal and batch verify** (task_012) — Full edit modal replacing prompt dialog (question text, choices A-E, correct answer radio, solution steps, concepts, difficulty). Batch verify button sends questions to OpenAI to flag answer inconsistencies with Fix buttons.
2. **Prevent copy/paste on math tests** (task_011) — Disable text selection, right-click, and Ctrl+C on math bank test page to deter cheating
2. **Math practice in learning plans** (task_010) — "+ Math Practice" button in learning plan management with concept/difficulty/mastery filters, plan completion detection
3. **Math bank tests with auto-grading and progress tracking** (task_009) — Create tests from math question bank, child takes MC test with timer, auto-graded with solution steps in review, per-question mastery tracking, dashboard integration with Bank badge
2. **Math question bank with AI generation** (task_008) — New math_question/math_question_progress tables, question bank page with search/filters (concept, difficulty 1-5, mastery), manual add, AI generate via OpenAI, copy prompt/paste response for ChatGPT, duplicate detection, difficulty control (mixed or focused)
2. **Auto-create writing assignment for reading** (task_007) — Adding a reading assignment to a learning plan auto-creates a writing test prompting the child to summarize and share their point of view, with grade-level word limits and toast notification
2. **Fix AI question answer distribution** (bug_002) — Expanded few-shot example and strengthened prompt to distribute correct answers evenly across A/B/C/D
2. **Power Words extraction from articles** (task_006) — Extract Power Words from Science News Explores articles during RSS import, store on material, parent can selectively add to child's vocab, source link shown in word bank, auto-creates study session in learning plans
2. **Reading picker filters in learning plan** (task_005) — Reading assignment picker in manage/create plan replaced with scrollable card list showing attempt badges, scores, last tried date, and filter buttons (All / New / Needs Review / Worth Refreshing)
2. **Fix vocab test detail back link** (bug_001) — Back link on vocab test review now navigates to learning plan page when accessed from a plan, falls back to dashboard otherwise
2. **Reading material attempt tracking** (task_004) — per-child attempt count, last tried date, correct ratio on materials page with filter buttons (New / Needs Review / Worth Refreshing)
2. **Writing auto-save with checkpoints** (task_003) — client-side auto-save (debounced + periodic), 5-minute checkpoint snapshots (last 2), revert UI, beforeunload warning, cleared on submit
2. **Web reading view for RSS materials** (task_002) — server-side proxy serves sanitized website content in sandboxed iframe, all links disabled, questions panel open by default
3. **AI question generation for reading materials** (task_001) — OpenAI integration, settings page, child grade levels, article import child assignment fix
4. Auto-save drafts for math/writing tests
3. Mastery filters with pagination for science questions
4. PDF content support for reading assignments
5. Parent review tracking + required explanations for reading/math tests
6. Search and inline edit for science question bank
7. Writing test send-back-for-revision
8. Science question mastery tracking with progress page
