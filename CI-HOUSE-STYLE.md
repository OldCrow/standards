# CI House Style — OldCrow Projects

Standard for GitHub Actions workflows in libhmm, pylibhmm, libstats,
pylibstats, ewcalc, and corvus. Every rule here was paid for by a real
failure; the incident is named so the rule can be re-argued against
evidence rather than restated as dogma.

Two constraints shape everything: hosted runners are small (Linux: 2 vCPU,
~7 GB) and their **hardware is not guaranteed** — a job runs on whatever
silicon it draws. Rules 3 and 4 both follow from the second.

## 1. Runner budget

- Minimize job count. Add a job only when it produces information no
  other job can.
- Prefer **Release-only + `<PROJ>_WERROR`** over Debug/Release matrix
  duplication. Warnings are the reason to run a second configuration;
  the second configuration is not.
- Sweep variants **inside one job** when the setup dominates: corvus's
  Linux job walks AVX2 → SSE4 → SSSE3 → SSE2 sequentially, rebuilding
  only corvus, because a matrix would rebuild Highway four times for the
  same information.
- macOS and Windows jobs must justify themselves by coverage they alone
  give: native arm64/NEON silicon, MSVC-only diagnostics, the
  multi-config generator path, the clang-cl driver path
  ([WINDOWS-TOOLCHAIN.md](WINDOWS-TOOLCHAIN.md) §5). Not tier or version
  breadth — with one exception, below.
