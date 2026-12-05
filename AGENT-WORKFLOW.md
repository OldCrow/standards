# Agent Workflow — OldCrow Projects

How an orchestrating agent briefs, routes, checks and recovers subagents
in the six repos. The global rules (explicit brief, smallest model,
results written as they go, orchestrator verifies builds and tests)
apply first; this file adds what failed without them.

## 1. Briefs

- **Name the mechanism, not the concept.** Agents told "foreground only"
  still set `run_in_background` or call the Monitor tool, then stop to
  wait, and a stopped agent is never woken by its own job. Write: "no
  `run_in_background`, no Monitor tool, no watchers, no waiting for
  notifications; all work synchronous in your turns." Run the final
  build or test in the foreground for the same reason.
- **Give every long command an explicit timeout.** The harness moves a
  foreground Bash call to the background when it passes the 120 s
  default, and the agent then parks on it exactly as if it had set
  `run_in_background` (a 7-minute `ninja` build, 2026-09-17). Write:
  "pass `timeout` (up to 600000 ms) on every build or long run, or split
  the work so no command nears 120 s; check a result with a fresh
  foreground command."
- **Give long waits a bounded poll.** Forbidding all waiting burns model
  turns on idle polls. One foreground call that sleeps and polls,
  capped under the tool timeout, returns without parking:
  `$i=0; while (!(Test-Path done) -and $i++ -lt 17) { Start-Sleep 30 }`.
