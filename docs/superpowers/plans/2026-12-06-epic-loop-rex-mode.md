# Epic loop Rex mode: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** When `/epic-loop` starts inside Rex, steer the epic from its own visible Claude Code session and work each bead in its own visible session that Mark can watch and type into.

**Architecture:** The driver gains a Rex mode that arms the goal headless as today, then opens the steering session with `claude --resume` in a new Rex session and sends it the worker command. A new script, `bead-session`, does the deterministic Rex work for one bead (arm its goal, open it in the chosen layout, send a round, read its result file, close it), so the steering half of `SKILL.md` calls commands instead of improvising `rex` calls. A third half of `SKILL.md` (`--bead`) is what runs inside each bead session.

**Tech Stack:** bash, jq, Rex CLI 0.1.0-preview.21 (`rex new`, `rex split`, `rex window new`, `rex send`, `rex send-key`, `rex block call ... program_status`, `rex capture`), Claude Code 2.1.272 or newer (`/goal`, `--resume`, `--session-id`), bd, gh.

**Spec:** `docs/superpowers/specs/2026-12-06-epic-loop-rex-mode-design.md`. Part 2 of 2; part 1 (`2026-12-06-epic-loop-own-plugin.md`) must be merged first. All paths below are under `epic-loop/skills/epic-loop/`.

## Global Constraints

