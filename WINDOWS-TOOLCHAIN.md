# Windows Toolchain — OldCrow Projects

Canonical Windows build environment (MSVC and clang-cl) for libhmm, pylibhmm, libstats,
pylibstats, ewcalc, and corvus. Consolidated 2026-09-07 from the four
copies that had grown independently in libstats, libhmm, pylibhmm, and
pylibstats. Each repo's AGENTS.md states only its *deviations* and the
repo-specific commands (its own targets, test binaries, and artifacts);
when they conflict, the repo's AGENTS.md wins for that repo.

Paths below are common defaults. Windows tool locations vary by
installation method — direct installer, `winget`, `chocolatey`, Microsoft
Store — and Build Tools and full VS editions install to different
directories. Prefer `vswhere` over hard-coding any of them.

## 1. One-time setup

- **Visual Studio 2022 (17.x) or later**, C++ desktop workload. Build Tools
  alone are sufficient; a full IDE edition is not required. Verified through
  VS 2026 (v18, MSVC 14.5x). Install from
  <https://visualstudio.microsoft.com/downloads/>,
  `winget install Microsoft.VisualStudio.2022.BuildTools`, or
  `choco install visualstudio2022buildtools`.
  - Build Tools: `C:\Program Files (x86)\Microsoft Visual Studio\{version}\BuildTools\`
  - Full editions: `C:\Program Files\Microsoft Visual Studio\{version}\{edition}\`
  - `{version}` is `2022` for VS 17.x and `18` for VS 2026; `{edition}` is
    Community, Professional, or Enterprise.
- **clang-cl**, for the repos that build with it (§5): the Visual Studio
  component "C++ Clang tools for Windows", which installs to
  `{VS}\VC\Tools\Llvm\x64\bin\`, or a standalone LLVM
  (`winget install LLVM.LLVM`). Either way it still needs the MSVC
  installation above for the linker, the CRT, and the Windows SDK.
- **CMake ≥ 3.25** — <https://cmake.org/download/>, `winget install Kitware.CMake`,
  or `choco install cmake`. Generator support for a new VS major version needs
  a correspondingly new CMake: VS 2026 needs CMake ≥ 4.1.
- **Smart App Control must be Off** — Windows Security → App & Browser
  Control → SAC settings. SAC blocks locally compiled executables outright.
  Turning it off is one-way: it cannot be re-enabled without a Windows reset.
- **Add a Defender exclusion for the repo root**, from an elevated shell:
  `Add-MpPreference -ExclusionPath "<repo root>"`. Without it,
  cloud-delivered protection intermittently quarantines freshly linked test
  executables. This surfaces as ctest reporting `BAD_COMMAND` or "Not Run" on
  a rotating subset of tests — on 2026-09-03 two consecutive suite runs each
  lost a different 3–5 binaries. The detection is consistently
  `Trojan:Win32/Wacatac.B!ml`: the `!ml` suffix marks it as Defender's machine
  -learning heuristic firing on unsigned, locally linked binaries, not a real
  finding. **If a test executable vanishes after a successful build, suspect
  quarantine before suspecting the build.**
- **Know the pinentry foreground trap; do not "fix" it by disabling the
  foreground lock.** A background process cannot raise a window while the
  foreground lock is active, and gpg-agent is one — so the pinentry it spawns
  opens *without focus*. It never reports a permission problem: a commit fails
  `gpg: signing failed: Timeout`, an SSH push or fetch fails `agent refused
  operation`, and a foreground command can simply sit for minutes with the
  dialog behind the terminal. On 2026-09-07 that cost four failures across two
  repos and two killed commands. **Until you answer it, a YubiKey touch lands
  in whatever window actually holds focus — for a key in OTP mode, that types
  a one-time password into that window.**
  - **Recovery when it happens:** click the unfocused pinentry in the taskbar
    (it flashes), enter the PIN, retry.
  - **The fleet's mitigation is fewer prompts, not less protection.** The
    native agent's `default-cache-ttl` is 3600 rather than the 600 default, so
    a working session meets the prompt roughly six times less often;
    `max-cache-ttl` stays at 7200, so the outer bound on a single unlock is
    unchanged. Batching helps for the same reason: a signed commit and its
    push share one cache entry, so doing them together costs one prompt.
  - **What we deliberately did not do:** set
    `HKCU\Control Panel\Desktop\ForegroundLockTimeout` to 0. That disables the
    foreground lock for everything, letting any process steal focus mid-typing
    — the mirror of the hazard above — and unexpected focus changes are worse
    than an occasional extra prompt. Two findings if you ever revisit it: the
    registry holds `200000`, which is Windows' own default and not anyone's
    choice, and no Group Policy imposes it; but the *live* value read through
    `SystemParametersInfo(SPI_GETFOREGROUNDLOCKTIMEOUT)` is `0x7FFFFFFF`, set
    at runtime by something we did not identify. A registry-only edit may
    therefore not take effect at all — `SPI_SETFOREGROUNDLOCKTIMEOUT` with
    `SPIF_UPDATEINIFILE | SPIF_SENDCHANGE` is the route that changes both, and
    even then it may not survive the next logon.
- **Triage a signing or SSH failure by its symptom before restarting
  anything.** Signing and SSH both go through the native gpg-agent
  (`C:\Program Files\GnuPG\bin`, home `%APPDATA%\gnupg`), which owns
  `\\.\pipe\openssh-ssh-agent`; the Windows `ssh-agent` service stays
  disabled so it cannot contend for the pipe. Five causes were recorded
  between 2026-08-01 and 2026-11-11, in five separate notes that had begun to
  contradict each other; the wrong remedy costs a PIN cache or an hour.

  | Symptom | Cause | Action |
  |---|---|---|
  | `Load key "...yubikey_ed25519.pub": invalid format`, then `Permission denied (publickey)` | The native agent is not running; it is not launched at login | Kill the MSYS agent, then launch the native one (commands below) |
  | `agent refused operation` right after `Server accepts key`; or the first commit after an idle spell fails `signing failed: Timeout` | A PIN prompt or a touch went unanswered | Retry once a few seconds later; it usually succeeds. A second failure: stop, the user must answer the prompt |
  | A commit sits for minutes, then `signing failed: Timeout` | The pinentry is open without focus (above) | The user clicks it in the taskbar; retry |
  | Immediate `Timeout` with no prompt, a retry does not clear it, SSH refuses in the same breath | The agent or scdaemon is wedged | `gpgconf --kill gpg-agent scdaemon`, `gpgconf --launch gpg-agent`, then a `gpg --clearsign` probe before the real commit. Expect a PIN prompt afterwards |
  | `server 'gpg-agent' is older than us` beside the timeout | An update replaced the clients but not the running daemons | `gpgconf --kill all`, relaunch. If it survives that, look for `*.exe.tmp` in the GnuPG `bin` directory and reinstall Gpg4win from an elevated shell |

  - Launch order after a cold start, from PowerShell:
    `& "C:\Program Files\Git\usr\bin\gpgconf.exe" --kill all`,
    `& "C:\Program Files\GnuPG\bin\gpgconf.exe" --kill all`,
    `& "C:\Program Files\GnuPG\bin\gpgconf.exe" --launch gpg-agent`. Verify
    with `C:\Windows\System32\OpenSSH\ssh-add.exe -l`, which lists the card.
  - **Run none of this from Git Bash.** Bare `gpg`, `gpgconf` and `ssh-add`
    there are the MSYS builds: they report success against a different
    agent, and that agent's scdaemon takes the card away from the native
    one. `ssh-add -l` from Git Bash fails whatever the real state.
  - The agent caches one PIN and offers it to both the signing and the
    authentication slot (seen in `gpg-agent.log` on GnuPG 2.4.4, Linux,
    2026-12-05; not re-checked on Windows), so one PIN entry serves a commit
    and its push. The card verifies each slot separately and each operation
    needs its own touch: a push that works says nothing about whether a
    commit will sign.
  - Run each signed commit, fetch and push as its own command, unpiped, and
    check it; that rule is in the global rules now, because it bit Linux
    too (a piped fetch printed the key error and exited 0, 2026-12-05).
    Here a timeout poisons the rest of the same command line, so a chained
    push fails with a generic `Permission denied`, and the last line of a
    failed fetch reads "and the repository exists."
  - To compare a clone with its remote without the key:
    `gh api repos/OldCrow/<repo>/commits/main --jq .sha` against
    `git rev-parse HEAD`. `gh` uses its own HTTPS token.
  - Tags are signed, so `git tag <name>` without `-m` fails "no tag
    message"; use `git tag -s <name> <ref> -m "..."`.
  - `GnuPG.Gpg4win` and `GnuPG.GnuPG` both install into
    `C:\Program Files\GnuPG`; an upgrade of either splits client and daemon
    versions. `GnuPG.GnuPG` is pinned (`winget pin add`) for that reason.

## 2. Per-session toolchain activation

Whether you need this depends on the generator, so check before assuming:

- **Visual Studio generator** (the CMake default on Windows): no activation
  needed. The generator locates its own toolchain.
- **Ninja, or invoking `cl.exe` or `clang-cl` directly**: activate MSVC once
  per PowerShell session. It does not persist. clang-cl takes `link.exe`,
  `rc.exe`, `INCLUDE` and `LIB` from this environment; with the
  VS-bundled copy, also put `$vsPath\VC\Tools\Llvm\x64\bin` on `PATH`.

```powershell
# Locate the newest installed Visual Studio, any version or edition:
$vsPath = & "${env:ProgramFiles(x86)}\Microsoft Visual Studio\Installer\vswhere.exe" -latest -products * -property installationPath
$vcvars = "$vsPath\VC\Auxiliary\Build\vcvars64.bat"
# Or pin one explicitly, e.g. VS 2022 Build Tools:
#   "C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\Auxiliary\Build\vcvars64.bat"
$envVars = cmd /c "`"$vcvars`" > nul && set"
foreach ($line in $envVars) {
    if ($line -match "^([^=]+)=(.*)$") {
        [System.Environment]::SetEnvironmentVariable($Matches[1], $Matches[2], 'Process')
    }
}
```

