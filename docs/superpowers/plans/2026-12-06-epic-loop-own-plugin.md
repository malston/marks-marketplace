# Epic loop as its own plugin, in every kit but acc: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Move `/epic-loop` out of `marks-dev-practice` into its own plugin, `epic-loop@marks-marketplace`, and enable it with `pr-review-toolkit` in `~/.claude` and every claude-kit kit except acc, which stays bare.

**Architecture:** A pure move inside marks-marketplace (no behaviour change), then a small script in the kits folder that enables a plugin across every kit in `kits.conf`, run once for the two plugins. This is part 1 of 2; Rex mode (`2026-12-06-epic-loop-rex-mode.md`) builds on the moved paths.

**Tech Stack:** bash, jq, git, gh, Claude Code plugin marketplace (`.claude-plugin/marketplace.json`, `plugin.json`), claude-kit.

**Spec:** `docs/superpowers/specs/2026-12-06-epic-loop-rex-mode-design.md`, section "Its own plugin, in every kit but acc" and "Order of work".

## Global Constraints

- The marks-marketplace repo is public. No client, customer or engagement names in any file, commit message or PR body.
- Commit and push only on a branch; Mark approves every push and every merge. Never push `main`.
- No em dashes in any text written.
- The move changes no behaviour: every file under `skills/epic-loop/` keeps its content except paths that name the old plugin.
- New plugin name `epic-loop`, version `1.0.0`. `marks-dev-practice` goes from `0.9.2` to `0.10.0`.
- Plugins to enable in every kit except acc: `epic-loop@marks-marketplace` and `pr-review-toolkit@claude-plugins-official`.
- Kits: every non-`~/.claude` kit in `~/.claude/kits/kits.conf` except acc (today addy, ecc, gc, matt, workshop, wsh). acc stays bare on purpose (Mark, 2026-12-06): no plugins, global CLAUDE.md excluded. The script has no exclude option, so pass `--kit` once for each of the six. Edit the versioned files in `~/.claude/kits/<kit>/settings.json`; never edit through a config dir's link by another path.

## Review Focus

1. A kit `settings.json` that already enables other plugins or has no `enabledPlugins` key at all: the script adds the two keys and changes nothing else (key order aside).
2. A kit that already knows `marks-marketplace` under `extraKnownMarketplaces` (matt): the entry is left as it is, not duplicated or overwritten.
3. A kit listed in `kits.conf` with no folder or no `settings.json`: the script says so and skips it, without creating one silently.
4. The `main` kit (`~/.claude`) and `alias` lines in `kits.conf` are not treated as kits to edit.
5. An installed copy of the old `marks-dev-practice` (0.9.2) still offers `/marks-dev-practice:epic-loop` after the new plugin is installed: two copies of the skill in `~/.claude` until `marks-dev-practice` is updated.

---

### Task 1: Move the skill into its own plugin

**Files:**
- Move: `marks-dev-practice/skills/epic-loop/` to `epic-loop/skills/epic-loop/` (`git mv`, whole folder)
- Create: `epic-loop/.claude-plugin/plugin.json`
- Modify: `.claude-plugin/marketplace.json` (new entry; `marks-dev-practice` description and version)
- Modify: `marks-dev-practice/.claude-plugin/plugin.json` (version, description)
- Modify: `README.md` (plugin list), `epic-loop/skills/epic-loop/evals/README.md` (baseline example path), any other file the grep in step 1 finds

**Interfaces:**
- Produces: the skill at `epic-loop/skills/epic-loop/`, scripts at `epic-loop/skills/epic-loop/scripts/{epic-loop,epic-loop-test,label-findings,label-findings-test}`. Plan 2 uses these paths.

- [ ] **Step 1: List every reference to the old location**

Run: `git grep -n -e 'marks-dev-practice/skills/epic-loop' -e 'marks-dev-practice.*epic' -e 'epic-loop.*marks-dev-practice'`
Expected: a short list (`README.md`, the skill's `docs/faq.md`, the evals README baseline path; grep works line by line, so the manifests' description lines do not match). Keep it; step 6 checks it is empty.

- [ ] **Step 2: Create a branch and move the folder**

```bash
git switch -c epic-loop-own-plugin
mkdir -p epic-loop/skills
git mv marks-dev-practice/skills/epic-loop epic-loop/skills/epic-loop
```