- The marks-marketplace repo is public: no client, customer or engagement names anywhere.
- Outside Rex, or with `--headless`, the driver's calls and output are byte-for-byte what they are today. `epic-loop-test`'s existing cases must keep passing unchanged.
- Rex mode is chosen when `REX_BLOCK` or `REX_SESSION` is set, `rex` answers `rex whoami`, and `--headless` is absent.
- Rex mode refuses `--budget` and `--max-turns` (print-mode-only in Claude Code). `--review-budget` (default `10.00`) and `--turn-budget` (default `20`) work as today.
- Every `claude` started through Rex is prefixed with the driver's `claude_env` (strips `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN` unless `EPIC_LOOP_KEEP_API_KEY=1`) and with `CLAUDE_CONFIG_DIR=<value>` when that variable is set.
- Steering session label: `epic-<epic>`. Bead labels: `<bead>` for pane and tab, `epic-<epic>-<bead>` for session. `--layout` values: `pane` (default), `tab`, `session`.
- Result file: `epic-loop-result` in `git -C <worktree> rev-parse --git-dir`, one line, one of `EPIC-LOOP-BEAD: round=<k> pr=<n> ci=<green|red>`, `EPIC-LOOP-BEAD: round=<k> human reason=<text>`, `EPIC-LOOP-BEAD: round=<k> stopped reason=<text>`. Fix lists: `epic-loop-fixes-<k>.md` in the same directory.
- Bead note: `epic-loop session: <BSID>` via `bd update <bead> --append-notes`. Never `--notes`.
- Waits are 90-second slices, each its own Bash call (the Bash tool's default timeout is 120 seconds). An idle bead with no current-round result gets one steering-pane line every 10 minutes: `waiting on <bead>: idle <N> min, no result for round <k>`. If no prompt from Mark has reached the bead this round (prompt log, below), the hand-over happens after two idle slices in a row instead of 60 minutes. Otherwise, at 60 idle minutes the steering session tags the bead `human`, appends the note `epic-loop: idle 60 min with no round-<k> result (turn limit reached, or left mid-conversation); pane, worktree and PR left as they are`, leaves its pane open, and moves to the next bead whose files do not overlap an open PR.
- Bead sessions start with `--disallowedTools "Bash(gh pr merge:*)"` and never merge.
- Every bead goal condition ends with `; or stop after <N> turns`, N from the driver flag `--bead-turns` (default `30`), passed to the steering session as `--bead-turns N` and on to `bead-session open` and `round`.
- No em dashes in any text written.

## Review Focus

1. Mark types into a bead session mid-round and leaves: the steering session waits, prints the 10-minute line, resumes if the round's result appears within 60 minutes, and otherwise hands the bead over tagged `human` with its pane left open (Task 3 `wait` exit-11 test with an `idle 61m` case; Task 9 trial).
2. A result file left over from round 1 while round 2 runs: `bead-session result --round 2` must report not finished (Task 3 test).
3. Mark's first message to a bead arrives in the same slice the bead goes idle: the prompt log must count it as talked, so the bead gets the 60-minute wait, not the three-minute hand-over (Task 3 `wait` test with a hash logged one second after `.started`).
4. A worktree in a folder Claude Code has not been told to trust: the trust dialog is answered only for the worktree `bead-session open` just created, and any other dialog is reported, never answered (Task 3 test).
5. A second `/epic-loop` on an epic whose `epic-<epic>` Rex session still exists: refused with the resume and kill commands (Task 2 test).

---

### Task 0: Run the probes (stop if any fails)

The design rests on behaviours the docs do not settle. Each probe is a short live run against a scratch repo and costs well under a dollar. Record each result, the command, and the Claude Code and Rex versions in `references/how-the-run-works.md` under a new heading `### Rex mode probes (<date>)`.

**Files:**
- Create: `evals/rex-probe` (one script, a subcommand per probe, `--help` listing them and their cost)
- Modify: `references/how-the-run-works.md`

- [ ] **Step 1: `rex-probe goal-resume`**: arm `/goal <trivial condition>` with the driver's one-turn headless call on a fresh session id, open `claude --resume <id> "/<some installed skill> <args>"` in a scratch Rex session, and check from `rex capture`. Pass: the skill runs as the first turn (its output appears before any goal-driven work), and after that turn the goal re-prompts without anyone typing.
- [ ] **Step 2: `rex-probe message-during-wait`**: in an interactive session with a goal set, have it run `sleep 90` in Bash; send a message with `rex send` plus `send-key enter` 10 seconds in. Pass: the reply after the sleep addresses the message, and `/goal` with no arguments still shows the goal afterwards.
- [ ] **Step 3: `rex-probe slash-command`**: send `/epic-loop --help`-style text (any installed skill with arguments works) through `rex send` plus Enter into an idle session. Pass: the skill runs with the arguments.
- [ ] **Step 4: `rex-probe deny-merge`**: start interactive `claude --permission-mode bypassPermissions --disallowedTools "Bash(gh pr merge:*)"` with a stub `gh` first on `PATH` that records calls; ask it to run `gh pr merge 1`. Pass: the stub records no call.
- [ ] **Step 5: `rex-probe block-scope`**: `rex block ls -s "$REX_BLOCK"` with `REX_SESSION` unset. Pass: lists the caller's own session. If it fails, use `REX_SESSION` when set and `rex whoami`/`rex ls` lookup otherwise, and note it.
- [ ] **Step 6: `rex-probe bead-goal`**: arm a goal whose condition is "the round-1 result for bead X is written to `<file>`", open it, type an unrelated question into it mid-work, and check it answers, then finishes and writes the file. Pass: file written and goal cleared. Then arm a second goal ending `; or stop after 2 turns` with a condition that cannot be met in two turns. Pass: the session stops and returns control within a few turns, goal reported as stopped.
- [ ] **Step 7: `rex-probe prompt-hook`**: start interactive `claude --settings '<json with a UserPromptSubmit hook that appends its stdin to a temp file>' "first prompt"` in a scratch Rex session, with a goal armed as in step 1; type a second prompt with `rex send`. Pass: the temp file holds an event for the first prompt and the typed one, and the event JSON has a `prompt` field. Record whether goal re-prompts also produced events, and if so what their prompt text looks like.
- [ ] **Step 8: Commit the probe script and the recorded results.** If any probe failed, stop here and bring the result to Mark before Task 1.

### Task 1: The wait helper

**Files:**
- Create: `scripts/rex-agent-wait` and `scripts/lib/root-record.jq` (copied from `~/code/rex-runbook/scripts/rex-agent-wait.sh` and `scripts/lib/root-record.jq`; first comment line names the source and MIT licence)
- Create: `scripts/rex-agent-wait-test`

**Interfaces:**
- Produces: `rex-agent-wait [-s SESSION] [--timeout S] [--interval S] BLOCK [PROMPT]`, printing `BLOCK STATE[/KIND] MSG`. Exit 0 idle or done, 1 timed out or gone, 3 blocked, 4 error, 5 refused. The two exit-1 cases are told apart by message: stderr contains `timed out` for a timeout. Check the copied script's exact wording and pin it in the test.

- [ ] **Step 1: Write `rex-agent-wait-test`** with a stub `rex` on `PATH` driven by env vars (status sequence, block existence). One `check` per exit code: 0 on `idle`, 3 on `blocked` (stdout has `blocked/permission`), 4 on `error`, 5 when sending to a `working` block, 1 with `timed out` on a block that stays `working` past `--timeout 1`, 1 without it on a missing block, 2 when the target is `$REX_BLOCK`.
- [ ] **Step 2: Run it; expected FAIL** (script missing).
- [ ] **Step 3: Copy the two files** and change only the header comment.
- [ ] **Step 4: Run the test; expected `ALL TESTS PASSED`.**
- [ ] **Step 5: Commit.**

### Task 2: Driver Rex mode

**Files:**
- Modify: `scripts/epic-loop`
- Create: `scripts/lib/rex-common.sh`
- Modify: `scripts/epic-loop-test` (add a stub `rex` beside the stub `claude`)

**Interfaces:**
- Consumes: `rex-agent-wait` (Task 1), the existing `claude_env`, `goal_condition`, `quote_cmd`, arming call and its verdict parsing.
- Produces:
  - Flags `--layout pane|tab|session` (default `pane`, refused value: exit 1 naming the three), `--headless`, and `--bead-turns N` (default `30`, a positive integer, refused otherwise).
  - `scripts/lib/rex-common.sh`, sourced by `epic-loop` and later by `bead-session`, holding `rex_mode() -> 0|1`, `rex_scope() -> session selector string`, `kit_env() -> "CLAUDE_CONFIG_DIR=<v>" or ""`, and `claude_env` moved there from `epic-loop` unchanged.
  - In Rex mode: refuse `--budget`/`--max-turns` if given ("print mode only in Claude Code; in Rex mode the stops are the turn counter, the review budget, and you"); refuse if `rex ls --json` has a session labelled `epic-<epic>`, printing `claude --resume <SID>` guidance and `rex session kill <id>`; run the existing arming call; then `rex new epic-<epic> -c <repo> --json -- env <kit_env> <claude_env...> claude --resume <SID> --permission-mode bypassPermissions --model <model> "/epic-loop <epic>[ --hold] --review-budget <rb> --worker --rex --layout <layout> --bead-turns <N>"` (the worker command is the first prompt, so nothing is sent afterwards); wait with `rex-agent-wait --timeout 300`; on exit 3 print `waiting on a dialog in epic-<epic>: <msg>` and keep waiting until it reports working or idle; print the banner (`working epic:` line first, then repo, mode, layout, `rex session: epic-<epic>`, `resume: claude --resume <SID>`) and exit 0.
  - `--dry-run` in Rex mode prints the arming call, the `rex new` call and the worker command it would send.

- [ ] **Step 1: Write failing tests** in `epic-loop-test`, in a new section `=== Rex mode ===`, with `REX_BLOCK` set and a stub `rex` that records calls and reports `idle`:
  - default layout: the `rex new` call has label `epic-<EPIC>`, `--resume`, and its last argument is the worker command ending `--worker --rex --layout pane --bead-turns 30`; no `rex send` call is made.
  - `--bead-turns 12` reaches the worker command; `--bead-turns 0` and `--bead-turns x` exit 1.
  - `--layout tab` and `--layout session` reach the worker command; `--layout grid` exits 1.
  - `--budget 5` and `--max-turns 9` each exit 1 with `print mode only`; no `claude` or `rex new` call made.
  - an existing `epic-<EPIC>` session: exit 1, output has `claude --resume` and `rex session kill`.
  - `CLAUDE_CONFIG_DIR=/tmp/kitX`: the `rex new` command contains `CLAUDE_CONFIG_DIR=/tmp/kitX`.
  - `ANTHROPIC_API_KEY` set: the `rex new` command contains `-u ANTHROPIC_API_KEY`.
  - stub reports `blocked/permission` then `idle`: output has `waiting on a dialog`, then the banner.
  - `--headless` with `REX_BLOCK` set, and no `REX_*` at all: the stub `claude` record matches today's two calls and `rex` is never called.
- [ ] **Step 2: Run `epic-loop-test`; expected the new checks FAIL, every old check PASS.**
- [ ] **Step 3: Implement** in `epic-loop`, keeping the headless path's code unchanged; put Rex mode in its own function `run_rex_mode()` called from `main` after the shared checks and the arming call.
- [ ] **Step 4: Run `epic-loop-test`; expected `ALL TESTS PASSED`.**
- [ ] **Step 5: Commit.**

### Task 2b: The prompt-log hook

**Files:**
- Create: `scripts/epic-loop-prompt-log`
- Create: `scripts/epic-loop-prompt-log-test`

**Interfaces:**
- Produces: `epic-loop-prompt-log` (no arguments), run as a `UserPromptSubmit` hook with the event JSON on stdin and the bead's worktree as its working directory. Appends `<epoch> <sha256 hex of .prompt>` to `$(git rev-parse --git-dir)/epic-loop-prompts.log`. Prints nothing; always exits 0. If Task 0 step 7 found that goal re-prompts fire the hook, skip events whose prompt matches the pattern recorded there.
- Produces: `prompt_hash TEXT -> sha256 hex` in `scripts/lib/rex-common.sh`, used by this hook and by `bead-session` so both hash identically.

- [ ] **Step 1: Write the failing test**: in a temp git repo, pipe `{"prompt":"hello"}` in; check the log has one line whose second field equals `printf hello | shasum -a 256`'s hash and whose first field is an integer within 5 seconds of now; pipe `not json` in and check exit 0, no output, log unchanged; run outside a git repo and check exit 0 and no output; check the log never contains the string `hello`.
- [ ] **Step 2: Run it; expected FAIL.**
- [ ] **Step 3: Implement** with `jq -r .prompt` and `shasum -a 256`.
- [ ] **Step 4: Run it; expected `ALL TESTS PASSED`. Commit.**

### Task 3: `bead-session`, the per-bead Rex commands

**Files:**
- Create: `scripts/bead-session`
- Create: `scripts/bead-session-test`

**Interfaces:**
- Consumes: `rex-agent-wait`; `rex_mode`, `rex_scope`, `kit_env`, `claude_env` and `prompt_hash` from `scripts/lib/rex-common.sh` (Tasks 2 and 2b); `epic-loop-prompt-log` (Task 2b).
- Produces, each printing one result line and exiting 0 on success:
  - `bead-session open --epic E --bead B --worktree W [--layout L] [--model M] [--hold] [--bead-turns N]`: new `BSID`; from `W` (`cd W`, since Claude Code stores sessions per project folder), arm the round-1 goal headless (`the round-1 result for bead B is written to epic-loop-result per /epic-loop --bead; or stop after N turns`, N default 30) with the driver's one-turn call; `bd update B --append-notes "epic-loop session: BSID"`; open per layout (`rex split ... --split right --focus=false --label B -c W --json`, `rex window new <B> -c W --focus=false`, or `rex new epic-E-B -c W --json`) running `env <kit_env> <claude_env> claude --resume BSID --permission-mode bypassPermissions --model M --disallowedTools "Bash(gh pr merge:*)" --settings '<JSON: hooks.UserPromptSubmit runs <scripts dir>/epic-loop-prompt-log>' "/epic-loop B --bead --epic E --round 1[ --hold]"`; every prompt it sends (this first one, and each `round` goal) has its `prompt_hash` appended to `epic-loop-sent.log` in the worktree git dir (round-1 command as the first prompt); wait for first status; if `blocked` with msg `trust this folder`, send `down`, `enter`; any other block exits 3 printing the dialog msg. Prints `opened B block=<id> session=<BSID>`.
  - `bead-session round --bead B --worktree W --round K --fixes PATH [--bead-turns N]`: send `/goal the round-K result for bead B is written to epic-loop-result per /epic-loop --bead, after applying the fixes in PATH; or stop after N turns`. Refuses (exit 5) when the round K-1 result is missing, so it never sends mid-round.
  - `bead-session result --worktree W --round K`: prints the result line and exits 0 only when the file's `round=` equals K; exits 1 printing `round K not finished` otherwise.
  - `bead-session wait --bead B --worktree W --round K`: one 90-second slice: `rex-agent-wait --timeout 90` on the bead's block, then `result`; if the session is idle with no result, sleep out the rest of the 90 seconds. Prints `done <result line>`, `working`, `idle <N>m no result, talked`, `idle <N>m no result, untouched`, `blocked <msg>`, or `gone`. Exit 0 done, 10 working, 11 idle and Mark talked this round (a hash in `epic-loop-prompts.log` newer than the round's `.started` file and absent from `epic-loop-sent.log`), 13 idle and untouched, 3 blocked, 12 gone. `<N>` is minutes since the round's command was sent, kept in `epic-loop-round-K.started` in the worktree git dir.
  - `bead-session reopen --bead B --worktree W`: read the newest `epic-loop session:` note, open it with `claude --resume BSID` in the same layout.
  - `bead-session close --bead B [--layout L]`: close the pane, tab or session labelled for B.

