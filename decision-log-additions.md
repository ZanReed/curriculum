# Decision log — additions and amendments from the platform alignment exchange

Source: *Platform ↔ Builder alignment* (2026-08-26), *Builder → Platform reply*
(2026-08-26), *Platform → Builder answers* (2026-08-26), *Builder confirmation*
(2026-08-26).

Four new entries, two amendments. Written in the log's existing form — the decision,
the reasoning, and what it cost — and to the log's existing standard: a future
conversation that proposes violating one of these without naming it is drifting.

Append D18–D21 to `decision-log.md`; apply the amendments in place.

---

## New entries

**D18. Activity identity is a declared `key:`, not the file path. A split mints two
new keys and retires the original.**
Every activity file carries `key: act.<domain>.<kebab-name>`, minted once, never
changed, never reused after deletion. The platform matches on it; the path becomes
browsing decoration.
*Why:* the path *was* the database identity — moving, renaming, or splitting a file
orphaned the old row and created a new one, losing published history. D1 says
activities are disposable and get split and rewritten, so under path-identity every
operation our model calls normal was destructive. The key is the field that makes
folder layout free to change.
*Split convention:* neither child is the parent, so neither inherits. The alternative
requires an unappealable decision about which half keeps the published history.
*Cost, priced late and worth restating:* **a student's link is built from the database
id, so retiring a key invalidates every existing link to the original activity** —
for students, and for anything a teacher has handed out. Free at zero submissions.
Not free later. **Split before distribution, not after.** The no-reuse commitment is
enforced by an importer warning rather than discipline, because the uniqueness
constraint deliberately excludes soft-deleted rows: a reused key does not collide, it
silently mints a fresh-looking activity.

**D19. The platform's coverage manifest is the coverage artifact of record — a
knowing exception to D3.**
Coverage is read from the platform's committed `skill-coverage-manifest.md` /
`skill-coverage.json`. Our independent count is deleted, not kept as a cross-check.
*Why:* both sides were about to compute coverage from different inputs, which is D3's
failure mode in a fourth guise (after `authored[]`, two prompts describing one
platform, and the hand-typed format prompt). The platform's is better positioned: it
reports **what actually imported**, ours reported what we believed we authored. A file
that failed to import is not covered, and the manifest saying so is the manifest
telling the truth.
*Why this does not reopen D3:* D3 forbids a **hand-maintained** duplicate of derivable
state. The manifest is machine-generated from the importer's own walk on every run. The
rule it is an exception to is the narrow one — derived state is not *stored* — and the
exception is logged rather than smuggled.
*Cost, accepted:* it is **author-refreshed, never CI-gated.** Our `.md` files live
outside the platform repository, so CI cannot regenerate it and no drift check against
it could pass. It is as fresh as the last import run and no fresher. Mitigation: both
files carry a run timestamp and file count, and we refuse to quote coverage when the
manifest timestamp predates the newest `.md` mtime.
*Do not:* rebuild a parallel count "as a sanity check." That is the drift, not the
defence against it.

**D20. Item-level skill targeting lives in reserved `x_` meta keys in the activity
file. The `.md` is the authored source, not a render target.**
`x_review_skills:` and `x_dol_skills:` carry the skill ids each component targets. Any
key beginning `x_` is skipped by the importer with no warning; the platform stores
nothing, reads nothing, validates nothing.
*Why:* the platform will not hold block- or item-grain skill ids (an id it stores and
never reads is its most expensive defect class, and we agree). But validator rules 6
and 7 — the DoL's second item and at least one review item reaching two or more rows
back — need exactly that data, and both are ours. Without a home in the file it lives
in a parallel document keyed against an artifact D1 calls disposable. The reserved
namespace keeps one source of truth per activity for the price of a prefix check.
*Keyed on skills, not position:* an earlier draft used positional indices (`1=`, `2=`).
Position is not stable across rewrites — inserting one review item silently reassigns
every mapping after it, and nothing validates the namespace to catch it. Rule 7 is
existential, so a set suffices; rule 6 is well-defined on an ordered pair because §8
fixes the DoL at exactly two items.
*Cost:* the namespace is unvalidated **by design**, so a typo (`x_reivew_skills`)
silently disables rules 6 and 7 for that file. The importer's per-run receipt line
naming ignored `x_` keys and their file counts is the only sensor on this; it is not
optional.

**D21. Misconception prefixes subdivide by error kind — ratified.**
`mis.rate.*` for unit-rate and proportionality *computation* errors, `mis.proportional.*`
for *conceptual* errors about proportional relationships and their graphs. Two prefixes
within one chain, mirroring `roc` / `deriv` in the calculus arc.
*Why:* proposed on symmetry, ratified on evidence — the platform reports the distinct
prefixes measurably help its near-duplicate detector avoid false pairs across the 13
live bindings. Moved from "proposed, awaiting ratification" to ratified.
*Cost:* an authoring judgment call per id about which side of the computation /
conception line an error falls on. Where it is genuinely ambiguous, prefer
`mis.<domain>.*` matching the skill's own domain.

---

## Amendments to existing entries

**D8 — amendment (2026-08-26). Auto-scores are server-computed, not client-computed.**
The original entry recorded the platform team's ground truth as "auto-scores are
client-computed and advisory." The first clause is **false** and was verified false
against code: the grading engine runs inside a server function and has no client
caller.
*What survives, and it is the load-bearing half:* only **teacher-entered grades are
server-authoritative**. Auto-scores are server-computed but are not the official grade.
*What this does not do:* it does not reopen D8. The decision was the two-axis split
(`scoring × captures_response` plus `score_shape` and authoritativeness), and the
distinction the split exists to preserve — advisory versus authoritative — is untouched.
Only the *where it computes* clause was wrong.
*Why the correction matters more than a typo:* `curriculum-architecture.md` is
explicitly a reference for the codebase. A session told to align code to the original
sentence would have moved grading client-side and reopened the answer-leak surface the
sanitize-and-strip design exists to close.

**D6 — amendment (2026-08-26). `approved` is the predicate; the platform's `published`
is the mechanism.**
D6 gates approval on two conditions: a human end-to-end read, and no dependency on any
`proposed` capability. Publishing is a human act performed in the platform app, so it
covers the first and **cannot** cover the second — the platform has no
capability-dependency concept and will not grow one.
*The rule:* we gate the act of publishing on our pre-publish dependency check, so
nothing reaches `published` with an open blocker. Given that, the two are equivalent in
practice and the platform's **covered (published)** count is correct by construction,
with no capability knowledge on its side and no coordination beyond us holding that
line.
*Why it needed stating:* left as a bare equivalence, an activity a human published
while it still depended on `seeded_data` or `nway_correspondence` would have counted as
covered — which is the exact failure D6 was written for, after the four-way
correspondence activity was marked approved while needing an unshipped capability.

---

## Not a decision, but it belongs somewhere: validator ownership

The §11 rule table in `curriculum-architecture.md` reads as one rule set. It is two,
across two systems, and the ownership column is now settled. Two changes from what that
document currently says:

- **Rule 9** (nothing a review item retrieves appears on the activity's reference
  panel) is **ours**, not the platform's deferred item. A rule owned by a party that has
  deferred it is a rule nobody runs, and the scope is narrower than it was priced: with
  `x_review_skills` in the file it is a lookup, not semantic overlap detection.
- **Rule 2** (exactly one primary skill) becomes machine-checked by the platform via
  `skill:`, required under `--strict`.

Both belong in the architecture document's table, not only here.

---

## Added 2026-08-26 (second exchange — multi-part skills)

**D22. The activity is the unit of scheduling; the skill is the unit of curriculum.
A skill may be delivered across two or more activities.**
`skill:` takes exactly one id per activity, and several activities may name the same
id. Parts are ordered by path order within the chain folder; nothing else declares
their sequence.
*Why:* the 20–25 minute cap (§10) exists so a teacher can slot an activity into the
period they actually have — it is a scheduling constraint, not a claim about how much
curriculum fits in one sitting. Forcing one skill per activity would either inflate
activities past the cap or fragment the graph into nodes that exist only to absorb
overflow. §6's part-2+ rule (a 60-second retrieval of the previous part, recovered
minutes to independent practice) already anticipated this shape; it had simply never
been stated as the normal case.
*The consequence that has to be written down:* **a chain whose skill count is well
below its activity count is expected.** A burndown reading activities-per-skill > 1 as
a smell will be wrong about most of the catalogue. The first session to notice 3 skills
across 4 activities in `chain.rate.proportional` proposed minting an integration node
to explain it; that conversation should not have to happen twice.
*What this does not weaken:* §2's "exactly one primary skill per activity" survives and
is reinforced — it is the rule that makes parts legible at all.
*Guardrail, so "part 2" does not become a dodge for an over-stuffed activity:* parts of
one skill **share a DoL target**. If part 2's DoL assesses something part 1's DoL could
not, it is a second skill, not a second part. Mechanically checkable, because §8 fixes
the DoL at exactly two items: the first `x_dol_skills` entry must be the same id across
both parts.
*Cost:* coverage stops being a boolean. A skill is covered only when every declared
part is published — see D23.

**D23. Planned part count is declared once, in `skill-registry.txt`. Coverage is
partial until every part is published.**
A bare id is a one-part skill; `id = n` declares a skill delivered in n parts.
Coverage reads: uncovered / partial (m of n) / covered, with the D6 publish gate
composing on top — a skill is **covered (published)** only when all n parts are
published.
*Amended before shipping (2026-08-26):* only activities marked `chain_role: part`
(the default) count against the declared count. A consolidation activity names a skill
as primary but does not teach it and is **not** one of its parts — see D24. Counting it
would make coverage read partial for a skill that is fully taught, which is the
opposite of the error this field exists to prevent.
*Why declared rather than derived:* only the author knows whether part 2 is coming.
Counting activities gives how many parts *exist*, not how many are *planned*, and the
gap between those two numbers is the entire reason the field exists. This sits inside
D3's stated exception — estimates are facts about intent, not derivable state.
*Why on the skill and not the activity:* `parts: 2` in each activity's meta fence
declares the same fact twice and the copies can disagree. D3's intent exception covers
declaring a non-derivable fact; it does not license declaring it in N places. The part
count is a property of the skill, so it lives with the skill.
*Cost:* one declaration per multi-part skill, and a new drift surface — a stale `= n`
after a part is added or cut. Mitigated by an importer warning when the activity count
naming a skill exceeds its declared part count.

**D24. Consolidation is a distinct chain role, not a part of a skill.**
Every activity in a chain is a **part** (teaches or continues teaching one skill) or a
**consolidation** (teaches no new skill; interleaves across the chain; sits after the
schema exists). A `chain_role: part | consolidation` meta key carries the distinction;
absent means `part`, so nothing already authored needs editing.
A consolidation still names exactly one primary skill — the chain's terminal skill — so
§2 is untouched. It simply is not one of that skill's parts.
*Why:* the two shapes are structurally different (a part continues teaching, faded
harder; a consolidation teaches nothing new and interleaves per §14) but look identical
to the platform, which sees only "a second activity naming skill X." Coverage is
computed on top of that distinction, so it has to be visible. Without the marker,
`rate.proportional-graph` reads **partial (1 of 2)** while being fully taught by
activity 03 — under-claiming completed work, which is worse than the over-claiming D23
was written to fix.
*Why a real key rather than the `x_` namespace (D20):* the coverage manifest depends on
it, and the platform cannot read `x_`.
*Scoping consequence — three checks are about parts only:* the
activity-count-exceeds-declared-parts warning (D23), the shared-DoL-target guardrail
(D22), and the part-adjacency warning. Each false-fires on a consolidation, which by
design sits at the chain's end and may be several activities from the part that taught
its primary skill.
*Open, and deliberately not decided here:* whether consolidation is a **chain-terminal
pattern** (every chain ends with one — in which case it belongs in the principles and
the chain projection should budget for it) or was an **opportunistic use of a spare
slot** in `chain.rate.proportional`. The builder's own account records that the
four-activity projection came first and the consolidation was fitted to it, so n = 1.
Rule this before chain 2 is authored, or a drafting model will infer the pattern from
a single instance.

---

## Amendments added 2026-08-26 (third exchange)

**§6 amendment — "Part" in the review paragraph means CHAIN POSITION and is renamed.**
The paragraph said *"Chain position governs the slice"* and then used "Part 1 / Part 2+"
to name it, one paragraph away from D22–D24's "part" meaning a piece of one skill. Three
uses of one word, two meanings, all load-bearing. §6's prose is the cheapest of the three
to change (a text edit, versus a parser and four live files), and it is the ambiguous
one. It now reads **chain position 1 / chain position 2+**; the word "part" no longer
appears in §6. `chain_role: part` and the registry's `= n` keep their meaning.

**Validator rule 7 is two clauses, and the split must be recorded or the mechanism looks
dropped.**
- **7a.** At **chain position 1**, at least one *review* item reaches two or more rows
  back.
- **7b.** At **every position**, the DoL's second item reaches two or more rows back
  (§8, uniform — already validator rule 6).

*Why the scope was missing:* §11 listed the unscoped version, and a validator
implementing it literally would fail three-quarters of a correct chain — chain positions
2+ get a 60-second retrieval of the previous position only, which is one row back by
definition. Found by the platform side reading the corpus rather than filing a violation.

*Why the second clause matters:* scoping 7a to position 1 alone reads as though spaced
retrieval is switched off for the rest of the chain, which would be a real pedagogical
loss — §6 calls retrieving only the previous skill *"yesterday's lesson repeated, not
spaced retrieval."* It is not switched off. It **moves component**: the DoL carries it at
every position. All four activities in `chain.rate.proportional` satisfy 7b. Rules 6 and
7 were sitting in §11 as unrelated entries when they are one mechanism split across two
components; annotate them as such.

**D24 amendment — `.docs/`, not `_docs/`.**
Reference documents live in `.docs/`. The importer's file walk collects `.md` files and
separately skips dot-directories; **a leading underscore is not special to it.** A
`_docs/` holding `.md` reference files would have been imported — the reference documents
landing as student-reachable worksheets, which is the exact failure the platform rejected
a chain-descriptor file over. The dot directory is a guarantee rather than a convention.

---

## Added 2026-08-26 (fourth exchange — graph reconciliation)

**D25. Authoring rules live in three regions with one owner each. Nothing appears twice,
and a check enforces it.**

| Region | Holds | Owner |
|---|---|---|
| `authoring_principles` prose | reasoning — why review comes first, why faded is mandatory, what a hook is for | curriculum |
| `activity_defaults` (JSON) | every fact a validator reads — budgets, edge distances, hook minimum, status values, contract shape | curriculum |
| the platform's generated format doc | fence syntax, meta keys, what `--strict` refuses | platform |

The prose **cites keys, never values**. The resolving question for any rule is: *does a
validator read this?*

*Why:* the two hand-maintained rule sets were D7's failure mode wearing new clothes, and
they had already diverged five ways — `final_position` existed only in JSON, D16's
broadening only in prose, the hook minimum said `projected` in one and `approved` in the
other, `grading_model` carried a false claim, and `status_values.approved` omitted D6's
capability gate. The third region is named explicitly because a two-region partition
invites someone to "complete" it by copying format rules into `activity_defaults`.

*Why not the original proposal:* the first version had prose authoritative and
`activity_defaults` generated from it. Generating structured constraints out of prose is
not tractable. Partition, do not project.

*Enforcement, and it is not optional.* A partition nobody checks is two copies within
weeks — the same decay as D7, just slower. `partition-check.py` fails the build when the
prose restates a value `activity_defaults` declares. It runs on one file, since both
halves live in the thread JSON.

*Two findings from building it, both worth keeping:*
1. **A bare-digit grep false-positives at ~60%** — on section refs (`§8`), worked examples
   (`f(3)`, `(2,1)`), and chain position labels (`Part 2`). It must suppress those and
   anchor on the unit or operator (`ceil(`, `60-second`, `20–25 minute`) rather than the
   digit. A check that cries wolf gets switched off — the same lesson as the `\$6.00`
   false-positive that killed the delimiter-scanning version of the math-blank detector.
2. **Word-spelled thresholds are invisible to any such check.** "One hook per two
   activities" and "at least one item reaches two or more rows back" are genuine
   duplications no regex catches without unacceptable false positives on ordinary prose
   ("exactly one primary skill", "two ideas in one activity"). The fix is upstream, not a
   smarter matcher: **thresholds are written as digits.** That makes the check sufficient
   rather than merely necessary. Spelled-out numbers next to a unit are listed as advisory
   and never failed on.

*Current state:* 6 hard violations in the prose at v0.11.0, all genuine — `20–25 minutes`
twice, the phase budget, `ceil(activities / 2)`, and `60-second`. Note that
`ceil(activities / 2)` in prose **already disagreed** with `ceil(approved_activities / 2)`
in JSON before the patch. The drift was live, not hypothetical.

**D26. `supporting_skills:` names only skills that are NOT ancestors of the primary
skill.**
Ancestors are already stated by the graph's prereq edges; restating one per-activity is a
hand-maintained duplicate that drifts when an edge changes (D3). Anything non-ancestral is
information the graph cannot express — which is the same gap `planting_for` fills on the
review side (D16). The field goes from mostly-redundant to all-signal.
*Consequence:* the field is empty across all four activities in `chain.rate.proportional`
and has been stripped. Coverage was unchanged by the strip, because every value removed was
an ancestor already covered as the primary skill of its own activity — evidence the field
was carrying no weight.
*Cost, accepted:* the `.md` is less self-describing. A drafting model has the graph
injected (D7) and a human debugging the catalogue has it open already, so the reader who
loses out does not currently exist.
*Corollary — external prereqs.* They are graph roots, so they are usually ancestors and
therefore usually excluded. **Not always, relative to a given primary:**
`ext.geom.coordinate-plane` is a prereq of `rate.proportional-graph` and not of
`rate.unit-rate`, so a unit-rate activity that plots something should name it. The
platform's `--external-prereqs` build is deferred with that as the trigger.
*Coverage semantics this settled:* a skill named only as a supporting skill and taught by
nothing is **uncovered**, not `partial (0/1)`. Coverage is about what teaches a skill;
leaning on one is not teaching it. The manifest distinguishes "leaned on, taught by
nothing" from untouched, because the first is the more actionable gap.

**D27. `capabilities[].grading.authoritative` is derived, not stored. And D8's
`captures_response` axis is confirmed load-bearing by a single record.**
Across all 22 capabilities, `authoritative` is a **total function** of `scoring` — auto →
advisory (13), none → none (7), rubric → teacher (2), no exceptions — and always will be,
because D8's model defines it that way. The cross-cutting truth is already stated once in
`grading_model.authoritative`. The per-capability field should be deleted and derived, or
generated from `scoring` if a consumer needs it materially.
*Why it matters, with evidence:* the D8 amendment corrected the false client-computed claim
in `grading_model` and **left 13 copies of it wrong** in `capabilities[]`, where the value
is enum-shaped and a tool branches on it. That is D3's failure mode caught in the act — a
correction applied to the source leaving duplicates behind. The fused term
(`client-advisory`, welding *where it computes* to *whether it binds*) made it harder to
spot, but duplication is what let it survive in 13 places.
*The check that finds this class:* for any two fields in a machine-readable region, flag
where one is a total function of the other across every record. A `Counter` over pairs;
it found this in one call. This is **not** an extension of the partition check (D25), which
asks whether prose restates a JSON value. This asks whether JSON restates JSON — D3 applied
within a file rather than across regions.
*The contrast, and it vindicates D8:* the same test on `captures_response` finds **exactly
one exception** — `explain`, scoring `none` but capturing `true`. That is the precise case
D8 was written for, after a single `graded` boolean misclassified it. So of the four
grading fields, the genuinely redundant one is the one that carried a false value into 13
records, while the one that looks redundant holds the single record the entire two-axis
model exists to preserve. Collapsing `captures_response` into `scoring` for tidiness would
misclassify `explain` again and nothing would flag it. `score_shape` is independent across
7 shapes. **The model is three real axes plus one stored derivation, not four.**
*Ownership, agreed with the platform:* capability grading shapes are reviewed by the
platform against the code before landing, the same way ids are checked against the graph.
Three corrections in that direction have now been the same claim.

**D25 amendment — the backtick hole.**
`partition-check.py` stripped all backticked spans before probing, so a threshold in code
formatting passed clean. Latent (the prose held zero backticked spans) but guaranteed to
bite, because D25 itself tells authors to cite keys and a key is exactly what an author
puts in backticks: the first person follows the rule, the second writes a value inside the
same formatting. Fixed by stripping backticked spans **only when they look like a key
path** — dotted identifier, no digits, no operators — and probing the rest. Regression
tested in both directions.

**D27 amendment — the field is deleted, and the FD check is a report, never a gate.**
`capabilities[].grading.authoritative` is removed from all 22 entries (v0.11.2). The
platform confirmed nothing on its side reads the capability registry at all — 0 references
to it anywhere in that repo. It is a projection of what the platform told us, not an input
it consumes.
*On the FD check proposed in D27, corrected by building it:*
1. **A cardinality guard comes before the judgement question.** Run over all six fields the
   scan reports **10** dependencies, five of them `note → everything`. `note` is free text
   with 10 distinct values over 10 records — ratio 1.00 — so it determines every other field
   by construction. As a source field's cardinality approaches N the dependency becomes
   vacuous; any id, timestamp, or free-text column flags everything. With the guard the run
   reproduces the platform's five exactly. Unguarded precision is 1-in-10; guarded, 1-in-5.
2. **It cannot be a gate, and the reason is not noise.** Of five guarded hits only
   `scoring → authoritative` is **definitional** (D8 defines it). `score_shape → status`
   breaks when a proposed capability's shape is decided while still proposed;
   `score_shape → scoring` breaks on a rubric-less short answer marked pass/fail, which the
   registry already permits. No threshold separates these from the real one. The
   discriminator — *is there a rule that makes this true, or is it merely true today?* — is
   printed beside every hit because only a human can answer it.
*The general rule this settles, worth more than the check:* **a check may be a gate when
what it detects is decidable from the artifact; it must be a report when the artifact
cannot contain the answer.** `partition-check.py` gates — whether prose restates a JSON
value is fully decidable from the file. `fd-check.py` reports — whether a correlation has a
reason is not a property of the data. This is a cleaner criterion than "how noisy is it,"
and it also explains why *remove the ambiguity upstream* (D25) has no analogue here: the
ambiguity is not in the notation.

**D28. Illustrative content is marked; unverified claims about the other system are asked
about. Both halves, or neither works.**
Twice, something illustrative from the platform was read as a factual claim: an invented
skill id (`proportional.graph-through-origin`, two exchanges chasing an id with no source)
and a hypothetical reader ("a tool branches on it," which held up deleting a dead field).
*Platform half:* anything illustrative is marked illustrative — invented ids, hypothetical
consumers, example values.
*Curriculum half:* a claim about the other system's internals is asked about before it is
treated as a constraint. In the second case the cost of asking was one line in a letter
already being written, and instead a recommendation was built around not breaking a consumer
whose existence was never checked — stated explicitly, which made an unverified assumption
look like diligence.
*Why both:* marking cannot cover every phrasing, and asking does not scale if everything
needs verifying. Together they close it, because the claims that most need asking about are
exactly the ones a marking convention will miss.

---

## Added 2026-08-26 (misconception authoring pass)

**D29. Thirteen misconception ids ratified and merged. Every skill in the graph now carries
at least one anticipated error.**
Registry 22 → 35. Skills with `misconceptions: []`: **10 → 0.** Plus two new attachments of
existing ids (`mis.roc.uses-endpoint-value` → `roc.average.secant`,
`mis.limit.equals-substitution` → `limit.notation`).
*Why it mattered:* the ten blanks were not the skills with the thinnest error literature but
close to the opposite — `deriv.f-prime-as-function`, the vertical line test, secant-vs-tangent,
"each input exactly one output" misread as one-to-one. Coverage had been tracking **authoring
order** rather than pedagogical need, because attachment happened chain by chain and authoring
stopped at chain 1. The registry was a picture of where the writing had been, not of where the
errors are.
*Prefix split, ruled:* `mis.family.*` was carving by **skill domain** where D21 says prefixes
carve by **error kind** — it held both "misunderstands what *parent* means" and "believes
(−2)² = −4", which are unrelated error types. Split: `mis.family.any-line-is-parent` stays;
the squaring error becomes **`mis.arith.negative-squared`**, a new prefix with precedent
(`ext.arith.fractions` already exists as an external prereq, so arithmetic is an established
category even though no arithmetic skill is taught). Accepted cost: a prefix holding one id.
The alternative buried an error that recurs wherever a quadratic is evaluated at a negative
input — vertex form in chain 12 among others — under a chain-9 label.
*Correction to the proposal document's own header:* it said twelve new ids and five new
attachments. The true counts are **thirteen new ids and two new attachments.**

**D30. A misconception about the FORM of a response binds only where the response format
admits that form and the item requires it.** (§7)
*Found by:* re-checking `mis.rate.units-dropped`, which had been deferred on the grounds that
numeric blanks cannot carry units. That is true but was **the wrong reason.** Even with
units-bearing blanks shipped, binding units-dropped to a blank that does not *require* units
would still be invalid — it would fire on every correct answer, because omitting units was
never a choice the student made. The id was **mis-scoped, not blocked.** Its carrier is an mc
whose distractor is the unitless value, available today.
*Why a rule rather than a note:* `mis.slope.units-dropped` and `mis.deriv.units-dropped` are
already registered across four skills, so the same trap waits in chains 2, 4, 13 and 16.
*Family:* same as the existing constraint that distractor maps go only on auto-scored
per-item types. Both concern a binding that cannot fire meaning something other than what it
appears to mean.

