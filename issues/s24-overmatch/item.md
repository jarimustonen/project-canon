---
created: 2026-11-29
updated: 2026-11-29
type: bug
status: open
priority: normal
---

# §24 check flags provenance references and ordinary prose as deferrals

## Problem

`doctor`'s canon §24 check reports every `issue <slug>` / `issue: @slug` reference to a closed or missing
issue as an "unverified deferral", whether or not the sentence defers anything. Running it across five
repositories of the family produced 23 findings; none guarded unfinished work. They were:

- provenance trailers in released CHANGELOG sections, e.g. `idempotent. (issue: @some-slug)`, which
  fragment-mode changelogs generate for every change (so each release adds new findings);
- comments citing the change that introduced a feature, e.g. `(issue `some-slug`)` next to code that
  implements it;
- prose where `issue` is followed by an ordinary word: `Scope of THIS issue: READ-ONLY analysis`,
  `the pre-existing issue`, a label name on the next comment line, a test fixture slug.

Each repository had to annotate or reword these by hand to pass. The canon's own text says §24 applies when a
reference "justifies a disabled feature, skipped step, or deferred piece of work", and its *Look for* line
speaks of "deferral language next to an issue slug", while the *Mechanical gate* paragraph asks for a scan of
the bare `issue <slug>` form.

## Wanted

Analysis: how the detector matches today, how often a real stale deferral would be missed if it required
deferral language (or skipped released CHANGELOG sections / provenance trailers), and a fix sketch. The
choice between narrowing the detector and changing the canon text is a decision for the maintainer.
