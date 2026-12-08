# Grounded ablation - results

Registered 2026-09-16 ([`PROTOCOL.md`](PROTOCOL.md), main a779242), amended the
same day before any result was read (Amendment 1: the local Qwen seat
withdrawn; three vendors). Arms ran 2026-09-16 and 2026-09-17. Every raw seat
output, attempt, ledger, Round 1 packet, judge prompt and reply, grounding
resolution, support judgment and log is under [`results/`](results/), redacted
with the sealed placeholder map (client name, addresses, identities, home
paths); the artifacts themselves stay private.

## Headline

**No lift on grounded review, under the pre-registered rule.** Across all
ten decisions, the full panel scored below the union of its own two solo
memos on must-catch rate and above it on decision correctness, while making
fewer false objections. *(Corrected in v1.1.14: this sentence said "about even
on decision correctness", from a strict-rule mean that did not apply the
registered rule; see [Corrections in v1.1.14](#corrections-in-v1114).)*

| Primary endpoint (paired, A_panel − A_2seat) | mean | n |
|---|---|---|
| must_catch_rate | −0.17 (an item counts if either solo surfaced it, as registered); −0.18 from the judge's direct reading of the union memo, as first published | 10 |
| decision_correct, strict rule | +0.33 (published as −0.06 until v1.1.14) | 9 (g01 is a design decision, excluded by protocol) |
| decision_correct, sensitivity rule (split union scores 0.5 if either solo was right) | +0.17 (published as +0.06 until v1.1.14) | 9 |
| false_objections, mean per memo | panel 1.10 vs union 2.60 (the judge's direct count on the union memo) | 10 |

Lift required both primary means to be greater than zero at two decimals and
the panel's mean false objections to be at most the union's. Decision
correctness passes, and false objections pass on the judge's direct counts; must-catch is negative, so the result
is still no lift under the pre-registered rule. The decision-correctness
figure rests on four decisions where the two solos split (g04, g06, g07,
g10) and the strict rule scores the union 0. Which pairs count as a split is
a reading of multi-question verdicts, stated in Corrections item 1; g02 is a
judgement call (+0.39 if it is a split). This is a scoring correction on
n=9, not evidence of a real-world gain. The
false-objection difference is real and in the panel's favour, and matches
the confirmatory study's fewer wrong objections. *(Corrected in v1.1.14: this
paragraph also said "no more correct calls"; against its own two solos the
panel now scores higher on decision correctness, because a union whose solos
split scores 0.)*

## What the grounded setting added

The confirmatory study's seats answered from model knowledge with tools
unused and diverged on 1 of 20 decisions. Here nine decisions gave every
seat a real artifact and one was a brief-only control:

- **Round 1 ran on all ten decisions.** Every panel had disputed claims; every
  Round 1 seat validated on its first attempt except the two capped Codex
  seats, which validated on attempt four (deviation 3); in every ledger the count of
  overturned claims was zero and no verdict input changed direction, so the
  delta-only Round 2 never triggered. Cross-examination produced concessions
  and confidence revisions, not reversals.
- **Grounding is high; support is not.** Mechanical `grounding_rate` (the
  cited `file:line` opens in the artifact) was 0.97 for Claude, 0.96 for Grok
  and 0.92 for Codex (0.83 as first published; g04 corrected in v1.1.14). `support_rate` (a non-author judge reads the opened
  lines and says they support the claim) was 0.81 for Grok, 0.67 for Codex
  and 0.50 for Claude. Seats cite real lines far more often than those lines
  carry the claim. This metric was defined for this study and has one known
  limitation (below).
- **The item the original panel missed stayed missed.** g03's sealed rubric
  carries the one must-catch fact the August panel did not find. No arm found
  it either.

## Solo arms by vendor

`decision_correct` is the mean over the nine decisions with a correct call
(g01 excluded, as the protocol requires); the other columns are over every
decision where the metric applies (ten for must-catch and false objections;
nine for grounding, g10 having no artifact). *(Corrected in v1.1.14: the
decision_correct column was a ten-decision mean that included g01, published
as 0.55 / 0.65 / 0.85; Codex grounding was 0.83.)*

| vendor | decision_correct | must_catch_rate | false_objections | grounding | support |
|---|---|---|---|---|---|
| Claude (headless `claude -p`, claude-opus-5) | 0.56 | 0.63 | 2.10 | 0.97 | 0.50 |
| Codex (gpt-6-astra, reasoning high) | 0.67 | 0.78 | 1.90 | 0.92 | 0.67 |
| Grok (Grok 4.6) | 0.83 | 0.77 | 1.30 | 0.96 | 0.81 |

Diagnostic, not a leaderboard: one operator's archive, ten decisions, rubrics
written by the orchestrator, judges rotating among the same three vendors.
Grok's solo beat the panel on decision correctness in this set (0.83 against
the panel's 0.72 over the same nine decisions); against a single strong solo
the panel's value here was fewer false objections, not more correct calls.

## Per-decision table

The full table (every arm, its judge, decision_correct, must_catch hits,
false objections, grounding, support) is in
[`results/SCORES.md`](results/SCORES.md). Judge JSON with the quoted spans
behind every point is beside each arm's output.

## Deviations and corrections, in order

1. **Qwen withdrawn (Amendment 1).** The local server was shared with another
   workload and could not hold the 35B model; the owner withdrew the seat. No
   Qwen arm ever ran. The judge table was reassigned under one rule: every
   score already taken stays valid and no vendor scores itself. Pair and judge
   counts are disclosed in the amendment.
2. **Validator false rejections.** The seat-output validator required a
   `CLAIM` heading at column one; Codex numbers its headings. Two complete
   Round 0 answers (g05, g06) were rejected three times each and accepted
   retroactively from their first attempt after the pattern was widened.
   Nothing was re-run. Logged in `results/run.log`.
3. **Codex usage cap.** During the g04 and g08 Round 1 runs Codex returned
   zero bytes three times each with a subscription-limit error. The packets
   were frozen with hashes; the seats were resumed the next day and
   validated on attempt 4, one attempt beyond the protocol's three, which is
   a deviation. The peer seat's Round 1 was never relayed to Codex; on g04
   the orchestrator had also left it unread, on g08 the orchestrator had
   already ledgered Grok's Round 1 before the resume (`g08/ledger.md`).
   Recorded in each `transformations.log`.
4. **`support_rate` window.** The first support-judging pass gave the judge
   about six lines around each pointer and was discarded before any number was
   reported; the second pass hands the full cited range plus context. The
   discarded pass is kept under `results/_superseded/`. Even widened, a judge
   reading an excerpt can miss support that lives elsewhere in the file, so
   `support_rate` is a lower bound.
5. **g04 grounding.** That decision's evidence is a capture pack inlined in
   the brief; seats quoting the pack have no `file:line` to open, so g04's
   grounding column reflects only source-file citations. *(Corrected in
   v1.1.14: this said "Codex cited none". Codex cited eleven source lines in
   a shorthand it declared at the top of its memo (`R`, `U`, `C` for three
   files under `apps/web/app/`); the resolver's pattern needs a file
   extension, so it read none of them and scored 0.00. See Corrections.)*
6. **The Claude seat's model.** The headless seat ran the host's default
   `claude -p` model, claude-opus-5, recorded in `results/MODEL-VERSIONS.txt`.
   The orchestrator was a different Claude model and never sat as a seat.

## Limitations

- Ten decisions from one operator's archive; the rubrics were derived by the
  orchestrator from outcomes it had itself adjudicated, mitigated by sealing
  before any run, mechanical pointer verification, and a two-seat review of
  the rubrics before registration. That review's surviving dissent asked for
  an independent semantic audit of every cited passage; that audit was not
  done, and `support_rate` is the study's substitute.
- Codex and Grok had seen eight of these artifacts as seats in August; both
  CLIs are stateless, so what can carry over is the model's disposition, not
  the rubric.
- Judges rotate among the three vendors being judged. No fourth party scored
  anything.
- The union arm's false-objection count is the judge's direct count on the
  union memo for all ten decisions; a direct judgment existed for every one,
  so no undeduplicated sum entered the mean. The two solos' counts summed
  without deduplication average 3.90. *(Corrected in v1.1.14: this bullet
  called 2.60 an upper bound built from undeduplicated sums.)*
- Judges were not blind to the arm. See Corrections in v1.1.14, item 3.

## Corrections in v1.1.14

An external audit of v1.1.13 reported errors in this record. Each item below
was re-checked against the published files in `results/` (and, for item 5,
against the private artifact the seat was given) before anything here was
changed; items the audit raised that could not be reproduced are not
corrected. [`results/SCORES.md`](results/SCORES.md) is kept as the
aggregator printed it, with a note at its top pointing here.

1. **The strict decision-correctness rule was not applied.** The protocol
   scores `A_2seat` 0 when its two solos publish different headline calls.
   The aggregator first applied that rule and then replaced it with the
   judge's direct score of the union memo, and it decided "same headline" by
   comparing the two solos' scores rather than their calls. Here a pair is a
   split when the two memos' `VERDICT INPUT` blocks give a different answer
   to any question (a different verdict label where the memos use labels, a
   different substantive call where they do not). Four decisions are splits:

   | decision | where the two solos' verdict inputs differ | A_2seat as published | A_2seat, strict rule | A_panel |
   |---|---|---|---|---|
   | g04 | Q1: Grok "speaks to the human Claude-Code uploader first"; Codex "Yes in audience language; incompletely in the first action" | 1 | 0 | 1 |
   | g06 | Q3: Claude `build-with-changes`; Codex `redesign` (both solos scored 1) | 1 | 0 | 0.5 |
   | g07 | Q2: Codex `redesign`; Grok `build-with-changes` | 1 | 0 | 0.5 |
   | g10 | Codex `LiteLLM=B ; Assistant=reclaim-GB10 ; hard-cap=none`; Grok `LiteLLM=A ; Assistant=down ; hard-cap=$5` (both solos scored 0.5) | 0.5 | 0 | 1 |

   g03, g05, g08 and g09 give the same answer to every question. The
   strict mean moves from −0.06 to +0.33 (3.0 ÷ 9). The sensitivity rule gives
   a split union 0.5 only if either solo scored 1: that holds for g04, g06
   and g07 but not g10, so the sensitivity mean moves from +0.06 to +0.17.
   The derived note in `SCORES.md` missed g06 and g10 for the same reason
   (equal scores). g02 is a judgement call: on Q1 Claude's solo says
   "survivable *only after* code changes" and Codex's "reject current
   economics; permit only a measured, tightly capped pilot". Read as the same
   call (as here) nothing changes; read as a split, the means are +0.39
   strict and +0.22 sensitivity. Must-catch is negative either way, so the
   headline stays no lift.
2. **Must-catch used the direct judgment of the union memo too.** The
   protocol counts an `A_2seat` item if either solo surfaced it. Computed
   that way from the solo judgments, the paired mean is −0.17 rather than the
   published −0.18 (only g08 differs: 7/8 against 8/8). Both are negative;
   the headline is unchanged.
3. **Judges could tell the arms apart.** The protocol says judges never see
   arm labels. In all ten decisions the `A_2seat` text given to the judge
   began with the line `A_2seat = union of two isolated Round 0 memos, no
   ledger, no Round 1` followed by `Memo 1` / `Memo 2` headings, and every
   `A_panel` text described itself as built from ledger rows and spoke as
   "the panel"; g02's panel text also kept an `A_panel arm` comment (see any
   `judge_A_*_by_*.json.prompt.md`). How much this moved the scores was not
   measured.
4. **The two arms were judged on very different amounts of text.** The
   union memo averaged 16.7 KB and the panel output 6.1 KB (panel ÷ union
   37.3% on average, 33.5%-45.0% per decision). Over the ten decisions the
   judges credited the union memo with 16 must-catch items the panel's
   output did not get, and the panel with 4 the union did not (15 and 4 if
   the union is scored from its solos). Some of the must-catch gap may
   come from what the panel rendering left out rather than from the debate;
   this study cannot separate the two. Bytes measure length, not content.
5. **g04 Codex grounding was 0.75, not 0.00.** The Codex memo declares
   `R`, `U` and `C` as shorthand for three source files and cites them as
   `` `R:72` ``, `` `U:182–184` `` and so on. Re-running the study's own
   resolver with only that shorthand expanded, against the artifact the
   Codex seat was given, all eleven pointers open and six of the eight
   claims are grounded. Codex's mean grounding is 0.92, not 0.83. Support
   for those pointers was never judged, so Codex's `support_rate` (0.67)
   still excludes g04.
6. **Panel grounding was not reported.** The protocol defines
   `grounding_rate` for `A_panel` over the ledger rows that entered the
   verdict. No such number appears in the published results: the `A_panel`
   grounding column in `SCORES.md` is empty for every decision, and no panel
   grounding file was published.
7. **Smaller record errors,** corrected above where they appear: the solo
   `decision_correct` means included g01 (the nine-decision means are 0.56,
   0.67 and 0.83); and the 2.60 false-objection mean for the union is the
   judge's direct count on the union memo in all ten decisions, not an
   undeduplicated upper bound (that sum averages 3.90). Whether the direct
   count equals the protocol's "deduplicated union of both solos' counts" was
   not checked item by item.

## What this changes in the repository

Nothing in `core/`. The README's position, no accuracy lift, now rests on a
grounded study as well as the knowledge-only one, with one sharpened
observation from this study: on these ten real artifacts the panel's
cross-examination ran every time and reversed nothing, and its measurable
contribution was fewer false objections. Under the strict rule it also
scores above the union on decision correctness (v1.1.14), but that comes
from the four decisions where the union's two solos split and score 0, not
from Round 1 changing anything.
