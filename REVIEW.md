# Things a person still needs to look at

Three files carry different jobs. `provenance/` explains **why** things are as
they are. `RESUME.md` says **where the work is up to**. This file lists what a
*person* must decide or check — open questions, not finished findings.

Nothing here blocks the deploy gate. That is the point: `preflight.py` catches
what a machine can catch, and everything below is what it cannot.

**Last reviewed 2026-09-21**, after the alt-text audit. Before that 2026-09-13, after
grade 6's alignment, the analyzer rewiring and the figure audit.

---

## 1. Alt text and figure crops: audited and fixed, 2026-09-21

Nothing open here; kept as a section because both were this file's largest risk
and because what is left over is small and specific.

**Alt text.** All 152 figures (148 since four became text, below) read against their committed crop: 138 sound, 14
failed (9.2%, against 31.7% for the `longDescription`s), every failure read a
second time before it was changed, all 14 corrected through the merge specs.
`provenance/figure_descriptions.md` has the audit, `provenance/figure_audit/`
the verdict per figure.

**Crops.** Reading every crop found what nobody was looking for: **33 of 152
were wrong**, where this file had known of two. 22 carried a line of their own
question sliced off beneath the artwork, and 11 had a ruled border cut off --
one of them, `g8-2026-037`, an answer-choice figure that had lost the letters A
and B. Two causes in `tools/extract_items.py`, both fixed, 39 crops re-cut, the
other 113 byte-identical and not one stem or choice moved.
`provenance/figure_crops.md` has both causes and the corpus diff.
`preflight.py` now fails a crop that slices a line of text.

**Left over, all small:**

- `g7-2023-005`'s crop still has two specks on its top edge: descenders of the
  stem line above, reached by the 8pt padding. `g7-2025-002` has a band of white
  beneath tables B and D. Neither loses or adds content.
- `g7-2024-015`'s crop still shows answer choice A beneath its expression, and
  its alt says so. The same thing was removed from `g7-2023-005` by the fix;
  this one survives because nothing on A's line is prose. Harmless -- the choice
  is published as text as well -- but inconsistent.
- Three figures are typed "Line Graph" and draw points with no line:
  `g6-2023-046`, `g7-2025-033`, and Kaley's half of `g8-2025-048`.
- The new crop check cannot see a ruled border cut off, only sliced text. That
  half is fixed at the cause (`extent_of`) and guarded by nothing.
- **MS343Teaching's decks and packs embed these crops** and keep the old ones
  until they are regenerated there (`make`, then `make freeze`).

## 2. Three figure descriptions still cannot be written

Each needs a value read off a drawing the audit did not resolve. All grade 7,
all `insufficient`:

| item | what is missing |
|---|---|
| `g7-2023-016` | the two box endpoints (Q1 and Q3) for each class |
| `g7-2026-014` | the dot counts above 0, 1, 2, 3, 4 on Team B's plot |
| `g7-2026-027` | the coordinates of Q, R and S — above all, which point sits at x = 1 apple |

The crops are at `assets/G7-2023/q16.png`, `assets/G7-2026/q14.png`,
`assets/G7-2026/q27.png`.

**Two of the three have now been read (2026-09-21), by two readers independently,
and agree.** `g7-2026-014`, Team B: 2, 4, 3, 5, 3 dots above 0 to 4 -- 17 in all.
`g7-2026-027`: P (0, 0), Q (1, 4), R (1.5, 6), S (2, 8); the grid is ruled every
half apple, and **Q is the point at x = 1**. The descriptions themselves are
still to be written. `g7-2023-016` is still unread.

## 3. Published data that is still wrong

- ~~**`g7-2026-026`'s stem.**~~ **Fixed 2026-09-21.** Stretched parentheses, brackets and
  braces are admitted to the decoder, by width, and labelled. 13 items moved. Four of the five
  "regressions" that stopped the first attempt were the page being right and the site being
  wrong -- `g7-2024-037` published a product as a mixed number, `g6-2024-018` two of its four
  choices as different numbers -- and `g8-2024-045` had been publishing a question about two
  ordered pairs with no pairs in it. `provenance/tall_delimiters.md`. Four `visuals` entries
  are now orphans in their specs (`G7-2023/q05`, `G7-2024/q15_1`, `G7-2026/q47`,
  `G8-2025/q15`): those figures became text.
