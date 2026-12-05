# Documentation Conventions — OldCrow Projects

How the repo-level documents in this ecosystem are structured and what
each one is *for*. The point is that a person or an agent arriving cold
can tell, without asking, where the current state lives and which
document wins when two disagree.

## 1. The files each repo carries

| File | Purpose | Audience |
|---|---|---|
| `README.md` | What the project is, how to build and install it | Users |
| `AGENTS.md` | Working contract: commands, architecture, conventions, deviations | Agents and contributors |
| `PLAN.md` | Current state: what's decided, what's open, next step | Whoever picks the work up |
| `CHANGELOG.md` | Released, user-visible change history | Users |
| `CONTRIBUTING.md` | Release process, review expectations | Contributors |
| `CLAUDE.md` | One line: `See @AGENTS.md ...` | Tooling |

`AGENTS.md` is canonical. `CLAUDE.md` is never a competing rules file —
it is a pointer, and nothing else.

**Layer diagram.** Each C++ repo also carries `docs/architecture-layers.svg`
(corvus, libhmm, libstats, ewcalc). The Python bindings do not: their
diagram would be one box over the core library. The rules:

- One style fleet-wide, the corvus band style: stacked rounded bands, top =
  consumer-facing, bottom = foundation (C++ standard library, or the SIMD
  backend), adjacency = dependency. Bands hold a title and an 11px
  subtitle; groups hold lighter sub-blocks and white pills. Things used
  across layers go in an orange side column, not in the stack.
- Explicit fills, no CSS, so it renders the same under GitHub's light and
  dark themes. No version stamp: libstats's `docs/UML/` set carried one
  and read as stale from the v2.5.0 release on, content unchanged.
- Draw it at the layer level. File and class names in it are examples, not
  an inventory; commentary goes in subtitles, listings in pills.
- README and the repo's architecture doc embed it. AGENTS.md's reading map
  marks it VISUAL REFERENCE ONLY — it restates the Architecture section and
  adds no constraint — and says when to update it: a layer or top-level
  directory added, removed, or moved.

Process-level diagrams (class hierarchies, dispatch flows) are separate
and optional; libstats keeps its own in `docs/UML/` under its own style
guide.

**Branding.** Each repo carries `docs/branding/` (a README, a philosophy
note, SVG masters and their PNG exports) in one family, "corvid
cartography" (2026-09-04): plates of one imaginary field guide. The rules
a repo's own README does not state:

- One corvid species and one mathematical figure per library, numbered in
  series: corvus is the crow, `fig. 1`; libstats the magpie, `fig. 2`;
  libhmm the raven, `fig. 3`. A new library takes a new species and the
  next number; a sibling changes only species, figure and what the gold
  marks.
- A binding is a supplementary plate, never a new species: pylibstats is
  `fig. 2a` and pylibhmm `fig. 3a`, the parent figure unchanged plus the
  shared python mark.
- An application sits outside the field guide: ewcalc is `plate i`, in
  the house palette, with no bird and a roman-numeral series.
- The SVGs are canonical, with text outlined to paths, and carry no
  version number; stamp one for a release if wanted. The scripts that
  generated them were not committed: extend the family from the committed
  SVGs.

## 2. AGENTS.md

Required sections: **Overview**, **Build/Test/Run Commands**,
**Architecture**, **Conventions**, **Open Items**. A section with nothing
to say gets a placeholder, not a deletion — its absence should mean "not
yet written", never "does not apply".

On standards: each repo's AGENTS.md states only its **deviations** from
the fleet standards ([CMake](CMAKE-HOUSE-STYLE.md), [CI](CI-HOUSE-STYLE.md)),
and each deviation says why. Where a repo's AGENTS.md conflicts with a
standard, **the AGENTS.md wins for that repo** — which is exactly why an
undocumented deviation is a defect: it wins silently. Keep the section
self-sufficient for day-to-day work, so an agent that cannot reach the
standards repo is still correct about this repo.

## 3. PLAN.md

**One canonical plan file per repo, updated in place.** Never dated
snapshots, never `PLAN-v2.md`.

It holds *state*, not activity: what has been decided, what is still
open, and the next concrete step. A running checklist of what was done
belongs in commit messages and issues, which already record it better and
with timestamps.

- Tag entries `[DERIVED]` (follows from evidence in the repo),
  `[ILLUSTRATIVE]` (example or sketch, not a commitment), or `[OPEN]`
  (undecided — say who or what unblocks it).
- **Absolute dates.** "Last week" is unreadable six months on and
  actively misleading after a compaction.
- **Point at sources of truth; do not restate them.** A dependency pin,
  a version, or a flag value copied into prose becomes wrong on the next
  bump and there is no mechanism that will catch it. Name the file that
  holds the value, or add a check that fails when they drift.
- Write durable state to the plan file *before* ending a session or
  compacting a conversation. Anything living only in conversation does
  not survive.
- Reading the plan file is how a session starts. If it does not answer
  "where does this stand", that is a bug in the plan file.

## 4. Cross-repo references

Fleet-wide standards live in this repo, outside any code repo, because
they belong to no single one. Reference them by **URL**, not by a local
path — `~/Development/...` resolves on exactly one machine, and a link
that only works for the person who wrote it is not a reference.

Cross-repo effort records go in [`records/`](records/) here, for the same
reason: an effort spanning six repos has no home in any of them.

## 5. Writing standard

**ABC: Accurate, Brief, Clear.** Prefer verbs to nouns and active voice
to passive. No hyperbole — especially internally, where "critical" and
"massive" are noise that crowds out the one time something really is.

Say what a thing does and, where it is not obvious, why it is that way.
A comment or doc line that explains a rejected alternative is usually
worth more than one restating what the code plainly says: it is the only
record of a decision that would otherwise be re-litigated. Where a rule
came from a specific failure, name the failure.

## 6. Commit messages

Conventional-commit style — `type(scope): summary` in the imperative,
e.g. `fix(ci): bound build parallelism to available memory`. Types in use:
`feat`, `fix`, `docs`, `ci`, `build`, `refactor`, `test`, `perf`, `chore`.

The body explains *why*, and names the evidence: the failing job, the
measured number, the issue. A commit that changes behavior on the
strength of a measurement should carry the measurement.

## 7. Starting a new repo

**Settle the conventions when the repo is scaffolded, not as each one
comes up.** Much of what reads as house convention in libhmm and libstats
(merge settings, naming, docs structure, build discipline) was learned
there over years, one incident at a time. A new repo starts where the old
ones ended. This is the owner's preference, stated 2026-07-21 during the
corvus scaffold audits, and corvus is the repo built this way; it is not
the lesson of one failure.

At scaffold time, raise and decide:

- naming conventions, and the public-header and API-surface policy;
- the documents in §1, the docs structure and a cap on its growth;
- the build: the [CMake](CMAKE-HOUSE-STYLE.md) standard, build types,
  exported requirements, warnings;
- repo settings (branch protection, merge method, security toggles) and
  [CI](CI-HOUSE-STYLE.md).

An item deferred at scaffold time goes into `PLAN.md` as `[OPEN]` with
what unblocks it, so it is a near-term entry and not a someday one. When
citing libhmm or libstats as precedent, cite the repo's current practice,
and do not present it as an original design choice: it may be a late
correction.
