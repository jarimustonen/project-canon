---
created: 2026-11-29
updated: 2026-11-29
type: bug
status: fixed
priority: normal
lane: unlaned
closed: 2026-11-29
commits:
- hash: c51d7fc
  summary: 'doctor: tie the §24 deferral cue to the issue slug'
- hash: f5082aa
  summary: 'doctor: §24 sentence ends after digits and closing quotes'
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

## Triage analysis

**Verdict: real bug, detector-side.** The canon text is already narrow enough ("deferral language next
to an issue slug"). The probe overmatches because its deferral gate looks at a loose three-line window
and its slug grammar accepts any hyphenated word after `issue`. A narrower gate, implemented only in
the probe, removed 12 of 13 false positives in the measured corpus and kept every true positive. One
sentence in the *Mechanical gate* paragraph should be clarified to match. Severity: normal. Every
adopting repository pays a recurring cost (fragment changelogs add new findings with each release),
but nothing breaks silently.

### What the detector matches today

`probe_verified_deferrals` (`crates/project-canon-cli/src/probes.rs`) takes a window starting at each
line: that line plus up to two more, stopping at a blank line or at source code between comments. In
non-prose files only comment text counts. It tokenises the window on everything except
`[A-Za-z0-9-]` and lowercases it. A finding needs both of these:

1. **Gate** (`looks_like_deferral`): *anywhere* in the window there is a token `defer`, `deferred`,
   `deferral`, `disabled`, `skipped`, `blocked`, `blocker` or `until`; or one of the pairs `owned by`
   and `not yet`; or `tracks … closing|gap`.
2. **Reference** (`issue_references`): the token after `issue` is slug-shaped (lowercase kebab with at
   least one hyphen), or a slug-shaped token is followed by `issue` and preceded within five tokens by
   `owned by` / `blocked by`. Punctuation, backticks, `@`, parentheses and line breaks are invisible.

The gate and the reference are not tied to each other. They only have to share the window. That
produces the three classes in this issue:

| Class | Observed example | Why it matches |
|---|---|---|
| CHANGELOG provenance trailer | `…migration completes. (issue: \`@slug\`)` | The trailer is a reference by grammar. The gate fires on a cue in the entry text before it: a sentence-ending `until`, `never blocked.`, `empty blocker list`, or `deferred_until`, which the tokeniser splits at `_` into `deferred` + `until`. |
| Citation comment next to code | `…already records skipped slugs… See issue: @slug.` | The same pattern: a reference by grammar, with an unrelated cue (`skipped`, or `blocker` on the next comment line) somewhere in the window. |
| Ordinary prose | `Scope of THIS issue: READ-ONLY analysis`; `follow-up issue (pre-existing; …)`; `skip the whole issue ──` / next line `needs-triage + deferred…`; `self-blocking issue (hand-edited \`blocked_by\`…)`; test-fixture slug `a-front` | Every hyphenated word is slug-shaped, and the token after `issue` is taken across `(`, `:` and line breaks. The gate fires on `DEFER` in a table row, on the label `deferred`, or on `blocked` taken out of the identifier `blocked_by`. |

### Options

| Option | Still catches | Misses | Canon text change? |
|---|---|---|---|
| **(a) cue near the reference**: the cue must be within ~6 tokens of the slug and in the same sentence (no `. `, `\|` or blank line between). Tokenisation treats `_` as an identifier character, so `blocked_by` and `deferred_until` are not cues. The `issue` noun and an unmarked slug must sit on one line unless the line break follows `issue:`. | Every measured true positive, including `…long-term home (issue \`x\`); until then` and `owned by the separate \`x\` issue` | A deferral whose cue is more than ~6 tokens or a sentence away from the slug, e.g. `stays disabled while we wait for the upstream refactor, see issue \`x\``. | No. It implements the existing *Look for* line. A one-sentence clarification of *Mechanical gate* is recommended so that `review` and other implementations agree. |
| **(b1) skip released CHANGELOG sections** (below the first `## [x.y.z]` heading) | Every non-changelog finding | A stale deferral written into a released changelog entry. By construction that is history, which the canon already says is not an active deferral. | Not strictly. It follows from "Historical quotations… are not active deferrals". A short note is helpful. |
| **(b2) skip the `(issue: @slug)` trailer shape everywhere** | Changelog noise is gone | **Real deferrals written in trailer form.** In the measured corpus it dropped one of the two stale `homebrew-adapter-fs-port` comments (`…long-term home (issue \`…\`); until then`). Rejected. | Yes, it would need an exemption in the canon. |
| **(c) a missing slug counts only if marked** (`@slug` or a backticked slug). A slug that exists but is closed always counts. "Must exist" would be worse, because invented or renamed owners would pass. | Closed owners; marked missing owners | Bare missing owners. The probe's own fixture `Feature disabled until issue missing-widget is resolved.` is a legitimate deferral and would stop matching. Alone, (c) leaves all four changelog trailers and both citation comments, because they are marked. | Yes. The *Mechanical gate* paragraph defines the bare `issue <slug>` form. <!-- canon:s24-allow: quoted test fixture --> |
| **(d) canon text only** | Unchanged | Unchanged. The overmatch is in the probe, not in the text. Rewording cannot remove the false positives, and adopters would keep annotating by hand. | Only text. |

**Judgment remainder.** `review` already surfaces §24 as a manual-verify row after the mechanical
pass and requires re-verifying stated blockers that prose scanning cannot settle. The residual miss
of (a) is a deferral phrased with distance between cue and slug. That fits the canon's own boundary,
"free-form references outside these shapes … remain part of the judgment check". The judgment row
should say so explicitly ("deferrals whose cue is not next to the slug"), so the narrowing is
visible and not silent.

### Measured counts

Measured on four sibling repositories of the family, each at the commit before its §24 cleanup (the
one with no cleanup at its current head). History was also sampled: about 40 first-parent commits
evenly spaced per repository, 149 checkouts in total. Results are deduplicated by logical reference,
so a comment moved by a rename or file split counts once. The current probe was instrumented to dump
every candidate reference, and a throwaway prototype re-evaluated the options over that dump. The
prototype was not committed.

Pre-cleanup snapshots (14 findings today, matching the cleanups' records):

| Class | today | (a) | (b1) | (b2) | (c) | **(a) recommended** |
|---|---|---|---|---|---|---|
| True stale deferral (closed owner) | 2 | 2 | 2 | 1 | 2 | **2** |
| Quoted history in a closed issue (canon's `s24-allow` case) | 1 | 1 | 1 | 1 | 1 | **1** |
| FP: CHANGELOG provenance trailer | 4 | 0 | 0 | 0 | 4 | **0** |
| FP: citation comment | 2 | 0 | 2 | 1 | 2 | **0** |
| FP: ordinary prose, label or fixture slug | 5 | 2 | 5 | 5 | 1 | **1** |

The (a) column without the line-adjacency rule still keeps the label continued onto the next comment
line. With the rule, only the test-fixture comment `Front issue \`a-front\` … is blocked by a
cross-lane dep` remains. It reads like a deferral and is a reasonable `s24-allow` or rewording.

Sampled history (distinct logical references flagged at any sampled commit):

| Class | today | recommended (a) |
|---|---|---|
| True: stale or closed local owner | 3 | 3 |
| True: cross-repository owner with no local mirror (canon says finding) | 2 | 2 |
| Quoted history | 1 | 1 |
| False positive | 12 | 1 |

No true positive found by today's probe was lost under (a). The corpus contains only 5 true positives,
so this shows the narrowing is safe on real text in this family. It does not prove that recall is
unchanged in general.

### Recommendation

Implement **(a)** in the probe, including identifier-aware tokenisation and the line-adjacency rule,
and add the one-sentence canon clarification. (b1) is optional belt-and-braces: with (a) it changed no
measured count. Do not adopt (b2) or (c). Each drops a legitimate deferral shape that the canon
explicitly names.

### Fix sketch

- `context_tokens`: also keep `_` inside tokens, and keep each token's byte offset and line.
- Replace the window-wide `looks_like_deferral(&tokens)` with a per-reference check. The same cue set
  must match within 6 tokens on either side of the slug, without crossing a sentence end (`.`
  followed by whitespace or end of line), a table-cell `|`, or a blank line. The window stays three
  lines so that wrapped comments keep working.
- `issue_references`: for the `issue <slug>` form, reject a slug on a later line unless the break
  follows `issue:` or the slug is written as `@slug` or a backticked slug.
- Tests: the existing deferral fixtures must still fail or pass as they do now. Add negatives for a
  released-changelog trailer after an unrelated `until`, for `blocked_by` / `deferred_until`
  identifiers, for `Scope of this issue: read-only analysis`, and for a label continued onto the next
  comment line. Add a positive for `…long-term home (issue \`x-y\`); until then`.
- Canon §24 *Mechanical gate*: state that the gate applies when a deferral cue occurs in the same
  sentence as the reference. Name the cue set as illustrative, with the judgment row covering the
  rest. In `review`'s §24 row, say that deferrals whose cue is not next to the slug are judged there.

## Decisions

### 2026-11-29T20:08:13Z · @claude-opus-5-5

Implemented option (a) in the probe (`crates/project-canon-cli/src/probes.rs`). Design decisions:

- Tokens are `[A-Za-z0-9_-]` runs with source case kept. Cues match case-insensitively. Slugs must be lowercase in the source, so `issue: READ-ONLY` is prose. This goes slightly beyond the sketch: issuectl slugs are lowercase, and it removes the `READ-ONLY` class even when a cue shares the sentence.
- A sentence ends at `.`, `!` or `?` followed by whitespace or end of line, with closing quotes and brackets allowed in between. It does not end at the second part of a one-letter dotted abbreviation (`e.g.`). A table `|` also ends it, and so does a continuation line that opens a list item or heading. `;` does not end a sentence, which keeps `(issue `x`); until then`.
- The cue window is 6 tokens on either side of the slug, within the same sentence. The window-wide `looks_like_deferral` gate is gone.
- Between `issue` and the slug, only whitespace, `:`, `@`, backticks, `*` and quotes may stand. That rejects `issue (pre-existing; …)` and `issue ──` + label. A slug on the next line needs `issue:` before the break, or a reference mark after it.
- The reverse form (`owned by / blocked by … slug issue`) must sit in one sentence.
- Rejected: (b1) skipping released changelog sections. It changed no measured count after (a) and adds a CHANGELOG-specific rule. Also rejected: (b2) and (c), per the analysis.
- `review`'s §24 judgment row now names the residual miss: deferrals whose cue is not next to the slug.
- The canon §24 text is unchanged. A *Mechanical gate* clarification is drafted for the maintainer in the run report.
- One focused review (gpt-6-astra) found three should-fix edge cases: a period after a single digit, a closing quote after a period, and a marked next-line slug. All three were reproduced by tests and fixed.

## Resolution

### 2026-11-29T20:08:19Z · @issuectl

Fixed by narrowing the §24 probe: the deferral cue must sit within six tokens of the slug in the same sentence (option a).