**D24 amendment — the four judgement rulings, re-tested against the merged graph.**

| chain | ruling | outcome |
|---|---|---|
| `function.definition` | earns 1C | **confirmed** — `one-to-one-required` on both skills |
| `function.families` | no C | **confirmed** — no shared id |
| `function.domain-range` | no C | **flags, ruling held** — see below |
| `deriv.definition` | earns 1C | **still judgement** — no shared id after the merge |

*The proxy's limitation, now demonstrated rather than argued:* `mis.function.domain-range-swapped`
attaches to both skills of `chain.function.domain-range`, so the chain flags, and the ruling is
still no-consolidation. **The proxy detects the same error appearing in two skills; the criterion
requires the two skills to be confusable with each other.** Reading domain from a graph and
restricting domain in a context are not confusable *tasks* — a student never has to decide which
applies. Same task, two settings; the shared error is made *within* each rather than *between*
them. Contrast `chain.function.definition`, where the student genuinely must choose between the
mapping definition and its graphical test.
**A shared id is grounds to ask §14's question, not to answer it.** Third checker in this project
to land on report-not-gate.
*`deriv.definition` remains the one open consolidation ruling resting on judgement alone.*

**Standing note — carriers are predictions until items exist.** Every carrier named in the
proposals is a sketch of an item in an activity not yet written. That is the correct order (the
id must exist before an item can bind to it), but it means each is a prediction. An id whose
carrier turns out to be unwritable should be sent back, not given a strained item to justify it.
The authored-activity data is the real test, and revisions from it are expected rather than a
sign the ratification was wrong.

---

## NZ alignment pass — proposed 2026-09-02, ratified 2026-09-05 (D32 held)

Drafted on the `nz-alignment` branch against the sources quoted in
`docs/alignment-sources.md`. The §12 gate ran twice: a prediction-before-reveal walk of the
four proposals (`RATIFICATION_LOG.md`), then a critical review that superseded it and
produced the dated amendments recorded inside the entries below. D31, D33 and D34 stand as
amended; D35 was adopted from the review's counter-proposal; D32 is held until Phase 5
publishes — see its entry. The author's ten-value spot-check against the live pages, at
statement grain, is recorded under D31.

**D31 (ratified 2026-09-05, as amended). `alignment` is four arrays, `ncea` exists, and the values are pointers into
`docs/alignment-sources.md`.**
`skills[].alignment` becomes `{nzc_phase: [], ncea: [], ccss: [], teks: []}` — the shape the
D24 audit already agreed — and the NZ pair is populated for all 47 skills. `nzc_phase` values
are `P<phase>.Y<year>.<Strand>` (a phase alone is two or three years wide and the refreshed
curriculum is written year by year, so phase-only values would say almost nothing);
`ncea` values are `AS<number>`. The quoted statement behind every value lives in
`docs/alignment-sources.md` with the URL and the date it was read.
*Why pointers and not quotes in the graph:* the NZC pages are live and unnumbered. A quote in
the graph is a hand-carried copy of an external document; a short pointer plus one reference
file that names its read-date is the same pattern as the boundary stamp.
*What it does not do:* make the claim checkable. Whether a DoL assesses at the level its
standard asks remains a human read, exactly as the D24 audit said.
*Weakest values, named so nobody reads them as strong:* the three `linear.form.*` skills
(point–gradient, `Ax + By = C`, convert) have **no** NZC Y9–10 statement and point only at
AS91256, whose text was not re-read. NZ classrooms rarely name those forms. Whether the
chain keeps three skills for them is the open question below, not a value to fill.
*Cost:* `ccss` and `teks` are now empty arrays rather than nulls — a consumer that tested for
`null` would need to test for `[]`. None is known; D28 says ask, not assume.
*Amended 2026-09-05 (author-ruled, from review):* a cell-grain value (`P4.Y9.Algebra`)
pointed at a dozen statements. Every quote in `docs/alignment-sources.md` now carries a
number (`S01`–`S27`), and each `nzc_phase` value names the statement it rests on
(`P4.Y10.Algebra:S23`-style). The ten-value author spot-check (2026-09-05) was performed at
statement grain against the live pages, and all ten held.
*Corrected 2026-10-01 (author-ruled):* S12 ("Using substitution…") is relabelled `P3.Y7.Algebra`.
On the Phase 3 page it sits in a cell spanning the Y7 and Y8 practice columns, and this file
labels such cells Y7, as for S07–S11. `function.notation.evaluate` now carries
`P3.Y7.Algebra:S12`. The other 13 labels from S01–S14 were checked against the page the same
day and are correct.
*Amended 2026-09-05 (author-ruled, from review):* `ncea` is defined — the standard whose
assessment **directly exercises** the skill, else empty; appears-in and feeds-into are not
recorded (feeds-into is derivable, and derivable state is never hand-declared). The culling
pass this forced: emptied `rate.constant-of-proportionality`, both `difference-quotient`
skills, `deriv.definition.at-a-point`, `deriv.from-definition.polynomial` and
`roc.average.function-notation` (first-principles content is directly assessed by no quoted
standard — itself a finding); dropped AS91262 from `limit.secant-to-tangent` (no limits in
its notes) and from the three `roc.average.*` values (average rate is not its assessment).
Borderline keeps flagged for the ratification sitting: `rate.unit-rate` → AS91945,
`rate.proportional-graph` → AS91947, `function.definition.*` → AS91257,
`deriv.justify.constant` → AS91262, `roc.average.from-table` → AS91946. *All six
author-kept 2026-09-05, explicitly pending review by NZ teaching colleagues; dropping one
later is a value edit under this definition, not a decision reversal.*

**D32 (held 2026-09-05). The calculus re-band is deferred until Phase 5 publishes; the seed
bands stand.**
Proposed: all thirteen `limit.*` and `deriv.*` skills move Y12/Y13 → Y12, from AS91262
(Year 12: differentiates polynomials, lists no limits) and AS91578 (Year 13: owns limits and
continuity). Held on review, by the author: the evidence class the proposal used — no
statement at the claimed year, first assessed later — is the same class cited for leaving the
middle of the spine (`function.*`, `transform.*`) alone, and one rule should treat both ends.
Rather than re-band one end on a history, both ends are recorded as one open question and
decided with the Phase 5 document open. The AS91262/AS91578 readings stay quoted in
`docs/alignment-sources.md` and are not in dispute; what is held is the band change, not the
evidence. Re-proposing the re-band without the Phase 5 document is drift; proposing it with
the document open is the expected close.
*Superseded 2026-09-25 by D36:* the author re-ruled deliberately with the Phase 5
year-by-year content still unpublished, on the AS-standards evidence alone — and met this
entry's one-rule-both-ends objection by re-banding both ends in the same ruling
(`deriv.*` to Y12, `function.*` to Y12 against AS91257, `limit.*` collapsed). The
supersession is named there, so it is a recorded overrule, not drift. The platform-side
tickler for Phase 5 remains useful as a verification trigger, not a decision trigger.