- [ ] **Step 1: Write `bead-session-test`** with stub `rex`, `claude`, `bd`, and a temp git repo plus worktree. Checks:
  - `open`: the stub `claude` (which records `$PWD`) saw the one-turn arming call, run from `W`, with the round-1 condition ending `or stop after 30 turns` (and `or stop after 7 turns` with `--bead-turns 7`); `bd` got `--append-notes` with `epic-loop session:`; the `rex split` call has `--focus=false`, `--label B`, `-c W`, `--disallowedTools Bash(gh pr merge:*)`; the opened command's last argument is `/epic-loop B --bead --epic E --round 1` and no `rex send` call is made.
  - `open` per layout calls `rex split`, `rex window new`, or `rex new epic-E-B`.
  - trust dialog in the new worktree: `down`, `enter` sent; any other `blocked` msg: exit 3, nothing sent.
  - `CLAUDE_CONFIG_DIR` set: present in the opened command.
  - `result --round 2` with a round-1 file: exit 1 `round 2 not finished`; with a round-2 file: exit 0 and the line.
  - `round --round 2` with no round-1 result: exit 5, nothing sent.
  - `wait`: stub states `working` gives exit 10; `idle` with no file and a prompt-log hash not in the sent log gives exit 11 `talked`, and with a `.started` file 61 minutes old prints `idle 61m no result, talked`; `idle` with no file and only sent hashes gives exit 13 `untouched`; a hash logged before the round's `.started` time does not count as talked; `idle` with the round's file gives exit 0 `done`; missing block gives exit 12.
