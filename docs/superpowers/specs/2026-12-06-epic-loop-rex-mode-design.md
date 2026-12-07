# Epic loop: Rex mode

Status: draft for Mark's approval, 2026-12-06.

## Why

Mark wants to watch `/epic-loop` steer an epic and talk to it at any point while it runs. Today the run is one headless `claude -p` process writing to a log file: nothing to watch, nothing to type into.

This replaces an earlier project-specific setup: separate advisor, builder and coordinator sessions driven by hand in Rex. Mark chose to fold the useful part of that setup, a steering session that drives visible worker sessions in Rex, into `/epic-loop` so every beads repo gets it. Coderay is the first repo to try it on.

## Goals

1. When `/epic-loop` is started inside Rex, the run steers from its own visible Claude Code session and works each bead in a separate visible Claude Code session.
2. Mark can type into the steering session, or any bead session, at any point, and the message reaches that session.
3. Mark picks where bead sessions open: a pane beside the steering session (default), a tab in the steering session's Rex session, or a separate Rex session.
4. Outside Rex, `/epic-loop` behaves exactly as it does today.
5. `/epic-loop` is available in every claude-kit kit except acc, which stays bare, as its own plugin.

## Non-goals

- Working beads in parallel. One bead at a time, as today.
- Changing the per-bead protocol (test first, mutation, PR sections, fix-or-file, land-or-hold) beyond splitting who runs which step.
- Changing how reviews are isolated. Reviews stay headless `claude -p` processes in sandboxed clones.
- Rex on remote hosts.
- The earlier setup's project-specific parts, such as its guard hooks and its name checks.

## Anti-goals

These would make it a failure even if it works:

- The steering session sends into a bead session that has not finished the work it was given, or answers a dialog Mark should answer. (Residual risk, accepted: if Mark leaves half-typed text in an idle bead session's input box right after it finishes a round, the steering session's next prompt is appended to it. Rex does not report input-box contents, and reading them off the screen would be fragile, since Claude Code also shows suggested replies there.)
- A bead session merges a PR. Only the steering session merges, and never in hold mode.
- Panes look idle while the run has silently stopped, with nothing on screen saying so.
- One stuck bead stops an unattended run.
- A message Mark types to the steering session sits unread for longer than a few minutes.

## Approaches considered

- **A. One watchable session.** The driver opens the existing single working session as an interactive `claude` in Rex instead of `claude -p`. Smallest change, but one context carries the whole epic and hits compaction partway through.
- **B. One session steers, each bead gets its own (chosen).** The steering session creates worktrees, opens a session per bead, waits on Rex's program status, runs reviews, sends fix lists back, merges or holds. Each bead starts with a clean context, and Mark can talk to the steering session or any bead.
- **C. Headless plus a message file.** Keep `claude -p`, tail the log in a pane, and have the loop read a file Mark writes to between turns. Dropped: Mark could only reach it between turns.

Mark picked B, with an option for panes, tabs or separate Rex sessions, defaulting to panes.

## Facts this design rests on

Checked against the Claude Code docs on 2026-12-06:

- `/goal` re-prompts after each turn in interactive sessions too: "After each turn, a model checks whether the condition holds. If the model judges it not yet met, Claude starts another turn instead of returning control to you." (code.claude.com/docs/en/goal.md)
- A message typed mid-turn is queued, and "if you queue a message while Claude is running tool calls, Claude Code passes it to Claude as soon as those tool calls finish, within the same turn." (code.claude.com/docs/en/interactive-mode.md) So the delay before the steering session reads Mark's message is the length of the tool call it is in.
- `--max-budget-usd` and `--max-turns` are "print mode only". (code.claude.com/docs/en/cli-reference.md)
- `--session-id <uuid>` is documented without a print-mode restriction.
- `--permission-mode bypassPermissions` works interactively, and shows a one-time warning dialog the first time unless `skipDangerousModePermissionPrompt` is already true in `~/.claude/settings.json`. (code.claude.com/docs/en/permission-modes.md)

Checked in Mark's `~/code/rex-runbook` (Rex 0.1.0-preview.21):