- [ ] **Step 3: Write `epic-loop/.claude-plugin/plugin.json`**

Same shape as `marks-dev-practice`'s: `name` `epic-loop`, `version` `1.0.0`, `description` "Work every open child of a beads epic unattended: a worktree, failing test, PR, fresh-context review and merge or hold per bead.", `author.name` `Mark Alston`.

- [ ] **Step 4: Update the marketplace and the old plugin**

- `marketplace.json`: add `{"name": "epic-loop", "source": "./epic-loop", "description": <same as plugin.json>, "version": "1.0.0", "author": {"name": "Mark Alston"}}` next to `marks-dev-practice`.
- `marks-dev-practice` (both `marketplace.json` and its `plugin.json`): version `0.10.0`; description drops "unattended epic loops, ".
- `README.md` plugin list: drop `epic-loop` from the `marks-dev-practice` line; add a line `- **epic-loop**: work every open child of a beads epic unattended (needs bd, gh, and pr-review-toolkit)`. The other lines use em dashes; this one uses a colon, because Mark's rule bans em dashes in anything we write.
- Evals README: change the baseline example path to `~/.claude/plugins/cache/marks-marketplace/epic-loop/<version>/skills/epic-loop`.

- [ ] **Step 5: Validate the JSON**

Run: `jq -e . .claude-plugin/marketplace.json epic-loop/.claude-plugin/plugin.json marks-dev-practice/.claude-plugin/plugin.json >/dev/null && echo ok`
Expected: `ok`

- [ ] **Step 6: Check nothing still points at the old location**

Run: the grep from step 1.
Expected: no output except this plan and the spec under `docs/superpowers/`.

- [ ] **Step 7: Run the moved driver's own tests from the new path**

Run: `epic-loop/skills/epic-loop/scripts/epic-loop-test --repo ~/code/coderay --driver epic-loop/skills/epic-loop/scripts/epic-loop`
Expected: last line `ALL TESTS PASSED`.

Run: `epic-loop/skills/epic-loop/scripts/label-findings-test`
Expected: passes (it prints its own pass line; read its `--help` if the flags differ).

Run: `epic-loop/skills/epic-loop/evals/run-comparison --smoke`
Expected: the smoke run reports the harness works and spends nothing.

- [ ] **Step 8: Commit and open the PR (after Mark's OK to push)**

```bash
git add -A epic-loop marks-dev-practice .claude-plugin README.md
git commit -m "Move epic-loop into its own plugin

Every claude-kit kit can then enable /epic-loop without taking the rest
of marks-dev-practice. No behaviour change: the skill's files move as
they are, and only paths that named the old plugin change."
git push -u origin epic-loop-own-plugin
gh pr create --fill
```

Merge only when Mark says to.

### Task 2: A script that enables a plugin in every kit

**Files:**
- Create: `~/.claude/kits/bin/kits-enable-plugin`
- Create: `~/.claude/kits/bin/kits-enable-plugin-test`
- Repo: the `~/.claude` git repo (the kits folder is versioned there)

**Interfaces:**
- Produces: `kits-enable-plugin [--kits-dir DIR] [--kit NAME]... [--dry-run] [--no-install] PLUGIN@MARKETPLACE [MARKETPLACE_REPO]`
  - `--kit NAME` (repeatable) limits the run to the named kits; a name not in `kits.conf` is an error.
  - For each kit line in `kits.conf` (format `<kit> <config dir> [args...]`; skip comments, blank lines, `alias` lines, and any kit whose config dir is `~/.claude`):
    1. If `<kits-dir>/<kit>/settings.json` is missing, print `skip <kit>: no settings.json` and continue.
    2. Set `.enabledPlugins["PLUGIN@MARKETPLACE"] = true`.
    3. If `MARKETPLACE_REPO` is given and `.extraKnownMarketplaces[MARKETPLACE]` is absent, add `{"source": {"source": "github", "repo": MARKETPLACE_REPO}}`. Leave an existing entry untouched.
    4. Write through a temp file and `mv`, keeping the file's 2-space JSON formatting (`jq --indent 2`).
    5. Unless `--no-install`, run `CLAUDE_CONFIG_DIR=<config dir> claude plugin install PLUGIN@MARKETPLACE`, and print `installed <kit>` or `install failed <kit>: <first line of stderr>`.
  - `--dry-run` prints what it would change per kit and writes nothing.
  - Exit 0 when every listed kit was updated or skipped as missing; 1 if any install failed.
  - `--help` says when to use it: adding a plugin every kit should have, and after creating a new kit.

- [x] **Step 0: Find out by hand what a kit needs to install a plugin**

Done 2026-12-06 on acc with `marks-writing`, then undone; acc stays bare, so never repeat it there. The finding: `marketplace add` is needed before install. What the step said:

On `acc` (which knows no marketplaces): add only the `extraKnownMarketplaces` entry and the `enabledPlugins` key to `~/.claude/kits/acc/settings.json`, then run `CLAUDE_CONFIG_DIR=~/.claude-acc claude plugin install epic-loop@marks-marketplace`. If it fails because the marketplace is unknown, run `CLAUDE_CONFIG_DIR=~/.claude-acc claude plugin marketplace add malston/marks-marketplace` first and retry. Write down which worked. The script's install step runs exactly that sequence (with a `marketplace add` call when needed, which the test's stub records). This needs Task 1 merged; until then, try it with a plugin already in the marketplace, such as `marks-writing`, and undo the change afterwards.