For Unicode glyphs in tool output, set UTF-8 for the session as well:

```powershell
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
$OutputEncoding = [System.Text.Encoding]::UTF8
```

## 3. Generator selection

Do not pin a generator locally. CMake's default auto-selects the newest
installed Visual Studio; a hard-coded
`CMAKE_GENERATOR="Visual Studio 17 2022"` breaks the moment VS upgrades in
place, because a 2022→2026 upgrade leaves an empty `2022\` directory behind
and the pin still resolves to it. Toolset reproducibility belongs to CI,
where the runner image pins it. Pass an explicit generator only to
troubleshoot generator selection itself.

This is the Windows case of the generator-agnostic rule in
[CMAKE-HOUSE-STYLE.md](CMAKE-HOUSE-STYLE.md) §1, and of its ban on a
`generator` field in presets (§9). The one exception is the
`windows-clang-cl` preset, which must pin Ninja (§5).

## 4. Multi-config hazard: stale Debug binaries

The Visual Studio generator is multi-config and writes Debug and Release
executables to the *same* output directory. A stale Debug executable next to
a Release DLL is a CRT mismatch, which presents as heap corruption at
runtime rather than as a link error.

`cmake --build --clean-first` does not save you: it cleans Release artifacts
but leaves existing Debug executables alone when their timestamps look
current.

After any clean rebuild, verify a dynamic test executable links the Release
CRT:

```powershell
dumpbin /imports <build>\tests\<some_dynamic_test>.exe | Select-String vcruntime
# VCRUNTIME140.dll  = Release, correct
# VCRUNTIME140D.dll = Debug, stale — delete the EXE and rebuild that target
```

Each repo's AGENTS.md names the specific binaries worth checking.

## 5. clang-cl

clang-cl is Clang behind an MSVC-style command line. It links against the
MSVC CRT and produces MSVC-ABI objects, so its libraries mix freely with
`cl.exe` ones. corvus and libstats support it; it is the full-speed
Windows build for anything that compiles corvus:

- **Highway blocklists every AVX-512 target under `cl.exe`**, so a
  corvus compiled by MSVC dispatches AVX2 at best, on any CPU.
- **`cl.exe` compiles corvus's kernels 3–19× slower** than clang-cl does
  at the same tier (Zen 4, 2026-09-30; libstats
  `docs/bench-evidence/2026-09-30-zen4-clangcl-avx2/`). Results are
  bit-identical.

So Windows performance numbers come from a clang-cl build, and a
`cl.exe` build of a corvus consumer is a correctness and diagnostics
build. libstats warns at configure time when `cl.exe` is compiling a
fetched corvus.

**Selecting it.** After §2's activation:

```powershell
cmake --preset windows-clang-cl        # Ninja, Release, clang-cl for C and C++
```

Beyond the build type, the preset pins two things no other preset does:

- *The generator.* The Visual Studio generator ignores
  `CMAKE_CXX_COMPILER` and `CMAKE_BUILD_TYPE`: without Ninja the preset
  silently yields an MSVC Debug build under a name promising clang-cl
  Release. This is the exception to the no-`generator` rule.
- *C as well as C++.* Highway enables both languages; leaving C to
  default hands MSVC-style flags to a GNU-driver `clang`.

With the Visual Studio generator, select the toolset instead:
`cmake -B build -A x64 -T ClangCL`.

**Three ways to combine the compilers**, all verified on libstats:
everything with clang-cl (the preset; dependencies fetched); `cl.exe`
for the consumer with a clang-cl corvus and Highway installed to a prefix
and found through `CMAKE_PREFIX_PATH`; everything with `cl.exe` (slow
corvus). One FetchContent tree cannot mix compilers, which is why the
second needs the installed prefix.

**ISA flags.** Give clang-cl `cl.exe`'s `/arch:` flags, not GNU `-m`
flags, so both compilers build the same ISA from one CMake branch:
`/arch:AVX2` is AVX2 plus FMA, F16C, BMI1/2, LZCNT and MOVBE;
`/arch:AVX512` adds AVX-512 F, CD, BW, DQ and VL. Branch on
`MSVC OR (CMAKE_CXX_COMPILER_ID MATCHES "Clang" AND WIN32)` for per-file
SIMD flags (libstats `cmake/SIMDApplication.cmake`, `606607f`). With
FMA enabled clang-cl contracts `a*b + c` by default (`-ffp-contract=on`)
while `cl.exe` does not, so an exact-arithmetic sequence must spell its
fusions or turn contraction off for its file; clang-cl takes that as
`/clang:-ffp-contract=off`.

**Porting a repo to clang-cl** — what broke in libstats, in order of how
much it explained:

- `-Wall` means `cl.exe`'s `/Wall`, i.e. `-Weverything`. Use `/W4`
  (clang-cl's `-Wall -Wextra`). Branch on
  `CMAKE_CXX_COMPILER_FRONTEND_VARIANT STREQUAL "MSVC"`, not on
  `CMAKE_CXX_COMPILER_ID` alone, which is plain `Clang`.
- Both `_MSC_VER` and `__clang__` are defined. An `#if` that tests
  `__clang__` or `__GNUC__` first takes the GNU branch
  (`<cpuid.h>`, `__cpuid_count`) while the includes took the MSVC one
  (`<intrin.h>`, `__cpuidex`). Test `_MSC_VER` first.