- ~~**Radical overbars publish as repeating-decimal marks**~~ **Fixed 2026-09-21**, in the
  decoder: sixteen radicals and nineteen segment bars, a phantom minus sign in
  `g8-2023-007`, and every repeating decimal's bar sitting over its decimal point.
  `g8-2024-047` was publishing three of its five numbers; also fixed.
  `provenance/radical_markup.md`. One orphan left behind: `merge_g8-2024.json` still has
  a `visuals` entry for `G8-2024/q47.png`, a figure the extractor no longer makes.
- **Two activity names publish with a drawn symbol missing**: `Using` is *Using π*
  (7.3.4), `Does Plus Equal ?` is *Does a² + b² Equal c²?* (8.7.7). Deliberate —
  a citation must quote what the index stores or the gate cannot resolve it. See
  `provenance/lesson_index_glyph_loss.md` for the font-size-aware technique that
  recovers such symbols when a placement turns on one.

## 4. Judgements a teacher should confirm

- **Three contested placements**, where the settlers and a blind re-test disagree
  and both readings are recorded: `g8-2023-043`, `g8-2026-020`, `g8-2026-025`.
  Each carries `contested: true`.
- **Nine placements rest on optional work** — `g8-2024-010` plus eight in grade 6
  (`g6-2023-024`, `g6-2023-044`, `g6-2023-045`, `g6-2025-017`, `g6-2025-021`,
  `g6-2026-019`, `g6-2026-032`, `g6-2026-046`). Each names its non-optional
  runner-up. A class following the pacing table's skips has never met the tested
  form of these questions.
- **58 standards place their items at more than one lesson.** Expected —
  alignment is per item — but it is also what drift looks like. The gate prints
  the list every run.
- **15 entries sit outside every unit the guide tables for their standard.**
  Three are `candidates-only` entries with `unit: null` tripping the report as
  noise; the real set is 12. Deliberate, but these are the first to check if a
  placement is ever questioned.