- [ ] **Step 1: Write the failing test**

`kits-enable-plugin-test` builds a temp kits dir with a `kits.conf` holding: a `main ~/.claude` line, kits `a` (settings with other `enabledPlugins`), `b` (settings with no `enabledPlugins` key), `m` (already has `extraKnownMarketplaces.marks-marketplace` with a sentinel field), `gone` (no folder), an `alias c a` line and a comment. It puts a stub `claude` first on `PATH` that records `$CLAUDE_CONFIG_DIR` and its args to a file. Then it runs `kits-enable-plugin --kits-dir <tmp> epic-loop@marks-marketplace malston/marks-marketplace` and checks with `jq -r` and `check label expected actual` lines (same style as `epic-loop-test`):
- `a`: `.enabledPlugins["epic-loop@marks-marketplace"]` is `true` and its other plugin is still `true`.
- `b`: the key exists and is `true`.
- `m`: `.extraKnownMarketplaces["marks-marketplace"].sentinel` still present.
- `a` and `b`: `.extraKnownMarketplaces["marks-marketplace"].source.repo` is `malston/marks-marketplace`.
- stdout has `skip gone: no settings.json`.
- the stub was called 3 times (a, b, m), never for `main`, `c` or `gone`, each with `CLAUDE_CONFIG_DIR` set to that kit's expanded config dir.
- a second run changes no file (compare `shasum` before and after).
- `--dry-run` changes no file and makes no stub call.
- a stub that exits 1 for kit `b` makes the script exit 1 and print `install failed b`.
- `--kit a` touches only `a`'s file and calls the stub once; `--kit nosuch` exits 2 naming the kit.

- [ ] **Step 2: Run it and watch it fail**

Run: `~/.claude/kits/bin/kits-enable-plugin-test`
Expected: FAIL (script missing).

- [ ] **Step 3: Implement `kits-enable-plugin`**

bash with `set -euo pipefail`, header comment saying what it is for and when to run it, `usage()` with the interface above. Expand a leading `~` in config dirs with `${dir/#\~/$HOME}`.

- [ ] **Step 4: Run the test until it passes**

Run: `~/.claude/kits/bin/kits-enable-plugin-test`
Expected: `ALL TESTS PASSED`.