- Claude Code reports `idle`, `working`, `done` and `blocked` through Rex program status. `rex-agent-wait.sh` sends a prompt and waits on it; exit 3 means blocked on a dialog, exit 5 means it refused to send because the session was working or blocked (recipe 1).
- `rex split --focus=false --label NAME -c DIR --json -- claude` opens a supervised Claude beside the caller (recipe 3). The trust dialog shows as `blocked/permission`, msg `trust this folder`, answered with `down`, `enter`.
- A Rex server restart on preview.21 brings panes back as plain shells, not as running Claude sessions (recipe 5).

## Design

### Starting a run

Mark types `/epic-loop <epic> [flags]` in a Claude Code session inside Rex. The launcher half of the skill is unchanged except that it passes `$REX_SESSION` through and reports a session label instead of a log path.

The driver (`scripts/epic-loop`) chooses the mode:

- `REX_BLOCK` or `REX_SESSION` set, `rex` reachable, and `--headless` absent: Rex mode.
- Otherwise: today's headless mode, unchanged.

Detection uses `REX_BLOCK` as well as `REX_SESSION` because Rex preview.25's guide documents only `REX_BLOCK` and says "a pane's full ID also names the session that holds it" (`~/code/rex-runbook/README.md`, "What preview.25 changes"). The running server is preview.21, which sets both. Every Rex call selects the session through one helper that uses `REX_SESSION` when set and falls back to `REX_BLOCK`; a probe on the running server confirms `-s <block id>` works before the builder relies on it.

If a Rex session labelled `epic-<epic>` already exists, the driver refuses and names it, with the two ways out: resume the run inside it (`claude --resume <SID>`), or kill it (`rex session kill`) and start again. This also stops two runs of one epic from starting through Rex.

Every `claude` the driver or the steering session starts through Rex is prefixed with `env CLAUDE_CONFIG_DIR=<value>` when that variable is set. Rex starts commands from the Rex server's login environment, not the caller's, so without this a run started from a claude-kit kit would open its sessions in `~/.claude`.

In Rex mode the driver:

1. Runs every check it runs today (bead exists, has open children, main checkout, tools present, claude version), plus `rex` present and reachable.
2. Refuses `--budget` and `--max-turns` with a message: both are print-mode-only in Claude Code, so in Rex mode the stops are the epic's turn counter, the per-review budget, and Mark. `--review-budget` and `--turn-budget` work as today.
3. Arms the goal exactly as today: the headless one-turn `claude -p "/goal <condition>" --session-id SID --max-turns 1 --disallowedTools ...` call. This keeps the arming call that is already tested, and stops the model from working beads before the protocol is loaded.
4. Opens a new Rex session labelled `epic-<epic>`, in the repo root, running `env -u ANTHROPIC_API_KEY -u ANTHROPIC_AUTH_TOKEN claude --resume SID --permission-mode bypassPermissions --model MODEL "/epic-loop <epic> --worker --rex ..."`, with the worker command as the resumed session's first prompt. Resuming first and sending the command afterwards would leave a window in which the armed goal starts working beads, in bypass mode, before the protocol is loaded: the failure the arming call's deny list exists to prevent (the key stripping and `EPIC_LOOP_KEEP_API_KEY` work as today). The steering session always gets its own Rex session, whatever the bead layout, so Mark's launching session stays free.
5. Waits for the new session to report `idle`. If it reports `blocked` (the bypass warning, or folder trust), it prints the dialog's message and tells Mark to answer it in the `epic-<epic>` session, then keeps waiting. The launcher half of `SKILL.md` treats a printed "waiting on a dialog" line as a started run that needs Mark, not as a failure to start, since answering the dialog can take longer than its 60-second wait.
6. (The worker command, `/epic-loop <epic> --worker --rex [--hold] --review-budget N --layout L --bead-turns N`, already went in as the first prompt in step 4.)
7. Prints the banner: epic, repo, mode (merge or hold), layout, Rex session label, and the resume command. Then exits.