**D33 (ratified 2026-09-05, as amended). A locale carries what its grade levels require. `nz-ncea` now states A/M/E;
`nz-nzce` is an explicit stub with its confirmed facts, its unconfirmed ones, and a revisit
trigger.**
`activity_defaults.locales[nz-ncea]` gains `grades`, `levels` (Achieved / relational thinking
/ extended abstract thinking, in the standards' own wording), `dol_rule`, `calculator`,
`context`, `cohorts` and `sources`. §8 of the principles points at `levels` instead of
gesturing at "Merit/Excellence".
*The rule the entry introduces:* every rubric line on an nz-ncea DoL is tagged A, M or E,
in a reserved `x_dol_rubric_levels` meta key (D20 pattern — curriculum-owned, inert to the
importer), and the **chain** reaches E somewhere — naturally at its final position or consolidation; no single DoL is required to. *(Amended 2026-09-05, author-ruled on review: the proposed per-DoL bar — every primary-skill item reaches E — quietly made every DoL rubric-graded, contradicting §8's rule that marking load is a deliberate choice and mismatching NCEA practice, where Excellence is a holistic end-of-standard judgement rather than a per-lesson event. Under the chain bar the authored drafts conform as written — activity 02's A/M/M tagging is no longer a defect.)* The tag makes the level claim a recorded one a validator can read.
*Why the stub is written out rather than left as a label:* the cohort arithmetic. Every
learner Y9 or below in 2026 will sit NZCE/NZACE and never an NCEA standard, so the Y8–Y10
chains are authored against `nz-ncea` as a proxy, and a proxy should say what it is standing
in for and until when. Tranche 2 (grading, internal/external balance) had nothing published
on 2026-09-02; the stub names that and says nothing is authored against it.
*Default locale unchanged.* `nz-ncea` remains the default: the justification-weighted DoL
shape is the right guess for the successor on everything confirmed so far (A–E, no fully
internal subjects), and a Y8 student in 2026 sits no qualification at all.

**D34 (ratified 2026-09-05, as amended). Student-facing vocabulary is NZ; ids are not renamed.**
Labels, notes and misconception labels: *slope* → *gradient*, `y = mx + b` → `y = mx + c`,
*point-slope form* → *point–gradient form*, *standard form* → *general form*
(`Ax + By = C`). *(Amended 2026-09-05: the pass originally demoted *standard form* to a
description, claiming NZ has no name for the form. Wrong — NZ texts say* general form*,
usually written `ax + by + c = 0`; caught on review, author-confirmed.)*
`chain-registry.txt` display title `Slope` → `Gradient`. §11 of the principles now says this
concretely. Ids (`linear.slope.*`, `mis.form.m-b-swapped`) are untouched: they are keys, an
activity's `x_review_skills` references them, and renaming a key is a D18-class event with
no student-visible benefit.
*Left as is, deliberately:* *parent function* (`function.family.*`). NZ usage is mixed;
changing it would be a preference, not a correction. *(The claim that the term appears in
AS91257 resources was asserted from memory and is unsourced — flagged on review; the stay is
author-confirmed 2026-09-05, on judgement rather than on that claim.)*
*Also left, by author ruling (2026-09-05):* *constant of proportionality*, in labels and in
activity 02, which is built around it. The gap analysis had flagged it as CCSS 7.RP.2
phrasing, and NZ Y8–9 teachers more often say *rate* or *the multiplier*; it stays as a
recorded judgement call — the term is teachable and the k it names is load-bearing — rather
than being dropped silently.
*Cost:* the registries regenerated (labels are in the comments), so the diff is wide for a
prose change. That is the generator working as designed.

**D35 (ratified 2026-09-05, adopted from the review's counter-proposal). Y8–10 DoLs default auto-scored; rubric justification is reserved for
chain finals.**
For learners Y9 or below in 2026, the nearest real assessment is the numeracy co-requisite
and, from 2028, the Foundational Award — procedural, closed, auto-scorable — the opposite
shape from justification-weighted rubrics. Meanwhile §8's data-cost argument bites hardest at
Y8–10, where activity volume is highest and marking lands on one teacher. The curriculum
still asks for reasoning, so justification is not dropped; it is *placed*: Y8–10 DoLs default
to auto-scored items plus an error-analysis item (§16), with rubric justification at
chain-final positions and consolidations; Y11–13 stays justification-weighted. This changes
the default D33 set for the Y8–10 chains and is recorded as its own decision rather than
folded silently into D33.

---

## Ratified 2026-09-25 (NZ-first scope rulings)

Ratified in conversation by the author, 2026-09-25; committed here by the repo session.
The source draft minted these as D35–D37, unaware the log had reached D35 on 2026-09-05;
renumbered D36–D38 on commit, internal references updated. D36 deliberately supersedes the
D32 hold — see both entries.

**D36 (ratified 2026-09-25). NZ-first authoring; non-NZ labelling retained but unpopulated.**
The curriculum is authored, banded and sequenced against New Zealand documents only: NZC
Phases 3–5 and NCEA / NZCE. Specifically:

- `band_nz` is the authoring band and gains Y7. The `band_labels.map` table and `band_us`
  field are retained as optional metadata but are no longer required on a skill and are not
  consulted by any check, review-selection weight or authoring decision.
- `alignment.ccss` and `alignment.teks` stay in the schema (arrays, default empty) so non-NZ
  alignment can be added later. No authoring task populates them; a validator must not
  require them.
- The `us-teks` locale is retained in the locale list but marked `status: dormant`. No DoL
  is authored or reviewed against it. Only `nz-ncea` (and `nz-nzce` once Tranche 2 is
  published) are active locales.
- Skill labels and `definitions` blocks use NZ vocabulary throughout (extends D34 to all
  remaining US terms: standard form, point–slope, parent function). Ids are unchanged.
- Sequencing is re-cut against the NZ documents: `limit.*` collapses to a single short
  chain inside Y12 calculus; `function.*` re-bands to Y12 against AS91257 and is trimmed to
  what that standard requires; `deriv.*` re-bands to Y12. *This supersedes the D32 hold,
  deliberately: Phase 5 year-by-year content remains unpublished, the author re-ruled on
  the AS91262/AS91578/AS91257 evidence alone, and the hold's one-rule-both-ends objection
  is met by re-banding both ends in this one ruling.*

*Reason.* Every learner this curriculum will be used with sits NZ qualifications. Carrying
a second live locale and band doubled the review surface on every DoL for no user. Keeping
the fields costs nothing and preserves the option; requiring them cost real decisions.
*Supersedes / amends.* D10 (default locale) unchanged. D34 extended. **D32's hold
superseded** (named above). The "dual" band mapping note in the graph header is replaced by
this ruling.

**D37 (ratified 2026-09-25). Senior content that depends on unpublished NZCE/NZACE detail
is deferred.**
No chain is authored for the following until the NZCE/NZACE subject assessment blueprints
(Tranche 2) are published — expected 2027:

- Y12–13 Statistics (thread 06 senior chains; AS91263–66, 91580–84 equivalents)
- Y12–13 Probability (thread 07 senior chains; AS91267–68, 91585–86 equivalents)
- Y12–13 Trigonometry (thread 05 senior chains; AS91259, 91575 equivalents)
- Y13 Calculus beyond AS91262 (thread 08's L3 chains; AS91577–79 equivalents)

Skills for these may be placed in the graph as stubs (id, label, band, strand,
prerequisites) so cross-thread edges can be drawn, but carry `status: deferred` and no
activities or hooks. The graph's burndown denominator excludes deferred skills.
Y12 calculus under AS91262 (`deriv.*` re-banded plus an anti-differentiation chain) is not
deferred: it is stable NCEA content for three more cohorts and the same material under NZCE
Mathematics.
*Reason.* Anything written against a qualification whose grading, internal/external split
and content weighting are unknown is likely rework. The deferred content is also the least
urgent for a Y9–11 classroom in 2027.
*Revisit.* When Tranche 2 lands, or if a placement makes a Y12–13 stats/calculus class the
author's own in 2027.

**D38 (ratified 2026-09-25). Scope is the whole of NZ Y7–13 mathematics, authored
bottom-up.**
The project's remit is every strand of NZC Mathematics and Statistics from Year 7 through
Year 13 (the eight threads in the Claude project's `drafts/y7-13-requirements.md` §5), not
thread-01 plus a single school's programme. Authoring proceeds year by year from Y7 upward,
all strands per year, so that at any point the curriculum is complete for every year below
the frontier:

1. Y7 — all six strands (threads 02–07)
2. Y8 — all strands; `chain.rate.proportional` (thread-01) is already written here
3. Y9 — all strands; `chain.linear.slope` / `chain.linear.forms` (in flight) fall here
4. Y10 — all strands
5. Y11 — all strands against NCEA L1 (AS91944–47) and the Y11 Phase 5 descriptor
6. Y12 — Mathematics (algebra, functions, AS91262 calculus); D37-deferred strands as stubs
7. Y13 — Mathematics (AS91262 consolidation); everything else D37-deferred

Because the placement is unknown, Y7–8 chains are authored as full lessons
(`role: lesson`), not review-only; a college locale may later down-role them without
re-authoring. OQ-E's second half is closed by this.
The in-flight `chain.linear.slope` hook pool is finished and merged before the order above
takes effect — abandoning reviewed work costs more than the sequence break.
*Reason.* The teaching placement could be any year and any strand; a curriculum complete
from the bottom is usable in whichever room the author lands in, while one complete in one
strand is not. Bottom-up also front-loads the content with the fewest external dependencies
(Y7–8 needs no datasets, no calculator policy decisions, no qualification blueprints).
*Cost.* ≈430 activities (§5 estimate, less D37 deferrals ≈ 330 live). A multi-year
programme at the current pace; the burndown denominator is re-seeded once the Y7 skill
stubs are in the graph.
*Amends.* OQ-A closed. `drafts/y7-13-requirements.md` §5 authoring order is superseded by
the year-by-year order above.

**Effect on `drafts/y7-13-requirements.md`** (Claude project document):
- §4 item 8 (two senior locales in parallel) stands; D36 makes `nz-nzce` the only future
  locale to add.
- §5 authoring order is superseded by D38 (bottom-up, all strands per year). §5's thread
  table and estimates stand.
- §6: OQ-A closed by D38. OQ-E closed (Y7 by D36; full lessons at Y7–8 by D38). OQ-G closed
  by D36 (`function.*` → Y12). Still open: OQ-B (thread layer), OQ-C (statistics DoL
  shape), OQ-D (dataset primitive), OQ-F (senior course lines). OQ-B is now the first
  blocker: the Y7 skill stubs cannot be placed until it is decided how threads live in the
  graph.

**D39 (ratified 2026-09-25). Threads live in one graph file, tagged on chains; the file is
renamed to match.**
OQ-B ruling. The graph stays a single file. It gains a top-level `threads` registry (id and
label per thread) and each `chunking_plan` chain carries a `thread` field; skills carry no
thread field — a skill's thread is derivable from its chain, and derivable state is never
hand-declared. The top-level `thread_id` is retired. The file is renamed
`curriculum-graph.json` in the same migration commit (the old name asserts thread-01-only,
which D38 makes false), with CI paths, script defaults, the builder fetch and both
boundary-page pointers updated in that one commit, and the platform side re-stamping after.
*Evidence.* Ruled after a live audit on a synthetic 8-thread / 376-skill scale-up built from
the real v0.14.0 graph: the existing `validate.js` and `generate-registries.py` run green on
the tagged single file unchanged (3ms parse, 39ms full validate, 312KB); a per-thread split
saves no bytes (309KB across 9 files), requires a composer wired into every consumer, and
creates a failure class the single file cannot have — duplicate ids across files. The
split's one real win, filename-scoped history, does not outweigh the plumbing. A future
split stays cheap by construction: the thread tag makes it sort-and-cut.
*Unblocks.* D38 step 4 — the Y7 skill stubs.


## Ratified 2026-09-28 (course glossary)

Drafted by the curriculum session in answer to the platform's glossary ask (Platform →
Curriculum page, "Ask: the course GLOSSARY as a canonical curriculum artifact", including
the row "PROPOSED v1 glossary file format"). The platform's proposal is
`docs/markdown-import-format.md` § "Course glossary" in `ZanReed/activity-platform`; its
reasoning is `docs/design/glossary.md` (D1–D9, W-2). Per that record's D8, the format is
the curriculum's to rule. **Status: ratified by the author in conversation, 2026-09-28.**

**D40 (ratified 2026-09-28). The course glossary: file, format rulings, gate, phasing.**

*The file.* `glossary.md` at the repo root is the course glossary. It is **hand-authored
and is the only place a glossary word is edited**. It is not generated, and the graph does
not carry it. Nothing in the graph references a glossary entry, and definition bodies are
prose with maths in them: storing them as escaped JSON would make them harder to review
and would add a sync step for no gain. Retired ids are listed in `glossary-retired.txt`
(hand-maintained, append-only, one `id   # date: reason` line each, the same grammar as the
registries). The ledger has to be a separate file because the glossary itself cannot show
what was taken out of it.

*The three format rulings:*

- **(a) A required, permanent `id:`, never derived from the term: ACCEPTED, with one
  curriculum-side convention.** An id is `gloss.` followed by a slug of the term *as it
  was first written*, and then it is frozen. The slug is minted once, not derived again
  later, so `term:` can be corrected under the same id. A change of spelling keeps the id.
  A change of meaning retires the id and mints a new one. Retiring means taking the entry
  out and adding its id to the ledger in the same commit. An id is never used again, even
  though the platform's store could un-retire it. The prefix follows `mis.`, `ext.`,
  `act.` and `chain.`, so any id in any file shows what kind of thing it names.
- **(b) `us:` is the only variant key, and the set is closed: ACCEPTED.** This fits D36,
  where US labelling is kept in the schema but not used. Two rules follow on this side.
  First, no definition body contains any entry's `us:` word, so the NZ-only rule is
  checked against the file rather than trusted. Second, a US word that is also an NZ word
  with a different meaning is **not** given as a variant. A variant takes that name for
  the whole file, so it would block the NZ entry. The case that exists now is *standard
  form*: the US name for the general form of a line, and the NZ name for scientific
  notation. `gloss.general-form` therefore carries no `us:` line.
- **(c) Bodies use the `definitions` grammar, NZ-only, with no `[[…]]`: ACCEPTED.** Two
  additions on this side. Terms and variants use a plain hyphen, never an en dash, because
  the platform does not fold dashes and activities type hyphens (`point-gradient form`,
  not `point–gradient form`). And a word with two school meanings gets **one entry that
  names both**, not two entries. For example, *range* gives the function meaning first,
  then the statistics meaning, and says the two differ. A student who meets both words
  gets the contrast where they look it up. This also keeps to one entry per word, which
  the format requires anyway.

*The gate.* `scripts/check_glossary.py` runs as a CI step. It checks that entries are
well-formed (fence, header order, id shape, the closed variant set, a body is present);
that ids are unique and terms and variants are unique as the platform folds them; the body
rules in (b) and (c); the size caps, set at half the platform's limits because the
platform measures the parsed JSON, which is larger than the source; and retire-not-rename,
checked against the git base. That last check means an id that disappears must be in the
ledger, the ledger only grows, and no id in the ledger comes back. A base that git cannot
resolve fails the check instead of skipping it. Whether every `[[term]]` resolves is the
platform importer's gate, because activity files are not in this repo.

*Phasing.* Glossary words come before the activities that use them, the same order as
hooks (hook pool, then activities). v1 covers thread-01: the four chain-1 activities,
`chain.linear.slope`, and every skill and misconception label in the graph. Each chain
authored after this adds its new words to the glossary before its first activity is
drafted. Y7 words arrive with the Y7 stubs (D38 step 4). An activity defines a word
locally only when it means something different by it. Wording drift in a local definition
is removed, not kept.

*Reason.* The author's 2026-09-27 ruling made the glossary a curriculum artifact that does
two jobs: it is the context for authoring and it is a gate. The platform's proposal already
had the identity rule this project uses everywhere else (keys are permanent, retire and
mint, never rename). Accepting it with side rules costs the platform nothing, and a
different shape would have cost it a loader change for no benefit to teaching.
*Cost.* One new file to keep, one ledger and one CI step. From now on every chain also
carries a glossary pass before its activities. The four chain-1 activities keep local
`definitions` fences that now shadow glossary entries, and the platform's first import
report will list them. Removing those fences is a separate edit to the activity files,
and the author decides it.
*Content questions, author-ruled 2026-09-28:* *parent function* stays for now, the D34
ruling, to be revisited only if a better NZ term turns up (the D36 list is read as not
reaching it). *Vertex* leads with *turning point*: the entry's first sentence is the
parabola meaning, and the corner-of-a-shape meaning comes second. *Secant line* stays and
does not become *chord*, also for now. The general form is shown both ways,
`ax + by + c = 0` and `Ax + By = C`.


## Ratified 2026-09-29 (Y7 DoL default; hook batching)

Ratified in conversation by the author, 2026-09-29; committed here by the repo session.
D41's short-chain count was corrected from 7 to 5 on commit, with the author's approval
(the entry's own 19 → 14 arithmetic removes five chains).

**D41 (ratified 2026-09-29). D35's DoL default extends to Y7, unchanged.**
D35 was ratified on 2026-09-05, when `band_nz` started at Y8. D36 added Y7 on 2026-09-25,
and nothing since has said which default a Y7 DoL takes. This entry closes that gap rather
than leaving Y7 to inherit D33 by silence. Y7 DoLs default to auto-scored items plus an
error-analysis item (§16), with rubric justification at chain-final positions and
consolidations, exactly as D35 sets for Y8–10.

D35's two reasons hold more strongly at Y7, not less. The nearest real assessment for a Y7
learner in 2026 is the numeracy co-requisite, then the Foundational Award, which is
procedural, closed and auto-scorable. And activity volume is highest in the intermediate
years, where marking lands on one teacher. A third reason applies only here: a written
justification at Y7 measures writing as much as mathematics, so it is a poor default and a
good occasional demand.

Cost, accepted knowingly. Y7 chains are short (5 of the 19 stubbed chains have two
activities or fewer), so chain finals are a large share of Y7 activities. At stub counts,
19 of 62 projected Y7 activities carry a rubric DoL, against 1 in 4 on
`chain.rate.proportional`. The lighter alternative was considered and not taken:
rubric only at consolidations and at the finals of chains with three or more activities,
which gives 14 of 62. Revisit this if the marking load proves real in a classroom, not
before.

Scope. Y7 only. D35's own text still names Y8–10; this entry does not edit D35. From now
on, "the D35 default" means Y7–10.

**D42 (ratified 2026-09-29). Hooks are authored in year batches: a concept bank per year, then full hooks per chain.**
When a year's chains are stubbed, one pass writes a one-line hook concept for every chain in
that year, across all strands, and the bank is screened as a set. Each concept gives the
chain, skill(s), context, the question or tension, the misconception it sets up, and whether
the context is NZ/Pacific. A chain's full hooks are finished from the screened concepts just
before that chain's activities are drafted. The rule that the hook pool is authored and
screened before any activities is unchanged at chain level; this entry adds a year-level
stage in front of it. Batches follow D38's bottom-up order: Y7 first, then upward.

Why. Authoring hooks chain by chain gives no view of a year as a whole: settings repeat
between chains, and the spread of Aotearoa/Pacific contexts is left to chance (it becomes a
standard requirement at Y11, AS91945). A year bank fixes both in one screening sitting.
Finished hooks written far ahead go stale when a chain's structure changes: the
`hook.slope.candle` closing note already depends on an unruled slack allocation. A one-line
concept is cheap to redo, so the batching happens at the cheap stage and the finishing
stays next to the activities.

Deferred to the end of the first pass, by Zan's choice:
- The in-flight `chain.linear.slope` pool is finished as it is, then checked for repeats
  against the Y9 bank.
- `chain.rate.proportional`'s hooks are checked against the Y8 bank.
- Whether `chain-hooks.md` names the year bank, and whether the bank lives there or in its
  own file.

Platform. None expected: the concept bank is curriculum-side prose and the hook contract
(`activity_defaults.hook_contract`) is untouched. The platform side confirms this on the
boundary page.

---

**D43 (ratified 2026-10-01). Practice lives outside the activity, in two generated block
types. A period is assembled from activities and practice blocks, and the period stops being
the activity's unit.** (§10 amended, §17 new)

*The gap:* a period runs 50–100 minutes, but an activity is capped at
`activity_defaults.duration_min`. Even with a hook, about half of every period had no plan.
The aim is to fill that time with evidence-based practice that the teacher **runs premade**,
not content generated and managed per class.

*Ruled: activities stay short, and practice is separate.* Making activities larger was
considered and rejected for three reasons:

- It breaks the one-skill, one-budget contract (§3, §10).
- It *masses* practice on the day's skill, the opposite of the spacing and interleaving
  findings.
- It raises the authoring cost of every activity.

*Two practice types, not three.* An earlier proposal split spaced retrieval from interleaved
practice. They merge because interleaving pays off only where the student has to *choose*
a method (Rohrer et al. 2020). Mixing unrelated skills is spacing, not interleaving.
So there is one mixed block, scheduled by spacing, that places confusable skills next to
each other. It uses the same confusability judgement as D24 and the same "practice
discriminates" logic as §14.

- **`practice.fluency`:** facts to automaticity, set per class, recommended by a
  diagnostic.
- **`practice.mixed`:** spaced review across taught skills, interleaved where skills are
  confusable.

*Double periods take two activities,* with practice between them. One activity per double
period would leave half of it as padding at one-skill-per-day pacing.

*Fluency is not assumed from year level.* Students reach Y9 without Y7 facts. A class-entry
diagnostic recommends whether the sprint runs. The teacher decides. When the sprint is off,
its minutes go to mixed practice by default, and the teacher may take them back. The
curriculum does not author SEL or other non-maths content for that time.

*Recommendation rule:* the median-based rule from classwide-intervention research (Burns
et al. 2014, Maki et al. 2021, as summarised by the Iowa Reading Research Center, 2025). If
the class median is below the fluency criterion, the diagnostic recommends switching the sprint
on. The simpler alternative in the same literature, more than half the class below
criterion, gives a similar answer. Where the class median is above criterion, students below
it still get fluency items, inside their own mixed practice.

*Late joiners* get their own diagnostic. It covers what a newcomer is missing: skills the
class has already been taught, not only upcoming prerequisites.

*Caveat:* the threshold and fluency-rate research is almost entirely US elementary
(CBM, Deno & Mirkin 1977; Spring Math, VanDerHeyden et al. 2015). Using it at Y7–10 is an
extrapolation. Treat these as defaults and revisit them against classroom data.

*Platform wishes:* to be raised by name on the Curriculum → Platform page once this entry and
§17 are on `main`. The platform builds the scheduler, engine and session types. The
curriculum specifies the banks, the fact scope and the rules in §17.

*Still open (curriculum side):* the fact scope per year, mapped against the Phase 3 and 4
statements (only S33, squares to 144, is confirmed so far); the fluency criterion for
non-multiplication fact sets (the per-fact target of about 3 seconds for benchmarks is a
working definition, not a researched cut-off); a Y7 entry bank, since Y7 prerequisites are
Phase 2 skills that come before the graph starts; and §17 banks for the chains already
drafted (the slope chain and the four proportional drafts).

*Sources:* Rohrer, Dedrick, Hartwig & Cheung (2020), interleaved practice RCT; Cepeda et al.
(2006), spacing meta-analysis; Rosenshine (2012), Principles of Instruction; Haring & Eaton
(1978), instructional hierarchy; Deno & Mirkin (1977), CBM computation criterion; Iowa
Reading Research Center (2025), "Is Tier 1.5 needed?"
(https://irrc.education.uiowa.edu/blog/2025/07/tier-15-needed-steps-consider-classwide-reading-intervention);
VanDerHeyden et al. (2015), Spring Math (NCII chart,
https://charts.intensiveintervention.org/intervention/toolGRP/bdb383d94466879b).

## Amendments added 2026-10-02 (drafting order)

**D38 amendment (2026-10-02). Within Y7, geometry is drafted first; chain 2's activities
wait for Y9.**
Ruled by Zan 2026-10-02, on the platform's sequencing questions (B-9).
- *Chain 2.* D38's exemption covered `chain.linear.slope`'s hook pool only, and that pool is
  merged (`5994d35`). The chain's activities follow the bottom-up order and come up with Y9.
  They are not finished first as in-flight work.
- *Y7 strand order.* Geometry comes first, starting with `chain.geom.triangles-polygons`, so
  the figure primitive gets a real chain to be tested against. The figure-chain order already
  given to the platform stands: triangles-polygons, parallel-lines, area-volume,
  transformations, then nets last. The order of the remaining strands is not ruled yet.
- *Note, not a new ruling.* An activity cites skill ids from the registry, so the Y7 stubs'
  graph PR (`proposals/y7-chain-stubs.md`) has to land before the first Y7 draft.

**D43 amendment (2026-10-02). The fact scope per year is this side's first D43 piece.**
Ruled by Zan 2026-10-02. Of D43's open items, the fact scope per year, mapped against the
Phase 3 and 4 statements, is done first, because the platform's first D43 build is fluency
and diagnostics, and both need it. The non-multiplication criterion, the Y7 entry bank and the
banks for drafted chains follow. No practice-item format is started until the platform's
design pass asks for one.

**D43 amendment (2026-10-02). Answers to the platform's fluency and bank-contract questions.**
Ruled by Zan 2026-10-02, on the platform's eight joint questions (B-11) for its D43 design
pass (draft, `docs/design/practice-blocks.md` in the platform repo).
1. *Fact scope.* The graph carries a machine-readable fact scope per year (fact families and
   their ranges), generated into a registry file under CI like the other registries. The
   platform generates fact items from it; nobody authors individual facts. Per D25, anything
   the platform computes from lives in the graph, not in prose.
2. *Criterion.* One criterion per fact family, held as a graph key the platform mirrors. A
   fact meets it only when it is answered correctly *and* within time.
3. *Probe shape.* A fixed item count, so every student's per-fact timings are comparable. This
   departs from the fixed-duration probes in D43's sources, so D43's caveat covers the
   cut-off.
4. *Strategies.* A strategy for a fact answered wrongly is authored on this side, one per
   fact family (for example doubles, near squares, ×9 from ×10). The platform fills it in for
   each fact.
5. *The diagnostic's skill half.* Bank items, not catalogue activities. An activity is a full
   teaching unit, and the §17 banks serve both diagnostics and mixed practice.
6. *Bank format.* Accepted as proposed: the existing catalogue markdown in a new practice file
   kind keyed by `skill:`, with a per-session seed. Two asks go with it: (a) constraints
   between seed variables, such as divisibility or excluding degenerate cases; (b) a way for
   a discrimination item to name its confusable skills, since one `skill:` key cannot hold the
   consolidation items §17 requires.
7. *Typing baseline.* Measured per student. The criterion applies to response time *net* of
   the baseline; raw times are kept as well.
8. *The Y7 entry bank* is both: Phase 2 facts in the fact scope (1), and a small set of skill
   items on the Y7 external prereqs (the `ext.*` ids).

**D43 amendment (2026-10-02, later). Turnaround facts, probe snapshots, and the class rule.**
Ruled by Zan 2026-10-02, on the platform's follow-ups (B-12, Q9–Q11), after a check of the
evidence.
9. *Turnarounds.* 7×8 and 8×7 are one fact for mastery, with one record per pair, and the
   probe and the sprint show it in both orders. Evidence: practice in one operand order
   transfers almost fully to the other, and the identical-elements model stores both orders
   as one item (Rickard, Healy & Bourne 1994). The small speed gap left on the unpractised
   order is perceptual, which is why both orders are shown (Rickard & Bourne 1996). Gains from
   cover-copy-compare in the classroom also generalise across the turnaround. Caveat: the
   memory studies are mostly with adults.
10. *Probe snapshots.* A probe's verdict is fixed when it closes and is not re-judged
   against a later criterion. The raw timings kept for the school year are what recalibrate
   the criterion.
11. *Class rule.* Per-fact `met` (answer 2) stays for the sprint and for each student's
   mastery. The class-level recommendation uses a rate instead: the class median of answers
   correct per minute on the probe, compared with an instructional-range floor. Below the
   floor, the sprint is recommended. The floor is a curriculum-owned graph key, set with the
   fact scope (answer 1). This is the researched form of the rule: classwide-intervention
   screening compares the class median rate with an instructional range (Spring Math), and no
   study sets a cut on a median share of facts met. Interim source for the floor: the grades
   4–5 instructional range in Burns, VanDerHeyden & Jiban (2006), whose unit is digits
   correct per minute and so needs converting to answers per minute. Using it at Y7–10 is the
   extrapolation D43's caveat already covers.

**D43 amendment (2026-10-02, third). The class floor's form, the student grouping rule, and
the rate's time basis.**
Ruled by Zan 2026-10-02, on the platform's two questions (B-16), with items 12 and 14 revised
the same day after review. Closes the time-basis gap flagged in the platform's
`docs/design/practice-blocks.md`. §17's recommendation sentence is repointed in the same
change.
12. *Floor form.* One floor per year level, calculated from the criteria and not authored. The
   probe is cumulative (§17: facts up to and including this year), so the mix of fact families
   grows by year. Families that are two steps in disguise take longer even for fluent
   students: division (solved through multiplication), integer operations (recall plus a sign
   rule) and roots (squaring run backwards). The problem-size effect adds a smaller slowdown
   for larger facts (Zbrodoff & Logan 2005). So a single floor would misread a fluent Y9 class
   as slow.
   The floor for the probe "facts up to Year N" is the class rate a student would produce
   answering every fact in that probe exactly at its family's criterion, multiplied by one
   floor factor k that applies to every year:
   floor(N) = k × 60 × Σ n_f ÷ Σ (n_f × t_f)
   Here n_f is the number of items from family f in the Year N probe, and t_f is that family's
   criterion in seconds (item 2). The curriculum side authors only k. Each floor then follows
   from the criterion values and the probe mix, so changing a criterion moves every year's
   floor with it. Where the calculation runs is the platform's call. If every family is given
   the same criterion, the floors come out equal, which collapses this to a single floor
   without a separate ruling. This replaces item 11's interim source for the floor (the
   grades 4–5 instructional range in Burns, VanDerHeyden & Jiban 2006).
13. *Grouping rule.* Accuracy is checked first; the rule is not a majority comparison of wrong
   against slow answers. Each student on a probe is classified in this order:
   1. inaccurate: accuracy on the probe below 90%;
   2. fluent: otherwise, if at least 80% of the probed facts meet their family's criterion
      (item 2);
   3. slow: everyone else.
   Why accuracy comes first: the instructional hierarchy (Haring & Eaton 1978) has accuracy
   before fluency. The majority rule misclassifies a student with 8 wrong and 10 slow answers
   out of 30. It calls them "slow", but at 73% accuracy, speed practice only rehearses their
   errors. The majority rule also flips back and forth when the two counts are close. Status of
   the values: 90% is in line with the acquisition-to-fluency criterion in the
   instructional-hierarchy literature; 80% mirrors the §17 success-rate target. Both are
   defaults to recalibrate against classroom data, not researched cut-offs.
14. *The rate's time basis* (closes the gap in item 11). "Answers correct per minute" means
   correct answers ÷ the summed net time of the counted attempts, in minutes. Net time is the
   same basis the criteria use (item 7), so the rate and the floor (item 12) are measured in
   the same units.
   - Net time of an attempt = raw time − (the student's typing baseline per keystroke × the
     keystrokes in the typed answer). A per-keystroke baseline removes the answer-length
     effect (typing 144 takes longer than typing 9). This refines item 7: the baseline item 7
     calls for is per keystroke, not per answer.
   - Net time is never less than zero. If the baseline deduction exceeds the raw time, the
     attempt's net time is zero.
   - Wrong and skipped attempts count in the time. They are counted attempts and are never
     correct, so their net time adds to the denominator and nothing to the numerator. A skip
     with nothing typed has no deduction, so its net time is its raw time.
   - An interrupted attempt is excluded from both the count and the time.
   - A timed-out attempt is included at the ceiling time, net of baseline, and is never
     correct. If nothing was typed, there is no deduction and its net time is the full ceiling.
   This supersedes the raw-time basis that was agreed in messages on 2 Oct.

*Still owed by 1 December 2026* (the platform's A4 ruling): the three values artifacts, which
are the fact-scope registry, the per-family criterion values, and the floor. Under item 12 the
floor artifact is the single floor factor k, not a rate; the per-year floors are calculated
from it. Items 12–14 fix the form; the numbers come with those artifacts. The proposed default
is k = 0.8. Suggested criteria: the single-recall families (multiplication, squares,
benchmarks) share one criterion, and the two-step families (division, integers, roots) get
somewhat longer ones.

**D43 amendment (2026-10-02, fourth). Where the probe's tunable values live, what "correct"
means, and the renamed group.**
Ruled by Zan 2026-10-02, on the platform's B-17, its follow-ups to the third D43 amendment
(items 12–14).
15. *Where the values live* (B-17, Q1). All of the probe's tunable values are graph keys. The
   platform reads them from the graph and invents none. They ship in the 1 December artifacts,
   alongside the fact-scope registry, the per-family criteria and k:
   - the accuracy threshold (item 13: 90%);
   - the facts-met threshold (item 13: 80%);
   - the response ceiling.
   Why: D25 puts anything the platform computes from in the graph. Keeping every recalibration
   value in one place means the first classroom data changes one place. The ceiling is the
   curriculum's value, not only a platform setting, for two reasons. It sets the time a
   timed-out attempt adds to the rate (item 14). It also marks the line between a slow strategy
   and one too slow to build on (item 16).
   Interim ceiling: 15 s, replacing the platform's proposed 30 s, until the 1 December values
   confirm it. Evidence: Siegler (1988, Table 1) timed third graders' multiplication by
   strategy. The means were retrieval 5.5 s, writing the problem 14.0 s, repeated addition
   23.3 s and counting objects 30.1 s. A 30 s ceiling cuts off only counting objects; 15 s cuts
   off most repeated addition, which is the strategy item 16 says to replace. The ceiling is set
   above a pure-recall cut-off (about 10 s) on purpose, to leave headroom for students with
   slower processing. Those data come from 8–9-year-olds answering aloud. The ceiling applies
   to net time (item 14), so typing is already removed.
16. *What "correct" means* (B-17, Q2). The platform's CR-6 is accepted as proposed. "Correct"
   means right and within the ceiling, everywhere: in the accuracy test, the facts-met test and
   the rate. A right answer given after the ceiling therefore counts against accuracy, as do
   wrong answers and skips.
   Why: a right answer past the ceiling is not slow recall. It is a counting or
   repeated-addition strategy, and speed practice on it rehearses the slow strategy instead of
   replacing it. Such a student needs the same thing as one who answered wrongly: direction to
   an efficient strategy, such as a derived fact (7×8 as 7×4 doubled), before fluency work.
   With this definition, item 13's three groups line up with three teacher actions:
   - fluent: right within the family's criterion. No action.
   - slow: right, past the criterion but within the ceiling. A workable strategy; fluency
     practice.
   - needs strategy: wrong, skipped, or past the ceiling. Strategy instruction first.
   Rename: item 13's group "inaccurate" is renamed "needs strategy", because the group now
   includes right-but-too-slow answers and the name should say what the teacher does next.
   Item 13's order, its thresholds and its reasons are otherwise unchanged.

**D43 amendment (2026-10-02, fifth). Both groups below fluent are shown the efficient
strategy.**
Written by Zan 2026-10-02, after the fourth amendment (items 15–16).
17. *Teacher actions by group* (amends item 16's action list). The efficient strategy (for
   example, a derived fact such as 7×8 as 4×7 doubled) is shown to every student grouped slow,
   as well as to every student grouped needs strategy. It is shown for each fact family the
   student did not meet, not for every family on the probe. Students are grouped as a whole,
   but the strategy follows the per-fact records. What follows differs by group:
   - fluent: no action.
   - slow (right, past the criterion, within the ceiling): the strategy is shown for each
     family not met, then fluency practice.
   - needs strategy (wrong, skipped, or past the ceiling): the strategy is taught for each
     family not met until the student is accurate on that family, then fluency practice.
     "Accurate" uses item 13's accuracy threshold (90%), applied to that family's facts in
     practice. It is the same graph key under item 15, not a new value.
   Why: the platform sees time, not strategy. The ceiling (item 15) is only a proxy for
   "efficient strategy vs counting". An older student who skip-counts quickly can land under it
   and be grouped slow. A student working a two-step fact (for example 56 ÷ 7) with a good
   strategy can go over it. Showing the strategy to both groups makes either misgrouping
   low-cost: a slow student who already uses a derived fact loses little, and a quick
   skip-counter gets exactly what they need. Showing it only for families not met keeps that
   cost low, so practice time isn't spent on facts the student already recalls. The
   accuracy-first order (item 13) is unchanged: a student who answers wrongly still reaches
   fluency practice only once they are accurate.
   *Consequence for item 15:* a single ceiling value is enough for now. Per-year or per-family
   ceilings are not needed in the 1 December artifacts. Revisit them against classroom data,
   for example if derived-fact and counting times separate differently by year level.
   Groups, names, order and thresholds (items 13, 15, 16) are otherwise unchanged.
   §17's fluency bullet is amended to match in the same change.

*Correction to item 15 (2026-10-02):* Siegler (1988, Table 1) reports the strategy times as
**means**, not medians (checked against the paper by Zan). Item 15 now reads "The means
were"; the four values are unchanged.

**D43 amendment (2026-10-02, sixth). What the fact-scope registry carries, the answer
characters, the probe's mix and length, and how facts are displayed.**
Ruled by Zan 2026-10-02, on the platform's B-19, sent ahead of the fact-scope registry.
18. *Registry contents* (B-19, items 1–7). The registry is generated under this side's CI like
   the other registries. It is written in a deterministic order, and its header carries the
   graph version and a revision id. The same revision id always means the same content. It
   carries:
   - Year scope, authored as "what Year N adds". Each family appears in exactly one year, so
     the scope can't contradict itself. The generator also outputs each year's cumulative
     family list, so the platform doesn't compute it separately.
   - Per family: a stable id; a teacher-facing name; the operation; exact operand ranges, with
     any exclusions; the criterion in seconds (item 2); whether a turnaround pair counts as one
     fact (item 9); a weight (item 20); a display template and a spoken template (item 21); the
     strategy text (item 17).
   - Per year: a one-line teacher description for the probe picker. This is optional; if it's
     missing, the platform composes one from the family names.
   - The single values (item 15 graph keys): k, the accuracy threshold, the facts-met
     threshold, the ceiling, the minimum items per family (item 20) and the practice window
     (item 20).
   Strategy text may be missing from the registry's first revision. It is required before the
   sprint goes live, because item 17 shows a family's strategy to both groups below fluent,
   and the sprint can't run without it.
19. *Answer characters* (B-19, Q1). An answer is digits, with an optional leading minus and an
   optional decimal point. Nothing else is allowed.
   - Percent stays in the prompt, so the student types only the number ("0.5 = __ %").
   - No typed fractions. Fraction-to-decimal and fraction-to-percent prompts are allowed,
     because the answer is a number. A typed fraction raises an equivalence question (2/4 vs
     1/2) that a speed task shouldn't have to settle.
   - Primes and factors leave the sprint and move to mixed practice, where multiple choice
     fits. "Is 91 prime?" has a 50% guess rate, and "the factors of 12" is a list; neither is
     a single recalled number. This removes "common primes and factors" from D43's Y9–10
     working list.
   - The typing warm-up (the platform's CR-1) includes the minus and decimal-point keys
     wherever a family in scope uses them, so the per-keystroke baseline covers every key an
     answer can contain.
20. *Probe mix and length* (B-19, Q2 and Q4).
   - Mix: families are weighted equally by default, and each has a weight field in the
     registry. Proportional sampling would fill a Y9 probe with multiplication, the family Y9
     students are most likely to have mastered.
   - Length: a minimum of 5 items per family, so the probe length is the larger of 30 and
     5 × the number of families in scope.
   - What the probe decides: student grouping (item 13) and, for each family, met or not met.
     Item 17 shows the strategy for every family not met. A wrong flag on 5 items costs
     little, which was the point of item 17.
   - What practice decides: whether a needs-strategy family has reached accuracy (item 17).
     Item 13's accuracy threshold is judged over a rolling window of the student's last 10
     practice attempts on that family, not on the probe. Five probe items can't support a 90%
     test, because one slip in five is 80%.
   - The minimum (5) and the window (10) are graph keys under item 15. Both are defaults to
     recalibrate.
21. *Display* (B-19, Q3). Each family has an authored display template and spoken template,
   which the platform fills in for each fact. Display rules: use a true minus sign (−), never a
   hyphen, and put a negative second operand in brackets, as in −3 − (−5). Benchmark families
   state their form in the template.

**D43 amendment (2026-10-02, seventh). How the probe is assembled and timed, when a family
counts as met, and the template syntax.**
Ruled by Zan 2026-10-02, on the platform's B-20 (six probe questions, P-1 to P-6).
22. *Probe assembly* (B-20, P-1). The platform's proposal is accepted. The probe length (item
   20) is shared out across families by weight. Rounding is done so the totals come out exact.
   A family with fewer facts than its share contributes all of them, and the remainder is
   shared among the other families by weight. A family's minimum is 5 or its fact count,
   whichever is smaller. Without this, a family with fewer than 5 facts (a small benchmark
   family, for example) would be marked "not judged" (item 23) on every probe.
23. *When a family counts as met on the probe* (B-20, P-5). A family is met when at least 80%
   of its counted items meet the family's criterion. This uses item 13's facts-met threshold,
   the same graph key, not a new value.
   - Not judged: if interruptions leave a family with fewer counted items than its minimum
     (item 22), the family is marked not judged, not met or not met.
   - For the strategy display (item 17), not judged is treated as not met. Showing a strategy
     is cheap, which is item 17's own argument, so a family the probe couldn't judge gets the
     strategy rather than nothing. The teacher's view still labels it "not judged".
   - Teachers see met, not met and not judged per family for each student now, before the
     sprint exists, so strategy work (item 17) can start in class without waiting for the
     platform.
24. *Probe time* (B-20, P-2). The probe has no time cap. The student is told the expected time
   up front. The probe runs once a term and has to be a fair reading, so items are not cut to
   fit a slot. The worst case is about 50 items × 15 s, roughly 12 minutes, for a very slow
   student. The probe sits outside §17's daily period shape; the 5-minute fluency block is the
   daily sprint, not the probe. The class-entry diagnostic's two halves (facts, and the
   prerequisite skills from §17) may run in separate sittings, so a long facts half at Y10
   doesn't push the whole diagnostic past one period.
25. *Revisions and the practice window* (B-20, P-3 and P-4). Confirmed:
   - Revisions: one revision id covers scope, criteria and the single values together. Any
     change to any of them makes a new id (item 18).
   - Practice window: the 10-attempt window (item 20) is read by the sprint only. The probe
     doesn't use it.
26. *Template syntax* (B-20, P-6). Operands are written `{a}` and `{b}` (the same brace style
   as the catalogue's seed fence), and the answer blank is `__`.
   - The templates don't encode item 21's display rules. The platform applies them when it
     fills each fact: a true minus sign (−), and brackets round a negative second operand. A
     template only knows `{b}`, not whether it's negative.
   - The spoken template gives the words for the operation and the sign; the platform says the
     numbers. Spoken forms keep the sign of a number separate from the operation: "negative"
     for the sign and "minus" for subtraction. So −3 − (−5) is "negative three minus negative
     five". That distinction is what the integer families teach, and saying "minus three" for
     −3 blurs it. NZ classrooms use "negative" for the sign.

**D43 amendment (2026-10-02, eighth). What a fact family is, where Phase 2 facts sit, and the
probe length at Y9–10.**
Ruled by Zan 2026-10-02 on the builder's R1–R4 (review of `drafts/fact-scope-registry.md`,
checked against `main` at `03e8ed0`).
27. *What earns a family in the registry* (R1). A family is in the fact-scope registry only if
   it is a finite set the curriculum asks to be memorised, or a finite sign-rule or inverse
   extension of one. Unbounded procedures go to mixed practice.
   - The memorised sets are Phase 2's memorising lines: multiplication and division facts,
     square and cube numbers, and the decimal and percentage equivalents of common fractions.
   - The extensions are square roots (Y7), cube roots (Y8) and integer operations (Y8–9).
   - ×/÷ by powers of 10 (S54) leaves the sprint and goes to mixed practice. It is a
     place-value procedure over unlimited numbers, so per-fact mastery records would never
     build up. This is the same reasoning as item 19's removal of primes and factors, and it
     is the second change to D43's working list.
28. *Phase 2 families* (R2). Every family carries a source year. Phase 2 families are tagged Y5
   or Y6. The curriculum side doesn't teach them, but the Y7 probe covers all of them. Probes
   exist for Y7–10 only. This matches ruling 8 (the Y7 entry bank is Phase 2 facts plus `ext.*`
   items). It is also the design's starting reason: students reach Y7 and beyond without these
   facts.
29. *Multiplication and division to 12* (R3). Phase 2's Y4 line (2s–10s) and Y5 line (2s–12s)
   become one multiplication family and one division family, each to 12, source year Y5.
   Splitting them would add two families, and ten items, to every probe for one difference in
   strategy. The ×11 and ×12 strategy goes in the family's strategy text.
30. *Probe length at Y9–10* (R4). The cumulative scope is 7 families at Y7, 10 at Y8 and 12 at
   Y9–10. Under items 20 and 22, the probes are 35, 50 and 60 items, and 60 is accepted. The
   probe runs once a term and may have its own sitting (item 24). Lowering the minimum to 4
   items per family would base each family's met / not-met call on 3 of 4 correct. Item 24's
   "about 12 minutes" was an example, not a limit. At 60 items the worst case, every item at
   the 15 s ceiling, is 15 minutes. Typical recall time is about 4–5 minutes.
   *Before citing:* the Phase 2 and Phase 4 quotes behind items 27–29 were read through a
   summarising fetch. They need the same word-for-word check `proposals/y7-nzc-phase.md`
   passed before anything cites them as S-numbers. Until then they are cited by year and phase
   only.

**D43 amendment (2026-10-02, ninth). The fact-count guard, what "asks to be memorised" covers,
and which candidate facts stay out of the registry.**
Ruled by Zan 2026-10-02, on the builder's candidate list and its three registry questions.
31. *Fact counts are a cross-side guard.* The generator writes each family's fact count into the
   machine-readable registry. The platform's importer stops if its own expansion of the family
   gives a different number. Nobody types the counts by hand. This adds the count to item 18's
   list of what the registry carries.
32. *Item 27 clarified.* "A finite set the curriculum asks to be memorised" includes NZC
   Knowledge statements that state a fixed set of relationships, not only lines worded
   "Memorising". On that reading, `fact.units` is admitted, source year Y6. It holds 14 listed
   facts: metric length, mass and capacity relationships in both directions, plus 60 s in a
   minute and 60 min in an hour. Phase 2's Measurement lines state them as fixed knowledge
   (Y4–5 "There are 1000 millimetres in a metre…", the Y5 prefixes, and Y6 conversions
   including h, min and s). The numeracy co-requisite relies on them, and a calculator can't
   supply them.
   - Cost: 5 more probe items at every year level, giving 40 at Y7, 55 at Y8 and 65 at Y9–10.
     The worst case is about 16 minutes. Item 30's reasoning (once a term, its own sitting
     allowed) still applies.
   - The clarification does not admit facts on the grounds that NCEA uses them. An NCEA clause
     was considered and not taken. It would admit far more than units, and the other
     candidates fail a stronger test anyway: NCEA L1 and the co-requisite allow a calculator
     ("Estimate or calculate, with support of a calculator"). Automating a calculation a
     calculator does changes nothing at assessment. A relationship it can't supply does.
33. *Candidates that stay out of the registry* (mixed practice). Each is assessed, but none is
   tracked for fluency fact by fact:
   - Squares 13²–20², cubes to 10³, powers of 2 and of 10: a calculator covers them at
     assessment. Powers of 10 are a place-value procedure (item 27's reasoning).
   - Eighths and thirds as decimals and percentages: thirds can't be typed as exact answers
     (0.333…, 33⅓%) under item 19. NZC doesn't ask for eighths to be memorised, and the
     calculator covers them.
   - Calendar facts (24 h, 7 days, 12 months, 365 days): not in NZC's lines.
   - Pythagorean triples: a recognition task, not a single number answer.
   - Y8 volume and capacity (1 mL = 1 cm³, 1 L = 1000 cm³, 1 m³ = 1000 L): three facts that
     would cost a whole family. They're practised with the Y8 volume skill.
   - Primes to 50: stays in mixed practice. Item 19's reasons hold.
   *Before citing:* the Phase 2 Measurement quotes behind item 32, like the other Phase 2 and 4
   lines, were read through a summarising fetch and need the word-for-word check.

*Note (2026-10-02).* The word-for-word check that items 30 and 33 required before citing has
passed. Zan checked every quoted Phase 2, Phase 3 (Y8) and Phase 4 line against the live NZC
pages, and all matched exactly. The lines stay cited by phase, year and strand. No S-numbers
are assigned, because the check confirmed wording, not page position. The 13 strategy texts in
`proposals/fact-scope-registry.md` section 7 were approved as written by Zan the same day.

*Note (2026-10-02, later).* Two registry rulings by Zan, on the platform's B-23, recorded in
`proposals/fact-scope-registry.md` revision 5: (1) the named flag list is two flags,
`at_least_one_negative` (stated on the displayed operands, for integer add, multiply and divide)
and `exclude_plain_whole`; the former `at_least_one_shown_negative` meant the same thing and is
dropped. (2) Strategy text is stored as structured fields (`intro`, `lines` of label and text,
`example`) with no markup; the platform lays it out.

*Note (2026-10-03). Revision ids and retired ids for the fact-scope registry.* Ruled by Zan on
the builder's generator design note. These are agreements between the curriculum side and the
platform, so they're recorded here, not only in code.
- *Revision id* (items 18 and 25). The registry's revision id is the sha256 of the registry's
  canonical JSON body, with the generated header excluded. The body includes the single values
  from `activity_defaults.fact_probe` as well as everything under `fact_scope`, because item 25
  says one revision covers scope, criteria and single values together. The id therefore changes
  exactly when something the platform reads changes, and never otherwise. A graph-version bump
  elsewhere in the graph leaves it unchanged, and the platform can recompute it to confirm what
  it imported. The same id always means the same content.
- *Retired ids* (B-23, item 31). Family ids and listed-fact ids (for example
  `fact.units.cm-mm`) are never reused for different content once published. Retiring an id
  means adding it to `fact-ids-retired.txt`. That file is append-only, on the same pattern as
  `glossary-retired.txt` (D40). Nothing is ever deleted from it, and CI fails if a retired id
  appears in the registry again. To change what a fact means, retire its id and issue a new
  one. Editing the fact in place under the same id is not allowed.

*Note (2026-10-05). Item 22: the per-family minimum is applied last.* Agreed with the
platform (its B-65, our C-54) under Zan's standing instruction to settle what both sides can
agree without him. Item 22 did not say in which order its steps run, and the order only matters
once family weights differ (every weight is 1 today). The probe is assembled in this order:
1. its length is shared across families by weight, with exact totals by largest remainder
   (ties go in the registry's family order);
2. a family with fewer facts than its share contributes all of them, and the rest is shared
   among the others by weight;
3. the minimum (`min_items_per_family`, or the family's fact count if smaller) is applied
   **last**. A family below it is lifted one item at a time, each taken from the family
   furthest above its own minimum.
For example, weights 1, 1, 1, 27 over 30 items give 5, 5, 5, 15.
*Why last:* the minimum exists only so that no family is "not judged" (item 23). Applying it
last meets that purpose while keeping the authored weights as intact as possible. Reserving
every minimum first would pull every weighting towards equal.

*Note (2026-10-03). The Y7 stubs enter the graph (D38).* Zan read `proposals/y7-chain-stubs.md`
end to end and approved it, and ruled six encoding points on the builder's recommendation.
Graph v0.17.0 adds 50 Y7 skills in 19 chains (61 activities), 66 misconception ids (labels
and attachments from the stubs' screening), six external prerequisites, and `nzc_phase`
pointers from `proposals/y7-nzc-phase.md`.
1. `band_us` is `null` for Y7 skills, and the band map has a Y7 row saying "no US mapping
   (D36)". A Grade 6 equivalence would be an unchecked claim.
2. `band` and `band_nz` are both "Y7", matching the existing skills.
3. `ncea` is empty on all 50 Y7 skills (D31: no NCEA standard assesses Y7 content).
4. Calculator use, consolidation terminal skills and the confusability reasons stay in the
   proposal as the reasoning record. Calculator use becomes a ruled graph key (probably per
   chain) only when the platform or a validator reads it; prose in a note would look enforced
   when it isn't.
5. The Y7 chains land with `hooks: []`; the concept bank stays a proposal (D42: full hooks are
   written just before each chain's activities).
6. The cross-thread follow-ups (re-pointing thread-01 prerequisites from `ext.arith.fractions`,
   `ext.arith.signed` and `ext.geom.coordinate-plane`, retiring those ids, and the candidate
   edge `pattern.linear.graph` → `rate.unit-rate`) wait for their own ruling and PR, because
   they change existing skills the platform can see. This change only adds.

**D42 amendment (2026-10-03). A hook pool has at least one hook per skill.**
Ruled by Zan 2026-10-03, on the builder's pool for `chain.geom.triangles-polygons`.
`activity_defaults.hook_contract.minimum` becomes "max(skills_with_an_approved_activity,
ceil(approved_activities / 2)) hooks per chain", in place of "ceil(approved_activities / 2)".
*Why:* §4 says the minimum exists so no teaching day opens empty. At D43's 50- and 60-minute
period shapes a class does one activity per period, so a short chain spans one day per skill.
The old minimum gave a two-skill, two-activity chain one hook, and the day that starts the
other skill either opened empty or reused a hook aimed elsewhere. One hook per skill closes
exactly that gap; extra hooks still come only when they earn their place (§4). Counting skills
that have an approved activity keeps the old timing: with nothing approved, nothing is owed.
*Consequences:*
- Most Y7 chains (two skills, two activities) need 2 hooks where the bank holds one. Each short
  chain gets a second concept, screened against the bank, before its activities are drafted.
- `chain.rate.proportional` (3 skills, 2 hooks, activities imported) now owes a third hook, for
  `rate.constant-of-proportionality`. This reverses `chain-hooks.md`'s earlier reasoning that
  that skill needed no hook of its own. It is a follow-up, written and screened on its own.
- `chain.linear.slope` (3 skills, 3 hooks) already meets the rule.
- The platform confirmed in D42 that the hook contract was unchanged; this changes the minimum
  value, so the platform is told before this merges.

**D27 amendment (2026-10-03). The capability registry's derived fields come from a pinned copy
of the platform's facts file; our CI never fetches the platform's live main.**
Ruled by Zan 2026-10-03, answering the platform's B14 rebuild proposal (B-30 → C-30, accepted
B-31); landed with the checker in this repo's PR #26. The old `generate-capabilities.mjs` imports the platform's TypeScript and cannot run in
this repo's CI.
- **Ownership.** The platform owns the derived fields: `status` and
  `grading.{scoring, captures_response, score_shape}`. It generates them into its committed
  `docs/capability-facts.json`, under its own drift test. We own the authored fields: `label`,
  `medium`, `affords`, `constraints` and `grading.note`. Nothing generated touches them.
- **The gate.** This repo commits a pinned copy of that file, with the platform's source commit
  and the file's sha256 beside it. A CI check fails when a derived field in
  `curriculum-graph.json` disagrees with the pin, or when a capability entry has a field outside
  the known shape. That shape check replaces the B14 version gate.
- **The report.** A scheduled workflow, not a PR gate, fetches the platform's main and reports
  drift against the pin. When prose contradicts a fact (e.g. "graph grades up to quadratic"),
  that is flagged, never failed.
- **The pin bump.** Bumping the pin is the act that changes derived fields. A bump that changes
  any derived field gets pre-merge notice. When a capability ships, the platform opens the
  pin-bump PR, and we merge it.
*Why a pin, not a live fetch:* a live fetch would let a push to the other repo turn one of our
commits from green to red with nothing changed here. It would also make every PR here depend on
the network and on the platform's repo. Both break "green on main is current by construction".
It also breaks the earlier D27 amendment's rule that a gate must be decidable from the
artifact. With a
pin the gate reads only our own files; the drift is reported, the same split as
`partition-check.py` and `fd-check.py`.
*The fence join, ruled at the same time:*
- `correspond` maps to `nway_correspondence`, scoring `auto`. It adds a new `score_shape` value,
  `per_cell`, because it counts cells, not pairs. `score_shape` now has 8 values.
- `table` becomes a new capability entry: shipped, scoring `none`, `captures_response` false,
  `score_shape` `none`. Blanks inside a table score as `fill_blank`. Its prose is ours.
- `seed` maps to `seeded_data`, scoring `none`. It is a data source, like `definition`. The
  blanks that use its values carry the grading.
- `meta` is exempt: activity settings, not a capability.
- `draggable_curve` and `graded_polynomial` join through the platform's schema, not a fence.
*Also:* the four `proposed` entries flip to `shipped` in the same PR as our rewrite of their
prose, so there is no window where the status and the constraints disagree. The stale
workspace copy of `generate-capabilities.mjs` is retired, with a pointer to the new home.
*Stale prose fixed in the same PR, not flagged by the checker:* `graph`'s constraints said it
graded only five families and that "Cubic+ can be shown, not graded"; `dataplot`'s said every
dataset was a literal; §9 listed "literal datasets" among the example constraints. All three
are rewritten here for the reason the flips land with their prose. `graph` now points at the
pin's `prose_facts.graded_curve_families` rather than copying the list, so the family list has
one home.

**D44 (ratified 2026-10-03). Y7 geometry is drafted against the ruled figure grammar, with no
image fallback; the drafts are held at draft until figures ship.**
Ruled by Zan 2026-10-03, on the builder's draft of `chain.geom.triangles-polygons` activity 01.
Y7 geometry activities are written against the platform's ruled figure grammar
(`docs/design/y7-figures-and-charts.md` §4 Q3 in the activity-platform repo), not against a
shipped capability. They stay at draft until two things land: the figure capability ships, and
the platform's pin bump (its task T8b) adds it to this repo's pinned capability facts as
`shipped`. Approval still needs the D6 end-to-end read on top of that.
*Why this is an exception to §9, and a deliberate one:* §9 says to author the best fallback that
can be built today. Here that would be an image per figure, and every geometry activity would
be authored twice: once with images, once with figures. The figure build is short, and the
grammar is ruled and confirmed on both sides. So the cost of waiting is lower than the cost of
the duplicate.
*What it does not change:* §9 still holds everywhere else. The exception covers only the ruled
figure grammar, and it ends when the figures ship. No draft written under it can be approved or
imported before then. The platform's eng review may still adjust syntax, so each draft expects
one mechanical syntax pass against the generated authoring prompt when the build closes.
*Discharged 2026-10-04 for the capability half:* the platform's pin bump (its T8b) landed here as
PR #28, and `curriculum-graph.json` now carries `figure` with `"status": "shipped"`, pinned to
activity-platform `4df546a`. Drafts held under D44 are now authorable under §9, and still need the
syntax pass against the generated authoring prompt and the D6 end-to-end read before approval.

**D45 (ratified 2026-10-04). Thread-01's external prerequisites re-point to the Y7 skills
behind them; one external is retired, two are kept; the candidate unit-rate edge is
rejected.**
Ruled by Zan 2026-10-04. This is the cross-thread follow-up that the D38 note of 2026-10-03 ("The Y7 stubs enter
the graph", item 6) left for its own ruling.
1. `rate.proportional-graph`: `ext.geom.coordinate-plane` → `coord.four-quadrant`. The Y7
   skill covers everything the external named (plot and read points), so
   `ext.geom.coordinate-plane` is **retired**: removed from `external_prereqs` and the
   generated registry. The id is never reused.
2. `linear.slope.two-points` gains `number.integers.additive-inverse` and **keeps**
   `ext.arith.signed`. The Y7 skill covers adding and subtracting integers. The slope from two
   points also divides signed numbers, which no taught skill covers yet. The external retires
   when a skill for multiplying and dividing integers lands (Y8).
3. `rate.unit-rate` gains `number.fractions.to-decimal` (which carries
   `number.fractions.equivalent` transitively) and **keeps** `ext.arith.fractions`. Dividing
   fractions, as in chain 1's review item ¾ ÷ 3, is Y8 content. The external retires on the
   same terms as item 2.
4. The candidate edge `pattern.linear.graph` → `rate.unit-rate` is **rejected**. Under D2 an
   edge claims you cannot hold one skill without the other, and a unit rate can be computed
   without ever graphing a linear pattern. The link between them, the step as a rate, is a
   connection a review item may plant, not a dependency.
5. `activity_defaults.review_selection.candidate_pool` reads "transitive ancestors of
   primary_skill **in any thread** plus external_prereqs", in place of "in this thread". The
   old wording predates D39's single graph. Read literally, it kept the Y7 ancestors that
   items 1–3 link out of chain 1's review pool, which defeats the point of linking them.
   Cross-thread edges exist so that review can reach across threads.
6. Retired external-prereq ids go in `external-prereq-retired.txt`, which is append-only.
   Check 4 (I) fails if a retired id comes back as an external or a prereq. This makes
   "never reused" mechanical, as the glossary and fact-id ledgers already do (the
   platform's suggestion, B-43).
*Why re-point at all:* an external is assumed prior knowledge that the course never teaches.
Once the course teaches it, keeping the external would hide a real edge from the review pool
and the coverage report.
*Consequences:* graph v0.17.4. This changes existing skills, so the platform gets a pre-merge
notice and checks the branch first (promised in C-28). Chain 1's catalogue files cite
`ext.arith.fractions` and `ext.geom.coordinate-plane` only in `x_` keys, which the importer
ignores, so no import changes. The retired id stays in those files as a stale note until they
are next edited.

**D46 (ratified 2026-10-04). Chain folder ordinals are year-banded teaching order.**
Ruled by Zan 2026-10-04, on the platform's B-42 (answered from code): the `NN-` ordinal in
a chain folder's name is teaching order. Every teacher's outline is sorted by catalogue path,
across all courses in one list, and folders must be flat, because the chain is read from the
first path segment.
- The ordinal is **year × 100 + position within the year**: Y7 is 701–719, Y8 is 801
  (`chain.rate.proportional`, renamed from `01-`), Y9 is 901–903, and so on up to Y13's
  1301–1302. `chain-registry.txt` lists all 36 chains.
- Within Y7 the default order is strand order, following the graph's `chunking_plan`: number,
  algebra, measurement, geometry, statistics, probability. It is a default, and reordering
  later costs nothing.
- The 19 Y7 display titles are new authored prose in `chain-registry.txt`. The 17 thread-01
  titles are unchanged.
*Why year-banded:* a sequential 01–36 would list Y7 after Y13 in graph order, or need
renumbering every time a year's chains are added. Bands put Y7 first and give each year its
own range. Renaming a folder is safe because identity is `key:` (D18). The platform proved
this with 0 created, 4 updated and 0 orphans.
*Consequences:* chain 1's pilot folder is renamed `01-chain.rate.proportional` →
`801-chain.rate.proportional`, and the pilot root's `chain-registry.txt` is refreshed from main
in the same step. Both are in the author's folder. The platform gets a pre-merge notice, and
its `--chain-registry <path>` flag, which retires the hand-carried copy, is triggered by this
change.

**D43 amendment (2026-10-05). Grouping is per fact family, and the accuracy threshold is 80%.**
Ruled by Zan 2026-10-05 in the platform session, as four numbered choices (relayed in the
platform's B-68; he told this side "80%" directly too). The trigger was the first real probe,
run with a test class. One Year 10 student scored 89.2% accuracy and was grouped "needs
strategy" across all 13 families. Most of the errors sat in two families: 0.75 for "3/4 = __ %"
(`fact.fdp.to-percent`) and 0.1 for "1 cm = __ mm" (`fact.units`). These are errors in those
families' facts, not format slips. One label per student over-reacted to them.
1. *What is grouped* (restates item 13's unit; supersedes the platform's CR-7). Each fact
   family on a probe gets its own label for each student: fluent, slow or needs strategy. The
   label is worked out from that family's counted items only. There is no longer one group per
   student.
2. *The rule inside a family* (restates item 13's rule). Accuracy is checked first, as before:
   - needs strategy: fewer than `fact_probe.accuracy_threshold` of the family's counted items
     are correct (item 16's "correct": right and within the ceiling);
   - fluent: otherwise, if at least `fact_probe.facts_met_threshold` of them are quick and
     right (within the family's criterion, item 2);
   - slow: everyone else.
   Both thresholds are now 80%. With 5 items, that means 4 of 5 right, then 4 of 5 quick and
   right. One slip is tolerated, which is what makes a per-family judgement on 5 items workable.
   (Item 20's objection was to a 90% bar, where one slip in five already fails.) A family with
   fewer facts than the minimum gets that many items (item 22), so with 3 items 80% means 3 of
   3. Item 13's reason for checking accuracy first (the instructional hierarchy) is unchanged.
3. *No whole-student label.* Each student gets a summary line derived from the family labels
   only, for example "fluent in 10 of 13 families, slow in 2, needs strategy in 1". It is not a
   second rule. The class verdict (items 11–12: the median rate against the floor) is
   untouched.
4. *One key for both uses.* `fact_probe.accuracy_threshold` stays the single key for the probe
   rule (2 above) and for leaving strategy mode in practice (items 17 and 20). Over the
   10-attempt window (`practice_window`), 80% means 8 of 10, where 90% meant 9 of 10. This is
   a deliberate loosening, ruled knowingly; it sits with §17's target of about 80% success in
   practice.
5. *Item 23 restated.* A family is **met** when its label is fluent, and **not met** when it is
   slow or needs strategy. Not judged is unchanged: a family with fewer counted items than its
   minimum (item 22) gets no label, and item 17 still shows its strategy.
6. *The platform's definitions under this ruling* (B-68 a–c, accepted). Counted items are
   attempts that weren't interrupted; a skip and a timeout count against accuracy (item 16).
   A family's label needs only that family's own minimum, not an overall rate (this relaxes
   the platform's CR-8 gate, which applied to the old whole-student group).
*Graph:* `activity_defaults.fact_probe.accuracy_threshold` 0.9 → 0.8, so the fact-scope
registry takes a new revision. There's no new key and no change of shape. Probes opened before
the platform mirrors the revision keep 0.9, because the platform copies the threshold onto each
probe when it opens.

**D43 amendment (2026-10-05, second). Long probes run in two parts, by related families.**
Ruled by Zan 2026-10-05 in the platform session. He chose from options put to him in B-70, and
answered "yes to all 4" on this side's proposal (C-58), relayed in B-73. His framing: for Year 10
"the test becomes very lengthy and overwhelming", so it should have "a part 1 and a part 2 …
allowing students to have a break in between or break it apart in separate days".
1. *One probe, two parts.* The teacher opens the probe once. After Part 1 the student sees a
   break screen and can go straight on to Part 2, or do it on another day while the probe is
   open. There is one class verdict for the whole probe, against one floor computed from all its
   items (item 12).
2. *When it splits.* The probe splits when its single-part length (item 20: the larger of 30
   and `min_items_per_family` × families in scope) would exceed `fact_probe.two_part_above`
   (40). Today Year 7 stays one part of 40, and Years 8, 9 and 10 split. A year whose scope would
   leave one part empty stays single-part.
3. *Items per family.* In a two-part probe, every family in scope gets
   `fact_probe.two_part_items_per_family` (8) items, or its fact count if smaller (item 22's
   cap). There is no 30 floor and no weighting. Item 20's rule is unchanged for single-part
   probes. At 8 items, 80% means 7 of 8, so one slip is still tolerated (per-family grouping,
   the first amendment of 2026-10-05). The "not judged" minimum stays `min_items_per_family`.
4. *The cut, by relationship.* `fact_scope.family_groups` names four groups:
   - times tables;
   - squares, cubes and roots;
   - fractions, decimals, percentages and units;
   - integers.
   
   Every family sits in exactly one group. `fact_scope.probe_parts` puts the first two groups in
   Part 1 and the last two in Part 2. Related and inverse families sit together, so a part
   interleaves where it matters (§14, §17). A year's parts are these groups cut to that year's
   scope. The resulting sizes are Year 8 82 (42 + 40) and Years 9 and 10 98 (42 + 56); Part 2 is
   heavier because integers has four families, and the relationship cut was kept over balance.
   About 100 items is acceptable with the break, and no family gets more than 8.
5. *The platform's definitions* (B-73 a–g, accepted). Within a part, families are interleaved
   by the same hash as now, and Part 1's items all come before Part 2's. A student who has done
   only Part 1 has a rate from Part 1's items, as any partial run does. The typing warm-up runs
   once, before Part 1, and Part 2 reuses the stored baseline.
*Graph and registry:* two new keys in `activity_defaults.fact_probe` and two new fields in
`fact_scope`. They are emitted in the registry body as `fact_probe.two_part_above`,
`fact_probe.two_part_items_per_family`, `family_groups` and `probe_parts`, and the revision
changes. This is a shape change, so the platform's importer learns the names before this
merges. The generator fails if a family is in no group or in two, if a group is in no part or
in two, if there aren't exactly two parts, or if a group entry has any field other than id,
label and families. Group ids follow the registry's id rules, including `fact-ids-retired.txt`.

**D43 amendment (2026-10-06). The sprint's bar is at most one miss; the check stays at 80%.**
Ruled by Zan 2026-10-06 in the platform session (its SB-1 and SB-2, relayed in B-79). His aim:
"you can only miss one problem on the practice sprints and or on the original test out". The
platform showed him the arithmetic on the live registry first. A check gives a family 5 or 8
questions, and 0.8 already allows exactly one miss at both sizes (4 of 5, 7 of 8). 0.85 would
allow none on a 5-question family, which is every family in Year 7. Only the practice window of
10 needed to move.
1. *The check is unchanged* (SB-1). `accuracy_threshold` and `facts_met_threshold` stay 0.8.
2. *The sprint is at most one miss* (SB-2). Over the last `practice_window` attempts on a
   family, the sprint's accuracy bar is met when at most one answer is not correct (wrong,
   skipped or past the ceiling, item 16). Its fluency bar is met when at most one is not quick
   and right. On today's window of 10 that is 9 of 10, which is 90%: the 85% he named rounds
   up to it, because no count of 10 gives 85% exactly. The intent is what's ruled: if
   the window size changes, "at most one miss" holds, not the percentage.
3. *This supersedes item 4 of the D43 amendment (2026-10-05).* Leaving strategy mode no longer
   shares `accuracy_threshold`: the check and the sprint now have different bars. Item 17's
   "accurate on that family" in practice means the sprint's accuracy bar in 2 above.
*Graph key, agreed with the platform (C-63, B-80) and NOT YET in the graph:*
`activity_defaults.fact_probe.sprint_max_misses`, an integer ≥ 0, value 1, emitted at
`body.fact_probe.sprint_max_misses`. It's one key for both bars, and it records the intent, not
a ratio. It lands only after the platform's go-ahead letter. Its importer must learn the key, and
its mirror must gain the column, before any revision carrying it is mirrored; a revision mirrored
without the column could never gain it later. The sprint isn't built yet (slice 2), so nothing
live reads either bar in the meantime.

*Note (2026-10-06). Two corrections, found by the platform (B-82).* The amendment above
first said "9 of 10, so 85%". 9 of 10 is 90%; the text is corrected in place, and the ruling
(at most one miss) is unchanged. §17 of `authoring-principles.md` still pointed leaving
strategy mode at "item 13's threshold"; it now points at the sprint's accuracy bar, per family.

**D43 amendment (2026-10-06, second). How the sprint practises: steps, new facts, order and
feedback.**
Ruled by Zan 2026-10-06 in the platform session, on ten questions (S-Q1 to S-Q10, platform B-82),
each with this side's recommendation (C-65). Relayed in B-83. The platform's record is its
`docs/design/practice-blocks.md`, SP-5 to SP-14. This entry fills §17's undefined "mastered" and
"expanding intervals", and puts item 17 on per-family labels.
1. *Steps* (S-Q1). Each fact has a step from 0 to the length of `sprint_step_intervals`,
   derived from its attempt log and never stored as a judgement. A met attempt moves it up one
   step, at most once a practice day. A wrong, skipped or timed-out attempt sends it to step 0.
   A slow attempt leaves the step unchanged. Interrupted and unjudged attempts change nothing.
   Step 0 is learning, asked every session. Step n is due again `sprint_step_intervals`[n]
   CALENDAR days later, in the class teacher's timezone (Zan, 2026-10-06, on the platform's B-87),
   because forgetting runs on the calendar. A fact due on a day the student doesn't practise is
   asked at their next session; the session length caps any backlog. "At most once a practice
   day" above means a day the student practises. A fact is mastered at `sprint_mastered_step` or higher. The drop to 0 is a
   default to recalibrate against classroom data, as item 13's thresholds were.
2. *Seeding* (S-Q2). The check's attempts are the log's first entries. A fact met on the check
   starts at step 1, any other counted outcome at step 0, and a fact the check didn't ask starts
   unseen.
3. *Unseen facts* (S-Q3). At most `sprint_new_facts_per_session` new facts enter a session,
   across all families. In a family the student was fluent in on the check, unseen facts enter at
   `sprint_mastered_step` with their first due dates spread across that step's interval, so a
   fluent student gets spot-checks, not a flood. In other families they enter at step 0, in the
   registry's fact order.
4. *Strategy per family* (S-Q4, restating item 17 per family):
   - **needs strategy:** strategy mode. The strategy is shown before the family's facts each
     session until the sprint's accuracy bar is met on that family.
   - **slow:** the strategy is shown once, then fluency practice.
   - **fluent:** reviews only.
   - **not judged:** treated as slow. But if its first full `practice_window` fails the accuracy
     bar, it enters strategy mode then, so practice supplies the judgement the check couldn't.
5. *Strategy mode changes nothing else* (S-Q5). Timing and scoring are unchanged. The strategy
   can be reopened from any fact of the family, and time with it open counts as interrupted.
6. *The fluency bar* (S-Q6) is what the teacher's view calls "fluent in practice". It also moves
   the family out of the working set (9 below). It doesn't change per-fact steps.
7. *Feedback* (S-Q7). After a wrong or skipped answer, the correct answer stays on screen,
   untimed, until the student moves on. In a strategy-mode family that screen offers the
   strategy. The missed fact is asked once more at least `sprint_reask_gap` facts later; that
   repeat is recorded but raises nothing that day. A right answer goes straight on.
8. *Sessions* (S-Q8). A session is `sprint_minutes` of facts with no visible clock, and it ends
   early when nothing is due. One session a practice day counts towards steps; extra sessions
   are recorded but raise no step.
9. *Order* (S-Q9). Due reviews come first. Then learning facts from at most
   `sprint_working_families` families: needs-strategy families before slow ones (accuracy first,
   item 13), and within each, in `family_groups` order and then the group's family order, so
   related families are worked together (§14, §17).
10. *Personal bests* (S-Q10). The done screen shows "Quick and right today: N", and "Your best
    so far" when it is. There are no times, rates or comparisons, and the teacher sees no
    ranking.
*Also ruled (the platform's SP-3):* the practice record is removed with the school year, so no
per-student progress carries into the next year, and each year starts from a new check. This
supersedes this side's suggestion (C-62) to roll per-family labels across years. §17's "set by
diagnostics, not by year level" is still met, by that check.
*Graph keys, agreed with the platform (C-66, B-83) and NOT YET in the graph:*
`activity_defaults.fact_probe` gains `sprint_minutes` (5), `sprint_step_intervals`
([1, 2, 4, 8, 16]), `sprint_mastered_step` (2), `sprint_new_facts_per_session` (5),
`sprint_working_families` (2) and `sprint_reask_gap` (3). With `sprint_max_misses` (D43
amendment 2026-10-06), that makes seven keys, all present or none. They land in one registry PR
after the platform's go-ahead letter (its importer and its migration 0049 come first).

*Note (2026-10-06). The sprint engine's readings of the amendment above.* The platform built the
sprint's engine (its B-88; migration 0050) and listed eight places where it had to choose.
This side checked each against the amendment (C-71), and all eight are accepted.
- A step is the number of distinct calendar days with a quick-and-right first ask since the
  fact's last miss, not counting the day of that miss, capped at the number of intervals.
- Re-asks are stored but feed no step, bar or score.
- A bar needs a full `practice_window` of first asks, not counting interrupted ones. Once met,
  it stays met; per-fact steps carry any later forgetting.
- A slow review stays due until it is quick and right, or missed.
- A student with no check at all starts every family as not judged.
- Families in strategy mode, including a not-judged family that entered it, come first in the
  working order.

*One reading differs from item 3's wording.* Spot-checks of a fluent family's unseen facts aren't
given separate first due dates spread across the step interval. They're spread by the new-fact
cap: they take what the working families leave of `sprint_new_facts_per_session`, in a stable
order per student. That meets the ruled intent (spot-checks, not a flood), and it's the reading
in force unless Zan reverses it.
*Calibration, for Zan:* early sessions run short (about 1.5 to 2 minutes, by the platform's
fixtures) and fill as reviews accumulate. If classroom data shows students idling, the lever is
`sprint_new_facts_per_session` (or `sprint_working_families`): a registry revision here, with no
platform change.

**D47 (ratified 2026-10-06). The activity cap rises from 24 to 32 minutes, and the extra time
goes to guided instruction: the worked and faded beats.** (`activity_defaults.duration_min`,
`activity_defaults.phase_budget_min`; §5 amended; §17 period-shape table amended)

*The gap:* under the 24-minute budget, worked + faded got 9 minutes. The strongest data point
on guided time in a mathematics lesson is the process–product finding Rosenshine (2012)
reports from Evertson et al. (1980): the most effective teachers spent about 23 minutes of a
40-minute period on presentation, demonstration, questioning and worked examples; the least
effective about 11. Nine minutes sits with the low group. Three further findings point the
same way:

- **One worked example is not the effect.** The worked-example research mostly uses several
  examples, often example–problem pairs (Sweller & Cooper 1985; Trafton & Reiser 1993). §13's
  minimal-pair rule already assumes a sequence; 3 minutes holds one example.
- **Spacing needs initial learning first.** Spaced and interleaved practice pay off after a
  student has reached criterion once (Rawson & Dunlosky, successive relearning). D43's mixed
  block cannot repair an acquisition that didn't happen inside the activity. Rosenshine's rule
  is guided practice until success is high (about 80%).
- **Independent practice at 4–8 items** is enough for well-prepared students and thin for the
  rest, so the DoL measures a skill some students never finished practising.

Review (spaced retrieval) and the DoL were already in line with the evidence and are unchanged.

*Ruled: 32, not 35.* At 35 the 50-minute period leaves about 5 minutes of mixed practice with
the sprint on: 3–5 items at 60–90 seconds each, too few to do the spacing job. At 32 it leaves
about 8–10. The 60- and 100-minute shapes have room either way.

*Rejected: keep 24 and give more skills a second part.* Cheap in calendar time (the free-day
count allows it), but it answers a different question. The evidence is about guided time
within one lesson; splitting an acquisition across two days adds a night's forgetting between
the worked example and the student's own attempt. Extra parts remain the right tool for skills
that hold more than one idea; that rule is a separate decision.

*Caveat recorded:* the Evertson/Rosenshine figure is correlational 1970s–80s research, not an
RCT. It is a strong signal, not a constant. The split below is a first value to recalibrate
against classroom data.

**D48 (ratified 2026-10-06). A skill's part count is set by its content: one part per idea.
Slack and free calendar days never earn a part. The count can go down as well as up.
Separately assessable ideas, and ideas that build on each other, are separate skills, not
parts, unless an idea is too small to fill an activity, in which case it stays inside a
neighbouring skill.** (amends D24's allocation rule for parts; §2, §6 and §10 amended)

*The gap:* thread-01's extra parts came out of the D24 slack audit, which distributed a
projected activity count, not a judgement about difficulty. The landing manifest kept those
allocations for thread-01 and left new threads to be allocated when stubbed, but nothing
says *by what rule*. Now that a full year shows 80–115 periods with no activity, "the
calendar has room" is a live temptation. D24 already rejected that reasoning for
consolidations ("earned by confusability, not spare slots"). This applies the same logic to
parts.

*Ruled:*

1. **One idea per part (the deciding test, applied at stubbing).** An *idea* is anything that
   needs its own worked-example sequence and its own fade. A skill's part count equals its
   idea count, and the stub lists the ideas by name. Several representations of one idea
   (table, graph, context) are one idea: they go into the example sequence as minimal pairs
   (§13), not into separate parts.

2. **Budget fit (the second test, applied at drafting).** If one idea's worked and faded
   sequence cannot fit `activity_defaults.phase_budget_min`, at the fade level its chain
   position calls for, the idea splits across parts, and the draft records why. This is
   where element interactivity counts: high-interactivity ideas show up as sequences too long
   for the budget. It is not a separate, judged test.

3. **The count runs in both directions.** The rule sets the number. A skill given 2 parts
   under the old 24-minute budget that now fits in one goes back to one. *Zan's reasoning:*
   time efficiency comes first. Being ahead of NCEA and writing extra material beyond it is
   the better problem to have than running short.

4. **Two skills, not two parts, when the ideas can stand alone.** If two ideas have different
   prerequisite sets, or are assessed separately (in NZC statements, NCEA, or the DoL), they
   are two skills. **Ideas that build on each other always count as skills:** when one idea
   needs the other, their prerequisite sets differ by definition, so the later idea is its own
   skill with an edge to the earlier one (as one-step and two-step equations already are).
   Parts therefore hold only ideas that sit side by side, sharing prerequisites, where neither
   needs the other; or one idea split by the budget (test 2). *Zan's reasoning:* the skill is
   the reference point teachers recognise, and it is more universally understood, so the
   graph should carry the distinction at the skill level where it is real. Consequences follow
   the existing rules: each new skill gets its own prereq edges (§2), a confusion between them
   attaches to both under the pair rule (§7), and the pair may earn a consolidation under D24.
   **Subject to the size floor (ruling 8).**

5. **Not grounds for a part on their own:**
   - the number of misconceptions (contrasts go in the example sequence and the practice
     bank);
   - how important the skill is;
   - free days in the calendar.

6. **The DoL on a non-final part covers only what has been taught.** Its primary-skill item
   tests the ideas taught so far (idea 1 on part 1, ideas 1–2 on part 2, and so on). The
   final part's DoL covers the whole skill. The review-pool item is unchanged.

7. **Classroom data is a review trigger, not an authoring rule.** If DoL results on a skill
   run low across classes, the first response is to review the activity. A part is added only
   if that review finds a second idea, or an idea that fails test 2. No threshold is set until
   there is data. When one is set, it is a graph key (D25), not prose.

8. **Size floor: an idea too small to fill an activity stays inside a neighbouring skill.**
   If a separately assessable idea could not fill an activity on its own (its worked sequence
   and practice would leave most of the phase budget empty), it does not become a skill of
   its own. It is taught inside the neighbouring skill it is usually taught with, as part of
   that skill's single idea or as a minimal-pair contrast, and the skill's label names both.
   *Zan's reasoning:* an idea that small isn't hard to teach, so a whole activity for it is
   low value, and time efficiency (ruling 3) comes first.
   - **The pairing happens in the graph, never in the activity.** Every activity still has
     exactly one primary skill (§2): the platform imports on one `skill:` key and the DoL is
     built around one primary skill. Two skills in one activity is not what this ruling
     allows.
   - Misconceptions for the small idea attach to the combined skill as usual (§7). Small is
     not the same as error-free: a small idea with a known misconception keeps it, and the
     contrast goes into the combined skill's example sequence.
   - Judged at stubbing, like test 1. If drafting shows the combined skill no longer fits the
     budget, test 2 applies and the skill takes a second part.

*Rulings record (6 Oct 2026):*

| question | ruling |
|---|---|
| Does the count run both ways? | Yes. Efficiency first; being ahead of NCEA is preferred. |
| Skill or part for separately assessable ideas? | Skill. Skills are the teacher-facing unit, and more universally understood. |
| Ideas that build on each other? | Skills, not parts (R1). |
| When to audit? | Y7 first, now, before any Y7 activity is drafted. Thread-01 as each chain reaches drafting (D38 order). |
| DoL on a non-final part? | Agreed: covers the ideas taught so far. |
| Ideas too small for an activity? | Stay paired inside a neighbouring skill (ruling 8). Pairing is at the skill level, not two skills in one activity. |

*Note (2026-10-06). The Y7 parts audit applies D48.* The audit is
`proposals/y7-parts-audit.md`, ruled and read end to end by Zan; it's in the graph at v0.17.14.
Y7 goes from 61 activities across 50 skills to 55 across 49, and total parts from 108 to 102.
Three points beyond the audit's text, ruled by Zan the same day on this side's review:
1. *Thread 01's edge.* `linear.slope.two-points` had `number.integers.additive-inverse` as a
   prereq (D45). It now points to `number.integers.subtract`, because slope from two points
   subtracts signed numbers. `ext.arith.signed` stays, as D45 ruled.
2. *Retired skill ids get a ledger.* `skill-ids-retired.txt` is append-only, like the fact,
   glossary and external-prereq ledgers. Check 4 (J) fails if a retired id comes back as a
   skill, a prereq or a chunking-plan entry. Its first entries are the audit's three
   retirements.
3. *Notice.* Retiring skills and moving misconception attachments is a platform-visible change.
   The platform reads the skill registry, and attachments reach the AI grader. So it gets a
   pre-merge notice, as well as the builder's notice line.

**D49 (ratified 2026-10-06). A teaching year is planned in period kinds. An activity period
runs D43's shape; every other period is one of five kinds: review, corrective, assessment,
transfer or buffer. The curriculum sets each kind's purpose, contents and default cadence; the
teacher places them.** (§18 new; `activity_defaults.year_plan` new)
Ruled by Zan 2026-10-06 on the builder's draft, accepting all five recommendations (Q1–Q5)
and this side's review points.
*The gap.* At one activity per single period, a Y7 class finishes the year's 55 activities
(graph v0.17.14) in about a third to two-fifths of its maths periods. At an assumed 35
effective weeks, Y7 has about 140 periods at 4 a week and 175 at 5 a week (the 380 half-day
minimum less events, assessment weeks and term edges: a working figure, not a sourced one).
That leaves roughly 85–120 periods with nothing planned, and the gap doesn't close as authoring
proceeds. D48 ruled that free days never earn a part; this entry says what they earn.
*Why the teacher places them.* Period boundaries, events and the order a class reaches chain
finals are classroom facts the data model can't see (`hook_contract.deployment`). The
curriculum supplies the kinds, their contents and a default cadence; the platform may suggest
the next one; the teacher decides.
*The five kinds:*
- **Review.** The whole period is D43 mixed practice, reaching further back in the graph than
  the daily block. It's the existing scheduler with a longer session, not a new engine; the
  fluency sprint still opens the period when it is on. Evidence: spacing (Cepeda et al. 2006),
  interleaving (Rohrer et al. 2020), the testing effect, and Rosenshine's weekly and monthly
  review; the strongest of the five. No authoring beyond the §17 banks already owed.
- **Corrective.** After a chain's final DoL, per student, on the mastery-learning cycle (Bloom;
  Guskey). A student whose chain DoLs and practice show a misconception gets that id's
  corrective: an explanation that differs from the lesson (Guskey's binding condition), then
  bank items tagged with that id. A student showing none gets the chain's discrimination items
  (§17), then harder mixed items (Q2). Evidence is moderate: Kulik, Kulik & Bangert-Drowns
  (1990) report about 0.5 SD on teacher-made tests; Slavin (1987) finds much smaller effects on
  standardised tests. A corrective is written once per misconception id, not per activity,
  because the id is the sensor (§7). It reads the auto-scored items and practice data, so it
  doesn't wait for rubric marking at chain finals (D35, D41).
- **Assessment.** The D43 class diagnostic, plus a cumulative test: a closed, auto-scored check
  across everything taught so far, from a separate item pool, kept apart from the practice
  banks and the DoLs (§17: a rehearsed item measures nothing). The test is a reading for the
  teacher in the curriculum's terms, not a grade; anything beyond that is the school's call
  (Q3).
- **Transfer.** Problem solving across skills, after fluency and never during acquisition (§1),
  because of the expertise-reversal effect (Kalyuga et al. 2003; Kirschner, Sweller & Clark
  2006). Rationed: at most one per thread per term, and only in a term where a chain of that
  thread has finished (Q4).
- **Buffer.** Explicitly unplanned. If it comes to less than the floor in `year_plan`, the
  cadence is too dense for that timetable.
*Not filled:* projects, games without retrieval, and unstructured catch-up. The teacher keeps
the right to teach a period their own way; the curriculum supplies no material for it.
*Cadence is graph keys (Q5):* `activity_defaults.year_plan` holds the kinds, the review share of
periods (Q1: a share, so it scales with the timetable; teachers are told "about weekly" as
guidance), correctives per chain, assessments per term, the transfer ceiling and its condition,
and the buffer floor. §18 cites the key and states no values (D25).
*Y7 at the default cadence, as a working estimate* (35 weeks; at the time of ruling the review
default was weekly, 35 periods; under the share key it is 28 at 4 a week and 35 at 5 a week):
activities 55–60 (up to 60 if the audit's test-2 flags split), review about 28–35, correctives
19, assessments 8, transfer 10–14. Under the share key the buffer is about 11–20 periods at 4
a week and 39–48 at 5 a week (under the draft's weekly default it was 4–13 at 4 a week).
Activities are under half the year by design.
*Stated dependency (this side's review):* review and corrective periods both run on §17 practice
banks, which no chain has yet, and review runs on the platform's mixed practice, which waits on
two chains with ratified banks. Until banks exist, neither kind can run. Chain 1's banks, then
the Y7 chains' banks, are therefore on the critical path for open periods.
*Curriculum obligations created:* correctives, one per misconception id, written per chain after
its activities and bank (66 ids at Y7, each needing a genuinely different explanation; a
commitment comparable to the activities themselves); a cumulative test pool per year level,
separate from banks and DoLs; transfer tasks per thread per term, after that thread's first
chain finals. Review periods add no authoring.
*Platform wishes*, as pointers after merge: a full-period mixed session; bank items retrievable
by misconception id and a corrective session that routes each student; a termly cumulative test
session from a separate pool; a way to mark a transfer task; and, the most optional, a teacher
year view that reads `year_plan`.
*Sources:* Cepeda et al. (2006); Rohrer, Dedrick, Hartwig & Cheung (2020); Rosenshine (2012);
Bloom (1968, 1984); Guskey (2007); Kulik, Kulik & Bangert-Drowns (1990); Slavin (1987);
Kalyuga, Ayres, Chandler & Sweller (2003); Kirschner, Sweller & Clark (2006).


**D50 (ratified 2026-10-07). Every activity carries a short teacher guide: a few authored lines on
what only the author knows. Everything else a teacher needs about the activity is generated by the
platform from the graph and the activity file, never written into the guide.** (§19 new;
`activity_defaults.teacher_guide` new)
Ruled by Zan 2026-10-07 on the builder's draft, accepting all three recommendations (Q1: a guide
is required for approval; Q2: `max_words` starts at the draft's first value; Q3: guides wait in the
catalogue). The platform gave no hold (B-98, platform main 6c946e0c).
*The gap.* An activity is written for the student. What the teacher needs to run it lives in three
places the teacher can't see: the activity's own reasoning (why the examples come in this order),
the drafting notes (where students go wrong, what to cut when time runs short) and the decision log
(why the review asks what it asks). The platform shows teachers per-question keys only: `answer:` and
`solution:` on free-response items, and the answer key. It drops every `x_` key on import. So a
teacher who didn't write the curriculum gets the student's view plus an answer key. That's enough to
mark the activity, but not enough to teach it the way it was designed.
*Why most of a guide is not authored.* D3 and D25 rule that derivable state is derived, never
hand-declared. Most of what a lesson-plan template asks for is already recorded:

| what the teacher needs | where it already lives |
|---|---|
| objectives | the activity's `objectives` fence |
| primary skill, prerequisites | `skill:`, the graph |
| what the review retrieves | `x_review_skills`, the graph |
| misconceptions this activity senses, and the feedback each one triggers | the `:: mis.*` bindings and their feedback text |
| the hook that opens the day | the chain's hook pool, `connects_to` |
| beat timings | `activity_defaults.phase_budget_min`, `chain_rules` |
| the DoL's rubric and level tags | the `shortanswer` rubric, `x_dol_rubric_levels` |
| glossary words | `[[term]]` references |

A hand-written copy of any of these drifts the first time the activity is revised, and stale
guidance that looks official is worse than none. So the platform generates that part of the teacher
view, and the guide holds only the rest.
*Ruled:*
1. **What the guide holds.** Only what the activity file and the graph can't show. Its sections,
   in order, are named in `activity_defaults.teacher_guide.sections`:
   - **The sequence:** the one idea, and what each change between examples is for (§13). One
     sentence per change that a teacher should point out aloud.
   - **Watch for:** what a teacher will see in the room at each beat that the auto-scoring can't
     see, and what to say. Name the misconception id where there is one; never restate its
     feedback text, which the generated view already shows.
   - **If time runs short:** the cut order, from the activity's own notes. The faded beat is never
     cut (§10), and neither is the DoL.
   - **Marking** (only when the DoL has a rubric): what earns each line, in the reasoning, not the
     prose (D41). This section is locale-bearing, like the DoL it marks (§8): when the DoL swaps,
     it swaps with it. Every other section is locale-neutral.
2. **Short by rule.** A guide stays under `activity_defaults.teacher_guide.max_words`. The cap is
   the guard against a guide turning into a second copy of the activity. A guide that can't fit is
   restating something the platform should generate, or the activity is carrying two ideas (§5).
   The cap is a first value, to be recalibrated after the first chain's worth of guides.
3. **Written with the activity, read with it.** The guide is drafted in the same pass as its
   activity and is part of the D6 end-to-end read: an activity is not approved without its guide.
   *Why a gate and not an option:* the authoring-order note in `chain-hooks.md` already found that
   a thing nothing requires gets written last and badly. A guide written at approval time, from
   fresh drafting notes, costs minutes; one written later costs a re-read of the whole activity.
4. **Keyed to the activity, not the skill.** A guide carries the activity's `key:` and is
   rewritten whenever its activity is. This doesn't break invariant 2 (durable data references
   skill ids), because a guide isn't durable data: it is disposable with its activity, like the
   activity's own text.
5. **Teacher voice, §11 otherwise unchanged.** Written for a colleague who knows the mathematics and
   hasn't read the decision log. No rule citations (§-numbers, D-numbers) in the guide: those are
   for reviewers. Mathematical words in full; no `[[term]]` markup.
6. **Where it lives until the platform shows it.** Nothing in the shipped format carries
   teacher-only activity text (§9). An `x_` meta key is single-line and dropped on import, and an
   unknown fence imports as plain text, which would show the guide to students. So a guide is
   never written into an activity file before the platform's teacher-only field ships (B-98).
   Until then, guides live in the catalogue as one file per activity under
   `.guides/<chain folder>/<activity key>.md`, with front matter `activity: <key>`, and land with
   their activity. The leading dot keeps the importer's file walk from reading them (the same rule
   that hides `.docs/`; confirmed in B-98 as the catalogue's only directory walk). When the
   platform field ships, the guides move into it mechanically, and this paragraph is amended.
7. **Chain-level guidance is generated, not authored.** A chain view needs the hook pool with its
   notes, the activities in order, and, once D49's correctives exist, the corrective for each
   misconception. All of it is already in the graph or the corrective files. No chain guide is
   written by hand.
*Activities that already exist.* Chain 1's four activities (`801-chain.rate.proportional`) predate
this entry. Their guides were written from their review notes and checked against the imported
files (every item number in "If time runs short" matches). The consolidation's guide is keyed
`act.rate.putting-it-together`, the live key: `act.rate.proportional-consolidation` is a deleted
platform row and is never reused (B-98). The two triangle activities' guides were drafted with
them and land with them.
*Not done:* a teacher's manual, slide notes or a scripted lesson. The worked and faded blocks
already carry the narration in teacher-speakable form (§5, §11). The guide adds only what a script
can't: what to watch for and what to give up when time runs short.
*Cost, accepted knowingly.* One more short file per activity: about 100–200 words, drafted from the
review notes that already exist, so most of the cost is splitting notes rather than writing new
ones. At Y7 that's 55 guides.
*Check.* `scripts/check_guides.py <catalogue> --graph curriculum-graph.json`: every activity in the
catalogue has a guide at its path, and every guide has an activity; each guide's `activity:`
matches its file name; each guide has the sections `teacher_guide.sections` names, in order, and
only those; no guide exceeds `max_words`; a guide whose activity has no rubric has no Marking
section, and one whose activity has a rubric has one. The cap and the sections are read from the
graph, never restated (D25). The catalogue has no CI of its own, so the check runs against the
catalogue folder before every batch import, beside `--strict`; this repo's CI runs it against a
fixture catalogue so the script itself can't rot.
*Platform.* Pre-merge notice C-79; no hold (B-98). The asks, filed in the platform's TODOS
(platform cb9e6fde) with their triggers: a teacher-only activity field that imports from the
activity file and is never served to students (the `answer:`/`solution:` rule, at activity level);
a generated teacher view of each activity, assembled from the sources in the table above, with the
guide beside it; a generated chain view (ruling 7), which also waits for D49's correctives. The
field's format is the platform's to design and comes to this side as a proposal. This side asks
only that a guide can be written in the activity file, so the two can't drift apart, and that a
teacher can open it from the activity and on the printed teacher copy.
*Amendment (2026-10-07, same day): the guide moves into the activity file.* The platform shipped
its teacher-only field as a ```` ```teacher-guide ```` fence (B-100, B-101; live per B-102,
platform main 1cb7f0a3; the pin bump that lists it under `exempt_fences` is separate). Ruling 6's
interim home is retired: a guide is the activity file's ```` ```teacher-guide ```` fence, one per
file and last in it, so the student content reads top to bottom first
(`activity_defaults.teacher_guide.home`). The fence is ordinary markdown. Headings, paragraphs,
lists, maths, bold, italic and code survive; anything else is dropped. Money is written `\$`, as
in the body. The platform checks only that the fence parses. Sections, their order, the cap and
the Marking condition stay with `scripts/check_guides.py`, which now reads the fence and fails
on a missing, doubled or non-final fence and on any `.guides/` folder left in the catalogue.
Chain 1's four guides moved into their activity files the same day. A guide still never goes into
a file before the platform's field is live. That condition is met, so the triangle drafts carry
their guides as fences.

**D51 (ratified 2026-10-07). The curriculum supplies printed assessments a school can report: a
termly exam and a short quiz about every two weeks. Both are authored as seeded templates and
printed in several forms, each with its own answer key. They come from their own item pools, map
every item to a skill so results can be reported by strand, and allow no graphing calculator at
Y7–10. On-screen testing is not designed for.** (amends D49's *Assessment* kind and its Q3; §18
amended; `activity_defaults.assessment` new; `teacher_guide` gains an assessment shape; threads and
one skill gain `strand`; check 4 K new)
Ruled by Zan 2026-10-07 on the builder's draft: the exam-and-quiz pattern, paper, four forms,
calculators and design-for-any-reporting in the draft's brief; the grading defaults, descriptor
reporting and practice link (rulings 7, 10, 11); then, on this side's review, five fixes (an
assessment guide shape, a reporting strand for every Y7–10 skill, §18 citing keys, calculator bands
listed as banned, D49's on-screen test wish withdrawn), the draft's open points 1–3 and 5 (seeded
forms; quizzes in the practice minutes; no reasoning items on quizzes; the first numbers), its open
point 4 dropped as superseded by ruling 10, and `type: quiz` / `type: exam` (B-107). The platform
gave no hold (B-107, platform main 2ed624eb).
*The gap.* D49 made the cumulative test "a reading for the teacher, not a grade", and left anything
beyond that to the school. But a teacher has to report, and nothing in the curriculum produces a
mark that can be reported. The DoLs are two-item exit checks, the banks are practice and the
diagnostic is a reading by design.
*Why paper.* An on-screen test in an ordinary classroom can't stop a student opening another tab,
and a lockdown browser is a large build for a small platform. Paper needs what the platform already
ships: authored print with a name/date header and work space, and an answer-key copy. It also makes
monitoring a room easy. The cost is hand marking until scan grading exists (ruling 9).
*Why quizzes as well as an exam.* Zan's reason is measurement: more marks make a more reliable
grade, and no single day decides it. The learning case is real but smaller here than in most
courses. Classroom quizzing has a medium effect on achievement (Yang et al. 2021, 222 studies,
g ≈ 0.50), but most of the gain comes from having some tests rather than none, and returns fall
quickly after that (Bangert-Drowns, Kulik & Kulik 1991). This curriculum already gives daily
retrieval (review, DoL, mixed practice), so a quiz adds mainly a mark and a check, not much new
learning. That's why quizzes are short and fortnightly, not weekly.
*Ruled:*
1. **Two instruments.**
   - **Exam:** one per term per year level (`assessment.exam`), in a D49 assessment period,
     fitting inside one period. It covers everything taught to the end of the term, weighted
     toward that term (the term-1 exam has no earlier terms, so all its weight is on term 1).
   - **Quiz:** about every two weeks (`assessment.quiz.every_weeks`). It covers the chains finished
     since the last quiz, plus a few items from earlier chains for spacing. It runs in the minutes
     the period shape gives to the fluency sprint and mixed practice that day (§17), so it costs no
     teaching time.
2. **Seeded templates, printed forms.** Each item is written as a template whose numbers come from
   seed lists, like the §17 banks, with the same exactness rules. The platform prints each form from
   its own fixed seed, with its own evaluated answer key; its print route already does this
   per test, separately from the per-student screen seed (B-107). So several forms cost about the
   same to author as one.
   - Items keep the same order on every form, so marking follows one layout; numbers, contexts and
     multiple-choice order differ.
   - Figure items can't be seeded yet (figure labels aren't a seeded field), so a figure item is
     the same on every form. Keep figure items to a minority of each test.
   - The seeds are fixed per test, never per student. A printed copy and its key must match, and
     per-student values don't survive a photocopier.
   - Seed lists are checked over every combination before a test is approved, as bank templates
     are.
3. **Their own pools.** Exam items and quiz items come from separate pools, and neither ever reuses
   a bank item, a DoL item or each other's items (§17: an item a student has seen measures recall
   of that item). A quiz is not a preview of the exam.
4. **What goes on them.** Items that work on paper and mark quickly by hand:
   - mostly short answers with working space, with units where the question has a context (§8);
   - multiple choice only where the distractors diagnose a named misconception;
   - figures and charts as in activities; graph-drawing items on a printed grid, with the correct
     graph on the key;
   - on the exam only, a few reasoning items ("explain", "is this claim right?") with a short
     rubric (`assessment.exam.reasoning_items_max`). At Y7–10 these stay a small share, for D41's
     reason: written justification measures writing as much as mathematics. Quizzes have none, so
     they mark in minutes;
   - nothing that only works on screen (drag to plot, drag to order).
5. **Calculators.** No graphing calculator on any Y7–10 assessment or activity
   (`assessment.calculators.graphing_banned_bands`): it does the task the item exists to test
   (plotting a line, finding an intercept, checking proportionality).
   - **Exams** have two sections: calculator-free (facts, mental strategies, reasonable written
     methods), then a section allowing a basic or scientific calculator, for items where the
     arithmetic isn't the point (239 × 573, a messy contextual rate).
   - **Quizzes** are calculator-free unless an item is in the calculator section of its skill's
     activity.
   - **Activities** keep setting `calculator:` per skill (`off` while the arithmetic is the skill,
     `scientific` when it isn't), never `graphing` at Y7–10. The platform takes the calculator only
     from that line, never from the course (B-107).
   - *Evidence:* meta-analyses don't find long-term harm to operational skills from calculator use
     (Hembree & Dessart 1986, 79 studies; Ellington 2003). The exception is while basic facts are
     still being learned (grade 4 in Hembree & Dessart), which is why the calculator-free section
     stays and why D43's fact work is calculator-free. The graphing ban rests on validity, not on
     harm.
   - *Open, for later:* NCEA externals allow an approved calculator. Before the Y11 chains are
     drafted, check what NZQA approves and make sure students have practised with it.
6. **Marking.** Every assessment has an answer key per form (the platform prints it) and a
   marking guide in its teacher guide (D50), in the assessment shape
   (`teacher_guide.assessment_sections`, `assessment_max_words`): marks per item, method marks,
   partial credit, and the common wrong answers with the misconception each signals. A quiz's guide
   also has the practice link (ruling 11). Each assessment has a fixed total. An activity's
   sections don't fit a test (it has no example sequence), and a test's marking guide doesn't fit
   an activity's cap.
7. **Reporting in the national descriptors, by strand.** From 2026, Years 0–10 maths is reported
   at least twice a year on five descriptors (Emerging, Developing, Consolidating, Proficient,
   Exceeding), judged against year-level Progress Markers in six strands. From 1 Jan 2027 the
   regulations require progress by strand in the report.
   - Every item names one skill (`x_item_skills`, in item order), and every Y7–10 skill resolves a
     reporting strand: its own `strand` if it declares one, else its thread's. Check 4 K enforces
     this, and that the strand is one of the skill's NZC phase strands where it has any. *Why not
     derive it from `alignment.nzc_phase` alone:* seven Y9–10 skills (`linear.form.*`,
     `function.*`) have no NZC statements, and one has statements in two strands. Thread-level
     strand with a skill override covers all of them with eight thread values and one override
     (`rate.unit-rate`, number in the rate-of-change thread).
   - Each assessment comes with a class results sheet: one row per student, one column per strand.
     A descriptor guide per strand says what each descriptor looks like in that strand's scores.
   - The guide is guidance for the teacher's judgement, never an automatic cut score: the
     descriptor is an overall teacher judgement from several sources, and the Ministry and NZCER both
     say so. The same score reads differently mid-year (below Proficient can be on track) and at
     year end (Proficient is the goal), so the guide gives both readings.
   - Where a school runs PAT, NZCER's published Proficient thresholds (PATM 65.3 at Y9, 70.8 at Y10)
     sanity-check the guide.
   - An alternative view maps the same results to N/A/M/E, because some schools grade junior tests
     that way (Botany Downs).
   - Exams and quizzes are evidence for the judgement, alongside the school's own tools (SMART, PAT)
     where it runs them. Their windows (Term 2 and Term 4, weeks 1–5) are left clear of exams.
   - *Source:* `docs/research-school-assessment-2026-10.md` (Ministry, NZCER and eleven schools,
     7 Oct 2026).
8. **The diagnostic stays a reading.** The start-of-term class diagnostic is unchanged (D43, D49).
   Exams and quizzes are the reportable instruments.
9. **Scan grading is the long-term path, and nothing waits on it.** Seeded forms are what a scan
   workflow needs: each printed page carries its form number, so a scanned page can be marked
   against the right key. The platform's photo-grading design already plans this (designed, not
   built). Until it ships, the teacher marks by hand against the key and records marks in the
   school's system.
10. **Recommended grading defaults** (`assessment.grading_defaults`). How a school grades is its
    own call. These are the defaults the curriculum recommends to a teacher who has none, from the
    grading research (Brookhart, Guskey et al. 2016; Butler & Nisan 1986; Carey & Carifio 2012;
    Kulik, Kulik & Bangert-Drowns 1990):
    - **Achievement only.** The grade or descriptor comes from exams and quizzes. Effort,
      completion and behaviour are reported on their own line (work habits or learning
      attributes), never mixed in.
    - **Practice is never graded.** That covers activities, DoLs, banks, mixed practice and
      homework. Practice targets about 80% success, which only works when mistakes cost nothing.
    - **The exam weighs more than the quizzes,** because the exam measures what students kept weeks
      later and a quiz comes days after teaching. Weights are set explicitly; by raw marks, the
      quizzes would outweigh the exams.
    - **One quiz resit,** on a different form, after the student completes that chain's corrective
      (ruling 11). The higher score counts. Exams aren't resat: they are the cumulative check.
    - **No zeros averaged in.** A missed quiz is recorded as missing and sat later on another form.
    - Teachers translate these into descriptors per ruling 7, not into a percentage.
11. **Making the link between ungraded practice and quiz results.** Students are not left to infer
    it, because the ones who most need the link are the least likely to draw it: novices misjudge
    their own learning, and a failed quiz is more often read as "I'm bad at maths" than "I skipped
    the practice". Four parts:
    - **Daily work is classwork.** The activity, the number facts practice and mixed practice
      happen in class with the teacher present. Ungraded doesn't mean optional, and homework stays
      optional (§17).
    - **Quiz items look like practice items.** Each quiz template is the same item type as bank
      items on its skill, with new numbers and contexts (still never a bank item, ruling 3). The
      quiz's teacher guide names one practice item and the quiz item it became, to show the class
      after marking.
    - **Students see their own data.** After each quiz, each student gets their practice record
      for the quiz's skills beside their quiz score, and the class sees an anonymous chart of
      practice done against quiz score, described honestly as a correlation.
    - **The corrective is the price of a resit** (ruling 10). Practice earns a better grade without
      itself being graded.
12. **Files and release.** An assessment is a catalogue file whose ```meta says `type: quiz` or
    `type: exam` (`assessment.type_field`). No such file is imported until the platform ships the
    two values (B-107); the trigger is before the first assessment file is drafted. An assessment
    is printed from its draft and never published or shared: any signed-in student can open a
    published activity by its id (the platform's standing OV-9 ruling), and the print route reads
    the draft, so an unpublished test never reaches a student. A release gate is needed only if a
    test is ever taken on screen, which this entry doesn't design for.
*D49 amended.* D49's *Assessment* kind and its Q3 ruling made the cumulative test an auto-scored
reading only. The exam replaces it, and `year_plan.assessment_per_term.cumulative_test` now points
to `assessment.exam.per_term` rather than holding a second copy (D25). The platform has withdrawn
D49 wish (3), the on-screen auto-scored test session (B-107).
*Not done:* on-screen testing, a lockdown browser, a test after every chain, and per-student seeded
paper copies.
*Cost, accepted knowingly.*
- **Authoring,** per year level per year: a termly exam and about a quiz a fortnight, so roughly
  200 item templates, each checked over its seeds. A term's exam and its quizzes can't be written
  until the chains they test are drafted.
- **Hand marking** until scan grading ships: about 10 minutes a class per quiz with an answer-only
  key, about an hour a class per exam.
- Y7 first, in step with its chains.
*Platform asks* (C-85; their state per B-107, each filed with its trigger):
1. Print form k from fixed seed k, with its own key: built (forms A–D). Owed: the form number on
   every page, and later a code a scanner can read.
2. Assessment files hidden from students: not needed (ruling 12).
3. Assessment print layout: the header lines exist. Owed: a cover page, marks beside each item,
   and a page break before the calculator section, in one design pass when the first quiz or exam
   is drafted.
4. `calculator: graphing` kept for senior use, never inferred from the course: built.
5. Later: scan grading per the photo-grading design, reading the form number, with per-item scores
   so results can be reported by skill. Importing `x_item_skills` rides with 5 or 6.
6. A per-student practice record for a set of skills, printable beside a quiz score, plus a class
   chart of practice against quiz score (ruling 11). Trigger: mixed practice's gate.
7. Corrective completion visible to the teacher per student and misconception, so a resit can
   be conditional on it (ruling 10). Trigger: the first corrective drafted.
8. `type: quiz` and `type: exam`, before the first assessment file is drafted.

**D52 (ratified 2026-10-07). An activity's tags are glossary terms: three to six per activity,
written exactly as the glossary writes them.** (§11 amended; `activity_defaults.tags` new;
`scripts/check_tags.py` new)
Ruled by Zan 2026-10-07, on the platform's note (B-117) that the Activity Bank shows `tags:` to
every teacher as filter chips.
*The gap.* Tags were a filing aid nobody saw, and they drifted: chain 1 used both "proportional
relationship" and "proportional relationships" (two chips for one idea), and the six imported
activities carried process words ("classify", "consolidation"), bare numbers ("180 degrees") and
an equation ("y = kx"). A teacher filtering the Bank sees every one of those as a separate topic.
*Why the glossary.* It is already the curriculum's single list of topic words: lowercase,
singular, NZ-spelled, one id per term, retired rather than renamed (D40). Drawing tags from it
makes them consistent by construction and checkable, and a topic that deserves a chip but has no
term gets a glossary entry first, which a student can use too. The cost is that a chip can't be
broader than the glossary: there is no "triangle" chip, only the six named triangles.
*Ruled:*
1. Every tag in an activity's ```meta `tags:` is a `term:` in `glossary.md`, character for
   character.
2. Between `tags.min` and `tags.max` tags, no repeats. Pick the terms a teacher would search for:
   the skill's own vocabulary first.
3. Assessment files (`type: quiz|exam`) are exempt: the Bank never lists them (D51 ruling 12).
4. `scripts/check_tags.py <catalogue> --graph curriculum-graph.json --glossary glossary.md` runs
   beside `check_guides.py` before every batch import; CI runs it against the fixture catalogue.
*Done the same day:* the six imported activities' tags were rewritten to the rule in the
catalogue (only their `tags:` lines changed), for the next import.

**D50 note (2026-10-08). Chain hook pools are generated for the platform's teacher view, and hook
ids are permanent.** On the platform's proposal (B-124, Zan's platform ruling of 2026-10-08) for
D50 ask 3's hook slice: a teacher-only chain page showing the hook pool, with per-class "used"
marks. Students never see hooks. Contract agreed in C-97:
- `hook-registry.json` is generated from `chunking_plan.chains[].hooks` by
  `scripts/generate_hook_registry.py`, with the fact-scope registry's header and revision rule.
  Chains without a pool are omitted; hooks keep their authored order (opener first);
  `connects_to` carries each skill's graph label; prompts and notes are plain text (the generator
  refuses markup). CI fails on a diff.
- Only approved hooks are in the graph (`chain-hooks.md` and the concept banks are the holding
  pen), so the file has no status field.
- A catalogue folder is `<ordinal>-<chain_id>` (D46; check 4 F), the join the platform uses.
- A hook id is never reused once it has been in the graph or was cut at screening.
  `hook-ids-retired.txt` is the append-only ledger; the generator fails if a ledger id reappears.

**Note (2026-10-10). The builder's draft tools live in the repo, and drafts are built from
sources.** On Zan's request; the builder agreed the layout and supplied three fixes; the platform
answered the two source questions (C-107, B-140). Ruled by Zan the same day: the
source-to-catalogue comparison runs locally before each import, not in CI.
- `tools/lint_draft.py`, `tools/check_figures.py` and `tools/check_bank.py` are the single
  copies. The lint reads its allowed fences from the pinned capability facts (the union of every
  `reached_by.fence` and `exempt_fences`, complete by the platform's CI: B-140), so no second list
  can drift. The figure check still mirrors the platform's figure grammar, with a comment naming
  the source, until the platform publishes it as data (filed on its side; queueing it is Zan's
  call).
- Each generated chain has sources at `drafts/<chain folder>/*.src.md` and a figure module in
  `tools/figs/`. The sources for parallel-lines and area-volume were recovered from the catalogue
  files themselves (not the builder's drafts, which predate the D52 tag and guide edits) and
  rebuild them byte for byte. Answers files are a build output and are not committed.
- `python3 tools/build_drafts.py --check <catalogue>` runs before every batch import, beside
  `check_guides.py` and `check_tags.py`. An edit made to a catalogue file during a read goes into
  its source file; otherwise the check fails before the import.

**D43 amendment (2026-10-20). How mixed practice is scheduled: steps, the pool, session fill,
"struggling", and worked solutions.**
Ruled by Zan 2026-10-19, on the platform's twelve asks for its mixed-practice design pass (B-185;
the platform's record is `docs/design/mixed-practice.md`, MP-1 to MP-15 and ER-1 to ER-14).
Answered in C-145 and accepted in full by the platform in B-186 (2026-10-20). The values land as
seven `activity_defaults.mixed_*` keys, guarded by check 4 L. This entry fills §17's undefined
"expanding intervals" for skills and the bank's solution rule, as the 2026-10-06 entry did for
facts.
1. *Intervals.* `mixed_step_intervals` = [1, 3, 7, 14, 28] calendar days, in the class teacher's
   timezone, as the sprint's. Not the sprint's [1, 2, 4, 8, 16]: the best gap grows with how long
   the learning must last, roughly 5–20% of that span for tests weeks to a year away (Cepeda, Vul,
   Rohrer, Wixted & Pashler 2008), and skills must hold to the term exam (D51) and to NCEA. The
   shape is expanding because the early, short gaps catch fast forgetting cheaply; expanding gaps
   show no reliable long-term advantage over equal gaps (Balota et al. 2006; Karpicke & Roediger
   2007; Latimier, Peyre & Ramus 2021), so reaching long gaps is what matters. The top step is
   maintenance: it recurs every 28 days until the year ends, because exams are cumulative. Five
   steps suffice: successive relearning finds most of the benefit in about three successful spaced
   retrievals (Rawson & Dunlosky).
2. *Step rule.* The whole practice day is judged per (class, student, skill), as the platform's
   ER-6. A day with every first try right moves the skill up one step, at most once a practice day.
   A day with any wrong first try moves it **down one step** (`mixed_wrong_drop` = 1), not to step
   0 as in the sprint. A skill item is a multi-step procedure with fresh numbers, so one miss is a
   noisier signal than a missed fact; a reset would bring the skill back daily and crowd out other
   due skills; and relearning after forgetting is faster than first learning. A default to
   recalibrate against classroom data, as the sprint's drop was. Discrimination banks keep their
   own step (ER-11) under the same intervals and rule.
3. *The pool.* A skill enters a student's pool on the practice day after **that student** first
   checks an activity whose primary `skill:` is that skill. This reverses the platform's ER-10
   (the class's first check). One student working ahead must not open a skill for the class:
   practice before initial learning fails D47's "spacing needs initial learning first" and §17's
   80% target. An absent student gets no practice on the skill until they check its activity; the
   missed activity is the catch-up. A future "mark as taught" applies to students present, never
   the roll. "Skills taught to this point in the sequence" (§17) means skills actually taught:
   skipped skills, `supporting_skills:` and earlier-year skills never taught here do not enter.
   Prerequisite gaps reach mixed practice through the diagnostic (§17).
4. *Session size and fill.* `mixed_items_per_session` = 6, from the 50-minute shape (about 8–10
   minutes at 60–90 seconds, rounded down for transitions); longer periods take a larger count
   through the platform's per-class setting (MP-8). That is arithmetic, not a research figure.
   A session fills in this order:
   - skills on their first spaced retrieval (taught the previous practice day), then backlogged
     skills, at most `mixed_new_skills_per_session` = 2 new skills a session. The first relearning
     gives the largest single gain. A bank ratified after its chain was taught drains at the
     teaching pace: backlogged skills enter at step 0, in chain order;
   - due skills, lowest step first, ties to the most overdue;
   - at most `mixed_max_discrimination` = 1 discrimination item, when eligible and due. It is
     eligible only when ALL its `discriminates` skills are in the student's pool.

   One item per skill per session: a second is massed practice. A session with fewer due skills
   than its size ends early, as the sprint's does. Items from confusable skills sit next to each
   other (D24, §14), because the interleaving effect comes from choosing the method on ordinary
   problems (Rohrer, Dedrick, Hartwig & Cheung 2020); never two in a row from one skill where
   avoidable. Within a skill, templates rotate in plain order, skipping the last one seen:
   varied practice supports transfer (Paas & van Merriënboer 1994). Weighting towards a student's
   misconceptions belongs to the Corrective period (§18), not daily practice.
5. *Discrimination credit.* A discrimination answer moves no skill step. A wrong choice shows the
   student picked the wrong method, not that they cannot do either skill. It is kept as the
   per-(class, student, discrimination bank) record that §18's Corrective period reads. No format
   change.
6. *Struggling* (the teacher's class view): fewer than `mixed_struggling_min_right` = 3 of the last
   `mixed_struggling_window` = 5 first tries on a skill right. A student truly at §17's 80% is
   flagged about 6% of the time (binomial); a student at 50% surfaces within a few windows. A
   statistical choice, not a research cut-off; recalibrate on classroom data.
7. *Worked solutions* (§17 bank rule, new). Every procedural item carries a worked solution of
   2–4 lines in its seeded values; every fixed item, its answer plus one line on why. Showing the
   correct answer after an error is the minimum (Pashler, Cepeda, Wixted & Rohrer 2005; Butler &
   Roediger 2008); for multi-step problems, feedback that shows the steps helps more (Shute 2008;
   van der Kleij, Feskens & Eggen 2015). Owed: chain 1's 17 items without a `solution` are
   retrofitted before the gate.
8. *Graded toggle* (the platform's MP-9, the author's ruling there). "Practice is never graded"
   stays the default. When a teacher turns grading on, the score is right ÷ items **planned**,
   shown with "answered n of N", labelled "practice score" and kept apart from attainment grades.
   Right ÷ answered would reward leaving hard items. Sessions are adaptive, so the score does not
   compare students. Grades lowered achievement and motivation compared with comments in a
   meta-analysis of school students (Koenka et al. 2021), which is why the default stays off.
9. *Named departure* (the platform's MP-11). Mixed v1 carries no fluency facts, though D43 says
   students below criterion "still get fluency items, inside their own mixed practice". Until it
   lands, a below-criterion student in a class with the sprint off gets no fluency work. Trigger:
   the first class to switch mixed practice on while its sprint is off.
10. *55-minute periods.* A row is added to §17's shapes: fluency 5 · hook 2–3 · activity (cap) ·
    mixed ~13–15 (about 9–10 items). Recorded now because the author's school runs 55-minute
    periods; the build direction that follows from his placement is a separate decision, pending
    the school's schemes.
*The gate is unchanged:* the platform builds nothing until a second chain's bank is ratified. It
will be a Y9-or-above chain, named once the school's schemes arrive; chain 1 (Y8) counts towards
it as prerequisite review.
*Sources:* Balota, Duchek, Sergent-Marshall & Roediger (2006); Butler & Roediger (2008); Cepeda,
Vul, Rohrer, Wixted & Pashler (2008); Karpicke & Roediger (2007); Koenka et al. (2021); Latimier,
Peyre & Ramus (2021); Paas & van Merriënboer (1994); Pashler, Cepeda, Wixted & Rohrer (2005);
Rawson & Dunlosky (successive relearning; review in *Current Directions in Psychological
Science*, 2022); Rohrer, Dedrick, Hartwig & Cheung (2020); Shute (2008); van der Kleij, Feskens &
Eggen (2015).

**D43 amendment (2026-11-04). Period shapes as keys, and exhausted sessions (amends §4, §17 and
item 4 above).** Zan's rulings, with the curriculum project's view, on the platform's period
assembly design (PA-1 to PA-12; C-180 to C-183, B-237). "Runs premade" in D43 is about content, so
period assembly is a convenience and not a D43 obligation.
1. *Keys.* `activity_defaults.period_shapes` holds §17's table, with its rules beside it.
   `mixed_seconds_per_item` = [60, 90] converts minutes to items; suggested sizes use 90, which
   gives about 6 items at 50 minutes, 9–10 at 55, 12–13 at 60, and 8 per block on a double. Both
   are mirrored in `practice-registry.json` (B-241), for the teacher's suggested-size line only;
   the scheduler reads neither. Item 4's default of 6 and the per-class setting don't change.
   `duration_min` (the §10 cap, which period_shapes names as a string) is mirrored too (B-247),
   so the importer can warn when an activity's `minutes:` is above it; the scheduler doesn't read it.
2. *Hook.* §17's order stands: fluency, hook, activity, mixed. §4 now says the hook comes before
   the day's activity.
3. *Exhausted sessions.* A second or later session the same day tops up to its size once due skills
   run out, one item per skill: due skills, then not-yet-due skills (stalest first), then skills
   already practised today. A first session still ends early (item 4).
4. *Early items.* A not-yet-due item changes the schedule only when wrong.
   - Right: no step up, and the due date stays. A day with any early attempt can't step up.
   - Wrong: drops a step.
   - Skipped: doesn't drop a step, because the session added the skill to fill itself, but still
     shows as a skip.
5. *Two readings per skill.* The last scheduled practice sets the due date. The last practice of
   any kind sets staleness and "practised today". The platform derives both from its attempts, with
   no new stored date (B-237).
*Why.* Early retrieval is less efficient than retrieval at the scheduled gap (Cepeda et al. 2006)
but better than none (the testing effect; Adesope, Trevisan & Sundararajan 2017). No step-up keeps
the cost to that.

---

## Ratified 2026-10-20 and 2026-10-21 (school-first overhaul, C-147 to C-154)

Ruled by Zan item by item from three drafts held in the Claude project: the decision draft
"school-first sequencing and hook concept banks per unit", the Y9 algebra chain stubs (now
`proposals/y9-algebra-chain-stubs.md`), and the Modern Classroom wishlist. D53 and D54 are taken
elsewhere; this series starts at D55. The working list with each ruling's wording is
`proposals/overhaul-decision-items.md`. Platform letters: C-147 to C-154; answers B-195 to B-198.

**D55 (ratified 2026-10-20). Authoring follows the school's programme: Y9 first, a school unit
at a time. The school's schemes are the scope authority and the NZC is the alignment reference.
D38's bottom-up order is superseded; D38's scope is not.**
Zan has a post at a school whose youngest year is Y9, with 55-minute periods, and its 2026 Y9
and Y10 schemes are in hand (in the Claude project only: they are the school's internal
documents). D38 chose bottom-up because the placement was unknown, and that reason has lapsed.
1. *Year order.* Y9 first, then Y10, then upward. The Y7 and Y8 chains stay as they are, as full
   lessons (`role: lesson`, D38): nothing is re-authored or down-roled. Under the school's tiers
   they are Y9's Developing-tier lessons and the review pool's ancestors.
2. *Unit order within a year.* One school unit at a time, with every chain the unit needs stubbed
   together. The first unit is Y9 Algebra: Expressions and Equations. It is the only Y9 unit with
   known timing (2025: 14–17 lessons, test included). Measurement, patterns and graphs, and
   geometry all assume it. It needs no figure capability. The order of the other units follows
   the school's 2027 planner, which does not exist yet.
3. *Scope authority.* For a year the school teaches, a skill is in scope when the school's scheme
   names it in a core tier (Developing, Consolidating or Proficient). Exceeding earns harder items
   and contexts inside existing skills, not new skills, unless it names a separately assessable
   idea. D36 (NZ documents only) stands.
4. *Banding when the school and the NZC disagree.* `band_nz` is the year the school teaches the
   skill in a core tier. `nzc_phase` still records the NZC statement and its year, so the
   disagreement stays visible in the data. The stub notes it on the skill.
5. *Tier tags.* Each stubbed skill lists the school section and tier(s) it serves as a short code.
   Quoted scheme text stays in the private project; a code reveals no more than a topic list. The
   code lives in the stub only (D67 adds no graph field; tier letters reach the platform through
   D66's template tags).
6. *Chain ordinals stay provisional.* New Y9 chains take free 9xx ordinals. One renumbering pass
   follows the planner, as path-only moves with every `key:` kept (B-195 item 2). The platform
   gets the full move list and dry-runs it before merge (B-196).
7. *In-flight Y7 work* (place value, area and volume, transformations, nets, parallel lines) is
   finished when its Y9 unit comes up, as that unit's Developing-tier lesson.
8. *Not ruled here; each gets its own decision when its unit comes up:* the assessment model
   (per-unit tests, five bands, per-paper cut-offs vs D51's term exam); rebanding the five
   `linear.*` skills the school doesn't teach in Y9 (a `band_nz` change on live skills, with its
   own letter); the `linear.form.point-slope` method mismatch; a statistics investigation format.
*Cost.* Y7–8 work drops in priority. Dot plots, mean and median, and probability lose their Y9
home; their Y7 chains stay as written.

**D55 amendment (2026-11-04). Number comes before Algebra (amends items 2 and 7).** Zan's ruling,
on the curriculum project's reading of the school's 2026 Y9 Number scheme, which puts Number in
Term 1. The scheme comes from the department's documents, and the department hasn't yet confirmed
this order for 2027 (to-do, HoD meeting).
1. *Unit order.* The first unit to stub and draft is Y9 Number, then Algebra: Expressions and
   Equations. The Algebra stubs stay as they are. The order of the later units still waits for the
   school's planner.
2. *The Y7 base.* Chains 702–706 are finished for this unit, as its Developing-tier lessons. Item 7
   didn't name them, because they weren't in flight. That is about 14 activities, so Number is a
   much larger job than Algebra.
3. *Order of work.* In each chain the activities come first and the bank after, as §17 says. D71's
   exception for one bank isn't extended to these 14 or so.
4. *Timing.* Features still come first, until the HoD meeting.

**D56 (ratified 2026-10-20). Hook concept banks are written per school unit, not per year
(amends D42).**
Under D55 a year's chains are stubbed one unit at a time, so a year bank would hold up the first
unit's hooks until every unit had been stubbed.
1. When a unit's chains are stubbed, one pass writes a concept for every chain in the unit,
   screened as a set with D42's fields.
2. Each later unit's bank is screened against the earlier banks of the same year, for repeated
   settings and the spread of Aotearoa/Pacific contexts. D42's year-level check happens
   cumulatively.
3. Unchanged: a chain's full hooks are finished just before its activities; one hook per skill
   (D42 amendment, 2026-10-03); `activity_defaults.hook_contract`.
4. D42's deferred check of `chain.linear.slope`'s pool now runs against the Y9 Patterns and
   Graphs unit bank.
No platform change.

**D57 (ratified 2026-10-20). A consolidation may include one skill from an earlier chain (amends
D24).** Text: *A consolidation may include one skill from an earlier chain when the confusion it
targets is named and attached to both skills under §7.* First case: `chain.algebra.terms` ends
with "collect or multiply?", discriminating `algebra.expressions.like-terms` (chain 707) and
`algebra.terms.multiply`, with `algebra.terms.divide` once taught. The named confusion is both
directions of a pair: `mis.like-terms.adds-to-power` and `mis.terms.product-as-sum`.
*Eligibility (Zan, same day):* a discrimination item is eligible once every skill it covers has
been **taught**, so a covered skill doesn't need its own ratified bank. In Zan's words, "this
lets me know if students need more attention in a specific area". This is the D43 amendment of
2026-10-20, item 4, as written. The platform's slice 1 had read it more strictly and now follows
it (B-196, platform 4d17b9af). A bank's `discriminates` may cross chains; the bank file still
sits in its own chain's folder (PB-7).

**D58 (ratified 2026-10-20). The Y9 algebra unit: five chains, 12 skills, 13 activities (graph
v0.18.0).** As stubbed in `proposals/y9-algebra-chain-stubs.md`: `904-chain.algebra.terms`
(2 skills, 2 practice + 1 consolidation), `905-chain.algebra.brackets` (3),
`906-chain.algebra.equations-multistep` (3), `907-chain.algebra.forming` (2) and
`908-chain.algebra.inequations` (2). Every skill is 1 part, `band_nz: Y9`, on
`thread.algebra-equations`. Ordinals are provisional (D55 item 6). `algebra.equations.brackets`
stays its own skill until drafting shows it can't fill an activity (D48 test 2 in reverse).
Alignment pointers (`nzc_phase`) are added with D63's statements. `ncea` is `null`, meaning not
read, not `[]` (D31: an empty array claims NCEA does not assess it).

**D59 (ratified 2026-10-21). Fourteen new misconception ids.** The stubs' 13, with their
attachments, plus `mis.inequations.sign-reversed-unneeded` (reverses the sign when no negative
multiplier or divisor is involved). That is the over-generalised mirror of
`mis.inequations.sign-not-reversed`. Each label names its own direction, so §7's pair rule is met
by wording. It attaches to both inequation skills. `mis.forming.order-reversed` also attaches to
the Y7 `algebra.notation.write`, the only change to an existing skill's attachments. It reaches
the AI grader through `misconception-attachments.txt`, so the platform gets a pre-merge notice.

**D60 (ratified 2026-10-21). A binding on the FORM of an answer needs a grader that checks form
(§7).** Where a skill's point is the form of its answer, an equivalence blank accepts the
question itself and every equivalent wrong form, so the binding cannot fire. Carry the form on
gaps inside the target form, exact alternates, or an mc distractor. A general rule, not a unit
note: "simplest form" (`number.fractions.equivalent`) has the same hole. The platform wish to grade
"equivalent and in the stated form" is on the to-do list in `proposals/overhaul-decision-items.md`,
not sent. Zan's priority note: building features is worth more than authoring activities until
the HoD meeting.

**D61 (ratified 2026-10-21). The Y7 like-terms label widens to "Collect like terms, including
negative coefficients"** when that activity is drafted, so the school's A1 Consolidating row is
covered. The skill id is unchanged; the label change gets the usual registry notice.

**D62 (ratified 2026-10-21). Twelve glossary words for the Y9 algebra unit,** written per chain
before that chain's activities (D40): term, like terms, index (variants: power, exponent),
expand, factorise, common factor, highest common factor, inequation (variant: inequality),
solution set, subject, formula, substitute. *Why "power" is a variant:* first ruled to keep
"power" free for the powers chain (702). Revised the same day after the D63 read: the NZC
Phase 4 Number knowledge says index, power and exponent are used interchangeably, and its Y9 word
list introduces *index*.

**D63 (ratified 2026-10-21). Alignment statements for the unit come from a read of the page's
own text, checked by Zan.** RATIFICATION_LOG (2026-09-03) voided values populated through
summarising fetches. So Claude read the Phase 4 page's own text and table cells on 2026-10-21, and
Zan ticks each statement against the page (`proposals/d63-nzc-phase4-check-sheet.md`). S28–S33
matched and sat where the stubs said. S34 is cited for the product and quotient rules only. S35
to S37 are added from the read. `ncea` stays unset. The statements and the skills' `nzc_phase`
pointers land in a follow-up commit after the tick. The read also found integer × and ÷ in Y9
Practices (bears on D45 item 2's missing skill) and `P4.Y9.Algebra:S19` sitting in the Y10 cell
(`open-questions.md`).

**D64 (ratified 2026-10-21). Catch-up videos with pause points: build now, pilot on the
platform.** Scope: catch-up after absence, late joiners, revision before a unit test, the Y10
spiral; never first teaching, Exceeding content or the hook. Eight rules: the script is the
activity's worked beat; a video goes stale when its activity's worked beat changes; one example
per clip, a few minutes at most; example before the try; fading carries across pause points
(the activity's own faded items); wrong answers route by misconception id; first tries at a pause
point feed the struggling rule; handwriting with voice-over, captions on, phone-first. The video
is hosted outside the platform and embedded, with a hosting-agnostic player (C-152). The pilot
uses 1–2 live activities (701 or a Y7 geometry chain). *Open before any build:* the platform
flags (B-198) that an embedded YouTube player loads third-party code and cookies on the devices
of students under 13. That is a data and compliance question for the school, beyond the hosting
policy Zan assumed from the school's Khan Academy references.

**D65 (ratified 2026-10-21). Every DoL is seeded, with one retake.** A student who misses the DoL
gets targeted practice on the misconception they showed, then one retake as a fresh draw of the
same items. Both attempts are stored, and the teacher sees the latest and the best. *Passed:* the
primary-skill item alone decides it, on the best attempt. The review-pool item feeds its own
skill's data and never blocks. *Rubric items:* a retake re-asks the same prompt with the first
answer hidden, marked as before. The platform leans to lifting B-162's BE-2 (derived and `where`
seed lines in activities) so that the DoL stays a section (B-198). The targeted practice draws on
the skill's bank, filtered by misconception id; §17 already requires a bank to cover every
misconception attached to its skill.

**D66 (ratified 2026-10-21). Practice-bank templates carry the school's tier.**
1. Per template, `tier: D | C | P | E` is the first non-blank line under its heading, and nowhere
   else outside a fence (B-197). Only the letter appears in files.
2. Optional in the format: chain 1's ratified Y8 bank stays valid unchanged. `tools/check_bank.py
   --graph` requires it in every bank whose skill (or, in a discrimination bank, any
   `discriminates:` skill) is Y9 or later.
3. Selection: per (student, skill), the criterion is passing the DoL (D65's rule). Before it, D
   and C templates; after it, P and E are added and D and C stay as maintenance. Untagged
   templates are never filtered.
4. E material sits in skill banks as E templates. Each unit's multi-skill Exceeding problem set is
   separate, for early finishers, and doesn't feed mixed practice.
The platform reads the tag now (0590aa27), and stores and selects on it later, in one slice with
D65's "DoL passed" signal.

**D67 (ratified 2026-10-21). A student-facing unit tracker,** digitising the school's student
overview. Rows are keyed by our skill ids, grouped by chain within the platform's `unit`. The
teacher enters the school's row wording in the platform, where it stays private; rows fall back to
the skill label. Statuses: not taught, taught (the D43 pool), DoL passed (best attempt),
struggling. "What to practise next" comes from D66's unlock. No school text enters this repo, and
no tier field enters the graph (B-198: derived from the template tags).

**D68 (ratified 2026-10-21). A "who needs me" teacher view during practice blocks.** A live list:
struggling students first, then students repeating one misconception id within the session (with
its label). The platform will build it inside its mixed-practice teacher slice, with
per-session misconception counts (B-198). Sprint answers carry no misconceptions, so ordering by
misconception applies to mixed practice only.

**D69 (2026-10-21). Mastery in reported grades is parked for the HoD meeting** (`open-questions.md`).

*Not adopted* (recorded so they aren't reopened): video as first teaching; whole-unit
self-pacing (students spread across a unit can't share a hook or a live worked example, which is
the core of explicit instruction; MCP handles fixed test dates itself, so that is not the
reason); unlimited retakes; students choosing their own skill order.

---

## Ratified 2026-10-21 (review fixes after the overhaul)

Ruled by Zan on his post-merge review of D55–D69, on `main` at a503b87 (graph v0.18.1). The four
open points were ruled the same day: the D24 wording in D70, writing the like-terms bank (D71),
the D74 names, and restoring quotes (D76).

**D70 (ratified 2026-10-21). The Y9 algebra unit is two chains, not five (amends D58 and D24).**
*Why.* `year_plan.corrective_per_chain` gives every chain a corrective period. Five chains need
13 activities + 5 correctives + 1 test = 19 periods. The school's window is 14–17 periods
(2025, test included). Two chains need 13 + 2 + 1 = 16, which fits.
`review_share_of_periods` and `buffer_min_share_of_periods` are read across the year, not
within a unit: their periods sit between units and at the end of term.
- `904-chain.algebra.manipulation`, *Simplifying, Expanding and Factorising*:
  - `algebra.terms.multiply`, `algebra.terms.divide`;
  - then the "collect or multiply?" consolidation (D57);
  - then `algebra.expand.single`, `algebra.expand.negative`, `algebra.factorise.common-factor`.
  - 5 practice activities + 1 consolidation = 6.
- `905-chain.algebra.solving`, *Equations, Formulae and Inequations*: the seven equation,
  formula and inequation skills in the stubs' order, 7 activities.
- The split follows the school's unit name: Expressions is sections A1–A5, Equations is A6–A10.
- No skill, misconception or edge changes. Hooks stay one per skill, 12 in all.
- `chain.algebra.terms`, `.brackets`, `.equations-multistep`, `.forming` and `.inequations` are
  replaced. Nothing was authored or hooked under them, and no ledger holds chain ids.
- In `chain-registry.txt`, rows 906–908 go and 904–905 are retitled.
*D24 amendment (the wording ruled the same day).* A consolidation may sit mid-chain, directly
after the last skill it discriminates; its primary skill is that skill. D24's "the chain's
terminal skill" and "sits at the chain's end" remain the default. Here the primary skill is
`algebra.terms.divide`, at position 3.
*Platform:* a pre-merge notice. Five rows become two, and no `key:` exists yet, so there is no
move list.

**D71 (ratified 2026-10-21). A consolidation's check admits the skills it discriminates into the
pool (amends the D43 amendment of 2026-10-20, item 3).** *When a student checks a consolidation
activity, each skill it discriminates that is not yet in that student's pool enters it on the
next practice day, as if its own activity had been checked.*
*Why.* Under D55, a Y7 skill reviewed inside Y9 work is never taught by its own activity, so
without this rule D57's "collect or multiply?" could never become eligible.
*Bank (Zan: write it).* `algebra.expressions.like-terms` gets a practice bank written with the Y9
unit, ahead of its own Y7 activity. That is an exception to §17's "bank after its activities",
and it is safe because the skill's misconceptions are already named in the graph. Eligibility
alone wouldn't need the bank: a covered skill without one still counts (B-196). The bank is so
that a Y9 student who slips on collecting gets spaced practice on it. Its templates carry tier
tags by choice. `check_bank` doesn't require them, because the skill is Y7.
*Platform:* a letter, because it changes the pool rule the platform implements.

**D72 (ratified 2026-10-21). Edge `algebra.expand.negative` → `algebra.inequations.negative-coefficient`.**
The label's −3x − 5(x + 2) < 19 can't be done without expanding by a negative multiplier, and the
edge lets review and the diagnostic reach the skill. `algebra.equations.form-from-words` stays
without geometry edges: its angle and perimeter items state the fact they rely on, because the
item tests forming the equation, not recalling the fact. That note goes in the activity's notes.
*Platform:* none, because edges reach no registry.

**D73 (ratified 2026-10-21). D64 reworded: build now, show students later.** *Catch-up videos
with pause points: the player and the pilot clips are built now; students see a video only
after the school clears how it is hosted.* Only one thing waits: serving any video to students
before the school answers the under-13 hosting question (B-198). These proceed: the player,
tested with teacher accounts; recording the pilot clips; and the eight authoring rules.
*Platform:* none, because B-198 already holds the question.

**D74 (ratified 2026-10-21). The reportable instrument is the school's unit test (supersedes D51's
term exam as the default; §18 amended).**
1. One printed test per school unit, sat on the school's date. Some units are assessed by an
   assignment instead, and the same rules apply, except that an assignment has one form and is
   marked with a rubric.
2. *Kept from D51:* printed and supervised; seeded templates; `assessment.forms` forms, each with
   its own key; a pool apart from banks, DoLs and quizzes; one skill per item; a marking guide
   in the teacher guide; no graphing calculators in Y7–10.
3. *The grade is a band* on `reporting.scale`, read from the test's percentage through cut-offs
   set per paper. The cut-offs go on the paper's own ```meta as `cutoffs:`: four ascending
   percentages, the lower bounds of Developing, Consolidating, Proficient and Exceeding. They are
   not a graph constant, because the department's papers differ (Y10 Number uses 20/50/70/90 and
   Y10 Measurement 20/40/60/80), and D25 puts a threshold in one place.
4. *A second track.* `track: basic` marks a basic paper, capped at Consolidating, with its own
   `cutoffs:`.
5. *Changed from D51:*
   - `assessment.exam` gives way to `assessment.test` (and `assessment.assignment`), with
     `types` = quiz, test, assignment;
   - the 70/30 term weighting goes, because a unit test covers its unit;
   - §18's "evidence for the teacher's judgement rather than a cut score" goes, because the band
     is the cut score;
   - reporting stays on the five-band scale, now per unit test;
   - `year_plan.assessment_per_term` keeps the diagnostic only, and `year_plan.unit_test` points
     at `assessment.test`.
6. Quizzes stay as practice and a check, not reportable unless the department agrees (D69,
   parked). `grading_defaults.weights` is unit tests only, until then.
*Platform:* a letter. The assessment types change (B-107's list gains `test` and `assignment`),
there are two new meta keys (`cutoffs:` and `track:`), and the results sheet is per unit and band.

**D75 (ratified 2026-10-21). `ncea: null` means "not read".** The value grammar in
`docs/alignment-sources.md` gains that sentence. The 49 Y7 skills carried `[]` from stubbing,
without the read D31 requires behind an empty array, and they now carry `null`. A later read
sets each. *Platform:* none, because `ncea` reaches no registry.

**D76 (ratified 2026-10-21). NZC statements may be quoted, with attribution.** The Tāhūrangi
copyright notice (read 2026-10-21) licenses its content under CC BY-NC 4.0, credited to the
Ministry of Education. It excludes logos, emblems, design elements, imagery and third-party
material. `docs/alignment-sources.md` carries the attribution. S28–S37 are restored as verbatim
quotes, matching S15–S27, pasted from the page by hand. The non-commercial condition is the
standing constraint: if the curriculum or platform is ever sold, the quotes need another look.

*Not a decision, recorded:* `702-chain.number.powers` keeps "Powers" in its display title. Its
activities are tagged `index` (D52), and a tap on "power" resolves through `index`'s variant.
README fixed: the log runs from D18 onward, and there are thirteen checks.

---

## Amendments added 2026-10-24 (the platform's D65 and D68 rulings; Zan's alignment review)

On the platform's design passes (dol-retake.md DL-1–DL-17, ruled; mixed-practice-teacher-panel.md
W-1–W-11, ruled; platform main d36560c5), C-162 to C-164, and B-207 to B-210.

**D65 note (2026-10-24). The DoL retake as ruled.**
- *Grammar* (the platform's DL-1, DL-4 and DL-17; lint in `tools/lint_draft.py`):
  - The DoL section's heading carries `{checkpoint dol}`.
  - `dol_skills:` replaces `x_dol_skills:`. Its order maps item to skill, and the first item is
    primary.
  - `dol_rubric_levels:` replaces `x_dol_rubric_levels:`.
  - The DoL's own seed fence may hold derived values and `where dol:`, which is the only `where`
    spelling in an activity: C-123's unscoped form is retracted for activities. B-162's BE-2 is
    lifted for that fence only.
  - A DoL item may not use an activity-level seed variable, because it wouldn't redraw.
  - Inside `$…$`, a seed reference is written `\seed{name}`.
  - The capability row and the pin bump follow the platform's push (B14).
- *Items* (DL-2): an item is a gradable block in the DoL, and the count equals `dol_skills`. The
  primary block carries two or three blanks or parts on the skill, and it is right only when all
  of them are right. The 21 live DoLs pass the count (B-210).
- *Parallel forms* (DL-4, DL-5): a retake redraws the DoL's seed fence. The fence's `where` lines
  remove the cases that change difficulty: a coefficient of 1, a common factor of 1, answers that
  are integers on one form and not another. An unseeded DoL gets the pass signal but no retake,
  and loses free re-checks on its next republish. Y9 DoLs are written seeded, and the live Y7–8
  DoLs are seeded as each file is next touched.
- *Between attempts* (DL-8): verdicts and mistake feedback show, but not worked solutions. The
  retake opens on the next practice day, in the **activity owner's** timezone. That departs from
  C-163's class timezone, and is accepted because a section check has no class context.
- *Rubric primary items* (DL-11): the teacher ticks "passed", prefilled when every line tagged at
  the locale's base level is met. There is no `pass:` key. `801/04` has no rubric levels, so it
  gets its `dol_rubric_levels:` when the file is next touched.
- *Pass on a multi-part skill:* asked of the platform in C-164. A pass should count only on the
  skill's final part (D48 ruling 6), and B-211 is owed on it.

**D68 amendment (2026-10-24). "Same mistake twice" uses the struggling rule's window, and the
wording is "Getting stuck on".** Group 2 is the same misconception id on two or more of the
student's last `mixed_struggling_window` first tries, across days, listed only for students who
practised today (C-162, W-4). Group 1 stays today. The sprint contributes only "needs a
strategy", shown by fact family and never merged with mixed practice's signal. "Struggling" no
longer appears on screen; the keys keep their names. *Open:* the platform's 0068 counts the
window per skill. C-164 asks for it across skills, because pair attachments were half the
reason. "Within the session", in D68 as first written, is superseded.

**D70 amendment (2026-10-24). At most one consolidation per chain.** Zan's ruling, on the review
finding that the platform admits a consolidation's skills from its chain's discrimination bank
(D71 as built), and that bank naming (`<chain>.discrimination.md`) allows one bank per chain. With
one consolidation per chain, "per chain" equals "per consolidation", and the build is correct. A
chain that needs a second consolidation writes to the platform first; the fix would key the bank
to its consolidation activity.

**D60 amendment (2026-10-24). The carriers for an answer's form, corrected to the platform's facts
(B-210).** A seeded blank can't hold a form, because its answer is evaluated to a number. A
`gap_equation` gap takes only a literal answer, with no binding and no seed. So the carriers are:
numeric blanks inside the target form, an mc whose distractors are the wrong forms, or, unseeded
only, exact-match alternates. §7 is rewritten to match. Wish filed with the platform: seeded
answers and bindings in `gap_equation`, triggered when 904 activity 01 is drafted.

*Owed (recorded so it isn't lost):* the `algebra.expressions.like-terms` bank (D71: the skill
enters Y9 pools with nothing to serve until it exists), and `801/04`'s `dol_rubric_levels:`.

**D65 note (2026-10-25). The DoL retake is live, and the pin follows it.** The platform shipped D65 (B-214, platform main 71510584). The capability-facts pin moves to `7b685b58` (sha256 `94a9e150…`), adding one capability, `dol_retake`: a flow capability like `columns`, shipped, with scoring none. Its prose is ours, written from the ruled rules (B-211, B-213). The pin also adds `prose_facts.dol_grammar`, and `tools/lint_draft.py` now reads the marker, the `where` spelling and the maths macro from it instead of copying them. *From this pin on,* activities are written with `dol_skills:`, `dol_rubric_levels:` and the `{checkpoint dol}` marker, not the `x_` keys. An unseeded DoL re-imported with the marker gets one attempt, so a live file is seeded before it gets the marker (C-163: as each file is next touched).

## Amendments added 2026-10-30 (D65 slice 2, targeted practice; C-167)

**D65 note (2026-10-30). Targeted practice before the retake, and its dose is a graph key.** The
platform shipped slice 2 (B-216, platform d47dca95): after a missed first try, the DoL offers
"Practise this skill (N questions)" from the primary skill's ratified bank, templates that bind
the misconceptions the student showed first, tier-filtered as in mixed practice. N is the graph
key `activity_defaults.dol_practice_items` = 4, carried in `practice-registry.json` and bounded
2–8 by check 4 L (C-167). The platform keeps its constant until its importer accepts the eighth
key, so the registry change waits on that. *A consolidation never grants a DoL pass* (confirmed
2026-10-30): its DoL tests choosing between skills, and the pass belongs to a skill's final part.
The import check B-198 promised (TP-8) is live: every `mis.*` a DoL binds must be bound by a
ratified template of the primary skill's bank, when that bank exists. `tools/lint_draft.py
--banks` checks the same rule first. Known case: 801/03 binds
`mis.proportional.one-pair-assumed-constant`, which `rate.proportional-graph`'s bank does not, so
the id is attached to that skill and a bank template binds it before 801/03 gets the marker.

**D43 note (2026-10-30). A skill's bank is ratified before its chain reaches students.** It is
still written after the activity (§17). Without it, mixed practice has nothing to serve the day
after the chain is taught, and the DoL's practice offer never shows. The
`algebra.expressions.like-terms` bank (D71) is first in the queue.

## Ratified 2026-11-02 (written explanations in the DoL)

**D77 (ratified 2026-11-02). Every lesson DoL ends with one written explanation, which never
decides the pass (amends D35, D41 and §8).**
1. *What.* After its auto-scored items, a Y7–10 lesson DoL ends with one open-response question
   asking the student to explain the reasoning behind the primary item, in more than one sentence.
2. *What it doesn't do.* The pass, the retake, targeted practice and every D65–D67 signal stay on
   the seeded auto-scored primary. The explanation never decides "passed", never blocks it, and
   never holds the retake.
3. *Why.* NZ assessment rewards explaining, and the school's unit test, not the co-requisite, is
   now the reportable instrument (D74). D35 placed justification only at chain finals because the
   nearest Y9 assessment was procedural; that premise no longer holds on its own. A daily open
   response builds the habit, and keeping it out of the pass keeps the D65 loop from waiting on
   marking.
4. *Format.* A `shortanswer` with a one- or two-line rubric and an `answer:` key. Marking is
   optional, and marked answers become labelled examples for the AI grader. The platform derives
   "optional" from the document (B-224): in a DoL, a rubric item that isn't the primary shows
   "Recorded", leaves the to-grade counts and stays markable on Responses. Until that fix is live
   it still shows as owed marking; that is the only difference. After a retake, Responses lists
   only the latest attempt, so first-try answers aren't marked, though both are stored.
5. *Spelling.* The primary skill is listed again as the last `dol_skills:` entry, so the one item
   per entry rule (DL-2) holds with no new key. Only the first entry decides the pass. Its rubric
   lines carry no level tags, and `dol_rubric_levels:` is left out, because the import refuses it
   on an auto-scored primary. Confirmed in B-224. Nothing on the platform reads the repeated entry
   today; if per-item skill data is ever built, an explanation would count twice, so tell the
   platform first.
6. *Writing rule.* The prompt asks why, not what: the student's own method, or what went wrong in
   the planted error (§16). It gives away no blank's answer, binds no misconception, and names the
   context but no new numbers, so it reads correctly on every draw without a seed.
7. *Scope.* Y7–10 lesson DoLs. A chain final or consolidation whose primary is already a rubric
   item doesn't get a second one. Y11–13 DoLs stay justification-weighted as now.
8. *Time.* `phase_budget_min` moves 2 minutes from `independent` to `dol`, and the cap holds (§10:
   the faded beat is not compressed). The budget is an authoring estimate; nothing times students.
   Live activities lose one independent-practice item when next touched, and each guide's "If time
   runs short" already names it.
9. *Amends.* D35 and D41: Y7–10 DoLs are auto-scored items plus an error-analysis item plus one
   written explanation. §8 and the `nz-ncea` locale's `dol_rule` follow. Zan's 15 October note in a
   project chat, that written explanations go in practice and not the DoL, is superseded.
Chain 1 (801/01–04) waits on the platform's answer, so its files republish once.

**D64 note (2026-11-02). One idea per clip, up to 5 minutes of talking (amends D64 rule 3).** D64
said "one example per clip, a few minutes at most". The lesson teaches one idea through a short
sequence of worked examples (§10), and the platform's pause-point design (B-229, not yet ruled) puts
a section's faded blocks on one clip. So:
1. *Rule 3 now reads:* one idea per clip, with up to 5 minutes of talking, not counting pauses. The
   number stands in for "a few", because the reason for the limit is watching on a phone.
2. *Rule 1 stands:* the script is the activity's worked beat. We looked at leaving out worked
   examples that don't lead directly into the faded blocks, and 701/01 shows why not. Its first
   example teaches tenths and hundredths, and the comparison examples are told in those words, so a
   returning student needs it. Its four worked examples read aloud in about 2.2 minutes at 130 words
   a minute, and the section's whole text before the first faded block in about 3.9. That leaves
   room under the cap, though writing by hand will take longer than reading.
Told to the platform in C-176. The rest of the D64 design waits for Zan's ruling.

**D64 note (2026-11-03). The `video` fence is pinned; students still can't see a clip.** Pin bump to
platform ca46308b (B-231), adding one capability and changing no other field. Graph v0.19.6. Added
since B-230: a clip is also refused in a `submission: locked` file, because a pause must not give a
verdict before a check that can't be redone. Zan ruled that it stays for now (B-232); if a locked file ever needs a clip, it's raised again. No
catalogue file is locked today. The pause check is its third build slice, and D73's gate stays closed.

**D43 note (2026-11-04). Practice banks are a pinned capability.** Pin bump to platform c24240c9
(B-235), adding the `practice_bank` row and changing no other field. Graph v0.19.7. The row exists
now that mixed practice serves students (the platform's MP-15 and PB-12). A bank is a file kind, so
the row is reached by a new `reached_by.bank` key, which the gate needed no change to accept. It
derives no scoring, as `dol_retake` doesn't: the items are graded under their own capabilities. One
row covers skill and discrimination banks (C-178). Nothing changes for authors.

**§10 note (2026-11-14). An activity's time estimate is `minutes:` in its meta fence.** For the
platform's period planner (B-246; answered in C-188, agreed in B-247). `minutes:` is the approver's
estimate for a typical class to finish the activity, review through DoL (§3). The hook, the fluency
sprint, mixed practice and transitions are left out, because the planner adds them as their own
parts of the day. It isn't named `duration_min`, which already means the cap
(`activity_defaults.duration_min`) and a quiz's sitting time (`assessment.quiz.duration_min`).
1. *Who sets it.* The person who approves the activity (§12), never the drafting model; a model's
   value would be the cap under another name. builder.html's Minutes field starts unset and won't
   approve without it, and its drafting form now calls the cap "Time cap".
2. *Bounds.* A whole number from 1 to the cap. Above the cap fails the lint (§10 holds for
   consolidations too, D24); the platform's importer only warns, and reads the cap from
   `practice-registry.json`. A teacher's own copy may hold 1–120.
3. *Required.* A lesson or consolidation carries it before import: `tools/build_drafts.py --check`
   fails without it, and the plain build only warns. Banks (including discrimination banks) and
   quizzes don't carry it; quizzes are printed, and their time is `quiz.duration_min`.

**D60 note (2026-11-14). Form answers are a pinned capability.** Pin bump to platform e34521e5,
adding the `form_answer` row and `prose_facts.form_grammar`, and changing no other field. Graph
v0.19.9. The platform built D60 from its design pass (FG-1 to FG-14, as amended by C-192's A1–A4 and B-252's A5):
`{{===…}}` on a blank, `\gap[form]{…}` on a gap, and the reserved `!form-wrong` match. The row's
prose was drafted by the platform and rewritten on the curriculum side; `fill_blank`'s row now records that a `!` entry on a `==` blank matches any equal answer. The §7 rewrite (C-193) can now
name `===` as the form carrier, seeded or not, bound or not.

**§17 note (2026-11-17). The skills diagnostic routes a gap to the Developing-tier lesson.** Zan's
ruling, made in answering B-254 (the platform's skills-diagnostic design pass), sent as C-194.
Amends §17's "Diagnostic gaps in prerequisites seed the mixed-practice queue from day one".
1. *Who takes the Developing-tier lessons.* Only students who need remediation. Under the D55
   amendment these are the Y7 chains 702–706 in the Y9 Number unit. The skills check decides who
   needs them, as the facts check decides who gets a strategy and who goes straight to fluency.
2. *A gap gets the lesson.* The teacher assigns it; the platform may suggest it, never assign it
   (D49). The skill enters the student's pool when they check the lesson (C-145). A gap is not
   seeded into practice, because spacing needs initial learning first (D47). A gap with no lesson
   behind it (none of 702–708 is drafted yet) shows on the class grid for the teacher to teach.
3. *A secure skill is seeded.* Maintenance seeding (the platform's SD-6 (b), held by Zan on
   2026-11-04) is required, not optional: it is the only spaced practice a student who skips the
   Developing lessons gets on those skills.
4. *Owed.* Each chain's diagnostic list (its Developing-tier skills and direct prerequisites, one
   level, prerequisites first), and the items-per-skill and tier keys, go in the graph when the
   platform's design is ruled. C-194 proposed 1 item per skill as a blank, gap = not every blank
   right, tiers D and C.

**§7 and §15 note (2026-11-17). Links, block hints and exact case.** On B-255 (platform cf1d1edd:
text answers ignore capitals, `^` opts back in, a `hint:` line in mc, match and order, https
links kept by the importer), after the builder's reading. Sent as C-195.
1. *Links (§15).* None in student-facing text: review is closed-book, a live page can show the
   answer or change, and it can't be checked as §11 checks a context. The one exception is a line
   beginning `Source:` that cites a real data source after the task, with every number the task
   needs in the activity. Links for the teacher go in the teacher guide. `tools/lint_draft.py`
   fails any other https link outside the teacher guide (images are not links).
2. *Block hints (§7).* A hint asks about the method, never the answer. Not on an mc, where every
   wrong option's own feedback hides it (the platform's grading/index.ts), so it shows only where a
   distractor lacks feedback. Optional on match and order. No hint of either kind in a DoL: B-256
   confirmed a DoL check returns block and blank hints on every attempt, and DL-8 holds back only
   the worked solutions. The lint warns on an mc `hint:` and fails a `hint:` line or a blank `?…`
   inside the DoL.
3. *Exact case (§7).* Nothing in Y7–10 needs `^`. The foreseen case is the sine and cosine rules.
   The lint warns on `^`, so a justified use stays possible.

Graph v0.19.10 carries both notes' principle text (§7, §15, §17); no key changes.

*Update (B-257, 2026-11-17).* The author ruled no hints in a DoL on the platform side too (platform
main 7ccc8aa5): a DoL check returns no blank or block hint on any attempt, and the served page no
longer carries one. §7's reason now says the DoL measures unaided work and a DoL hint is dead text.
The lint is unchanged.

**§7 note (2026-11-17). The form bullet is rewritten around `===`.** The rewrite promised to the
form-grading sessions in C-192 (c) and C-193, now that D60 is live (B-253, platform e34521e5).
It replaces the D60 amendment's carriers (numeric blanks inside the form, a wrong-form mc, or
unseeded exact alternates), which were a workaround "until the platform grades equivalent and in
the stated form". Now:
1. A form skill is graded with a `{{===…}}` blank, never `==`. Its key is written in the form
   wanted, and its prompt names that form in words. Another acceptable form is a `|` alternate.
2. What is and isn't form follows the shape rule as built (B-253 §3, amendments A1–A4): order,
   spacing, the multiplication sign, sign placement, `x/2` ≡ `½x` and mixed ≡ improper aren't
   form, while expanding, collecting, cancelling and folding are.
3. Named wrong forms are bound with `!` entries, which match by meaning in any order. `!form-wrong`
   is optional; without it the platform's built-in line answers (C-192 (b)).
4. Seeded form keys keep their form; a collapsing row gets a `where` line.
5. Numeric blanks inside the form and wrong-form mcs remain valid carriers, for items about each
   part's value or about recognising the form. A `\gap[form]{…}` gap holds a form but binds
   nothing (C-163), so it stays for unbound faded steps.
No draft in drafts/ uses a `==` blank at all, so no file changes. Still owed: the lint that a `===`
prompt names its form in words, which needs a ruling on what wording counts.

**§18 note (2026-11-17). Review-period rules are graph keys.** On B-259 (the platform's PA-9), after
the builder's reading; Zan ruled R1–R4. Sent as C-196. A review period is the mixed scheduler (C-180),
so the ten `activity_defaults.review_*` keys are overrides: any rule without one inherits its
`mixed_*` value. They are mirrored in practice-registry.json and bounded by integrity check L.
1. *Size.* (period minutes − sprint minutes) at `mixed_seconds_per_item`'s 90 s, at most
   `review_items_max` (36). The sprint stays; when it is off its minutes go to review.
2. *Pool.* The student's own (C-145) plus seeded secure skills (C-194), with no look-back limit.
3. *Per skill.* At most `review_max_items_per_skill` (2), at least `review_same_skill_min_gap` (5)
   items apart, relaxing to never adjacent when the pool is too small. The cap never rises.
4. *Discrimination.* Up to `review_max_discrimination_share` (0.33) of the session; both skills of a
   pair in the pool.
5. *Order (R3).* `review_pull_order` "elapsed_share": not-yet-due skills by days since practice ÷
   current interval, highest first (Cepeda et al. 2006). C-183's exhausted-session top-up changes
   to the same measure.
6. *Steps and due dates (R2).* No step up on a pulled-forward item (`review_pulled_step_up` false).
   A right one leaves its next due date unchanged (`review_pulled_moves_due` false); a wrong one
   drops a step (`mixed_wrong_drop`) and reschedules from today.
7. *Re-try (R1).* A wrong answer earns `review_retry_after_wrong` (1) re-try at least the gap later,
   outside the per-skill cap: the within-session criterion step of successive relearning (Rawson &
   Dunlosky). Then the session ends, and unused minutes show as unassigned.
8. *Floor.* `review_min_fill` (0.67): below it the platform doesn't suggest a review period, and one
   the teacher places anyway serves what it has and says the pool is thin.
9. *Scoring.* The class's mixed-practice setting (D43 amendment item 8); "planned" means the items
   generated.
10. *Before a test.* Up to `review_focus_share` (0.6) from the chains the teacher ticks as the test's
   (tests are printed and never imported, so no skill list reaches the platform).
*R4.* 36, 0.67, 0.6 and 5 are judgements, not research figures, and move with classroom data.
Graph v0.19.11.

**§17 note, continued (2026-11-17). The skills check's keys.** For the platform's design, ruled on its
side as B-258. Zan set the whole-class threshold at 0.5.
1. *Per chain.* `chunking_plan.chains[].diagnostic_skills`: the skills read before that chain
   starts, being its direct prerequisites outside itself, one level, with skills taught earlier in
   the school year and ext ids the facts check reads left out. A skill never comes before one it
   depends on; otherwise first use in the chain goes first. Written so far for 904
   (algebra.notation.write, algebra.expressions.like-terms, ext.arith.signed) and 905 (adding
   algebra.equations.two-step, ext.arith.fractions, algebra.formulae.rearrange). The Y9 Number
   chains get theirs, the 702–706 Developing-tier skills plus ext.arith.whole-ops, when they are
   stubbed. A skill on two ticked chains' lists is read once.
2. *Keys.* `diagnostic_items_per_skill` 1 (a blank, gap = any blank wrong); `diagnostic_tiers` D, C
   (untagged templates served, D66 item 3); `diagnostic_class_threshold` 0.5, the share of a class
   with a gap on a skill above which the whole-class re-teach is suggested; and
   `diagnostic_false_secure_tries` 2, a seeded secure skill wrong on that many first tries being
   paused and its lesson suggested. 0.5 and 2 are judgements, not research figures.
3. *Mirrored* in practice-registry.json (`diagnostic_skills` keyed by chain id) and bounded by check
   L. Graph v0.19.12.

**D43 amendment (2026-12-09). Number facts: the school's requirements (overrules items 19, 27, 29
and 33 in part).** The Head of Department's requirements R1–R5, kept by Zan and confirmed as his
ruling 2026-12-09 (B-265; the platform's design record `docs/design/number-facts-family-split.md`
at fd05b8bf). Settings ruled by Zan the same day on the curriculum side's D1–D14 (C-201).
1. *Overruled.* Item 29 (one × and one ÷ family); item 19's factors bullet (factors to mixed
   practice); item 33's powers-of-2 bullet; and item 27 for rounding to decimal places, a procedure
   item 27 would send to mixed practice. The rest of those items stands: every other family keeps
   single-number answers, and primes to 50 stay in mixed practice.
2. *Times tables (R1).* Three × families, each fact once in its earliest group, factors 2–12,
   turnaround on: `fact.mult.2-5-10-11` (38), `fact.mult.3-4-9` (18), `fact.mult.6-7-8-12` (10).
3. *Division (R2).* Three ÷ families by divisor, quotient 2–12: `fact.div.2-5-10-11` (44),
   `fact.div.3-4-9` (33), `fact.div.6-7-8-12` (44). The six table families keep source year 5,
   Year 7's scope, × 3 s and ÷ 4 s.
4. *Factors (R3).* Operation `factors`, shape x, the answer the sorted list of all factors, comma
   separated, exactly the set. `fact.factors.1-20` (6 s) and `fact.factors.21-40` (10 s). List
   answers are exempt from item 19's characters and the 8-character limit, and only they are.
5. *Rounding (R4).* `fact.round.dp`, listed, 24 facts (12 to 1 d.p., 12 to 2 d.p.), round half up
   (the next digit 5 or more rounds up), 5 s. The family carries `answer_match: "text"` (B-266: an
   optional key on listed families, default "number"), so answers that keep a zero (3.00) need the
   zero, and all 24 ship.
6. *Powers of 2 (R5).* `fact.pow2`, listed, 2¹ to 2¹⁰ (2⁰ left out), 3 s.
7. *Years.* Factors, rounding and powers of 2: source year 7, added in Year 8's scope (the Y7 check
   doesn't test what Y7 hasn't taught; a teacher switches them on once taught, the platform's R6).
8. *Groups and probe.* New `group.factors-powers`, "Factors and powers" (both factors families and
   powers of 2), in probe part 2; rounding joins "Fractions, decimals, percentages and units".
   `two_part_items_per_family` 8, `min_items_per_family` 5 and `sprint_working_families` 2 are
   unchanged. Probe items become Y7 93, Y8 146, Y9–10 162; accepted as the cost of the requirements.
9. *History.* `fact.mult.to-12` and `fact.div.to-12` are retired. A generated body key
   `fact_id_aliases` maps all 187 old fact ids to their new ids (platform id rule: family id, `:`,
   shown operands). It is append-only and carried in every later revision, values always pointing at
   the newest id.
*Owed before generating:* the generator's `factors` operation and alias builder, and strategy text
for the 11 new families (item 18). Generated on a branch, merged on the platform's clearance.
*Two revisions* (Zan, 2026-12-09, on B-266's offer): the first carries the six table families, rounding,
powers of 2, the alias map and the groups; the second adds the two factors families once the platform's
list answer is live. Each is generated on a branch and merged on its own clearance letter. Revision 1 is graph v0.19.13; revision 2 is v0.19.14.
*Factor ceilings* (Zan, 2026-12-10, F1–F3; the platform asked the same in B-267): the factor families get
their own response ceiling, an optional family key `response_ceiling_s` that overrides the registry-wide
15 s: `fact.factors.1-20` 20 s, `fact.factors.21-40` 30 s, net of typing as everywhere. Criteria stay
6 s and 10 s, so each family keeps a wide slow band. Why: a factor list is a search over pairs (36 is
five pairs), not one recall, and the 15 s value came from single-fact recall times (item 15); typing
is already netted out, so the extra time is thinking time. Worst-case probe length grows about 3 minutes
in part 2 from Year 8; accepted. The key is the platform's grammar, so it goes as an ask-back (C-206) and
revision 2 is regenerated. The generator refuses a ceiling at or below the family's criterion, or above 60 s.

**Review note (2026-12-10). Small first reviews: the new-skills cap is lifted in a review (B-264, C-208).**
Ruled by Zan 2026-12-10, on the platform's B-264. Their review planner capped never-practised skills
(taught, never retrieved) at the daily `mixed_new_skills_per_session` (2), so a class with little daily
practice got about 6 items of a 33-item review.
1. *Lift in a review.* Never-practised taught skills fill like any other skill, at most
   `review_max_items_per_skill` (2) each. The daily block keeps its cap of 2. Why: the activity taught the
   skill (C-145), so the review item is its first delayed retrieval, the most valuable one. The daily cap
   protects a 6-item block's spacing and drains a backlog at the teaching pace; a review has neither need.
   No key: a review-only cap would only ever be "none".
2. *Order.* Never-practised, then due, then pulled-forward, as built. A due skill left out of a short
   period is still due tomorrow.
3. *Scheduling.* A never-practised item is a first retrieval, not a pulled-forward one, so item 6 of the
   review rules (R2) does not apply: right → step 1 from today; wrong → stays at step 0, with the usual
   re-try (R1).
4. *Floor.* `review_min_fill` counts never-practised taught skills in the pool.
5. *Late starters.* Nothing extra: reviews clear the backlog, and the daily cap drains the rest.
Platform migration only; no graph or registry change.