- [ ] **Step 5: Commit in the `~/.claude` repo (after Mark's OK)**

```bash
git -C ~/.claude add kits/bin/kits-enable-plugin kits/bin/kits-enable-plugin-test
git -C ~/.claude commit -m "kits: add kits-enable-plugin to enable one plugin in every kit"
```

### Task 3: Roll out to `~/.claude` and every kit but acc

Runs after Task 1's PR has merged.

**Files:**
- Modify: `~/.claude/kits/{addy,ecc,gc,matt,workshop,wsh}/settings.json` (by the script; acc stays bare)
- Modify: `~/.claude/settings.json` only if a plugin key is missing

**Interfaces:**
- Consumes: Task 1's merged plugin; Task 2's `kits-enable-plugin`.

- [ ] **Step 1: Update the marketplace and install in `~/.claude`**

```bash
claude plugin marketplace update marks-marketplace
claude plugin install epic-loop@marks-marketplace
claude plugin uninstall marks-dev-practice && claude plugin install marks-dev-practice@marks-marketplace
```

The README says `claude plugin update` can report "Plugin not found", hence uninstall and install. Expected: `~/.claude/plugins/cache/marks-marketplace/epic-loop/1.0.0/skills/epic-loop/SKILL.md` exists, and `marks-dev-practice/0.10.0/skills/` has no `epic-loop`. `pr-review-toolkit@claude-plugins-official` is already `true` in `~/.claude/settings.json`; check with `jq`.

- [ ] **Step 2: Dry-run the rollout**

Run: `~/.claude/kits/bin/kits-enable-plugin --dry-run --kit addy --kit ecc --kit gc --kit matt --kit workshop --kit wsh epic-loop@marks-marketplace malston/marks-marketplace` and the same for `pr-review-toolkit@claude-plugins-official anthropics/claude-plugins-official`.
Expected: six kits listed, none skipped, acc not listed. Before the second command, check the repo name of `claude-plugins-official` in `~/.claude/settings.json` under `extraKnownMarketplaces`, or in Claude Code's docs. Use what you find, not the guess here.

- [ ] **Step 3: Run it on one kit first**

Run both commands with `--kit gc` (it has no `enabledPlugins` key yet). If either fails, stop and bring the error to Mark.
Then check: `ls ~/.claude-gc/plugins/cache/marks-marketplace/epic-loop/1.0.0/skills/epic-loop/SKILL.md` exists, and `jq '.enabledPlugins' ~/.claude/kits/gc/settings.json` shows both keys `true`.

- [ ] **Step 4: Run it on every kit**

Run both commands with `--kit addy --kit ecc --kit gc --kit matt --kit workshop --kit wsh`.
Expected: `installed <kit>` for each of the six, exit 0, and `~/.claude/kits/acc/settings.json` unchanged.

- [ ] **Step 4b: Replace old marks-dev-practice copies that still carry epic-loop**

An install of marks-dev-practice older than 0.10.0 still offers `/marks-dev-practice:epic-loop` beside the new plugin. List them in every config dir:

```bash
for d in $(claude-kit kits | cut -f2); do f=$d/plugins/installed_plugins.json; [ -f "$f" ] && jq -r --arg d "$d" '.plugins["marks-dev-practice@marks-marketplace"][]? | "\($d) \(.version) \(.scope) \(.projectPath // "")"' "$f"; done
```

At review time this found one beyond `~/.claude`: one kit has 0.9.1 at project scope in one project. For each line below 0.10.0, from that project folder for project scope: `CLAUDE_CONFIG_DIR=<dir> claude plugin uninstall --scope <scope> marks-dev-practice@marks-marketplace`, then `claude plugin install --scope <scope> marks-dev-practice@marks-marketplace`. The project-scope install writes the project's `.claude/settings.json`; show Mark that diff before keeping it.
Expected: the loop prints only 0.10.0 lines.

- [ ] **Step 5: Commit the kit settings in `~/.claude` (after Mark's OK)**

```bash
git -C ~/.claude add kits/*/settings.json
git -C ~/.claude commit -m "kits: enable epic-loop and pr-review-toolkit in every kit but acc"
```

### Task 4: Point the docs at the new plugin

**Files:**
- Modify: `~/code/coderay/docs/epic-loop.md` (the sentence "The skill ships in the `marks-dev-practice` plugin")
- Modify: `~/.claude/kits/kits.conf` header comment (one line: "A new kit: run `bin/kits-enable-plugin` for epic-loop@marks-marketplace and pr-review-toolkit@claude-plugins-official, unless the kit is meant to stay bare like acc.")

- [ ] **Step 1: Edit coderay's doc on a branch in a coderay worktree**, never in coderay's main checkout. Change the plugin name to `epic-loop`. Run `make spelling` there; expected clean.
- [ ] **Step 2: Commit and PR coderay (after Mark's OK)**, message "docs: epic-loop now ships in its own plugin".
- [ ] **Step 3: Edit the `kits.conf` comment and commit it in `~/.claude`** (after Mark's OK).