- The driver rejects GNU options that are not warnings: `-pedantic` is
  `-Wpedantic`; others pass through as `/clang:<option>`.
- `/arch:SSE2` does not exist on x64. `cl.exe` ignores it; clang-cl
  warns.
- A fetched GoogleTest builds its own sources with `-WX` under an
  MSVC-style driver; 1.17.0 trips Clang 21's `-Wcharacter-conversion`.
  Suppress it on GoogleTest's targets, and fetch GoogleTest `SYSTEM`.
- Expect diagnostics the `cl.exe` build never showed: undiscarded
  `[[nodiscard]]` results, `inline` on a function defined in another
  file, and under a strict warning set sign conversions in Win32 calls.

**CI.** A clang-cl leg asserts its own compiler — `CMakeCXXCompiler.cmake`
must say `Clang` with the `MSVC` frontend — because a leg that falls back
to `cl.exe` still builds and tests green. Hosted runners do not all have
AVX-512, so a leg cannot assert a SIMD tier; tier evidence comes from
native runs.

## 6. Timing runs: power throttling

A locked screen puts running processes under Windows power throttling
(EcoQoS): the process runs at base clock, about
1.5× slower on a Zen 4 laptop, and it keeps that state after unlock
(libstats, 2026-10-05: an overnight R3/R8 run throttled for its whole
length). Timing results from such a run read as a dispatch or threshold
anomaly, not as a clock change.

