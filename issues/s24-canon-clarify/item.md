---
created: 2026-12-01
updated: 2026-12-01
type: chore
status: done
priority: normal
lane: unlaned
closed: 2026-12-01
---

# Canon §24 text: state that the deferral cue must sit next to the slug

## Problem

§24's *Mechanical gate* paragraph says `doctor` scans for the `issue <slug>` form, and its *Look for* line speaks
of "deferral language next to an issue slug". Since 0.10.2 the probe requires the deferral cue to sit within a few
words of the slug in the same sentence (`s24-overmatch`). The canon text does not say so, so another implementation or
a `review` pass could read the gate as matching any `issue <slug>` reference.

## Done when

- The *Mechanical gate* paragraph says, in one or two sentences, that a reference counts as a deferral only when a
  deferral cue (for example `until`, `disabled`, `deferred`, `blocked`, `owned by`) sits next to the slug in the same
  sentence, and that deferrals phrased with the cue further away belong to the judgment remainder.
- The judgment remainder names that residual case.
- The canon version note and any bundled copies or tests that pin the canon text are updated consistently; §1–§24
  numbering unchanged.

## Decisions

### 2026-12-01T05:41:31Z · @agent

Done: §24 Mechanical gate now states the cue-proximity rule (cue within a few words of the slug, same sentence; cue-less mentions such as citations and provenance trailers are not deferrals). Judgment remainder names the residual case (cue further away, e.g. a later sentence). Look-for line adjusted. cli-canon conformance-probes §24 Signal updated to match; the review row in canon.rs already fit and was left unchanged. Canon version stays 4: this clarifies existing behaviour rather than adding a rule. Rejected: bumping to 5, which would signal a new obligation that does not exist. No tests pin the canon text by hash; all derive from CANON. Downstream homebase copy is a separate follow-up.