- **Three cited standards have no counterpart in `standards.json`**:
  `NY-6.SP.7a`, `NY-8.EE.8c`, `NY-8.SP.4`. The last is understood (removed under
  NGMLS, and the guide's table was never regenerated). The other two want a look.

## 5. Two permanent categories, not backlog

- **Nine `candidates-only` items sit on image-only PDF pages.** The released PDFs
  carry pages with no text layer, so `build_pagemap.py` will not place an item
  there and the prose-fidelity rule cannot be satisfied. Closing this means OCR
  plus a human proofread, or relaxing the rule that makes every transcription
  worth trusting. **A decision, not a task.**
- **Two `NY-5.OA.3` items are `no-lesson-found`** (`g6-2025-033`, `g6-2026-042`).
  It is a grade 5 standard, there is no grade 5 curriculum in this repository,
  and the home-grade rule has no grade to search. Both blind readings reached
  this independently. NYCPS also had to leave grade 6 to place it.

## 6. Data with no independent check

- **`data/glyphs.json`** — 441 clusters, 174 labelled by hand, 267 unlabelled, and
  no regenerability check. A *missing* label fails loudly; a *wrong* one decodes
  silently wrong, and prose fidelity cannot catch it because it strips the decoded
  mathematics before comparing. Two near-misses are on record.
- **`data/content.json`** has no regenerability check, unlike `data/items.json`
  where `build_items.py --check` makes a hand patch impossible to hide. Its own
  meta says not to hand-edit it; nothing enforces that.
- **`meta.reviewNotes` is populated for exactly one test of twelve.** Whether that
  means "reviewed, nothing to note" or "not reviewed" is a question only the
  author can answer, and it changes how much the other eleven can be trusted.
- **No placement has ever been checked against whether students who were taught
  that lesson did better on that item.** 385 items carry a judged placement, each
  with a named activity and page, and the blind second pass is good evidence the
  *method* works — grade 8 agreed with itself 55.6% of the time, grade 6 settled 18
  disagreements. But that measures two readings against each other, not either
  against reality. The only real test is next year's performance on the exact
  standard, which is the same once-a-year signal AlgebraTeaching's gaps register
  calls `verified`. Worth looking back at in 2027 planning.
- **Nor has any credit target.** MS343Teaching tells a student they need six more
  credits, off a curve recovered from one year's conversion. Nothing checks a year
  later whether they got them.

## 7. Smaller things a maintainer would trip over

- `README.md` still tells a first-time reader that grades 6 and 8 are "not
  started", and its `data/` layout block documents five of the nine files —
  omitting `content.json` (634 KB, hand-owned) and `glyphs.json` entirely.
- The phase table in `RESUME.md` uses the number 4 for two different phases and
  runs 0, 1a–c, 2, 3, 4, 5, 3a, 3b, 3c, 4. It wants renumbering.
- `g7-2024-015` has `choicesInImage: false` while its crop shows choice A.
- `g7-2025-002`'s `choices` array is stored A, C, B, D — the two-by-two visual
  order, not alphabetical. The `label` fields are right; confirm nothing
  downstream indexes that array positionally.
- Figure `type` labels are not normalised: `Data Table`/`Data Tables`,
  `Box Plot`/`Box Plots`, `Dot Plot`/`Dot Plots`. Nothing keys off `type` today
  except the new answer-choice rule, which matches on a substring.
- `tools/test_engine.js`'s only end-to-end check against a **real** ISA export
  skips unless `MATHALIGN_ISA` is set, so it never runs on the gate.
- **And when it is set, three of its checks fail — today, and for a reason nobody
  has looked at.** `MATHALIGN_ISA=<the grade 6 2026 export> node tools/test_engine.js`
  reports 3 of 125 failed: Unit 6 carries 8 gating credits where 11 is pinned,
  weeks 21–29 carry 13 where 17 is pinned, and `NY-6.G.5` is no longer in
  `placement.unplaced`. All three have the same cause and it is the *good* kind:
  grade 6's judged alignment landed, the judged placement replaced the
  standard-to-lesson table, and `NY-6.G.5`'s item 22 moved to Unit 1 Lesson 17
  *Squares and Cubes*. The fixture-based checkpoint test WAS rewritten for exactly
  this (its comment says so — "it no longer works as a fixture"); the real-ISA
  pins beside it were missed. So these are stale expectations rather than a
  regression, and re-deriving them means confirming the three new numbers by hand
  rather than pasting in what the run prints. **Verified identical before and
  after the September 2026 placement change**, so nothing in that work caused
  them. The reason this sat unnoticed is the bullet above: the gate never runs
  this path.
- **`/analyze/` is live and has never been opened by a human.** It passes 57 render
  checks, two of which are the nearest automated substitute — every class it uses is
  styled, and the print rules cover the checkpoint sheet — but "every class is
  styled" is not "it looks right". Everything reachable from a shell checks out:
  extension 1.0.93 in Chrome Profile 4, that profile signed in as the matching
  account, the native host registered at `~/.claude/chrome/chrome-native-host` and
  executable, the extension ID allow-listed. Restarting Chrome fixed one real thing
  — the process had been up ten days running 1.0.90 with three newer versions
  unloaded on disk. What remains is inside the extension UI: site permission for
  `localhost`, and a claude.ai login in that profile. Check in particular that a
  checkpoint prints one page per unit with the answer key last; a sheet that prints
  badly will not get used.
- **RESOLVED 2026-11-24: `standards.json` says its statements are empty, and 110 of them are not.**
  - **What was done.** The owner asked why Grow343 showed one sentence for all five
    NY-6.G standards. `statement` is now read from NYSED's own standards document for
    all 112 grade 6–8 codes (`statements_from_nysed` in `tools/extract_standards.py`),
    the note is corrected, and preflight section 7b checks the output. The course
    guides' wording turned out to be Common Core wording for many codes, so it is kept
    only as `courseGuideStatement`. The site still publishes cluster descriptions only;
    whether it should show statements, now that they are NYSED's, is open.
  - The finding as first written:
  - **What the note says.** The `meta.note` written by
    `tools/extract_standards.py:561` still reads "`statement` is null throughout …
    Use clusterText".
  - **What is true.** Since `858c144` (2026-09-11), the same extractor
    (lines 541–547) fills `statement` from the Teacher Course Guides for 110 of the
    146 codes and records `statementSource`. The 36 still null are the 34 grade 5
    codes, `NY-6.G.5` and `NY-7.SP.1`.
  - **Everything downstream behaves as if the note were true:**
    - `build/payload.py` publishes `clusterText` but no `statement`.
    - Grow343's `app/models/standard_snapshot.rb` sets `description: nil` for
      grades 6–8, with the comment "MathAlign68 publishes cluster wording, not each
      standard's statement".
    - `RELATIONSHIPS.md` says the same.
  - **Two decisions for a person, not one fix:**
    - **Correct the note.** That changes generated output, so it means re-running
      the extractor with the gitignored guides present and letting `preflight.py`
      confirm.
    - **Decide whether the site and Grow343 should carry statements at all.** The
      wording is taken from Imagine Learning's guide, not from a NYSED document.
      That is a sourcing question, not a typo.
  - **Found 2026-11-22**, building the root CSV export
    (`tools/export_alignment_csv.py`), which does use the statements. That script
    and its CSV are untracked by the owner's choice, so a fresh clone has neither.

## 8. Curriculum findings — not defects, and not backlog

These belong in a teaching document rather than an open-items list. Collecting
them is the next piece of work after the alt-text audit.

- **No required grade 8 Unit 2 activity dilates about the origin**, yet every
  NYSED dilation item does. Those items sit at p = 0.34–0.42.
- **Grade 6 never asks for a part-to-total ratio**; two items ask exactly that.
- **Combining like terms lives only in an optional grade 6 lesson** (U6 L11);
  three items need it.
- **No grade 6 activity asks for a perimeter expression with a variable** —
  including `g6-2023-040`, the hardest item on any of these tests at p = 0.13.
- **The decimal test for irrationality is teacher-facing only** (8.7.17's
  synthesis and summary, never a student task); three grade 8 items are built on
  it.
- **No grade 8 Unit 5 activity compares an equation to a table**, which
  `g8-2025-041` (p = 0.23) needs.
- **Finding the whole from a non-benchmark percent is barely taught** in grade 6.

These were derived from grades 6 and 8. **The equivalent sweep for grade 7 has
never been done** and is cheap now that all three grades are aligned.

## 9. Phases never started

- **National IM 6–8 alignment from the public tables** — `RESUME.md` marks it
  "after 2" and Phase 2 finished long ago. Only two national-edition unit guides
  are on disk, so the corpus for it is fragmentary.
- **The CCLS-era archive (2016–2022)** stays deferred. `fetch_sources.py` already
  encodes the shape of that archive — the URL split at 2023, the one-off 2017
  grade 7 filename, that 2020 does not exist and 2021 has no scoring materials.
  One open fact: **`sources/ccls/` holds 2022 grade 6 and grade 7 but no grade 8**,
  and nothing records whether that test exists upstream or was skipped.
- **2027** needs one number changed in `fetch_sources.py` and three new
  `blueprint.json` entries. Nothing else appears year-hardcoded.

## Two working habits this project paid for

Both were caught by looking at a result and disbelieving it, and both instruments
were wrong in the direction that flattered the conclusion being tested.

- **A blind test of grade 8's settlement fed the first pass a strawman.** It took
  each entry's `evidence[0]`, which is usually the *introduces* citation at a
  different lesson than the primary, and paired it with the primary lesson —
  making the first pass appear to cite activities from the wrong lesson in 12 of
  18 items. Thrown away and re-run.
- **The citation checker reported page offsets of −59.** Every one was the quote
  appearing in the unit's front matter, because the checker took the *first* page
  containing it rather than the nearest.

A third, from the figure audit: **arithmetic alone would have passed three of the
nine `wrong` descriptions**, and every failure in the second wave existed only
because somebody looked at the picture. When a check and a reading disagree,
find out which is wrong before trusting either.

## 10. Grade 5 (added 2026-12-19)

- **Should grade 5 join `site/data.json`?** It is published as `site/data-g5.json` so that MS343Teaching and Grow343, which read `data.json`, see no change. Joining means checking every reader of `meta.grades` and of the curriculum block first.
- **Run preflight once on the Mac**, where the Imagine guides are, to confirm `data/standards.json` still rebuilds from them: it was regenerated without them on 2026-12-19 (RESUME.md, "Grade 5").
- **Pin PyMuPDF.** Extraction needs 1.26.x; 1.27+ drops Type3 glyph outlines and every 2023 test uses them. Nothing enforces this yet.
- **Twenty-three grade 5 figure descriptions** were written from the crops in one pass and not yet re-read by a second reader, unlike grades 6-8's audit. Two descriptions state counts read from the art and consistent with the key but hard to see in it: 2025 item 29 and 2026 item 15.