Opt each measured process out before it starts measuring:
`SetProcessInformation(…, ProcessPowerThrottling, …)` with
`PROCESS_POWER_THROTTLING_EXECUTION_SPEED` in `ControlMask` and a
`StateMask` of 0. It is per process, changes no system setting, and is
not inherited by children, so launch every timed binary yourself rather
than through `ctest` or another runner. A PowerShell helper that sets
and reads the state is in libstats
`docs/bench-evidence/2026-10-05-zen4-msvc-vs-clangcl/nothrottle.ps1`.
Correctness runs need none of this.

**Hand-off.** A run on a locked machine is a run with the user away, and
every commit, tag, fetch and push needs the YubiKey (§1). Finish those
before asking the user to lock the screen, and run none until they are
back: an attempt can only time out, and each timeout counts against the
card (2026-12-04: agents committed at the end of quiet runs they had asked
the user to leave). Leave results in the working tree and report what is
waiting. A Claude Code hook refuses these commands while the screen is
locked, but only the rule covers an unlocked, unattended machine.

**Modern Standby.** On a machine whose only sleep state is S0 Low Power
Idle (`powercfg /a`), the display turning off, which follows a lock,
enters Modern Standby; its disconnected phase suspends processes, opted
out or not (libstats, 2026-11-28: a run suspended for 48 minutes between
rounds). Hold the display on for the run's lifetime:
`SetThreadExecutionState(ES_CONTINUOUS | ES_SYSTEM_REQUIRED |
ES_DISPLAY_REQUIRED)` from the launching script, the counterpart of
macOS `caffeinate -d -i` (per thread, no setting changes; the screen
still locks). Then check the System log for Kernel-Power 506/507
(standby entry/exit) between the run's start and end; a run with one is
not a record. libstats `scripts/windows_quiet_run.ps1` has the opt-out,
the hold and the check; it is on the `dev/v3.0.0-corvus-adoption` branch
(commit `5a99465`), not yet on `main`.