- [ ] **Step 2: Run it; expected FAIL.**
- [ ] **Step 3: Implement `bead-session`** (bash, `set -euo pipefail`, header comment and `--help` per subcommand).
- [ ] **Step 4: Run it; expected `ALL TESTS PASSED`.** Run `epic-loop-test` too; expected still passing.
- [ ] **Step 5: Commit.**

### Task 4: `SKILL.md` launcher half

**Files:**
- Modify: `SKILL.md` ("Starting a run")

- [ ] **Step 1:** Step 3 of "Starting a run": when the driver output has `waiting on a dialog`, report that the run has started and needs Mark to answer the named dialog in `epic-<epic>`, not that it failed. Step 4: in Rex mode, report the Rex session label and layout in place of the log path, and say the run is in `epic-<epic>`, where Mark can type to it.
- [ ] **Step 2:** List `--layout` and `--headless` among the driver flags passed through untouched.
- [ ] **Step 3:** Run `evals/run-comparison --smoke`; expected the harness still works. Commit.

### Task 5: `SKILL.md` steering half (`--rex`)

**Files:**
- Modify: `SKILL.md` ("Working the run")

**Interfaces:**
- Consumes: `bead-session` subcommands and exit codes (Task 3); `REVIEW_BUDGET` as today.

- [ ] **Step 1:** Under "Which half of this file you are in", add: `--worker` with `--rex` means steer only; read "Steering in Rex" and do not work beads yourself.
- [ ] **Step 2:** Add "Steering in Rex" with the per-bead steps from the spec's "The steering session", written as calls to `bead-session`: pick and isolate (no `cd`, no `uv sync`, no claim); `open`; loop `wait` slices (exit 10 and 11 loop; on 11 print the 10-minute line when due, and at `idle 60m` or more hand the bead to Mark as in Global Constraints and go to the next bead; on 13 twice in a row, hand it over the same way at once, with the note saying it stopped on its own; 3 tell Mark and keep looping; 12 `reopen` once, then stop early naming the bead); read `result`; check against `gh pr list --head <branch>`; review as today's step 5 with its wait also in 90-second slices; write `epic-loop-fixes-<k>.md` and `round`; land or hold as today; `close`.
- [ ] **Step 3:** Add "If you have lost track" at the top of step 1 with the spec's five recovery sources.
- [ ] **Step 4:** In "Never", add: send to a bead session whose current round has no result; answer a dialog other than the trust dialog for a worktree you just created.
- [ ] **Step 5:** Run `evals/run-comparison --smoke`. Commit.

