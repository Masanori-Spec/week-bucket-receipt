# WeekBucketReceipt

[配布ZIPをダウンロード](./WeekBucketReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Offline date-only reporting-week migration planner, with actual calendar membership runs.** Python 3.10+ standard library / recent SQLite date functions · MIT · no network, accounts, package installation or real database.

日本語（配布ZIP内: `README.ja.md`） · Validation and sources（配布ZIP内: `VALIDATION.md`）

## Why

An ISO week belongs to its ISO week-year (%G), not necessarily its Gregorian calendar year (%Y). For example, 2018-01-01 and 2018-12-31 are both labeled 2018-W01 if ordinary %Y is mixed with ISO week number %V. They are 364 days apart. Merely preserving totals or week-number text can hide this collision. Sunday-first %U and Monday-first %W instead use week 00 before the first relevant weekday, and date shifts around weekend/year boundaries can move rows without changing their count.

The planner receives explicit date ranges and synthetic event rows, reporting configurations with old and permitted candidate alternatives, and declared observations. It finds the smallest permitted changed-report layout, compares actual Python and SQLite date/week behavior for relevant configurations, and reports every original row's assigned label, ID-level group membership, exact unit totals, and contiguous **original-date** intervals within the explicitly supplied range. A disjoint label is one with more than one interval in that range.

## Quick start

From the extracted folder, use fresh output paths:

    python -B week_bucket.py plan examples/01-mixed-iso-week-calendar-year-disjoint-bucket.json --out receipt.json --export reviewed
    python -B week_bucket.py check examples/01-mixed-iso-week-calendar-year-disjoint-bucket.json receipt.json
    python -B reviewed/replay.py reviewed/recipe.json

Example 01: old SQLite %G-W%V separates January 1/7, 2018 from December 31, 2018. Candidate %Y-W%V combines them under 2018-W01, producing two disjoint calendar runs and a combined units total. Restoring the permitted ISO year restores the old group identity and dated runs in one reporting configuration. Example 14: even with no event rows, a changed calendar label can violate a declared run contract. Example 28: secondary objective prefers preserving an effective date when two edits restore the row label.

Export includes recipe.json, standalone replay.py, trace.json and observations.json. For every selected SQLite report/fixture, sqlite/<fixture>/<report>.sql contains a self-contained synthetic experiment. It can be executed with a SQLite engine on a new disposable database, then inspected via calendar_result, row_result, group_result and run_result. Do not run against an existing database. Python-selected reports use the standalone recipe; no unsupported alternate-engine guarantee.

## Input contract

A complete small example:

    {
      "version":1,
      "fixtures":{
        "Main":{
          "start":"2018-01-01","end":"2018-12-31",
          "rows":[
            {"id":"start","date":"2018-01-01","units":2},
            {"id":"end","date":"2018-12-31","units":7}
          ]
        }
      },
      "reports":[
        {
          "id":"Weekly",
          "old":{"engine":"sqlite","week":"iso","year":"iso","shift_days":0},
          "choices":[
            {"engine":"sqlite","week":"iso","year":"calendar","shift_days":0},
            {"engine":"sqlite","week":"iso","year":"iso","shift_days":0}
          ]
        }
      ],
      "views":[
        {"id":"labels","fixture":"Main","report":"Weekly","metric":"groups","target":"old"},
        {"id":"runs","fixture":"Main","report":"Weekly","metric":"label_runs","label":"2018-W01","target":"old"}
      ]
    }

- Fixtures 1–6. Each has inclusive start/end valid Gregorian dates in yyyy-mm-dd, source years 1600..2399, length 1..740 days, and 0..120 event rows within that range. Each row id is unique, ASCII letter-led (letters/digits/underscore/hyphen, ≤32 chars). Date may repeat; IDs remain distinct. units is a signed integer -1,000,000..1,000,000; zero and negative values are permitted synthetic quantities. No time-of-day/timezone/financial data.
- Reports 1..48 unique IDs with old and permitted choices (1..5, distinct, index zero candidate). Configuration is engine python or sqlite; week iso (%V, Monday first week with Jan 4), sunday (%U, Sunday-first calendar-week week00 before first Sunday), monday (%W, Monday-first calendar-week week00 before first Monday); year iso (%G) or calendar (%Y), independently specified to expose mixed conventions. shift_days is -7..7 integer calendar days added to the row/calendar date before labeling (effective date may cross input year bounds). Fixture/report IDs must also be case-insensitively distinct within their list for export paths. Engine changes are evaluated only where allowed.
- Output label is four-digit year + "-W" + zero-padded week. Using a mixed year/week rule is allowed so it can be reviewed; no invented week is normalized. weekday of effective date is ISO 1..7. Python uses actual platform strftime with date arithmetic; SQLite uses date modifiers and actual strftime directives. The installed Python platform and SQLite version must support the selected formats.
- Views 1..60 distinct IDs: rows (full ordered assignments), labels (ordered ID/label pairs), groups (sorted label records with row IDs in input order, count and integer units), calendar_runs (chronologically ordered original-date intervals with label/start/end/days), disjoint_labels (sorted labels with multiple runs within range), group_count, row_label or row_effective (additional row field = known event ID), label_members, label_units or label_runs (additional label = YYYY-W00..W53). Absent group yields [] members and null units, not zero: a group with signed units summing to zero remains present. Calendar runs can exist with no data rows; their dates refer to original date domain, after applying the selected shift for labels.
- All runs are inclusive and clipped to the supplied calendar range. This is an actual membership scan, not an assumption of natural 7-day or globally contiguous intervals. Weeks outside the supplied range are not proved. An absent event group does not mean no dates in the calendar preview.
- Target old must restore original values; candidate must guard choice-zero values; soft is reported and counted toward secondary objective. Unlisted observations are not protected. At least one hard view needed. Strict JSON, no unknown/duplicate keys, nonfinite constants, malformed dates or out-of-bound values. Input and receipt 6 MB each, layout evaluation cap 15,000 default. Native precheck covers all distinct fixture/config pairs before enumerating layouts; cap counts report-choice layouts, not days or native queries.

## Proof, outputs and scope

Every distinct declared fixture/config pair is verified with its actual engine and a pure ordinal-based calendar model before exploring full report layouts. Actual SQLite forms include recursive calendar generation, row joins to date labels, group COUNT/SUM and window-based run segmentation. The native trace must agree with the model or no certified result. Candidate counts as one layout. Search examines choices by increasing changed-report count, completes entire first feasible depth, then minimizes declared changed observations relative to candidate and lexicographic index vector in original report order. If cap interrupts a feasible depth it produces hold_cap without selection.

Exit 0 match/repair, 3 hold_infeasible (all allowed choices exhausted) or hold_cap, 2 malformed/unsupported input, native/model mismatch, I/O or invalid receipt. Hold does not create selected reports or an export. The receipt records canonical input SHA-256, runtime versions, old/current/selected configurations and traces, hard targets, native profile/day counts, evaluation and nominal layout counts, edits and score. Check repeats the entire bounded proof and compares canonical receipt. New output paths only; I/O failure may leave partial new directory, so require successful completion and receipt agreement.

## Reproduce

    python -B tests/oracle.py
    python -B tests/matrix.py
    python -B tests/release.py

Verified CPython 3.12.16 on glibc 2.41 and SQLite 3.55.0. Independent oracle uses date.isocalendar, first-weekday walking, per-label positions/run grouping, exhaustive Cartesian choice enumeration, and both actual engines. Dense matrix checks the complete Gregorian 400-year cycle 2000–2399 against the six actual directives in both engines plus independent calculations. Standalone recipe and direct emitted SQL replay are tested.

This is a bounded date-only analysis, not a calendar or time-zone library, financial reporting advice, fiscal/retail/custom week rules, locale/holiday calendars, week parsing, timestamp cutoff, production SQL migration or real-data audit. Actual reporting rules can involve time zones, local cutoffs, irregular fiscal intervals and data quality. Those and unlisted events/observations are outside scope. Verify the actual application and calendar rules separately. No demand or all-platform compatibility claim.