## 7. Shell and text traps

Each of these corrupts text silently: the command succeeds and the damage
shows one step later.

- **Edit and patch scripts go in a file, never a heredoc.** The Bash tool
  collapses backslash sequences even in a quoted `<<'EOF'`: `"\\n"`
  anchors stop matching, and a doubled `\\` in a Windows path becomes an
  invalid escape. Write the script with the Write tool and run it. Write
  Windows paths from PowerShell, and check them with `od -c`; the display
  collapses backslashes too.
- **Python stdout is cp1252.** `python ... > file` dies at the first `√`
  or `—`, and the next step runs on the empty file (`gh release create
  --notes-file` published empty notes). Open the output file in the
  script with `encoding='utf-8'`.
- **`[IO.File]` resolves relative paths against the process directory**,
  not PowerShell's location: an edit meant for ewcalc rewrote the
  same-named libstats file. Pass absolute paths, and run `git diff --stat`
  in every repo the session touched.
- **An idempotency guard must not fire on its own output.** "Skip if
  `new` is present" re-applies when `new` starts with `old`; a suffix was
  appended three times. Guard with `old not in s and new in s`, and anchor
  on the following line instead of a prefix of the replacement.
- **Commit messages go through a file.** A here-string piped to
  `git commit -F -` is read as a pathspec; the commit does not happen and
  a chained push or CI dispatch runs on the old tree. Write the message to
  the scratchpad, run `git commit -F <path>`, and push in a separate call.
- **Long inline PowerShell breaks; a `.ps1` file does not.** Nested
  `$( )` with quotes inside a double-quoted string fails to parse;
  `gh --jq` with `\"` reaches jq with the backslash (pipe `--json` to
  `ConvertFrom-Json` instead); `Invoke-Expression` on a built git command
  dropped its `-F <file>`.
- **A restored source keeps its old mtime.** `Copy-Item` (and `cp -p`)
  back after an A/B swap leaves the file older than the last build's
  objects, so ninja skips it and the tree keeps the other side. Set
  `(Get-Item f).LastWriteTime = Get-Date` before building, and hash-compare
  the A and B executables before timing: an A/B that reads exactly 1.00×
  everywhere compared a binary with itself.
- **Run mingw-built binaries from PowerShell.** From Git Bash they
  segfault in `libstdc++-6.dll`, because Git for Windows' runtime comes
  first on `PATH`.