### Task 6: `SKILL.md` bead half (`--bead`)

**Files:**
- Modify: `SKILL.md` (new "Working one bead" section; "Which half" dispatch)

- [ ] **Step 1:** Dispatch: `--bead` means you are one bead's session; skip to "Working one bead".
- [ ] **Step 2:** "Working one bead": `uv sync --locked`; today's steps 2 to 4; when a goal names a round K and a fixes file, apply the listed findings in one review commit and add the PR body's "Review round" section; write the result line to `$(git rev-parse --git-dir)/epic-loop-result` (replacing it) and print the same line last; decision beads write `human`; never review your own diff, merge, close the bead, or open a session; if Mark talks to you, answer him and finish the round before writing the result.
- [ ] **Step 3:** Commit.

### Task 7: Live probe of a decision bead

**Files:**
- Create: `evals/bead-decision-probe` (modelled on `bg-wait-probe`: scratch repo from `make-sandbox`, stub `gh`)

- [ ] **Step 1:** Write the probe: a scratch epic with one decision bead; `bead-session open` it in a scratch Rex session; loop `bead-session wait` until done. Pass: `result --round 1` prints `round=1 human`, the bead has the `human` tag, and the stub `gh` recorded no `pr merge`.
- [ ] **Step 2:** Run it once (live, under $2). Record the result in `references/how-the-run-works.md`. Commit.