- **A repo builds at its supported floors.** The supported floor is what
  the README promises
  ([CMake house style, two floors](CMAKE-HOUSE-STYLE.md#compiler-minimum-version-guards-two-floors)),
  and a promise no job builds is untested. Where a hosted image provides
  the floor compiler, one leg builds and tests with it on a pinned image:
  AppleClang 16 on `macos-15` with
  `DEVELOPER_DIR=/Applications/Xcode_16.0.app/Contents/Developer`, and
  MSVC 19.44 on `windows-2022` (VS 2022 17.14). The floating legs stay
  for the newest toolchain. GCC 13 and Clang 17 are versioned tools on a
  pinned Ubuntu image (below); libstats builds both, corvus neither yet.
  Each floor leg asserts its compiler (§4).
- Docs-only pushes skip CI:
  `paths-ignore: ['**.md', 'docs/**', 'LICENSE']` on `push` and
  `pull_request` in real CI workflows (never on release/tag/pages ones).
- **Lint-only changes skip the jobs that need macOS.** A `changes` job
  classifies the diff, and those jobs carry a job-level `if:` on its
  answer; where macOS is a leg of a matrix, the whole matrix skips.
  Lint-only means `.pre-commit-config.yaml`, `lint-workflows.yml` and, in
  the Python repos, the mypy pin in `pyproject.toml`: most Dependabot PRs.
  - It fails towards building: an unknown path, a failed lookup or a
    failed `changes` job all build, and so do `schedule` and
    `workflow_dispatch`.
  - **Compare a push with the last green push run, not with the previous
    commit.** `cancel-in-progress` lets a lint-only push cancel the run
    before it; diffed against the previous commit, it would then skip and
    leave that code untested on `main`. The consequence: merge lint bumps
    once `main` is green, or they build. ewcalc, whose `changes` job
    predates this rule and compares with the previous push, skips on pull
    requests only.
  - Use a job-level `if:`, never `paths-ignore`, for these files: the
    `precommit` job must still run, and a skipped job satisfies a required
    check where a workflow that never starts leaves it pending.
- Every workflow sets `concurrency: { group: ..., cancel-in-progress: true }`
  and `permissions: contents: read`; every job sets `timeout-minutes`.

### Runner labels: float the label, or pin the image and the tool together

- **Default to `*-latest`.** A pinned label hard-fails on the day GitHub
  retires the image, and the job is cancelled before any step runs, so it
  leaves no log. A floating label rolls instead; a roll that breaks
  something fails a step, with a log. The incident: ewcalc pinned
  `macos-14` with no stated reason; GitHub retired the image on
  2026-11-02, and every PR was blocked on a required check that could not
  start. The monthly canary did not help — it passed on 2026-11-01.
- **A job that installs a versioned tool pins its image**
  (`clang-17`, `gcc-13`, `clang-format-17`), and the two move in one
  deliberate commit. A versioned tool on a floating label is the worst
  mix: the image rolls underneath an environment the job assumes is
  fixed. The incident: libstats ran `gcc-13` + `lcov` and `clang-17` TSan
  on `ubuntu-latest`; the roll to ubuntu-26.04 (lcov 2.x, libstdc++ 15)
  failed both legs in 2026-11 with no source change.
- **The same holds for `actions/setup-python`: never `python-version:
  "3.x"` under a tool that is not maintained against new Pythons.** Name
  a version, and say beside it when to raise it. The incident: libhmm's
  pre-commit job asked for `"3.x"`, which began resolving to 3.15 in
  2026-11; the `cmake-format` hook (cmakelang 0.6.13, no newer release)
  crashes there with `ValueError: Cannot use capturing groups in
  re.Scanner`, and the job read as a formatting failure on correctly
  formatted files (libhmm PR 149; pinned to 3.14 in `653f5ed`). It fires
  only when a changed file is CMake, so it stayed latent until one was.
- **Every pinned label carries its reason in a comment beside it.** The
  legitimate reasons so far: a versioned tool (above), a deliberate oldest
  baseline (ewcalc's AppImage builds on `ubuntu-22.04` for its glibc
  floor), a supported-floor leg (`macos-15` for Xcode 16.0, `windows-2022`
  for MSVC 19.44: the leg moves when the floor does), and no floating
  label existing (`ubuntu-24.04-arm`, and
  pylibhmm's `macos-15-intel` for native x86_64 wheels until libhmm can
  be cross-built). A pin with no comment is a defect.
- **The macOS runner image is not the macOS deployment target.**
  `MACOSX_DEPLOYMENT_TARGET` / `CMAKE_OSX_DEPLOYMENT_TARGET` set the
  oldest macOS the binary runs on and stay fixed while the image floats.
  No hosted runner executes on the deployment floor (macOS 13); the fleet
  machines verify it.
- Dependabot does not update `runs-on` labels. Review the pinned ones
  when GitHub announces an image retirement, which it does about a month
  ahead on the GitHub changelog.

### When hosted macOS runners are short

GitHub cancels a hosted job that gets no runner within about 15 minutes.
Its arm64 macOS pool ran short from 2026-11: 45% of our macOS jobs ended
that way from 2026-12-28 to 12-30. GitHub expects recovery over
January and February 2027
([staff reply](https://github.com/orgs/community/discussions/211885)).

- **Recognize the signature**: the job is `cancelled` with no steps and no
  runner, the run is `failure`, and the annotation reads "not acquired by
  Runner of type hosted". It says nothing about the code. A job cancelled
  within seconds was superseded by a newer push.
- **Re-run it; do not change its label.** `macos-15` and `macos-latest`
  fail alike. A waiting job tends to get a runner at about 0, 5 or 10
  minutes, so do not cancel it early.
- **Retry automatically with `retry-unacquired.yml`** [pilot in libstats,
  2026-12-31; not yet seen to retry a real run]. It re-runs a run only
  when every failed job has the signature, at most three times, and only
  the newest run of a concurrency group: re-running an older one cancels
  the newer. Copy it to another repo once the pilot has worked; remove it
  when the pool recovers.
- **No self-hosted runner on a public repo.** A pull request could run
  its code on the machine.

## 2. Never `--parallel` unbounded

`cmake --build --parallel` with no argument means unlimited `make -j`,
which OOM-kills a 7 GB runner. Bound every build step to memory:

The fleet idiom, verbatim (libstats `ci.yml`, `avx512-testing.yml`):

```yaml
- name: Build
  run: |
    MEM_GB=$(awk '/MemAvailable/{printf "%d", $2/1048576}' /proc/meminfo 2>/dev/null || echo 4)
    CPU=$(nproc 2>/dev/null || echo 2)
    MEM_JOBS=$(( MEM_GB / 2 ))
    JOBS=$(( MEM_JOBS < CPU ? MEM_JOBS : CPU ))
    JOBS=$(( JOBS < 1 ? 1 : JOBS ))
    echo "Parallel build jobs: ${JOBS}"
    cmake --build build --parallel "${JOBS}"
```

Divide by 3 rather than 2 for sanitizer builds (ASan+UBSan roughly
doubles peak memory per TU). The `|| echo` fallbacks keep the block
portable to runners without `/proc/meminfo` or `nproc`; echoing the
chosen count is what lets a later OOM be diagnosed from the log alone.
macOS runners (14 GB) use the full logical CPU count.

**Recognize the signature**: exit 143, "runner received a shutdown
signal", mass `Terminated` messages, dying at 2–3 minutes. That reads as
a timeout or as infra preemption, and it was misdiagnosed as both for a
full session (libstats `8e12517`, then again in `avx512-testing.yml` at
`6a68200`, where the bug hid because the step usually skips). It is OOM.
The tell that it is *not* preemption: other jobs on the same commit that
already bound their parallelism run to completion.

## 3. Never `-march=native` on a hosted runner

Use the project's portable/baseline mode instead
(`-DLIBHMM_PORTABLE=ON`). Runtime-dispatch TUs keep their per-ISA
targeted flags, so SIMD coverage is unchanged — only the
whatever-this-host-happens-to-be flag goes away.

The incident (libhmm `995ba60`): a runner advertised `avx10.1-256`;
current Clang promotes that to `avx10.1-512` with
`-Winvalid-feature-combination`, fatal under `-Werror`. **Do not fix this
class by suppressing the warning** — the promotion can emit 512-bit code
that a 256-max VM faults on, trading a red build for a SIGILL in tests.
The same reasoning bans CPU-probed `/arch:` selection under MSVC.

## 4. Assert what a job proves

A job that infers its own configuration from the host is not evidence.

- Cap the dispatched SIMD tier explicitly *and* assert the tier reached
  (corvus `CORVUS_DISABLED_TARGETS` + `CORVUS_EXPECT_TARGET`). Uncapped,
  a job silently tests whatever silicon it drew and skips the tier its
  name claims.
- A floor leg asserts the compiler it is named for, and fails closed
  without it: an image change that drops the toolset still builds and
  tests green on the image's default compiler, and checks no floor. The
  macOS leg greps `clang++ --version` for `Apple clang version 16\.`; the
  MSVC leg greps `build/CMakeFiles/*/CMakeCXXCompiler.cmake` for
  `set(CMAKE_CXX_COMPILER_VERSION "19.44.`. libstats verified both on
  2026-12-12 (Apple clang 16.0.0, MSVC 19.44.35230).
- Assert configure-time decisions the job depends on — corvus greps its
  configure log for `using system Highway` before trusting that the
  install rules were even enabled.
- Where a green run only re-exercises a fix if it draws particular
  hardware, say so in the workflow comment and carry it as a watch item.
  A green that skipped the step is not a green.
- **A guard must be able to fail, and that is proved by running it once
  against the broken build, on the platform it targets** — not by reading
  it. libstats #97 shipped two guards in a row that were structurally
  inert and looked fine in review: a *one-sided* assertion ("Tier 2 is
  within 1.6e-7") that also passes on a Tier 1 build, so it could never
  notice the regression it existed for; then a guard placed in a
  timing-labelled binary that the correctness run excludes by label, so a
  full green CI proved only that it compiled. libhmm's #75 fix ran its
  new guard against the pre-fix build and confirmed the failure with its
  diagnostic; libstats did not, and that omission is what let the second
  inert guard through.
- Configuration guards are **two-sided**: the guard decides the expected
  answer independently (e.g. via `__cpp_lib_math_special_functions`
  whether the compiler has the C++17 special math functions), then
  requires the library to agree. Asserting only that the fallback meets
  the fallback's tolerance verifies nothing about which path was built.

## 5. Actions hygiene

- **SHA-pin every action**, third-party and `actions/*` alike, with a
  `# vX.Y.Z` comment. Resolve via
  `gh api repos/OWNER/REPO/commits/TAG`, cross-check against
  `gh api repos/OWNER/REPO/tags`. Watch two shapes the naive pin regex
  misses: non-`vN` refs (`pypa/gh-action-pypi-publish@release/v1`) and
  subpath actions (`github/codeql-action/init`).
- `persist-credentials: false` on every checkout.
- `permissions: contents: read` at workflow level; elevate
  (`pages: write`, `id-token: write`, `attestations: write`) on the
  single job that needs it, never workflow-wide.
- Dependabot covers the `github-actions` ecosystem in every repo.
  **Group `github/codeql-action*`** — init and analyze must move
  together, and split bumps are individually un-mergeable by
  construction (each fails with a version-mismatch error).
- Merging a Dependabot PR that touches `.github/workflows/**` through
  `gh` needs the token's `workflow` scope; without it only already
  up-to-date PRs merge.

## 6. Linting the workflows

Every repo carries an identical `lint-workflows.yml`, triggered only on
`paths: ['.github/workflows/**']`: `reviewdog/action-actionlint`
(`fail_level: error`) plus a pinned `zizmor` run with
`--min-severity medium`. The severity floor is deliberate — zizmor's CLI
exits nonzero on *any* finding including informational ones, and the
actual bar is zero medium/high.

Two traps, both cost real time:

- **Two different check-runs are named `actionlint`.** The Actions *job*
  passes or fails on reviewdog's `-fail-level`; the reviewdog
  `github-check` reporter posts a *separate* check-run of the same name
  governed by `-level`, which goes red on findings in changed files. A
  repo's native CodeQL "Default setup" can post a third. Always trace
  job ID → run ID (or the check-run's `.app.name`) before attributing a
  failure.
- **Findings are latent until a PR touches the file.** `filter_mode: file`
  means only changed files report, so pre-existing findings in `ci.yml`
  stay invisible until a Dependabot PR edits it. "Green on main, red on
  the bump PR" is expected, not a regression. Fix at source so it does
  not matter which file the next PR touches.

A third, fixed: **`reviewdog: failed to post result: PATCH
…/check-runs/<id>: 404 Not Found` is not a lint finding.** reviewdog
creates its check-run and updates it about a second later; GitHub
sometimes answers the update with 404 because the new check-run is not
yet visible where the request lands. reviewdog 0.21.3 retries it, and
`reviewdog/action-actionlint` bundles that from v1.83.0. Seven runs failed
this way across four repos on 2026-11-11, all on v1.81.x or older; corvus,
already on v1.83.0, had none in 40 runs. Keep the action at v1.83.0 or
newer.

Two shellcheck findings are known false positives — fix the *expression*,
never the logic: SC2193 on `[[ "${{ matrix.x }}" == gcc* ]]` (actionlint
substitutes a placeholder before shellcheck sees it; route matrix values
through step `env:` and compare the shell variable — also the
injection-safe pattern), and deliberate word-splitting (ewcalc's keychain
list), which takes a targeted `# shellcheck disable=` plus a reason.

### Pre-commit hooks

Adopted fleet-wide 2026-11-11. Every repo has a `.pre-commit-config.yaml`.

- **One config, run in two places.** The local hook
  (`python -m pre_commit install`) gives feedback before the commit
  exists; a `precommit` job in `ci.yml` runs the same config and is the
  gate. A local hook is opt-in per clone: libstats had the fullest hook
  set in the fleet and, on the Windows machine, no installed hook and no
  workflow running it, so nothing enforced it.
- **CI runs every hook on all files, every time**
  (`pre-commit run --all-files`). libhmm's job checked changed files
  only, which is how a hook that crashed on Python 3.15 stayed hidden
  until a PR touched CMake (libhmm PR 149), and how 9 of its 10 CMake
  files drifted out of the style the hook was supposed to hold.
- **Necessary and sufficient.** Every hook must be able to fail, and no
  hook repeats another.
  - *Show it fails.* Run each project hook against a planted violation
    before trusting it. libstats carried three hooks that printed
    warnings and always exited 0; in CI they were indistinguishable from
    working ones.
  - *No second opinion.* libstats's include-order hook expected the
    reverse of the order `.clang-format` enforces and warned on almost
    every correctly formatted file (335 warnings over 223 files). The
    formatter owns include order; the hook was deleted.
  - *No rule the repo does not follow.* Its copyright-header hook warned
    on 756 files, and no C++ file carried a header. Deleted.
  - *Gaps first.* Make a check that cannot fail enforce before deleting
    a duplicate; a faithful port of a broken check is not done until the
    report says what is broken.
- **Base hooks in every repo** (`pre-commit/pre-commit-hooks`):
  `trailing-whitespace`, `end-of-file-fixer`, `mixed-line-ending
  --fix=lf`, `check-yaml`, `check-json`, `check-merge-conflict`,
  `check-case-conflict`, `check-added-large-files`. actionlint is not a
  local hook: it needs a Go toolchain, and `lint-workflows.yml` already
  runs it.
- **`.gitattributes` with `* text=auto eol=lf` is a precondition.**
  Without it a Windows checkout is CRLF and the line-ending fixer
  rewrites the working tree on every run. ewcalc adds `eol=crlf` for the
  files Visual Studio and PowerShell own.
- **Captured output keeps its bytes.** Exclude generated data, oracle
  reference sets and archived bench evidence from the fixers (corvus,
  libstats). Two libstats evidence files hold lone carriage returns that
  the line-ending fixer would have corrupted.
- **Pins.** Every hook `rev` is a released tag; the job pins
  `pre-commit` and names its Python (§1). Dependabot's `pre-commit`
  ecosystem opens the update PRs. A linter has one pin: pylibstats and
  pylibhmm took `ruff` out of the `lint` job when the hook arrived.
- **Project hooks are Python**, not shell, so they run on a Windows
  clone without Git Bash.
- **CMake is formatted with gersemi.** cmake-format (cmakelang 0.6.13)
  has no newer release and crashes on Python 3.15.
- **No `actions/cache` for hook environments where zizmor objects.** Its
  `cache-poisoning` audit rejected the cache step in ewcalc's and
  libstats's `ci.yml`; those two jobs reinstall the hooks each run.
- **A hook that rewrites a file fails the commit and leaves the old
  content staged.** pre-commit stashes unstaged changes, runs, and
  restores them; a fixer (whitespace, clang-format) exits non-zero with
  its fix unstaged. In a sequence of commits the next `git add` and
  commit then carry the first group's files as well (libstats,
  2026-10-14: three failed rounds and one merged commit that had to be
  split). Run the hooks on the files first
  (`python -m pre_commit run --files …`), start each group from a clean
  index (`git reset`, then `git add`), and read `git status --short`
  before each commit: a `git add` that names one path already removed
  stages nothing at all (libstats, 2026-07-21: 11 files missed their
  commit).

Adopting a source formatter is a separate decision per repo:

- **Read the repo's `PLAN.md` and `AGENTS.md` for an earlier formatter
  decision first.** ewcalc went through two clang-format PRs although its
  `PLAN.md` had already rejected `dotnet format` for the same reason.
- **Tune the style to the code, measure, then decide.** corvus tried
  both sibling styles (about 15,900 changed lines each) before a config
  matching its own code brought that to about 1,800.
- **A formatter can be the wrong tool.** ewcalc's C++ is hand-aligned
  throughout, and clang-format has no option that keeps aligned call
  arguments: with a tuned style, about 1,690 of 2,434 changed lines were
  lost alignment. ewcalc has no source formatter, by decision.
- **Reformatting is not behaviour-neutral for the tooling.** ewcalc's
  first attempt split one-line `if` statements. That detached a
  `cppcheck-suppress` comment from its line, and cut measured line
  coverage from 77.0% to 68.4% against a 75% gate, with no code change.
- **Guard tables.** clang-format rewrites a braced table to one element
  per line. corvus wraps its coefficient and test-vector tables in
  `// clang-format off` / `on`.
- **The reformat is its own commit**, listed in `.git-blame-ignore-revs`,
  and merged by a method that keeps its SHA (a merge commit; squash and
  rebase both rewrite it).

## 7. Caching

No caching by default — it is complexity that hides staleness. Add it
when a step's cost actually grows, and say so in a comment. The one
adopted case is corvus building pinned Highway 1.4.0 from source (~2–4
min/run): key = pin + `runner.os` + `runner.arch`, **exact match only, no
`restore-keys`**, so a pin bump always rebuilds rather than silently
resurrecting the old prefix.

## 8. What CI must exercise

- The **installed** path, not just the build tree: install to a prefix,
  configure and build `consumer_example/` against it via `find_package`,
  run the resulting binary, then `pkg-config --exists --print-errors
  <proj>`. One leg (Linux/Release) is enough.
- Sanitizers (ASan+UBSan together, one Debug job) — not separate runners.
  Turn tools and examples off in that job; only `ctest` output counts, so
  instrumenting them buys nothing but compile time.
- A **weekly canary**: `schedule:` cron (Saturday, minutes staggered across
  repos), so runner-image and toolchain drift surfaces without waiting
  for a push. Publish and packaging steps stay gated on tag refs, so
  scheduled runs build and test only. Check job-level `if:` conditions
  actually admit `github.event_name == 'schedule'` — otherwise the canary
  silently no-ops.
  - Saturday, because macOS runners are least contended then: from
    2026-11-09 to 12-30 none of 17 Saturday macOS jobs went without a
    runner. GitHub starts scheduled runs hours late (7 to 17 in
    2026-12), so the day matters and the hour does not: Monday 03:00 UTC
    crons ran at the weekday peak, and on 2026-12-28 11 of 12 arm64
    canary jobs got no runner.
  - Weekly, not monthly, because Dependabot opens PRs weekly and a
    monthly baseline cannot say which side broke. The incident
    (2026-11): the ubuntu-26.04 roll failed libstats's coverage and TSan
    legs, and it surfaced as red Dependabot PRs that looked like bad
    bumps. A red PR against a green canary is the bump; a red canary is
    the environment.
  - Every scheduled workflow ends with a `canary-report` job that
    `needs:` the others and, on `schedule` only, opens a
    "Canary failed: <workflow>" issue or comments on the open one.
    GitHub notifies only whoever last edited the cron line, which is not
    a reliable signal.
- Release and publish jobs trigger on tag push or `workflow_dispatch`
  only, never on PR. `paths-ignore` is not evaluated for a new tag, so it
  cannot skip a release.

## 9. Wheel builds (pylibhmm, pylibstats)

The contract settled at pylibhmm v0.10.0 and pylibstats v0.5.0
(2026-08-16). Every rule failed silently before it was written down.

- **`CIBW_BUILD` allowlist, never a `CIBW_SKIP` denylist.** The denylist
  cannot express the invariant it exists for and fails open: in one
  pylibstats tag run, `cp314-*` did not match the free-threaded `cp314t-`
  prefix, and nothing named cp315 because 3.15 did not exist when the
  line was written — so the run built and died on interpreters that were
  never in the intended set. An allowlist fails closed, and 3.15+ needs
  no workflow change until it is deliberately admitted. `musllinux` stays
  a `CIBW_SKIP` entry: it is an ABI axis orthogonal to the interpreter
  set, and SKIP is applied after BUILD.
- **The allowlist is *defined* as what the `ci.yml` matrix covers.** The
  two must agree or the allowlist is decoration — pylibstats shipped
  cp314 wheels from 0.1.5 onward while `ci.yml` never tested 3.14.
- **`requires-python` moves in the same change as the built set.**
  pylibhmm 0.9.2/0.9.3 declared `>= 3.11` on PyPI while shipping no
  cp311 wheel: a 3.11 user passes the metadata gate, finds no wheel, and
  pip silently falls back to compiling the sdist on their machine.
- **The abi3 pairing is one mechanism in two files — set both or
  neither.** `wheel.py-api` only *tags* the wheel; nanobind's
  `STABLE_ABI` gates on `TARGET Python::SABIModule`, which exists only
  when `find_package(Python)` is given `${SKBUILD_SABI_COMPONENT}`. The
  key without the component produces a wheel tagged `cp312-abi3` around a
  version-locked binary — installs on 3.13+, then fails to import, and
  nothing warns at any layer. CI is structurally blind to it:
  cibuildwheel tests each wheel on the interpreter that built it, the one
  version where the broken form still works. Verify by inspecting the
  module's link target (`_core.pyd` → `python3.dll`, not
  `_core.cp312-*.pyd` → `python312.dll`), and keep the later
  interpreters in the allowlist even though they add no wheel —
  installing the abi3 wheel on an interpreter it was not built with is
  the only check that closes the class.
- **Pin cibuildwheel.** Unpinned, the set of interpreters it knows about
  grows on upstream's schedule — which is what flipped a passing
  2026-08-01 canary to a tag-day failure with no commit in between. Same
  reasoning as the action pinning in §5.
- **Require CMake 4.1.2+ through `cmake.version`, not the runner image.**
  It is upstream's supported CMake for free-threaded builds: below it,
  scikit-build-core cannot set `Python_FIND_ABI` without breaking
  `Development.Module` discovery. 1.1.0 set it regardless and failed every
  3.14t job on the runners' CMake 3.31 (2026-09-28, both repos;
  scikit-build/scikit-build-core#1597); 1.1.1 reverted to a fallback. Set
  `cmake.version = ">=4.1.2"` under `[tool.scikit-build]` — when the CMake
  on PATH is older, scikit-build-core fetches one from PyPI, so CI, the
  wheel jobs and sdist users all build on the same supported floor
  without a workflow step. A scikit-build-core release that breaks a job
  is excluded by `!=`, not capped by `<`: a cap also blocks the fixed
  release after it.
- **Hold the release tag until the post-merge `main` run is green.** In
  both repos a `v*` tag push runs `wheels.yml` and its publish job, so
  the push is the PyPI release, and PyPI never lets a version be
  uploaded twice. Create and verify the signed tag locally after the
  merge; push it once every job of the `main` run has passed, even when
  the PR's own run passed on the same tree; watch the wheel and publish
  jobs; publish the GitHub release last. This is a decision, not the
  lesson of a failure (owner, 2026-09-19: a few minutes of CI is cheap
  against a publish that cannot be undone). One approval to publish
  covers both repos in a session.

## 10. Verification discipline

- The first real CI run is the gate. Local `actionlint`/`zizmor` do not
  reproduce reviewdog's severity mapping or zizmor's exit behavior, and
  YAML validity proves nothing about a job.
- A local AppleClang build says nothing about a GCC or Linux-Clang flag
  set. GCC reports every diagnostic in a TU but stops the build at the
  first failing TU, so strict-warning fixes arrive one wave per CI round;
  budget for that, or reproduce locally with bare
  `g++-NN -fsyntax-only` over the flag list from `flags.make`. On
  Windows, run the mingw `g++ -fsyntax-only` over every changed TU before
  pushing: MSVC and AppleClang supply transitive includes (`<cstring>`
  for `std::memcpy`) that libstdc++ does not, and that miss failed all
  four Linux legs of libhmm v4.4.1 at once.
- **Brace every `if` and `else if` whose body is a gtest macro.**
  `EXPECT_*` and `ASSERT_*` expand to `if`/`else`, and GCC's `-Wall`
  rejects the unbraced form under `-Werror` (`-Wdangling-else`). gtest
  silences the same warning for Clang, so AppleClang reports nothing
  even with `-Werror=dangling-else` (checked against AppleClang 15 and
  GCC 16, 2026-12-04), and MSVC did not flag it either: only a GCC leg
  sees it. It cost libstats PR 147 three CI rounds (2026-09-05), the last for
  an `else if` site a grep sweep had missed. Check locally with
  `g++-NN -fsyntax-only -Werror=dangling-else` over the test sources,
  not with a pattern search.
- `gh pr checks` reports a job that hit `timeout-minutes` as `cancel`,
  not `fail`.
- Enabling a strict configuration that has never run to completion is a
  code change, not a CI change. Expect it to fail the first time.