New driver flags: `--layout pane|tab|session` (default `pane`) and `--headless` (force today's mode inside Rex).

### The steering session

The steering session is the existing "Working the run" half of `SKILL.md`, with `--rex` changing who does steps 2 to 6. The turn counter, findings epic, stopping early, decision beads and the "Never" list are unchanged.

Per bead, the steering session:

1. **Picks and isolates** as today (step 1): fetch, reconcile held PRs, pick a non-overlapping bead, create the worktree. It does not `cd` into it, run `uv sync`, or claim the bead; the bead session does those.
2. **Opens the bead session** in the worktree, using the layout:
   - `pane`: `rex split -s $REX_SESSION -b $REX_BLOCK --split right --focus=false --label <bead> -c <worktree> --json -- <claude cmd>`
   - `tab`: `rex window new -s $REX_SESSION <bead> -c <worktree> --focus=false -- <claude cmd>`
   - `session`: `rex new epic-<epic>-<bead> -c <worktree> --json -- <claude cmd>`

   `<claude cmd>` is `env -u ... claude --resume BSID --permission-mode bypassPermissions --model MODEL`, like the steering session's, with a fresh `BSID` whose goal was armed first by the same headless one-turn call the driver uses (see "Goals in bead sessions" below). Before opening, it records `epic-loop session: <BSID>` on the bead with `bd update <bead> --append-notes`, so the bead can be resumed with `claude --resume BSID` after a Rex restart.
3. **Handles startup.** Waits for the first status report. A `trust this folder` dialog in a worktree the steering session just created is answered with `down`, `enter`. Any other dialog: tell Mark in the steering pane which bead session needs him, and wait.
4. **Sends the work:** the round-1 command, `/epic-loop <bead> --bead --epic <epic> --round 1 [--hold]`, goes in as the first prompt of `claude --resume BSID` when the session opens, for the same reason as step 4 of starting a run. The bead's goal is armed by the headless one-turn call run from the worktree, since Claude Code stores sessions per project folder.
5. **Waits in short slices.** It calls the wait helper with a 90-second timeout (under the Bash tool's default 120-second limit), again and again, each as its own Bash call, until the bead session settles. A message Mark types to the steering session is then read within about 90 seconds. All the slices sit inside one turn, so waiting does not spend the epic's turn counter. Called with no prompt, the helper returns at once on a session that is already idle, so a slice that returns early sleeps out the rest of its 90 seconds before the next check. The helper exits 1 both for a timeout and for a session that is gone; the steering session tells them apart by the helper's message. Reviews (step 7) are waited on in the same 90-second slices, replacing today's single long Monitor wait.
6. **Reads the result.** The bead session writes its result to a file, `epic-loop-result`, in the worktree's own git directory (`git -C <worktree> rev-parse --git-dir`), which is outside the working tree and never committed (format below). The steering session reads that file, not the screen, and accepts it only when its `round=` matches the round it sent; then it checks it against GitHub (`gh pr list --head <branch>`). A file from an earlier round, or no file, means the round is not finished: someone is talking to the bead session or it stopped early. The steering session says so in its own pane and keeps waiting in slices. It never sends into a bead session whose current round has no result. Mark's decisions (2026-12-06): it waits, and every 10 minutes prints one line in its own pane naming the bead and how long it has sat idle without a result, for example `waiting on coderay-x1y: idle 20 min, no result for round 1`. Those notes go out from the waiting slices, inside the same turn, so they do not spend the turn counter. After 60 idle minutes with no result for the current round, it hands the bead to Mark and moves on: `bd tag <bead> human`, `bd update <bead> --append-notes "epic-loop: idle 60 min with no round-<k> result (turn limit reached, or left mid-conversation); pane, worktree and PR left as they are"`, then the next bead whose files do not overlap an open PR. It does not close the bead's pane. This keeps an unattended run moving past a bead that hit its turn limit or gave up, since such a bead sits idle with no result just as one Mark walked away from does, and Rex cannot tell the two apart (its program status has no input-activity or goal state).
7. **Reviews** exactly as today's step 5: headless `claude -p` in a sandboxed clone, started by the steering session. The before-and-after checks also record the bead worktree.
8. **Sends the fix list** back to the bead session (findings labelled Critical, Important or HIGH, and any correctness or security defect). It writes the list to `epic-loop-fixes-<k>.md` in the worktree's git directory and sends one message, `/goal the round-<k> result for bead <bead> is written to epic-loop-result per /epic-loop --bead, after applying the fixes in <path>; or stop after <N> turns`, where `k` is the next round. One message expands only one slash command, and the protocol is already loaded in that session, so the goal alone carries the round. Then it waits as in step 5 for a result with `round=<k>`. Everything else is filed under the findings epic by the steering session, as today.
9. **Lands or holds** as today's step 7. Then closes the bead's pane or tab (`rex block close` or `rex window close`), or kills the bead's Rex session, and moves on.

If the wait helper reports the bead session gone (crashed or closed), the steering session opens a new one with `claude --resume BSID` in the same worktree and waits again. If that fails, it stops early naming the bead.

### The bead session

A third half of `SKILL.md`, selected by `--bead`. It starts with `uv sync --locked` in its worktree, then runs the existing step 2 (claim and scope), step 3 (test first, mutation), step 4 (push, open the PR, wait for CI), and, when the steering session sends a fix list, the fix commit of step 6 plus the PR body's "Review round" section. It never reviews its own diff, never merges, never closes the bead, and never opens another session.

When it finishes a round it writes exactly one line to `epic-loop-result` in its worktree's git directory, replacing what was there, and prints the same line as the last line of its reply so Mark can see it:

```text
EPIC-LOOP-BEAD: round=<k> pr=<n> ci=<green|red>
EPIC-LOOP-BEAD: round=<k> human reason=<one line>
EPIC-LOOP-BEAD: round=<k> stopped reason=<one line>
```

`human` covers a decision bead (recommendation written, `human` tag set). `stopped` covers anything it cannot finish.

The bead session's `claude` is started with `--disallowedTools "Bash(gh pr merge:*)"`, so it cannot merge even if told to; the protocol's "never merge" is backed by the tool rule.

If Mark talks to it, it answers him and does not write the result file until it has finished the work it was given.

### Telling a stuck bead from a conversation

Mark's decision (2026-12-06): add a prompt log, so a bead that stopped on its own comes back to him at once, and the 60-minute wait applies only when he has been talking to it.

- Each bead session starts with `--settings` carrying a `UserPromptSubmit` hook (a documented Claude Code hook) that runs `scripts/epic-loop-prompt-log`. The hook reads the event JSON on stdin and appends one line, `<epoch seconds> <sha256 of the prompt text>`, to `epic-loop-prompts.log` in the worktree's git directory. It stores no prompt text, never blocks a prompt, and exits 0 even on bad input.
- `bead-session` appends the same hash of every prompt it sends to `epic-loop-sent.log` beside it.
- A logged hash since the round started that is not in the sent log is Mark talking to the bead.
- Idle, no result for the current round, and no prompt from Mark since the round started: the bead stopped on its own (turn limit or goal gave up). After two such slices in a row (about three minutes, to ride out a gap between goal turns), the steering session hands it to Mark as below, without waiting 60 minutes.
- Idle, no result, and Mark has talked to it this round: the 10-minute lines and the 60-minute hand-over apply.

Probe first: that the hook fires in an interactive session started with `--settings`, for typed prompts and for the first prompt passed on the command line, and whether goal re-prompts fire it too. If they do, record how to recognise them (for example a fixed prefix in the prompt text) so they are not counted as Mark.

### Goals in bead sessions (approved by Mark 2026-12-06, pending a probe)

Without a goal, a bead session that ends its turn early on its own, with its round unfinished, just sits idle. Under Mark's "wait and say so" rule the steering session would then wait indefinitely for a session nobody is talking to, and an unattended run stalls until Mark notices the 10-minute notes.

Decision: arm a goal in each bead session for each round, so it keeps working until its round's result file exists.

- Round 1: before opening the pane, the steering session runs the driver's headless one-turn arming call, from the worktree, against the fresh `BSID` with the condition `the round-1 result for bead <bead> is written to epic-loop-result per /epic-loop --bead`, then opens the pane with `claude --resume BSID "<round-1 command>"`.
- Later rounds: the steering session sends `/goal the round-<k> result for bead <bead> is written per /epic-loop --bead, after applying the fixes in <path>` into the session. The protocol is already loaded there, so starting work at once is what is wanted.

Every bead goal ends with a turn limit, `or stop after <N> turns`, where N comes from a new driver flag `--bead-turns` (default 30). Rex mode has no dollar or turn cap (both are print-mode-only), so without it a bead session stuck on a failing test could keep trying for a long time; the goal docs list a turn clause in the condition as one of the ways a goal stops. A bead session stopped this way sits idle with no result, so the steering session's 10-minute line shows it.

Probe first: that a goal armed this way survives `--resume`, that the turn clause stops it, that it survives Mark typing into the session, and that the evaluator can judge "the result file is written" from the transcript.

### Recovering the steering session

The waiting slices add many small tool calls to one long context, so the steering session will compact during a long epic. Everything it needs is outside its context, and after a compaction or a `claude --resume` it rebuilds its state from:

1. The epic: `bd show <epic>` for the turn counter and any `halted:` note.
2. Claimed beads: each one's `epic-loop session: <BSID>` note.
3. Each claimed bead's worktree: `epic-loop-result` and the newest `epic-loop-fixes-<k>.md` in its git directory give the current round and whether it is finished.
4. Open PRs: `gh pr list --label epic-loop`.
5. Rex: the panes, tabs or sessions labelled with bead ids, through the session helper.

The "Working the run" half of `SKILL.md` gets this as a short "If you have lost track" step at the top of step 1.

### The wait helper

`scripts/rex-agent-wait`, copied from `~/code/rex-runbook/scripts/rex-agent-wait.sh` with its `lib/` (MIT, Mark's own) so the plugin has no path dependency on another checkout. Its exit codes are the steering session's contract: 0 settled, 1 timed out or gone, 3 blocked, 4 error, 5 refused to send.

### Restart after a Rex server restart

Panes come back as shells. Mark types `claude --resume <SID>` in the `epic-<epic>` session (the banner and the epic's notes both give the id). The goal survives a resumed session. The steering session's step 1 then finds a claimed bead with an `epic-loop session:` note and no live pane, and reopens that bead's session with `claude --resume BSID`.

### Its own plugin, in every kit but acc

Mark's decision (2026-12-06): `/epic-loop` moves out of `marks-dev-practice` into its own plugin, `epic-loop`, in marks-marketplace, so every claude-kit kit can enable it without taking the rest of `marks-dev-practice`.

1. `marks-dev-practice/skills/epic-loop/` moves to `epic-loop/skills/epic-loop/` with its own `.claude-plugin/plugin.json`, and gets an entry in `.claude-plugin/marketplace.json`. `marks-dev-practice` drops it and its description stops mentioning epic loops; `marks-dev-practice` goes to 0.10.0 and `epic-loop` starts at 1.0.0.
2. `~/.claude/settings.json` and every kit's `settings.json` under `~/.claude/kits/` except acc enable `epic-loop@marks-marketplace` and `pr-review-toolkit@claude-plugins-official` (the second review runs `/pr-review-toolkit:review-pr`). A kit that lacks `marks-marketplace` in `extraKnownMarketplaces` gets it added. Today none of the seven kits (acc, addy, ecc, gc, matt, workshop, wsh) enables either plugin; only matt knows marks-marketplace. Mark's decision (2026-12-06): acc stays bare on purpose (no plugins, global CLAUDE.md excluded) and gets neither plugin.
3. Each kit's install is run once with `CLAUDE_CONFIG_DIR=<kit dir> claude plugin install ...`, and checked by starting the kit and confirming `/epic-loop` is listed.
4. `~/.claude/kits/` gets a short note (where the kits are documented) that a new kit enables these two plugins, unless it is meant to stay bare like acc.
5. Coderay's `docs/epic-loop.md` says the skill ships in the `epic-loop` plugin instead of `marks-dev-practice`.

## Verify before building

Two behaviours the design depends on are not settled by the docs. Probe each with a cheap live run before writing the steering protocol:

1. `claude --resume SID "/epic-loop ..."` in an interactive session runs the slash command as its first prompt, loading the skill before any goal-driven turn, and the goal armed by the headless call then keeps re-prompting there.
2. A message typed into an interactive session that is running a 90-second Bash call is delivered when that call returns, and the goal is still set afterwards.

3. `rex send` of a slash command with arguments, plus Enter, runs the skill in an interactive session. Recipe 1 verified only plain prompts.
4. `--disallowedTools "Bash(gh pr merge:*)"` is the right syntax and still blocks the command under `--permission-mode bypassPermissions`.
5. `-s <full block id>` selects the session on the running Rex server (see detection above).
6. The goal probe under "Goals in bead sessions".

`rex window new` accepting `-c` and `--focus=false` is already confirmed from its `--help` (2026-12-06).

If any fails, stop and bring it back to Mark before going further.

## Order of work

Two independent projects share this doc. Do them in this order, each as its own PR:

1. **The plugin move and the kit rollout** ("Its own plugin, in every kit but acc"). A pure move with no behaviour change, so its diff reads as a rename.
2. **Rex mode**, starting with the probes under "Verify before building".

## Tests

- `scripts/epic-loop-test` gains a stub `rex` and checks, with `--dry-run` and stubs, that Rex mode builds the right `rex new` and `claude --resume` calls for each layout, refuses `--budget` and `--max-turns`, and that `--headless` or a missing `REX_SESSION` gives today's calls unchanged.
- The wait helper keeps rex-runbook's own checks; the copy is tested against a stub `rex` for each exit code.
- The prompt-log hook is tested on its own (hash written, no prompt text stored, bad input ignored, never blocks), and `bead-session wait` is tested for talked and untouched idle beads.
- `evals/` gains a case that a `--bead` session given a decision bead writes a `round=1 human` result and does not merge.
- One end-to-end trial on coderay in hold mode, on a small epic Mark picks, watching it live.

## Docs

- `SKILL.md`: the Rex-mode launcher lines, the steering changes under "Working the run", the new "Working one bead" half.
- `references/how-the-run-works.md`: a "Rex mode" section with the calls, the budget change, the slice length, and restart.
- `README.md` and `docs/faq.md`: how to start, watch, talk to, and stop a Rex-mode run.

## Calls I made (for Mark to check)

1. The steering session always gets its own Rex session; `--layout` applies to bead sessions only.
2. Rex mode refuses `--budget` and `--max-turns` rather than ignoring them.
3. The steering session waits in 90-second slices, so Mark's message reaches it within about 90 seconds.
4. The wait helper is copied into the plugin, not referenced from `~/code/rex-runbook`.
5. Bead panes, tabs or sessions close once the bead is merged or held; the session id stays in the bead's notes.
6. Reviews stay headless and are not shown in their own pane.
7. The only guard against sending over Mark's typing is a result file for the current round; half-typed text in an idle bead session is an accepted risk (see Anti-goals).
8. Rex is detected through `REX_BLOCK` as well as `REX_SESSION`, so the mode survives the move to preview.25.
9. An existing `epic-<epic>` Rex session makes the driver refuse, naming it.
10. `CLAUDE_CONFIG_DIR` is passed explicitly into every Rex-started `claude`.
11. Bead sessions are denied `gh pr merge` by a tool rule.
12. Results travel through a file with a round number in the worktree's git directory, not through the screen.
13. The plugin move ships before Rex mode, as its own PR.
14. Each bead goal carries `or stop after <N> turns`, N from `--bead-turns`, default 30 (raised by a side review: Rex mode has no other cap on a bead session).
15. A `human` hand-over after 60 idle minutes leaves the bead's pane open, so Mark can pick the conversation up where it stopped.
16. The prompt log stores hashes only, and an untouched idle bead is handed over after two idle slices (about three minutes).

## Left to the builder

- Exact wording of the new `SKILL.md` sections.
- How the dry run prints the Rex calls.
- Whether the driver's own launch log is kept in Rex mode.