- **Name the governing repo when it differs from the session root.**
  Subagents inherit the session repo's AGENTS.md and apply it elsewhere
  (a corvus Highway/MSVC rule cited as libhmm's). Write: "AGENTS.md from
  <session repo> may be in your context; it does not apply. Read
  <target repo>/AGENTS.md."
- **No recursive searches over a repo or drive.** `find` or
  `Get-ChildItem -Recurse` across the `build-*/_deps` trees runs long
  enough to look hung. Give known paths up front; use Grep and Read.
- **Partition parallel agents by disjoint file sets**, and keep
  `CHANGELOG.md` and `PLAN.md` for the orchestrator, so merges stay
  conflict-free.
- **Add the target folder to the session before spawning into it.** An
  agent sent to work outside the session's folders raises a permission
  prompt on its first call. A background agent's prompt appears in the
  main session, and until it is answered the agent looks dead. Adding the
  folder (desktop app: **+** → Add folder, or the directory-request tool;
  CLI: `/add-dir`) covers the file tools and the Bash sandbox's write
  scope together. Turning the sandbox off for a Bash command is a
  different switch: it gives the file tools nothing. In the libstats trig
  derivation (2026-07-19) the first agent sat about 10 minutes on its
  opening `cd`; a second was launched, access was then granted, and both
  ran in one directory.
- **A worktree-isolated agent starts from the default branch**, not the
  current one. For dev-branch work, give it the main checkout with an
  explicit file list, or have it run `git checkout <dev-sha> -- <dirs>`
  first.

## 2. Routing

Estimate the acceptance protocol separately from the diff. Multi-toolchain
builds, environment bootstrap (vcvars, generator choice) and waits on
detached processes push a mechanical change up a model tier, or require a
brief that spells out each mechanism and the wait recipe.

## 3. Checking what comes back

- **Check a reported measurement against independent arithmetic** before
  treating it as a finding. An agent escalated a resolvability limit that
  five lines of CLT arithmetic showed impossible; the defect was its
  harness.
- **Do not retract a defect claimed over a parameter band on one clean
  point.** Re-check 3 to 5 points spread across the stated band, its
  worst-case corner included, with two independent oracle forms. In the
  corvus hunt of 2026-10-10 the orchestrator retracted an agent's
  beta gamma-limit-band claim on one row that happened to be clean; the
  numerical review then proved the defect real (OldCrow/corvus#54) and
  the retraction had to be withdrawn from OldCrow/corvus#53 and
  `PLAN.md`. When the evidence is one point, write "not reproduced at
  row X", not "retracted".
- **"Passed, 0 flagged" can mean exit 0.** A warn-only hook exits 0 with
  findings. Count the output lines.
- **Take over when escalations stop converging.** At each chained
  escalation, ask: are the fixes symptoms of one design flaw the agent
  cannot see whole, is it guessing rather than diagnosing, does
  re-briefing cost more than the work? Any yes: do it at the orchestrator
  and record the decision in `PLAN.md`. Depth alone is not the test; a
  well-diagnosed chain may continue.

## 4. Recovery

Resume with SendMessage, which keeps the agent's context: after a
usage-limit kill (read what it already wrote first), or when its
completion text reads mid-thought ("I'll wait for..."), which means it
parked; say "you were not woken by your job; finish and report."
Relaunch only an agent wedged on a hung tool, and stop it first. An agent
silent since its first call is waiting on a permission prompt until shown
otherwise (§1): find the prompt, answer it, and let that agent continue.

## 5. Background processes

- A watcher must match the watched tool's exact final line, copied from
  its source or a prior run. A pattern that never matches leaks a process
  for as long as the session lasts; the harness timeout does not reap the
  shell tree. Prefer the task's own completion notification to a second
  watcher, and confirm leftovers exited (`Get-CimInstance Win32_Process`).
- **A background shell starts in a reset working directory, not the
  repo.** Begin every watcher command with `cd <repo> &&`: without it,
  `git` and `gh` fail silently, which broke the orchestrator's own CI
  watchers three times in one corvus session (2026-07-27/28).
- **On macOS, a run expected to pass about 1.5 h goes detached in its
  own session**, outside the sandbox, logging to a file. The Bash tool's
  `run_in_background` stopped a libstats overnight chain at 2 h
  (2026-10-04). `nohup … & disown` outlives that cap but stays in the
  Claude app's process group: when the app updated at 23:58 on
  2026-10-08, its cleanup killed every child (exit 137) and the chain
  lost its AVX, SSE2 and TSan legs. macOS has no `setsid` command, so:
  `python3 -c 'import os,sys; os.setsid(); os.execvp(sys.argv[1], sys.argv[1:])' <script> > <log> 2>&1 < /dev/null &`.
  The script waits for its own prerequisites and for the repo's quiet
  gate, and stamps a code hash at start and end. Read the log to check
  progress; do not poll.
- **On macOS, hold the machine awake for the run's lifetime**: start the
  launcher under `caffeinate -is -w <pid>` and confirm it with
  `pmset -g assertions`. The M1 sleeps a minute after the screen locks
  (AC `sleep 1`, `standby 0`); its libstats run of 2026-10-05 finished
  only because another process held a sleep assertion. The Windows
  counterpart, and the rule that a locked machine gets no git command,
  are in [WINDOWS-TOOLCHAIN.md §6](WINDOWS-TOOLCHAIN.md#6-timing-runs-power-throttling).
- **Replace a running launcher in three steps: kill it by pid, wait until
  the pid is gone, then start the new one.** bash defers a TERM trap until
  its foreground child (`sleep`, `top -l`) exits, so an EXIT trap that
  resumes suspended processes can fire after the new launcher has stopped
  them (libstats on the M1, 2026-11-29). `pkill -f <script>` also matches
  the shell that runs it and kills that shell (exit 144): find the pid
  with an anchored `pgrep -f '^/bin/zsh /path/script'`. Never edit a
  running shell script in place; the shell reads it as it goes.
- **Parallel oracle sweeps cap memory per worker, not only worker count.**
  One mpmath evaluation can allocate gigabytes faster than free-memory
  polling reacts; a bare `multiprocessing.Pool(6)` filled 16 GB and forced
  a hard reboot. Run one pool at a time, at most 6 workers on the 16 GB
  Windows machine, and call corvus `refgen_common.cap_process_memory()` in
  every pool initializer, scratch sweeps included.

## 6. Actions the permission classifier refuses

The auto-mode classifier judges the command, not the conversation: it
refuses `git push --force-with-lease`, `git push origin --delete`,
`gh workflow run` and `gh release create` even when the request implies
them. Do not retry or route around it. Do every step before it, give the
user the one command, then verify read-only (`git ls-remote --heads`,
`gh release view`, `gh run list`).

- `gh pr merge` belongs on that list: on the Kaby Lake Mac it was refused
  every time (2026-08-22/23), in narrower forms too, and so was writing a
  script that contained it. Where a repo's AGENTS.md says to merge with
  `gh pr merge`, read the PR's CI run, then give the user that command
  with the full head SHA filled in.
- Write a force-push as `--force-with-lease=<branch>:<old-sha>`, so it
  refuses if the remote moved.
- Delete only branches the session created.
- `gh release create --notes-from-tag` cannot take `--repo`; run it from
  inside the clone.