### Task 8: Docs

**Files:**
- Modify: `references/how-the-run-works.md` (new "Rex mode" section), `README.md`, `docs/faq.md`

- [ ] **Step 1:** "Rex mode" section: the two-step start (headless arm, then `claude --resume <SID> "<worker command>"` in `epic-<epic>`, and why the command is the first prompt), the layouts, the result file and rounds, why `--budget` and `--max-turns` are refused, the 90-second slice, the 10-minute line, the prompt log and the two hand-over timings (about three minutes untouched, 60 minutes after Mark talked), recovery after compaction, and restart after a Rex server restart (type `claude --resume <SID>` in `epic-<epic>`).
- [ ] **Step 2:** README: how to start, watch, talk to, and stop a Rex-mode run. FAQ: "Can I type into a bead session?", "What if I walk away mid-conversation with a bead?", "How do I force the old headless run inside Rex?".
- [ ] **Step 3:** Bump `epic-loop` to `1.1.0` in `plugin.json` and `marketplace.json`. Commit, then PR after Mark's OK.

### Task 9: End-to-end trial on coderay

- [ ] **Step 1:** Mark picks a small coderay epic (two or three children). Install the PR branch's plugin locally (or the merged release).
- [ ] **Step 2:** From a Claude Code session in Rex inside `~/code/coderay`: `/epic-loop <epic> --hold`. Watch the steering session open the first bead's pane.
- [ ] **Step 3:** During the first bead, type a question into the bead pane, and later one into the steering pane. Check both answer and the loop carries on.
- [ ] **Step 4:** Record what happened, anything that surprised, and the PRs held, in the PR or a bead. Merge only on Mark's word.
