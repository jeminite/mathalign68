# The Imagine Learning guides: not in the repository, and what depends on them

Imagine IM New York's Teacher Course Guides and per-unit Teacher Guides are **gitignored**.
They are Imagine Learning's copyrighted curriculum and are not this project's to redistribute.

The three course guides were tracked until 2026-09-12, when the repository was first pushed to
GitHub and 101 MB of licensed PDF went to a third party's servers with it. They were purged from
history with `git filter-repo`, the GitHub repository was deleted and rebuilt from the clean
history, and they are now ignored alongside the per-unit guides. **Do not re-add them.**

## The edition this project was built against

Verify a restored copy against these before rebuilding anything. A different edition renumbers
lessons, and this project's whole alignment resolves lessons *by title* precisely because
editions renumber.

| file | bytes | sha256 |
|---|---|---|
| `ImagineIM_NY_6__TCG_NA_V2_EN_DIG.pdf` | 45,373,508 | `6feb7c5015d5e43b864681602975f8f6ebedf0ba8525398861a9c2cee6f89ecf` |
| `ImagineIM_NY_7__TCG_NA_V2_EN_DIG.pdf` | 43,823,920 | `019f866396b195767d348b4a6bb07765c236ec945166f544ff2d5caac75db78e` |
| `ImagineIM_NY_8__TCG_NA_V2_EN_DIG.pdf` | 11,587,306 | `e9d3d72e01c27ac8425bc5aec40a201e19e5cc836e2d4d4f2e629696515325fb` |

```bash
shasum -a 256 sources/ImagineIM_NY_?__TCG_NA_V2_EN_DIG.pdf
```

**There is no URL to fetch them from.** `provenance/sources.json` records a URL and a hash for
every NYSED source, and `tools/fetch_sources.py` re-downloads all of them unattended — but it
has no Imagine entry and no flag that could get one. These arrived by hand, and so did the nine
per-unit guides. That is a real gap: if this machine loses them, restoring them means going back
to Imagine Learning or the district, not running a script.

## What reads them, and what that costs a fresh clone

| script | reads | produces |
|---|---|---|
| `tools/extract_standards.py` | all three TCGs | the `courseGuideStatement` field on 110 of 146 standards in `data/standards.json` (comparison only since 2026-11-24; `statement` is NYSED's own wording) |
| `tools/extract_im_ms_lessons.py` | all three TCGs | `data/im_ms_reference.json` — units, sections, 427 lessons, the standard-to-lesson tables |
| `tools/extract_pacing.py` | all three TCGs | `data/im_ms_pacing.json` — days per unit, optional lessons, cross-checked between the three guides |
| `tools/extract_im_ms_lesson_detail.py` | the per-unit guides | `data/im_ms_lessons_detail.json`, also gitignored — it reproduces Student Task Statements verbatim |

**Every one of those outputs is committed**, so a clone builds and deploys the site without a
single PDF. What a clone cannot do is *re-derive* them, which is why `preflight.py` skips those
three regenerability checks with a reason rather than failing.

So the README's old claim — everything but `alignment.json` is reproducible from `sources/` with
no human step — now has one documented exception. The published site is unaffected: no field
that reaches `site/data.json` carries guide wording.

**Corrected 2026-11-24.** This file used to say that `standards.json`'s statements were NYSNGMLS
text that Imagine reprints. For many codes that is not so: the guides print the older Common
Core wording under NY codes (NY-6.G.1, NY-7.SP.3; NY-6.SP.4 still lists box plots, which New
York moved to grade 7), and some fractions are broken in the text layer (NY-7.RP.1). `statement`
is now read from NYSED's own standards document, `sources/nys-next-generation-mathematics-p-12-standards.pdf`
(public, tracked, in `provenance/sources.json`). The guides' wording stays in the file as
`courseGuideStatement`, for comparison, and is not published or displayed.

## What is still tracked, and why that is different

NYSED's released-items PDFs and educator guide **are** tracked. They are public state assessment
material, posted by NYSED, and every one has a public URL and sha256 in `provenance/sources.json`
that `fetch_sources.py` will re-download. NYCPS's alignment CSVs are exports of public Google
Sheets, documented in `sources/nycps/PROVENANCE.md`. Those are a different category from a
commercial publisher's curriculum.

---

## What a clone can check without the guides

The lesson-detail index is gitignored because it reproduces Student Task
Statements verbatim. The consequence went unnoticed for a long time: three of the
checks that make `data/alignment.json` trustworthy — that every cited activity
exists, that its page is the page the index gives it, and that every quote really
appears in that activity — resolved through that file. On any machine but the
author's they skipped, so **a collaborator who cloned the repository got a
preflight that passed without verifying a single one of the published
citations.**

Worse, only ONE skip was printed where three checks left the run. A skip and a
pass are different outcomes, and a check that disappears is worse than either —
the rule this project already had, applied here to itself.

### `data/alignment_citations.json`

Generated by `tools/build_citation_index.py` from the alignment and the guides.
For each of the 473 distinct activities a published citation names: the lesson
title, the activity's page and its section letter. Plus a digest over
`(course, lesson, activity, quote)` for each of the 639 distinct citations.

**It discloses nothing new.** Every field in it is already on the public site, on
the question card of any item that cites it — the site publishes activity name,
page and the quote itself for all 1,153 citations. There is no task statement, no
narrative, no activity body. An activity that no citation names does not appear.

It makes two of the three checks real everywhere:

- *every cited activity is one the citation index certifies*
- *every evidence page matches the citation index*

The third cannot be made portable. Deciding whether a quote is a substring needs
the text it came from, and that text is the licensed part. What stands in its
place is weaker but not nothing:

- *every published quote is one that was verified against the guides*

which compares a digest and so catches the realistic failure — a quote reworded
in `alignment.json` on a machine with no guides, which would silently stop
matching its source.

The index is generated, so where the guides ARE present preflight regenerates it
and fails on any difference. Otherwise it would be an assertion that the
citations were fine, written by the same hand that wrote them.

### What a clone still cannot do

Five checks skip, each named individually in the run:

| skipped | needs |
|---|---|
| `alignment_citations.json` rebuilds | the guides |
| the lesson-detail index passes its own gate | the guides |
| every cited activity exists in the lesson | the guides |
| every evidence quote appears in the activity | the guides |
| every evidence page is the page the index gives | the guides |

Three of those five are now *duplicated* in portable form by the citation index,
so what a clone actually loses is the ability to re-derive the certification —
not the certification itself.
