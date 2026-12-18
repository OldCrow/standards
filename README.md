# OldCrow Engineering Standards

Fleet-wide standards for the OldCrow C++/Python projects — [libhmm],
[pylibhmm], [libstats], [pylibstats], [ewcalc], and [corvus].

These documents live here rather than in any one project because they
belong to all six. Each project's `AGENTS.md` states only its
**deviations** from them, and where a project's `AGENTS.md` conflicts
with a standard, the `AGENTS.md` wins for that project — so an
undocumented deviation is a defect.

| Document | Covers |
|---|---|
| [CMAKE-HOUSE-STYLE.md](CMAKE-HOUSE-STYLE.md) | Target-first CMake: naming, scoping, generator expressions, build types, options, the install contract, dependencies, presets |
| [CI-HOUSE-STYLE.md](CI-HOUSE-STYLE.md) | GitHub Actions: runner budget and runner labels, bounded parallelism, ISA hazards on hosted runners, action pinning, workflow linting, pre-commit hooks and when to adopt a formatter, what CI must exercise (weekly canary included), wheel builds |
| [DOC-CONVENTIONS.md](DOC-CONVENTIONS.md) | What `AGENTS.md`, `PLAN.md`, and the other repo documents are each for, how they cross-reference, the layer diagram and branding families, and what a new repo settles at the start |
| [WINDOWS-TOOLCHAIN.md](WINDOWS-TOOLCHAIN.md) | Windows build environment (MSVC and clang-cl): one-time setup, Smart App Control and Defender, per-session MSVC activation, generator selection, the multi-config stale-Debug hazard, clang-cl selection and porting, shell and text traps |
| [AGENT-WORKFLOW.md](AGENT-WORKFLOW.md) | Orchestrating subagents: briefs that name mechanisms, routing by acceptance protocol, checking reported results, recovery, background processes and sweep memory caps, commands the permission classifier refuses |
| [SESSION-START.md](SESSION-START.md) | The architecture check every session opens with, why a carried-over build path invalidates a validation leg, and enabling the commit hooks in a clone |
| [NUMERICAL-KERNEL-PROMOTION.md](NUMERICAL-KERNEL-PROMOTION.md) | When a consumer finds a better numerical method: fix it locally, write it to be moved, file it with corvus, corvus decides by its doctrine, one copy afterwards |
| [PERFORMANCE-MEASUREMENT.md](PERFORMANCE-MEASUREMENT.md) | **Rules 1–8 bind corvus (libstats audit open); 9–10 bind libstats.** Measuring a library function so the number is what a consumer gets: the shipped artefact, two build trees, the caller's shape, cold and warm; two hot-path rules (no small aggregates by value behind a wrapper, rare-path constants behind a branch); and attributing a cost: rule out code placement, separate the machine from the code |

## Records

[`records/`](records/) holds cross-repo efforts — the reasoning and the
evidence behind decisions that are now standing rules, plus any
follow-ups those efforts left open. At most one record is in progress at
a time, and it says so in its first line.

- [BUILD-STANDARDIZATION-PLAN.md](records/BUILD-STANDARDIZATION-PLAN.md)
  — the 2026-07 build-stack standardization across all six repos
  (complete; carries the open follow-up ledger).
- [CORVUS-ADOPTION-WORKPLAN.md](records/CORVUS-ADOPTION-WORKPLAN.md)
  — the order of work and machine needs for adopting corvus in libstats
  and libhmm (ACTIVE since 2026-09-28).
- [FLEET-DESIGN.md](records/FLEET-DESIGN.md) — the library family's
  shape: the peer rule (decided 2026-11-02), and the proposed library
  contract, parallelism model, composition concepts and candidate
  libraries (PROPOSAL; a design record, not an effort in progress).

## Using these

Every rule here was paid for by a real failure, and the incident is named
so the rule can be re-argued against evidence rather than restated as
dogma. If a rule no longer earns its keep, change it here — then update
the projects, not the other way round.

Reference these documents by URL. A `~/Development/...` path resolves on
exactly one machine; these are meant to work from any of them, from CI,
and from a browser.

## Contributions

This repository is published to be read, not contributed to — it records
decisions for a specific set of projects, so a change here without the
matching change in those projects is not a change worth taking. Pull
requests are not accepted; read, fork, or copy freely under the MIT
licence.

`main` takes direct pushes from the owner only, and a ruleset enforces
**verified signatures** on every commit, with no bypass — force-pushes and
branch deletion are refused as well.

[libhmm]: https://github.com/OldCrow/libhmm
[pylibhmm]: https://github.com/OldCrow/pylibhmm
[libstats]: https://github.com/OldCrow/libstats
[pylibstats]: https://github.com/OldCrow/pylibstats
[ewcalc]: https://github.com/OldCrow/ewcalc
[corvus]: https://github.com/OldCrow/corvus
