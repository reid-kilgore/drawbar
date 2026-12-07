---
name: drawbar-ship
description: Unattended overnight burn-down of a Linear parent's stories — delegate each story to an Opus story-lead, sync knowledge, and move to the next. Never merges; the operator reviews and merges. One story per invocation; drive it with /loop.
argument-hint: "<TEAM>-#### parent issue id, or a single story id"
---

# drawbar ship

Take one story from `Todo` up to the point a human takes over, then stop. It never
merges — the operator reviews and merges. Driven by
`/loop /drawbar-ship <TEAM>-####` it burns a parent down overnight; invoked bare it does
exactly one story, which is the right way to run it attended.

**You are a thin orchestrator.** The implementation and the review loop all happen inside a
dispatched `drawbar-story-lead` agent, so its diffs, test output and review bodies never
enter your context. You hold only: the snapshot, the Linear writes, the KB push,
and the burn-down.

**You own every Linear write.** The story-lead has no Linear tools at all. That is
deliberate and mechanical: it is why a story agent cannot set a completion status.

**This extends `/drawbar-work` past its hand-off point** — that command opens a PR and
stops, because humans own everything downstream of code-is-up-for-review. This one keeps
going instead of stopping there: it picks the next story, delegates it, and advances,
story after story — but it never merges the PR it opens.

Sequential only. **Never** run two stories concurrently — they are dependency-ordered, and
story N is based on story N−1's branch, which does not exist until N−1 has finished.

## The stack model

Each story becomes one pull request, and the pull requests form a **stack**: every PR is based
on the one before it, so each diff shows only its own story's changes and every branch is
buildable on its own. Stories are dependency-ordered, so this is required rather than
incidental — story N+1 generally does not compile against the configured base at all.

**How a base is chosen (Locked A).** The base is the configured `baseBranch` for the **first**
story of a run, and the **previous story's branch** for every story after it. Exactly one thing
produces that value — `scripts/lib/stack.ts`'s `resolve-base` verb, invoked in §4 — and it is
**never re-derived in bash**, never lifted out of the run-state file by hand, and never left to
a default. `resolve-base` is the only producer that shape-gates the branch name with
`isValidRefName`; the run state it reads is agent-writable, so a base copied straight out of
`stack[]` carries no validation at all. Omitting `--base` is the same failure from the other
side: `gh` would fall back to the repo's default branch, producing a PR whose diff carries every
earlier story's work too — green, plausible, and near-impossible to spot in the morning. The
story-lead is **handed** its base and cuts from it; it never resolves one.

**What `flagged` means.** A `flagged` story is one whose single fix pass left Important findings
alive. **The PR opens anyway**, annotated with an `## Problems the reviewers found and did not fix` section, and **the
stack continues on top of it** — the next story is based on this story's branch exactly as if it
had come back clean. A story that is 90% right belongs in front of the operator at 8am,
annotated, rather than costing the rest of the night's throughput.

**"No PR could be opened" differs in kind from `flagged`, not in degree.** With no pull request
there is no branch for the next story to base on, so the chain has no anchor and the run
**parks and halts** (§4, Outcome A). Never collapse the two: `flagged` continues stacking, a
missing PR stops the night.

**A schema story is never a stack base** (Reid, MAESTRO pane, relayed 2026-10-12: "what we need is
for the schema to be a fully separate PR not in the stack"). A schema story is one whose diff touches
the database schema or its migrations (in hourly, `backend/prisma/`). Its PR opens against the
configured `baseBranch` as its own pull request, and the operator merges it alone, first. The trunk
takes squash commits only, so after the operator's squash the next story still carries the schema's
original commits. A queue that replays commits then applies them on top of their own squash and ejects
the whole stack. That happened to two stacks on 2026-10-12, while GitHub showed every member CLEAN.
Stories after the schema may stack on the schema branch during the run, because they need its types.
The app stack is rebuilt onto the trunk after the schema lands ("After the run", step 2). A schema
story that the snapshot places after an app story cannot become a separate PR, so park it and halt.

**CI runs on the top of the stack only.** A stacked PR's CI workflows skip because its base is not the
trunk, so a green unlabelled member means skipped, not passed. Exactly one member, the top, carries the
`run-ci` label, and only until its run is green; see §4's `run-ci` rule for when to add and remove it.

**The operator's contract in the morning: review bottom-up and merge bottom-up, in order.** The
stack was built bottom-up, so only the bottom PR's diff is meaningful against the configured
base; every PR above it is meaningful only once the one below has landed. Reviewing or merging
out of order reads a diff against a base that has moved.

**Locked F — `drawbar-ship` never merges, never verifies a merge, and never inspects whether one
happened.** Keeping the stack mergeable is the operator's job. **No detection or repair of
out-of-order merges exists or is planned** — that is a contract, not a gap awaiting a follow-up,
so do not file one for it. Building it back would re-introduce exactly the merge-state gating
this design deleted: nothing here can know whether a merge was clean or in order without the
gate that made the old design expensive and unwanted. If a stack does get merged out of order,
the recovery is a human rebase, and this command has no opinion about it.

## Preflight (halt on any failure)

> The config's validated `repo` identity below is what anchors every `gh` call at the right
> target; this repo is public, so treat that identity as accident containment, not a security
> boundary.

```bash
command -v drawbar-kb >/dev/null || { echo "no drawbar-kb — run /drawbar-setup"; exit 1; }
command -v gh        >/dev/null && gh auth status >/dev/null 2>&1 || { echo "gh not authed"; exit 1; }

# A WARNING, not a halt: only a story stacked on a previous story's branch (every story after
# the first in a run) reaches the `gt track` / `gt submit --update-only` path that stacks its PR, so a
# single-story or leaf run never needs this. A multi-story run that does need it fails loud at
# that later, story-specific point instead of here.
command -v gt >/dev/null 2>&1 || echo "WARNING: no \`gt\` (Graphite) CLI — any story after the first in this run will fail to stack its PR"

# A WARNING, never an exit: a brief-sourced review is degraded but honest, and it is reported as such.
# Unattended, the operator's only signal is this line — without it "every story is flagged because
# this machine has no CLI" and "every story is flagged because every story has caveats" print the
# same run output, and the first is a machine problem nobody will look for.
command -v linear >/dev/null 2>&1 || echo "WARNING: no \`linear\` CLI — every review will report spec_source: \"brief\" and no story can come back clean"

# MUST-CHECK repo-anchor-guard-is-what-gates-an-unfixed-vulnerability: fail closed if the
# plugin root isn't set — nothing below can find ship-config.ts without it. Every later fence
# in THIS file (§4 and §6) re-declares this same guard, because no shell state survives across
# two Bash tool calls. The story-lead runs no such guard — it is handed absolute paths and
# invokes no plugin script — so do not cross-reference it here.
: "${CLAUDE_PLUGIN_ROOT:?CLAUDE_PLUGIN_ROOT must be set}"

# Locked 17: CONFIG comes from config, resolved EXPLICITLY. No walking up to a parent
# directory, and no probing for a sibling knowledge-repo checkout anywhere in this file —
# both are gone for good; every downstream value comes from the validated config instead.
CONFIG="${DRAWBAR_SHIP_CONFIG:-$PWD/.drawbar/ship.config.json}"
# Cross-reference: this fallback duplicates ship-config.ts's `resolveConfigPath` — keep both
# in sync if the default location or the env-var name ever changes.
[ -f "$CONFIG" ] || { echo "FATAL: no config at $CONFIG — copy .drawbar/ship.config.example.json, fill in real values, and either place the copy there or set DRAWBAR_SHIP_CONFIG to point at it."; exit 1; }

# MUST-CHECK config-file-must-not-be-tracked-by-git (Important 8, fix pass 2): the mechanism
# this replaced read its config from EXPORTED ENV VARS — only the operator's own shell could
# set those. $CONFIG is now a file inside a working directory, and any repository can carry
# one in its tree (`.drawbar/` is an established convention adopting projects commit); a
# contributor PR adding `.drawbar/ship.config.json` is easy to miss, and the operator's next
# run from that repo root loads it with no prompt. The repo-anchor guard alone does not stop
# this — `repo` matching projectDir's remote says nothing about whether the CONFIG FILE ITSELF
# was planted. A planted config still controls envDir (where $KB and the run-state file get
# written) and team; `requiredChecks` is validated and persisted too, but currently
# unenforced — no consumer reads it — pending a later story.
# Enforce the invariant the `.gitignore` line already encodes: a real ship
# config is NEVER tracked by git. Fails closed on a genuine tracked hit; a `git` failure
# (e.g. $CONFIG's directory isn't a repo at all) is not itself the vulnerability this guards
# against, so it does not need special-casing here.
# A committed DIRECTORY SYMLINK would otherwise defeat this refusal outright: `git -C` chdirs
# THROUGH the symlink, git's cwd becomes the link target, and the absolute pathspec then matches
# nothing in the index (which knows the real path), so `--error-unmatch` exits 1 and the guard
# reads "not tracked" for a config the branch under review has committed. Resolve every
# symlinked component first and ask git about the real path.
CONFIG_REAL=$(readlink -f "$CONFIG") || { echo "FATAL: cannot resolve $CONFIG to a real path — refusing."; exit 1; }
git -C "$(dirname "$CONFIG_REAL")" ls-files --error-unmatch "$CONFIG_REAL" >/dev/null 2>&1 \
  && { echo "FATAL: $CONFIG is tracked by git — a committed ship config is never trusted. Untrack it (git rm --cached) and keep it out of version control."; exit 1; } \
  || true

# --- ship inputs directory ------------------------------------------------------------------
# Four files the agent writes with the Write tool are consumed further down, and the agent has to
# know their ABSOLUTE path before §4's fence runs — no shell state survives between two Bash tool
# calls, so the path cannot be handed forward in a variable, and `pwd` is printed here rather than
# guessed. That fence recomputes the same path from its own `$PWD` and refuses outright if the two
# ever differ. The `.gitignore` is created HERE, before anything is written into that directory,
# and not in that fence: the fence runs AFTER the writes, and a run killed between them never
# reaches it at all. `$PWD` is a working tree that `drawbar-story-lead` stages with `git add -A`,
# so a PR body left behind by a killed run would otherwise be swept into the NEXT story's commit
# and pushed to a public PR, carrying the issue ids and team prefixes the inputs document holds.
mkdir -p "$PWD/.drawbar/tmp/" || { echo "FATAL: cannot create $PWD/.drawbar/tmp/ — refusing."; exit 1; }
printf '%s\n' '*' '!.gitignore' > "$PWD/.drawbar/tmp/.gitignore" || { echo "FATAL: cannot write $PWD/.drawbar/tmp/.gitignore — refusing."; exit 1; }
echo "SHIP_CWD: $PWD"
# --- end ship inputs directory ----------------------------------------------------------------

# Fetch the Linear facts THIS AGENT SESSION can see via MCP — ship-config.ts has no Linear
# tools of its own, only the session driving this command does — and hand them to the
# validator as JSON on stdin, the same convention `drawbar-kb add` uses:
#   list_teams -> feeds "teams": [...]
# Assemble `{"teams":[...]}` and pipe it in. All four Locked-18 assertions —
# repo identity, projectDir/envDir separation, team resolution, and baseBranch being the
# repo's actual default branch — run inside ship-config.ts; they are never reimplemented here
# in bash.
RESOLVED=$(echo "$LINEAR_FACTS_JSON" | bun run "${CLAUDE_PLUGIN_ROOT}/scripts/lib/ship-config.ts" validate --config "$CONFIG") \
  || { echo "FATAL: ship-config validation refused — see stderr above for the specific reason."; exit 1; }
# Expected stdout on a pass (the `resolved_config` payload — every field present, none null):
#   {"envDir":"/abs/path/to/knowledge-repo","projectDir":"/abs/path/to/code-repo",
#    "repo":"<org>/<repo>","team":"<TEAM>","baseBranch":"main",
#    "requiredChecks":["<check>"],"observed":{"projectDirRemote":"<org>/<repo>",
#    "envDirRemote":"<org>/<knowledge-repo>","defaultBranch":"main"}}

# --- derive from the resolved config -----------------------------------------------------
ENV_DIR=$(echo "$RESOLVED" | jq -r '.envDir // empty')
PROJECT_DIR=$(echo "$RESOLVED" | jq -r '.projectDir // empty')
REPO=$(echo "$RESOLVED" | jq -r '.repo // empty')
BASE_BRANCH=$(echo "$RESOLVED" | jq -r '.baseBranch // empty')

# MUST-CHECK repo-anchor-guard-is-what-gates-an-unfixed-vulnerability: quote every one of
# these, and assert each is non-empty and NOT the literal string "null" before anything below
# depends on it — jq's `// empty` already collapses a JSON `null` to `""`, but a value that
# somehow arrives as the STRING "null" (a malformed `resolved_config`) must not silently
# satisfy a downstream substring/case guard either.
for v in ENV_DIR PROJECT_DIR REPO BASE_BRANCH; do
  eval "val=\${$v}"  # eval, not bash-only indirect expansion: the Bash tool may run zsh; v is one of the literal names in this loop
  [ -n "$val" ] && [ "$val" != "null" ] || { echo "FATAL: $v is empty or null after validation — refusing."; exit 1; }
done
KB="$ENV_DIR/.drawbar/memory"
# --- end derive from the resolved config -------------------------------------------------

[ -d "$PROJECT_DIR/.git" ] || { echo "FATAL: no git repo at $PROJECT_DIR"; exit 1; }

# This repo is public. NEVER a bare `gh repo view`: $ENV_DIR is itself a git repo with a
# GitHub remote, so from that cwd it resolves to the WRONG repository and every `gh pr` call
# would silently target it, succeed, find no matching PR, and never satisfy the gate. The
# validated $REPO above — resolved and checked by ship-config.ts, never re-derived here — is
# what anchors every downstream `gh` call at the actually-configured project repo instead.

# Locked 16 (S8, PCO-353, F8): the checks above cover $PROJECT_DIR — nothing above ever looks at
# the KNOWLEDGE repo ($ENV_DIR), which is the one step 6's rebase actually depends on being
# clean, `merge=union`-covered, and carrying a `.drawbar/runs/.gitignore`. Delegated whole to
# `kb-sync.ts preflight` — no second, hand-copied bash implementation of any of its three
# assertions here (single-implementation-site regression discipline).
# `--config-path` is REQUIRED and is the TRUST ROOT for `--env-dir`: kb-sync.ts re-reads the
# operator-authored config itself (via ship-config.ts's `parseShipConfig`) and refuses unless
# the config's `envDir` equals the `--env-dir` it was handed — so a wrong or planted `$ENV_DIR`
# cannot reach a single `git -C` call. It also pins WHICH file may vouch (the one this
# environment's own `$DRAWBAR_SHIP_CONFIG`/`$PWD` resolve to) and re-runs the tracked-config
# refusal above with its own injected runner, so naming a planted config as its own trust root is
# refused too. `$CONFIG_REAL` (not `$CONFIG`) is passed because the flag requires a clean absolute
# path and `DRAWBAR_SHIP_CONFIG` may legitimately be relative; the module compares the two
# symlink-resolved, so both forms agree.
bun run "${CLAUDE_PLUGIN_ROOT}/scripts/lib/kb-sync.ts" preflight --env-dir "$ENV_DIR" --dir "$KB" \
    --config-path "$CONFIG_REAL" \
  || { echo "FATAL: kb-sync.ts preflight refused — see stderr above for the specific reason."; exit 1; }
```

Dirty `$PROJECT_DIR` tree → **do not halt blindly**; go to *Crash recovery* below. A dirty tree
is the signature of a crashed run, and halting on it means every crash costs a human.

Confirm the Linear MCP answers (`list_issue_statuses` for team **<TEAM>**). If unavailable,
**halt** — §1's pick rule and the blocker gate both read issue status, and neither can
function without it.

**Assert-or-create the `found-in-review` label.** Step 3 mandates it; it did not exist
until 2026-07-27, so earlier runs silently dropped it (<TEAM>-L1 and <TEAM>-L2 carry no labels).
`list_issue_labels` for the team; create it if missing. Never assume it exists.

## 0. Snapshot the story list (first invocation only)

State file: `$ENV_DIR/.drawbar/runs/<ARG>.json` (gitignored, absolute). If absent, create
it in the PINNED schema below (Locked 12) — `scripts/lib/run-state.ts`'s `parseRunState`
rejects any other shape loudly, structural-only, never silently tolerating an unknown key:

```
{
  "arg": "<the id this run was invoked with>",
  "invoked_as": "parent" | "leaf",
  "started_at": "<ISO timestamp>",
  "order_rationale": "<how the snapshot below was topologically sorted>",
  "snapshot": ["<story id>", ...],
  "stories_done": [],
  "in_flight": null,
  "stack": [],
  "subissues_filed": [],
  "resolved_config": { /* Preflight's $RESOLVED, verbatim — ship-config.ts's ResolvedConfig */ }
}
```

The canonical story-list key is **`snapshot`** — never `stories`. Persist `resolved_config`
at this point too (T0), copying Preflight's already-validated `$RESOLVED` verbatim: it is
`scripts/lib/ship-config.ts`'s `ResolvedConfig` shape (the six configured keys plus
`observed`), never a second hand-copied shape.

The shape of `snapshot`/`invoked_as` depends on what you were invoked with:

- **`$ARGUMENTS` is a parent** (has sub-issues) → `list_issues` with `parentId`; record
  every child whose status is `Todo`.
- **`$ARGUMENTS` is a leaf story** (no sub-issues) → a single-story snapshot containing
  just that id. Record `"invoked_as": "leaf"` so later steps and any resume know not to
  look for siblings.

**Then topologically sort the snapshot by `blockedBy` relations among its own members**, and
persist that order. `list_issues` returns creation/update order, not dependency order, so
without this the run order is whatever the API happens to hand back.

> This is not theoretical. For <TEAM>-P the API returned <TEAM>-A first and <TEAM>-C before
> <TEAM>-B — and <TEAM>-C is `blockedBy` <TEAM>-B. Picking <TEAM>-C first would hit the
> step 1 blocker rule and **halt the entire night** on a blocker that was merely later in
> the same queue.

Members with no relation between them keep their `list_issues` order — a stable tiebreak,
not a judgment call.

**Locked 11 — an empty relation set is not evidence of independence.** Establish each
member's dependencies from **both** Linear's `blockedBy` relations **and** its own
`## Dependencies` prose section, never from relations alone: "no edges returned" from the
relation query is not the same fact as "no edges exist." Independence must be **stated**, not
inferred from silence: a member counts as independent only when both sources give a positive
artifact saying so — the relation query actually returned (even an empty result) **and** the
issue carries a `## Dependencies` section (even one that states "none"). A member with **no**
`## Dependencies` section at all halts, and a member whose relation query **errored** halts
too — neither is evidence of independence, both are missing evidence.

Distinguish the two by the **tool result itself**, not by its contents: a call that returned a
result object — even one carrying an empty relation list — is a positive artifact; a call that
raised an error, timed out, or returned no result object at all is a failed read. Record which
of the two you observed for each member, so the halt condition is something you can actually
evaluate rather than infer. An unrecordable premise is not a gate. If dependency information
cannot be established for a snapshot member from either source, **halt and notify**.

This halt applies to a **multi-member** snapshot, where ordering is what is being established.
A single-member snapshot (`"invoked_as": "leaf"`) has no ordering to establish and does not
halt on a missing section. Note the interaction with step 3: sub-issues this command files
carry no `## Dependencies` section of their own, so step 3 writes one — otherwise a triaged
finding becomes a `Todo` child, joins the next parent run's snapshot, and halts it.

If the relations contain a cycle, halt and notify too: that is a planning error no unattended
run should paper over.

Also record `started_at` and `stories_done: []`.

**This snapshot is the entire scope of the run.** Sub-issues filed *during* the run are
deliberately **not** added to it.

> Why: the termination condition is "no `Todo` children left," but each story's review can
> file more. Without a snapshot the loop may never end. More importantly, a bug found at
> 2am has had none of the planning every snapshotted story went through — no spec, no
> `Locked` decisions, no acceptance criteria. Implementing it unattended is exactly the
> case where there is nobody to ask.
>
> One real exception has occurred: <TEAM>-#### was created mid-run as a **hard prerequisite**
> that made its parent story physically unshippable (two CI gates contradicted each other).
> If a discovered issue blocks the *current* story outright, you may work it — but say so
> in the notification, and add it to the snapshot explicitly so the record matches reality.

## 1. Pick the story, and clear its blockers

Next id in the snapshot not in `stories_done`, whose Linear status is still `Todo`.
Snapshot exhausted → go to *Finishing the run*.

**Blocker rule.** A `blockedBy` relation is resolved by exactly one of the following four
clauses — but they do not all mean the same thing. Clauses 1, 2 and 4 **clear** the blocker: the
gate is satisfied, proceed with the current story. Clause 3 is different in kind, not just in
number: it means your **pick** was wrong, not that the blocker cleared — its outcome is
**re-pick, never proceed**.

1. the blocker is `Done` / `Rolled Out`, **or**
2. the blocker **has children** and all of its non-`Unplanned` children are `Done`, **or**
3. **(re-pick, not a clearance)** the **unsatisfied** blocker is **itself a member of this
   snapshot** and not yet in `stories_done`. Membership is **exact, case-sensitive equality**
   against the `snapshot[]` array in the run-state file — a partial, prefix, or
   case-insensitive match is **not** membership. The topological sort in step 0 was wrong, or
   a relation was added mid-run. **Re-sort and continue**: re-sort the snapshot, **persist**
   the new order and `order_rationale` to the state file (step 0 already requires the order
   be persisted — a crash after an unpersisted re-sort would resume on the stale order), then
   return to the **top of this step** and re-pick. The re-sort re-runs step 0's sort **in
   full, including its cycle check** — a relation added mid-run is exactly what introduces a
   cycle, and step 0's halt is the only thing that catches one. **Terminator:** **halt and
   notify** if any story is picked twice within this step — not merely if the re-sort leaves
   the pick unchanged. Comparing against the immediately-previous pick alone misses a
   two-cycle: a mid-run `A blockedBy B` plus `B blockedBy A` yields X→Y→X→Y, where every
   re-sort *does* change the pick and a previous-pick-only terminator never fires.
4. **(stacked on the blocker)** the blocker is in `stories_done` of **this run**, **and** the
   run state's `stack[]` holds an entry for it (its PR was opened in this run) — **any** entry,
   not only the last. The stack is linear and the current story's base is the last entry's
   branch, so a blocker anywhere in `stack[]` is already beneath the current story. This
   relies on the chain being intact: step 2's `assert-chain` gate proves, before every
   dispatch, that each entry is an ancestor of the next, and a refusal there parks the story
   before this clause matters. Membership in `stories_done` is **exact, case-sensitive
   equality**, as in clause 3. The blocker's Linear status does not matter here: it is still
   `In Progress`, by design (step 5). A blocker that is not in `stories_done`, or has no
   `stack[]` entry, is **not** cleared by this clause. A blocker outside the snapshot, or in
   the snapshot but not done in this run, keeps today's behavior (clause 3 re-pick, or the
   halt below). A `flagged` entry still counts: `flagged` continues stacking.

Otherwise **halt and notify**. Never proceed past a blocker with `Todo` or `In Progress`
children. An **unsatisfied** blocker **outside** the snapshot always halts — clause 3 never
applies to it: clause 3 only ever re-picks, it can never itself clear a blocker, so a blocker
genuinely outside the snapshot can only ever reach this halt.

> Clause 4 exists because step 5 leaves every story `In Progress` at PR open and never moves it
> further, so in a stack where each story is `blockedBy` the one below, story 2's blocker is
> done in this run, its PR is open, and its status can never reach `Done` or `Rolled Out`
> overnight. Clauses 1-3 alone halted at story 2 — the gate would end every dependent stack
> after its first PR. The branch already carries the blocker's work, and the PR is stacked on
> it, so the dependency is satisfied in the only way this run can satisfy it.
>
> Clause 2 exists because a real run hit a blocker sitting in `Unplanned` whose seven
> children were all `Done` — a tracking issue, not live work. A literal gate ends the night
> on bookkeeping; ignoring blockers ships on a real gap. This is the judgment nobody is
> awake to make, so it is written down instead.

## 2. Delegate the whole story

**Before dispatching, `in_flight` is the authoritative duplicate-dispatch guard (Locked
13).** Check the state file: a non-null `in_flight` means a dispatch may already be running.

- **First, run the liveness test below.** A lead the test finds **dead** goes straight to
  *Crash recovery*, whatever `agent_dispatched_at` reads — a nudge does not revive a dead
  lead, so do not send one first, and do not wait out the rest of the heartbeat window on a
  lead that has already stopped existing. Age alone cannot tell a dead lead from one quietly
  working; that is the gap this test closes.
- If the lead is **alive**, or liveness **cannot be established** (see below), fall back to
  age: if `now - in_flight.agent_dispatched_at` is **within** 2x the heartbeat (see below), this
  is a fresh, live dispatch — **no-op, do not dispatch a second agent at all, for ANY story,
  while `in_flight` is non-null.** The guard is per-run, not per-story: `in_flight` names one
  story-lead dispatch at a time regardless of which story it names, so a different story
  never justifies a second dispatch either. A confirmed-**alive**-but-quiet lead is the one
  case that does not simply wait out the heartbeat: schedule the next check early — see "Early
  re-check" below — instead of sleeping the full window.
- If it **exceeds** 2x the heartbeat (strict `>` — exactly 2x is still fresh, a deliberate
  boundary choice), the prior dispatch is presumed crashed — go to *Crash recovery* instead
  of no-op'ing forever. (The repo probe used there is a crash-recovery tool only, with a
  blind window between dispatch and first commit — it read "indistinguishable from never
  started" one minute after a live dispatch, so it must never gate a fresh in-window check.)
- If `in_flight` is `null`, proceed to dispatch below. So is an `in_flight` whose story is
  already in `stories_done` and has a `stack` entry: that story reached Advance, its claim is
  spent (a missed clear, or a state file from an older runbook), so there is no lead to wait
  for — treat it as `null` and skip the liveness test.

**Liveness test.** Run this whenever `in_flight` is non-null and not spent (see above), before consulting its age. A
process check is deliberately not part of this test: `lsof +D "$PROJECT_DIR"` also lists the
ship session's own Claude process, its shell, and `lsof` itself, all of which have that
directory as an ancestor of their cwd — so a process-based check reads "alive" unconditionally
and never detects a dead lead. A lead is **dead** when the newest activity in its own subagents
directory is 20 or more minutes old, where "its own subagents directory" is not just the lead's
own transcript file: after Fix 1, the lead spends most of a story blocked in the foreground on
whichever sub-agent it dispatched (the implementer, a reviewer), writing nothing to its own
transcript for 30 minutes or more while that child runs, and that child's transcript lands in
the *same* subagents directory the lead's does. Liveness is therefore the newest `.jsonl` mtime
across that whole directory, not the lead's file in isolation.

A crash or a timeout are not the only ways a lead goes quiet for 20+ minutes: a lead blocked in
its tmux pane on a permission prompt it cannot resolve unattended — a real incident had a
dangerous, unresolvable `rm` glob command produce exactly this — writes nothing to its own
transcript or any child's for the same reason a dead process does. This test cannot tell the two
apart, which is exactly why *Crash recovery* below stops the dispatch before treating it as gone.

```bash
# Locate the lead's transcript by the deterministic name it was dispatched under, scoped to
# THIS project's own encoded-cwd directory — never a scan across every project's transcripts.
STORY="${IN_FLIGHT_STORY}"   # in_flight.story, read from the state file
ENCODED_CWD=$(printf '%s' "$PROJECT_DIR" | sed 's/[\/.]/-/g')
TRANSCRIPT=$(command ls -t ~/.claude/projects/"$ENCODED_CWD"/*/subagents/agent-adrawbar-story-lead-"$STORY"-*.jsonl 2>/dev/null | head -1)

if [ -z "$TRANSCRIPT" ]; then
  echo "LIVENESS: transcript for drawbar-story-lead-$STORY not found under $ENCODED_CWD — cannot establish liveness, falling back to heartbeat age."
else
  # The directory the lead's own transcript lives in also holds every child it dispatched
  # (implementer, reviewers) in this story — the newest file there, not the lead's file alone,
  # is the activity signal.
  SUBAGENTS_DIR=$(dirname "$TRANSCRIPT")
  NEWEST=$(command ls -t "$SUBAGENTS_DIR"/*.jsonl 2>/dev/null | head -1)
  MTIME=$(stat -f %m "$NEWEST" 2>/dev/null || stat -c %Y "$NEWEST" 2>/dev/null)
  MTIME_AGE_S=$(( $(date +%s) - MTIME ))

  # 20 minutes, not 10: a synchronous Bash call inside the lead or a child cannot run past the
  # harness's own ~10-minute tool timeout, so 20 minutes leaves a full timeout's margin for a
  # long foreground command before treating silence as death. An unrelated agent writing into
  # this same directory can only ever push this test toward "alive" — never toward "dead" — so
  # the failure mode of sharing the directory is one extra heartbeat wait, not a missed crash.
  if [ "$MTIME_AGE_S" -ge 1200 ]; then
    echo "LIVENESS: dead — newest activity in $SUBAGENTS_DIR is ${MTIME_AGE_S}s stale."
  else
    echo "LIVENESS: alive — newest activity in $SUBAGENTS_DIR is ${MTIME_AGE_S}s old."
  fi
fi
```

**If the transcript cannot be located** — the deterministic name was never recorded (an older
run, or a dispatch made before this rule existed), or nothing on disk matches it — liveness
**cannot be established**. Do not guess dead: log the line above and fall back to today's
2x-heartbeat behavior for this check.

**Early re-check.** A lead confirmed alive but quiet does not need the full 45-60 minute
heartbeat before the next look — schedule the next check in about 10 minutes instead. Where
this run is driven by `/loop`, that is a `ScheduleWakeup` call with `delaySeconds` around 600
in place of the loop's normal fallback interval; the state file's own heartbeat value is
untouched; only the timing of the *next check* moves in. If the invocation has no such
scheduling available — a bare, non-looped run of this command — there is no mechanism here to
act on early, so keep only the detection: log that the lead is alive-but-quiet and let the
run's normal cadence decide when it is checked again.

`scripts/lib/run-state.ts` (`dispatchVerdict` / `maybeDispatch`) implements this verdict as a
pure function with an injected clock — follow the same boundary and ordering as
`dispatchVerdict` / `maybeDispatch` here rather than reimplementing the logic ad hoc.

**Then assert the chain before dispatching — never branch off an incomplete base.** Story N+1
is dispatched onto story N's branch (Locked A), so story N's branch must hold **at least one
commit beyond its own base**. A branch with zero commits passes every other integrity check
there is: its base is still an ancestor of it, trivially, because they are the same commit.
That is exactly what a dead implementer leaves behind, and it is the difference between one
failed story and three garbage PRs stacked on nothing. `assert-chain` refuses it as
`branch_commitless` — a reason deliberately distinct from `branch_moved`, because a commitless
branch is safe to reset and a moved one never is.

The first story's link to the trunk is judged against the remote-tracking ref
`refs/remotes/origin/<baseBranch>`, not the local trunk branch: several sessions may share one checkout and
fast-forward the local trunk at any time, and the trunk moving forward is harmless. The caller
fetches first (the gate below does), and a failed fetch refuses rather than passing on stale
data. Links between stories are still checked against their local predecessor branch, exactly as
before.

This gate is **executable, not advisory**. A rule stated only in prose can be reasoned past;
this one refuses.

```bash
# Re-derived here: no shell state survives between tool calls, and nothing already in this
# session's context is a trust root — least of all the run state, which is agent-writable.
ARG="<the id THIS RUN was invoked with — it names the state file>"
LINEAR_FACTS_RAW='{"teams":<the list_teams result for this session, as a JSON array>}'
LINEAR_FACTS_JSON=$(printf '%s' "$LINEAR_FACTS_RAW" | jq -c 'if (.teams|type)=="array" then {teams:.teams} else empty end' 2>/dev/null)
: "${CLAUDE_PLUGIN_ROOT:?CLAUDE_PLUGIN_ROOT must be set}"
for v in ARG LINEAR_FACTS_JSON; do
  eval "val=\${$v}"  # eval, not bash-only indirect expansion: the Bash tool may run zsh; v is one of the literal names in this loop
  [ -n "$val" ] && [ "$val" != "null" ] || { echo "FATAL: $v is empty, null, or the wrong JSON type — refusing."; exit 1; }
done
case "$ARG" in ''|*/*|*'\'*|*..*) echo "FATAL: ARG is not a safe path segment — refusing."; exit 1;; esac

# MUST-CHECK r3-must-not-source-project-dir-from-pasted-run-state: --project-dir comes from THIS
# fresh validate and nowhere else. Both of Preflight's config guards run again, verbatim.
CONFIG="${DRAWBAR_SHIP_CONFIG:-$PWD/.drawbar/ship.config.json}"
[ -f "$CONFIG" ] || { echo "FATAL: no config at $CONFIG — refusing."; exit 1; }
CONFIG_REAL=$(readlink -f "$CONFIG") || { echo "FATAL: cannot resolve $CONFIG to a real path — refusing."; exit 1; }
git -C "$(dirname "$CONFIG_REAL")" ls-files --error-unmatch "$CONFIG_REAL" >/dev/null 2>&1 \
  && { echo "FATAL: $CONFIG is tracked by git — a committed ship config is never trusted."; exit 1; } \
  || true
RESOLVED=$(echo "$LINEAR_FACTS_JSON" | bun run "${CLAUDE_PLUGIN_ROOT}/scripts/lib/ship-config.ts" validate --config "$CONFIG") \
  || { echo "FATAL: ship-config validation refused — see stderr above."; exit 1; }
ENV_DIR=$(echo "$RESOLVED" | jq -r '.envDir // empty')
PROJECT_DIR=$(echo "$RESOLVED" | jq -r '.projectDir // empty')
BASE_BRANCH=$(echo "$RESOLVED" | jq -r '.baseBranch // empty')
for v in ENV_DIR PROJECT_DIR BASE_BRANCH; do
  eval "val=\${$v}"  # eval, not bash-only indirect expansion: the Bash tool may run zsh; v is one of the literal names in this loop
  [ -n "$val" ] && [ "$val" != "null" ] || { echo "FATAL: $v is empty or null after validation — refusing."; exit 1; }
done
STATE="$ENV_DIR/.drawbar/runs/$ARG.json"

# `assert-chain` judges stack[0] against `refs/remotes/origin/$BASE_BRANCH` and never fetches, so fetch it
# here. A failed fetch (offline, auth) REFUSES: judging the chain on a stale trunk ref would pass a
# story whose work already landed on the trunk. Local `$BASE_BRANCH` is deliberately not consulted.
git -C "$PROJECT_DIR" fetch --quiet origin "+refs/heads/${BASE_BRANCH}:refs/remotes/origin/${BASE_BRANCH}" \
  || { echo "NO_DISPATCH: could not fetch origin/$BASE_BRANCH — refusing rather than judge the chain on a stale trunk; park the story."; exit 1; }

# Echo `.reason` and NOTHING else — `.detail` carries absolute paths and the real repo slug,
# and this repo is public.
CHAIN_JSON=$(bun run "${CLAUDE_PLUGIN_ROOT}/scripts/lib/stack.ts" assert-chain --state "$STATE" --project-dir "$PROJECT_DIR")
CHAIN_OK=$(printf '%s' "${CHAIN_JSON:-null}" | jq -r 'if (type=="object" and .ok==true) then "true" else "false" end' 2>/dev/null)
[ "$CHAIN_OK" = "true" ] || { CHAIN_REASON=$(printf '%s' "${CHAIN_JSON:-null}" | jq -r '.reason // "unreadable-verdict"' 2>/dev/null); echo "NO_DISPATCH: assert-chain refused ($CHAIN_REASON) — do NOT dispatch; park the story. Paraphrase, never paste, the detail on stderr."; exit 1; }
echo "CHAIN_OK: every recorded branch exists, still descends from its base, and holds commits"
```

A refusal here **parks the story and halts the run** — it never skips ahead to a later one.
`branch_commitless` in particular means a recorded predecessor is empty, so there is nothing to
stack on; go to *Crash recovery*, which is where an empty branch gets resolved.

**Post a `save_comment` on the story before dispatching** — that implementation is starting,
with the branch name and timestamp. A crashed run that never commits leaves *no* record of
intent otherwise; this comment is what makes a crash recoverable. Move the story to
`In Progress`.

**Write `in_flight` at dispatch, and re-arm the heartbeat (F13).** Set
`in_flight: {story, agent_dispatched_at: <now>}` in the state file, where `<now>` is a **UTC
ISO 8601 instant** — the exact form `new Date().toISOString()` produces (e.g.
`2026-07-28T03:14:15.000Z`). Never a bare `YYYY-MM-DD HH:MM:SS` or any other non-ISO form:
those parse as LOCAL time, not UTC, so the same literal timestamp means a different instant
depending on the machine's timezone — silently corrupting every later staleness comparison.
The heartbeat is **2700-3600 seconds** (45-60 minutes) and is **re-armed at every dispatch** —
this dispatch's `agent_dispatched_at` is what the 2x-heartbeat staleness check above measures
from, which is exactly what makes that threshold well-defined rather than a moving target.

**Name the dispatch deterministically: `drawbar-story-lead-<STORY>`.** This is not a schema
change — `in_flight` already names the story, and a name derived from it needs no new field
and nothing new to keep in sync. It is what lets the liveness test below find the lead's own
transcript later, from `in_flight.story` alone, without trusting anything the lead itself
could have written.

Then dispatch **one** `drawbar-story-lead` agent (Opus), named `drawbar-story-lead-<STORY>`
as above. The brief must carry:

- the story id, full description, and acceptance criteria
- every `Locked` decision and `MUST-CHECK:` verbatim
- `$KB` (absolute), `$PROJECT_DIR`, `$REPO`, `$BASE_BRANCH`, and the branch name — prefer
  Linear's `gitBranchName` from `get_issue`, which guarantees the PR auto-links
- that it must **not** merge and has no Linear authority

It returns the JSON report in its §7: `{story, status, branch, base, parked_reason, spec_source,
reviewed_sha, head_sha, findings, dedup, mutation_pairs, out_of_scope, false_claims, lessons, screenshots, no_visual_change, summary}`. It carries no `pr` — it opens none; §4 below is what opens
the PR and learns its number. **Do not ask it for the diff.** If you find yourself wanting
one, the split is not working.

`status: parked` → skip to *Parking a story*.

## 3. File out-of-scope findings as sub-issues

**Search the parent's existing children before you file anything.** `list_issues` with the story's
parent as `parentId`, then match every `out_of_scope` and every `findings[]` entry against those
children on `dedup_key`: a child whose body carries the same `claim_hash` is the same defect already
filed from an earlier story's review, and so is a child carrying the same `file` and the same `line`
under a claim that restates it. A defect re-found by a later story is not new work — one story
re-found a defect an earlier story had already filed, and it was filed a second time.

- **On a match, `save_comment` on the existing sub-issue and file nothing new.** The comment names
  the story that re-found it, which reviewer reported it, and this story's branch — that naming is
  the point, because an uncommented match leaves the earlier sub-issue looking stale rather than
  re-confirmed. A second sub-issue for one defect splits the discussion across two ids and gets
  triaged as new work.
- **On no match, file it** under the rules below, and put the finding's `dedup_key` in the body.
  That key is what the next run matches against; a body without one is unmatchable forever after,
  and the search above degrades to nothing for every story that follows.

**Print every match and every suppression in the run output**, one line each: the `dedup_key`, the
sub-issue id it resolved to, and whether you commented or filed. The story-lead's own `dedup` array
is printed here too, so a finding the two reviewers both raised and the story-lead collapsed into
one is visible as a collapse rather than as a finding that went missing. **Nothing is dropped
silently** — a suppression nobody can see is indistinguishable from a finding that was never
reported.

**Mandatory, not discretionary.** For each entry in `out_of_scope`, `save_issue` a new
sub-issue under the same parent: title naming the bug not the symptom; description naming the
file and symbol (not a line number — the issue outlives the tree), what is wrong, why it is out
of scope here, and the PR that surfaced it; status
`Unplanned`; label `found-in-review`. Never file it `Todo` — `Unplanned → Todo` is the human
triage gate, and this command has no authority to walk a finding through it unattended.

**File one sub-issue for every surviving `findings[]` entry too**, under the same rules —
status `Unplanned`, label `found-in-review`, a `## Dependencies` section — and record its id
alongside the `out_of_scope` ones. `findings[]` carries the Critical and Important findings
that outlived the story-lead's one fix pass, unfixed **security** findings included, and §4's
`## Problems the reviewers found and did not fix` section is allowed to name a finding by sub-issue id and title, plus one plain sentence on what goes wrong:
with no sub-issue filed here there is no id for §4 to render, so a flagged story's surviving
findings would be unpublishable and would die with the session exactly as an unfiled
`out_of_scope` entry does. Put the finding's `detail` in the sub-issue body — a Linear issue
is not world-readable the way the pull request is, which is the whole reason the split exists.

**The title of every sub-issue filed here carries no `file:line`, no path, and no quoted
source** — those go in the body only, and this rule outranks any wording that reads as
encouraging them, because §4 publishes the title verbatim in a public PR body while forbidding
exactly those three things there. A title like "path traversal in `scripts/lib/stack.ts:165`"
satisfies "name the bug not the symptom" and still announces an unpatched detail to every repo
watcher; name the bug and its component instead.

**Give every filed sub-issue a `## Dependencies` section**, stating `none — filed from review
of <PR>` when it has none. Step 0 halts on a snapshot member that carries no such section, and
a finding filed here becomes exactly that member once a human triages it `Unplanned → Todo`.
Omitting the section here is a halt on some later night, in a different command, with nothing
pointing back to this step.

Not added to the snapshot — they wait for the next run.

> The reviewer agents explicitly "return categorized findings; do not write to Linear," and
> the story-lead has no Linear tools. If you skip this, the finding dies with the session.

## 4. Open the stacked PR

**This step is the only thing in the whole run that opens a pull request.** The story-lead's
own §6 pushes its branch and stops there — it opens none. Were both to open one, they would
submit the identical head+base pair on the run's first story, GitHub would refuse the second
with a 422, and the run would park on story 1 every night.

This step resolves the base by delegating to `stack.ts` — never re-derived in bash — and
opens the PR with an explicit `--base <base>` flag; `--base` is never omitted (Locked A): the
default would silently fall back to the repo's default branch, producing a PR whose diff
carries every earlier story's work too — green, plausible, and near-impossible to spot in
the morning.

**Every story opens through `gh pr create` with `--base` set explicitly, from title and body text
that has already passed the reader review below (the reader gate, a PreToolUse hook, refuses
`gh pr create` and `gh pr edit` of any other text). The run's first story is based on the trunk. Every story
after it is based on a previous story's branch, not the trunk, and ships as a Graphite stack
by default: it runs `gt track` against that real parent, opens the PR with `gh pr create` against that
parent, then runs `gt submit --update-only` so Graphite links the open PR into the stack.**
Shipping a dependent-PR wave through Graphite is the default everywhere in this repository, and
this run's own stack is exactly that wave. `gt submit` without `--update-only` is never run here: for
a branch with no PR yet it would write the PR text from a commit message the reader review never saw,
and the gate refuses it. Both paths still read the PR title and body only through the tool that
consumes them at runtime (the one exception is the title, below), and both still go through the same
PR-number read-back and stack-entry gates.

**The `run-ci` label lives on the top of the stack only (Reid, 2026-09-17).** A stacked PR's CI
workflows filter on the base branch, so every member above the first skips its suites and still
shows green; the label makes the full suite run. The top's tree contains every member below it, so
one labelled run covers the whole stack, and labelling every member multiplies CI minutes for no
extra evidence, worst of all when a change ripples up the stack.

- **Add** `run-ci` to the PR this step opens, once it is open (`gh pr edit <n> --add-label run-ci`).
  Add it again when a change is pushed to the current top and needs verifying.
- **Remove** it when that labelled run is green, or just before the next story's PR is submitted on
  top, whichever comes first (`gh pr edit <n> --remove-label run-ci`). The new top gets it.
- **At most one member carries it at a time, and none once the top's run is green.**
- **Ripple a change up the stack unlabelled.** Push every member without the label and label only
  the top once the ripple reaches it; its run covers every member below.
- **Evidence for any member is the top's labelled green run on a head that contains it.** A green
  unlabelled stacked member means its suites skipped, not that they passed.

`FLAGGED` comes from the story-lead's §7 report `status` field, on the `ok | flagged`
contract: `flagged` becomes the JSON boolean `true`, `ok` becomes `false` — a `parked` story
never reaches this step at all, because §2 routes it straight to *Parking a story*. On a
**flagged** story, the PR body carries an `## Problems the reviewers found and did not fix` section, built before
`gh pr create` runs, never appended after. That section names each surviving finding by
its filed sub-issue id and title, plus one plain sentence on what goes wrong for a person — never the finding body, `file:line`, a finding's
`dedup_key` or any of its `file` / `line` / `claim_hash` fields, or a quoted source excerpt;
the full write-up already lives in the sub-issue §3 filed for it, and republishing it in a
public PR body announces an unpatched detail to every repo watcher before the operator's
morning review. The `dedup_key` is named here beside `file:line` because it is the same
location in structured form: a serializer that drops `detail` and emits the key has published
the location anyway, and a ban worded against one spelling is not a ban on the field.

**A story that changed something a person sees carries its screenshots in the PR body (Reid, 2026-09-26: "all the prs that have visual components mUST have screenshots").**
Build a `## Screenshots` section before `gh pr create` runs, linking each image in the story-lead's
`screenshots.images` as a plain GitHub blob link (the `<path>` of the image) into the product repository, pinned to
the report's `evidence_sha` on the evidence branch and not to `head_sha`, labelled with its `shows` text and
"(click to view)". Open the section with one line saying the images open in GitHub and do not show inline: blob
links into a private repository do not render as images in Graphite. The images live
only on that evidence branch, which never lands in the base and gets no PR; never copy them onto the story branch. When
the report instead carries `no_visual_change`, the body says `No visual change:` and that reason. After the PR
opens, run `pr-screenshot-check <pr> -R <repo>` (from the meta-agent repo, on PATH): exit 1 means a visual change
went out without images, or the PR's own diff carries image files, and the story is reported flagged, never ok.

**Every PR body opens with what the story changes for a person, and ends with a folded evidence block
that carries the review-provenance line.** The text is read by someone who has not seen this run, and the
reader review below fails it otherwise. Build the title and the body from the story-lead's `summary` and
the story's sub-issue, in this order:

- **Title.** What a person gets, in no more than 12 words, with no ticket code, flag name or file name.
  Use only letters, digits, spaces and `. , : ( ) / + -`: the title is typed into the opening command
  as a literal (see the reader review below), and a title with a quote, a dollar sign, a backtick or a
  backslash is rewritten, not escaped.
- **Opening, one or two sentences.** Who is affected, what they can now do or see, and why. A story
  with no visible effect says so ("No one sees a difference; this removes a risk of ..."). No
  mechanism, file, flag or code name here. A new term gets a one-line meaning at its first use. A
  sub-issue id is always followed by its title.
- **Stack sentence, when the PR is not the run's first.** One sentence on what the stack achieves for
  a person and where this PR sits in it. Name the other PRs by title.
- **`## Problems the reviewers found and did not fix` and `## Screenshots`**, when the rules above call for them, each built
  before the reader review runs.
- **The ask, one sentence.** What the reader must do and by when, for example "Review and merge this
  PR in order with the others when you are back; no decision is needed first."
- **Last, one folded evidence block** (`<details>` with a summary line `Evidence`), holding the tests
  run, the gate results and the review-provenance line, which is a line of its own:
  `Review provenance: reviewed at <reviewed_sha> from <spec_source>; N commits since`,
  where `<reviewed_sha>` is what the reviewers read, `<spec_source>` is `cli` or `brief` — the source
  that review actually read the spec from — and `N` is the commit count between the sha and the
  story-lead's `head_sha`, all three taken from that report. The fix pass commits after the reviewers
  read the diff, so every review is stale by construction and `N` is normally non-zero; stating it is
  the whole point, and no second review round closes it. **State `N` even when it is zero** — an
  omitted line reads exactly like a review that was never stale, which is the claim this line exists
  to stop anyone making. **State `<spec_source>` even when it is `cli`** — a review that never reached
  Linear is blind to an AMENDED banner, a superseded section and a struck decision, and on this
  unattended path the PR body is the only place a reader can find that out; printing it only when it
  is `brief` makes its absence the signal, and an absence is what nobody notices at 3am. The line
  moved from the top of the body to this block because the reader standard puts evidence last and
  folded (rules RS1 and RS6); the fence below still refuses a body that lacks it, and finds it
  anywhere in the body.

If the session's own instructions require an attribution footer, it goes into the body file now, before
the reader review. The review stamps every byte, so a footer added later is refused.

**Shape-check both shas before you build the provenance line, and park the story if either refuses.**
`reviewed_sha` and `head_sha` reach you as free text from a subagent that read a branch under
review, and the story-lead's contract copies them through verbatim — nothing between there and here
has looked at them. Each must match `^[0-9a-f]{40}$`, and each must resolve in the repository this PR opens
against: `git -C "$PROJECT_DIR" cat-file -e "<sha>^{commit}"`. `N` is then
`git -C "$PROJECT_DIR" rev-list --count "<reviewed_sha>..<head_sha>"`, anchored the same way and
never derived from whatever branch happens to be checked out. A sha that is malformed, or that does
not resolve here, parks the story with that as the reason — it attests to a tree this repository
does not have, and a foreign 40-hex sha is shape-identical to a real one once it is in the PR body.
Where the two reviewers read different shas, name both, one line each.

**Nothing carries over into the fence below.** No shell state survives across two Bash tool
calls, so every value it consumes is re-derived inside it from one source of truth — a fresh
`ship-config.ts validate`, behind the same two `$CONFIG` guards Preflight runs, because
`$CONFIG` is re-resolved from `$PWD` and a branch under review can plant one. An ambient
exported `REPO` would otherwise win and aim every `gh` call at an unvalidated repository, and
an empty `$BASE` yields `--base ""`, which is Locked A's exact failure mode.

**Every value that came out of the repository under review reaches the fence as a FILE you
write, never as text substituted into the fence.** The branch name, the PR title and the PR
body all originate in text produced from the repository under review, and the inputs document
is the only other thing you fill in. **Write all four with the Write tool before you run the
fence**, at exactly these four paths — `<cwd>` is the absolute path Preflight printed as
`SHIP_CWD:`, never a path you infer; the fence recomputes the same four from its own `$PWD` and
refuses outright if the two differ, rather than reading a file it did not expect. **Rewrite all
four every time**: the fence deletes them on every path it reaches, but a run that dies before
it leaves them on disk, and no gate can tell a stale input from a fresh one.

- `<cwd>/.drawbar/tmp/ship/inputs.json` — the inputs document below, filled in.
- `<cwd>/.drawbar/tmp/ship/branch` — the story-lead report's `branch` field, verbatim,
  one line and nothing else.
- `<cwd>/.drawbar/tmp/ship/title` — the PR title, one line and nothing else, in the shape the
  title rule above gives.
- `<cwd>/.drawbar/tmp/ship/body` — the PR body, verbatim, built as the list above says: the
  plain-language opening first, the folded evidence block last. The evidence block holds the
  line `Review provenance: reviewed at <reviewed_sha> from <spec_source>; N commits since`, with
  both shas already shape-checked and resolved per the prose above. On a flagged story it is
  written out here with its `## Problems the reviewers found and did not fix` section already in it, listing each
  surviving finding as `<SUB-ISSUE-ID> — <sub-issue title>` then one plain sentence on what goes wrong for a person, and nothing else: never the finding
  body, never a `file:line`, never a `dedup_key` or any of its fields, never a quoted source
  excerpt.

### Reader review: run it on the final title and body before anything opens

The reader gate refuses `gh pr create` and `gh pr edit` unless the exact text `title`, a blank line,
then `body` has a passing stamp from `reader-review` (rules RS1 to RS12 of the `reader-standard`
skill, kind `pr`). Once the four files are written, run
`bash "${CLAUDE_PLUGIN_ROOT}/scripts/pr-reader-review.sh"` with the Bash tool's `timeout` set to 600000
(the review is a model run). The script reads only `title` and `body` under `<cwd>/.drawbar/tmp/ship/`,
checks the title's shape, joins the two into `pr-text` there, runs `reader-review` on it and prints
`READER_PASS` with a `PR_TITLE_LITERAL:` line, or `READER_FAIL` with the findings.

**Project glossary (rule RS8).** A story that names a new product concept can only pass when the
reviewer is given the project's glossary. If the project keeps one, set `DRAWBAR_READER_GLOSSARY` to
its absolute path in the shell that runs this command, next to `DRAWBAR_SHIP_CONFIG`; the script
passes it to `reader-review` as `--glossary`. An optional first argument to the script does the same
and wins. With neither set, the review runs without a glossary. A glossary path that is set but is
not a readable file is a `READER_FAIL`, never a silent skip.

**One fix-and-retry round, then park.** On `READER_FAIL`, read the findings it printed, rewrite
`title` and `body` with the Write tool to fix each finding by its rule (the most common are the
opening naming a mechanism, a bare ticket or PR number, and evidence above the end of the body), and
run the script a second time. A second `READER_FAIL`, or a `reader-review` that cannot run, parks the
story: go to *Parking a story* as Outcome A, with `parked_reason` naming the rule numbers that
failed and never the quoted text. **There is no bypass.** Never put `READER_GATE=off` in a command
here, never `--no-verify`, and never open the PR from text the script did not pass.

**The title is the one value the opening fence has typed into it.** The reader gate has to read the
exact title before the command runs, and it cannot read a value that a shell builds at run time, so
the opening fence's `gh pr create` and `gh pr edit` carry `--title '<the PR_TITLE_LITERAL line>'` as a
literal, in single quotes. Copy it from the review script's `PR_TITLE_LITERAL:` output and from nowhere
else. The script's title shape gate is what makes that safe: a title that passes it holds nothing a shell
treats as special inside single quotes. The body is not typed anywhere: both commands pass
`--body-file .drawbar/tmp/ship/body`, a relative path the gate resolves from the same working
directory the fence runs in. After a pass, do not touch `title` or `body` again; one changed byte
voids the stamp and the gate refuses the opening command.

**The opening fence authors none of those four files and substitutes only the title literal into itself.** Every
other value it consumes it reads back out of a file it did not write, with `jq -r`, `cat` or
`--body-file`, so no text from the repository under review is parsed by a shell, except a title that the
review script's shape gate has already passed. That is the whole guarantee: the one slot there is has
a gate before it and a stamp on the exact text.

**The inputs document is a file you write, never a string the fence assembles.** `branch` is
not a key in it: a `"` in a value placed between two `"` inside a hand-assembled JSON document
does not produce invalid JSON that `jq -e .` would refuse — it appends keys, and `jq` resolves
duplicate keys last-wins, so it silently overrides any key declared above it (`arg` names the
state file, `story` picks the base). Both shape gates then pass, because they see only the
laundered values. A key whitelist is not a defence: the injected document has exactly the same
key set. Only values the repository under review cannot author live in here at all.

```json
{
  "arg":     "<the id THIS RUN was invoked with — it names the state file>",
  "story":   "<TEAM>-####",
  "teams":   <the list_teams result for this session, as a JSON array>,
  "flagged": <the report `status`: flagged -> true, ok -> false; a JSON boolean, never a string>
}
```

**The four quoted heredocs this step used to carry are retired, and must never come back.**
They passed the branch, the title, the body and the inputs document through the shell parser.
Quoting neutralised `"`, `$(...)` and backticks — but not a substituted line equal to the
terminator itself, which closed the heredoc and left every line after it parsed as shell:
arbitrary command execution under the operator's authenticated `gh`, with the written file left
looking entirely correct, and the terminators were fixed literals published in this public
repository, so the value an attacker needed was never secret. The interim mitigation was an
instruction above the fence to check each value for such a line and halt; it is deleted here
because it is now inert — there is no terminator left to collide with, and an instruction of
that kind only ever proved it had been written down, never that it was obeyed. Re-adding a
heredoc that carries substituted text reopens the vector in full.

```bash
: "${CLAUDE_PLUGIN_ROOT:?CLAUDE_PLUGIN_ROOT must be set}"

# NOTHING in this fence is substituted except the stamped title literal in Check 3 (two places; see
# there), and it authors none of the four files it reads. The
# four values that come out of the repository under review — the inputs document, the branch
# name, the PR title, the PR body — were written by the agent with the Write tool before this
# block ran, and this block only ever reads them back with `jq -r`, `cat` and `--body-file`, so
# untrusted text is never parsed by a shell at all. The four QUOTED heredocs that used to carry
# them are gone for good: a substituted line equal to a heredoc terminator closes it early and
# the rest is parsed as shell, and those terminators are fixed literals published in this public
# repository. Do not reintroduce a heredoc, a here-string, or any other fill-in slot here.
# The path is DETERMINISTIC rather than `mktemp -d`, because the agent has to know where to
# write before this block runs; Preflight prints it, so it is never guessed. That gives up
# everything `mktemp -d` provided for free, and each half is bought back explicitly below.
# Unguessability is replaced by the directory gate: this path is entirely predictable, so a
# branch under review can commit `.drawbar/`, `.drawbar/tmp/` or `ship` itself as a DIRECTORY
# SYMLINK (git stores mode 120000 and it survives checkout), and `-L` on the four LEAF paths
# cannot see a symlinked component above them — the agent's writes and this block's cleanup
# would both follow it and truncate four arbitrary files under the operator's
# identity. The gate therefore refuses unless $IN_DIR resolves to exactly itself.
# Freshness is replaced only PARTLY, and the limit is stated rather than papered over. The EXIT
# trap truncates all four to zero bytes however this block ends, so a run that REACHES it leaves
# nothing reusable behind: the file gate below refuses a zero-byte file. It truncates rather than
# deletes, and it skips a leaf that is a symlink: `: >` follows a symlinked leaf and would
# truncate its target, where `rm -f` only ever removed the link;
# but a run that dies before it — session killed, agent errored, story parked in an earlier
# section — leaves all four on disk, and the file gate cannot tell a stale file from a fresh one.
# Rewrite ALL FOUR immediately before running this block. That is the one thing here no gate can
# check for you, and it is why the gate refuses an EMPTY file too: a zero-byte `body` would
# otherwise open a PR with no review provenance and no `## Problems the reviewers found and did not fix` section at all.
# What the gate CAN tell is authorship: a branch under review can also just COMMIT four ordinary
# regular files at these names, and they would satisfy every other check on the very first run,
# so a tracked input is refused exactly as a tracked `$CONFIG` is.
IN_DIR="$PWD/.drawbar/tmp/ship"

# --- inputs directory gate ----------------------------------------------------------------
# BEFORE the trap is armed: the trap's `: >` follows a symlinked path component exactly as the
# agent's writes do, so a redirected $IN_DIR has to be refused while there is still nothing armed
# to truncate through it. Both sides are symlink-resolved, so an operator whose checkout is reached
# through a symlink is not refused, while a symlink at any component under it is.
PWD_REAL=$(readlink -f "$PWD") || { echo "FATAL: cannot resolve the working directory to a real path — refusing."; exit 1; }
IN_REAL=$(readlink -f "$IN_DIR") || { echo "FATAL: cannot resolve $IN_DIR to a real path — write all four inputs with the Write tool first; refusing."; exit 1; }
[ "$IN_REAL" = "$PWD_REAL/.drawbar/tmp/ship" ] || { echo "FATAL: $IN_DIR does not resolve to itself — a symlinked path component would aim these reads, and the cleanup below, at another directory; refusing."; exit 1; }
[ -d "$IN_REAL" ] || { echo "FATAL: $IN_DIR is not a directory — write all four inputs with the Write tool first; refusing."; exit 1; }
# --- end inputs directory gate --------------------------------------------------------------

INPUTS="${IN_DIR}/inputs.json"
BRANCH_FILE="${IN_DIR}/branch"
PR_TITLE_FILE="${IN_DIR}/title"
PR_BODY_FILE="${IN_DIR}/body"
trap 'for f in "$INPUTS" "$BRANCH_FILE" "$PR_TITLE_FILE" "$PR_BODY_FILE"; do [ -f "$f" ] && [ ! -L "$f" ] && : > "$f"; done' EXIT

# --- inputs file gate -------------------------------------------------------------------------
for f in "$INPUTS" "$BRANCH_FILE" "$PR_TITLE_FILE" "$PR_BODY_FILE"; do
  [ -f "$f" ] && [ -s "$f" ] && [ ! -L "$f" ] || { echo "FATAL: $f is missing, empty, is not a regular file, or is a symlink — write all four inputs with the Write tool immediately before running this block; refusing."; exit 1; }
  git -C "$IN_REAL" ls-files --error-unmatch "$f" >/dev/null 2>&1 \
    && { echo "FATAL: $f is tracked by git — a committed input is never trusted, whatever it contains. Untrack it (git rm --cached) and keep .drawbar/tmp/ out of version control."; exit 1; } \
    || true
done
# --- end inputs file gate ---------------------------------------------------------------------

# The body must carry its `Review provenance:` evidence line (it sits in the folded block at the end,
# not at the top). A zero-provenance body is refused here, before any PR is opened.
grep -q '^Review provenance: reviewed at ' "$PR_BODY_FILE" \
  || { echo "FATAL: the body has no 'Review provenance: reviewed at ...' line — refusing; write the body again and rerun the reader review."; exit 1; }

# --- read the written inputs ------------------------------------------------------------
jq -e . "$INPUTS" >/dev/null 2>&1 || { echo "FATAL: the inputs document is not valid JSON — refusing."; exit 1; }
ARG=$(jq -r '.arg // empty' "$INPUTS")
STORY=$(jq -r '.story // empty' "$INPUTS")
# Read from its OWN file, never out of the inputs document: `branch` derives from the repository
# under review, and a `"` in a value placed between two `"` in that document would append keys
# rather than break the parse — jq takes the LAST of a duplicate key, so an injected
# `"arg"`/`"story"` silently wins and aims $STATE, assert-chain and resolve-base at a different
# run. Nothing about this value's text can reach a JSON key, and its emptiness is refused by the
# ref-name shape gate below.
BRANCH=$(cat "$BRANCH_FILE")
# `flagged` and `teams` are TYPE-checked at the source, not merely non-empty: `flagged` reaches
# `jq --argjson` below, where the string "true" would produce the string "true" in the stack
# entry and `isValidStackEntry` demands a strict boolean.
FLAGGED=$(jq -r 'if (.flagged|type)=="boolean" then (.flagged|tostring) else empty end' "$INPUTS")
LINEAR_FACTS_JSON=$(jq -c 'if (.teams|type)=="array" then {teams:.teams} else empty end' "$INPUTS")
for v in ARG STORY FLAGGED LINEAR_FACTS_JSON; do
  eval "val=\${$v}"  # eval, not bash-only indirect expansion: the Bash tool may run zsh; v is one of the literal names in this loop
  [ -n "$val" ] && [ "$val" != "null" ] || { echo "FATAL: $v is empty, null, or the wrong JSON type in the inputs document — refusing."; exit 1; }
done
# --- end read the written inputs ------------------------------------------------------------

# $ARG is interpolated into the state-file path, so it must be a single safe path segment —
# the same shape run-state.ts's `isSafePathSegment` enforces on the value it round-trips.
case "$ARG" in ''|*/*|*'\'*|*..*) echo "FATAL: ARG is not a safe path segment — refusing."; exit 1;; esac

# --- branch ref-name shape gate ------------------------------------------------------------
# $BRANCH comes from an agent report and reaches `--head` and the stack entry. Gated HERE, at
# the top, before it can reach either. Mirrors ship-config.ts's REF_NAME_SHAPE plus its `.lock`
# refusal — i.e. exactly what run-state.ts's `isValidStackEntry` re-applies to the entry
# written below, so a branch that would brick the state file is refused before a PR is ever
# opened for it. `[[ =~ ]]` and not a `grep` pipeline: grep matches LINE by line, so a BRANCH
# carrying an embedded newline would satisfy it twice over while `isValidRefName` refuses that
# same value. `LC_ALL=C` inside the subshell keeps `A-Za-z0-9` byte ranges rather than locale
# collation ranges. (The `/` is written FIRST inside the bracket expression on purpose: this
# file is scanned for concrete GitHub org-and-repo slugs, and a slash between two word
# characters reads as one.)
( LC_ALL=C; [[ "$BRANCH" =~ ^[A-Za-z0-9][/A-Za-z0-9._-]*$ ]] ) || { echo "FATAL: BRANCH is not a valid git ref name — refusing."; exit 1; }
case "$BRANCH" in *..*|*"@{"*|*.lock) echo "FATAL: BRANCH is not a valid git ref name — refusing."; exit 1;; esac
# --- end branch ref-name shape gate ---------------------------------------------------------

# $CONFIG is re-resolved from $PWD here, so BOTH of Preflight's guards run again, verbatim.
# Dropping them lets a branch under review plant `.drawbar/ship.config.json` and feed its own
# `projectDir` into `--project-dir` and `git -C`; an equality guard does not help, because both
# sides then agree — on the attacker's directory. (The tracked-config refusal keeps Preflight's
# `&& { ... } || true` shape deliberately: it is the same guard, not a reworded copy of it, and
# it is asked about the symlink-resolved path for the reason Preflight's copy spells out.)
CONFIG="${DRAWBAR_SHIP_CONFIG:-$PWD/.drawbar/ship.config.json}"
[ -f "$CONFIG" ] || { echo "FATAL: no config at $CONFIG — copy .drawbar/ship.config.example.json, fill in real values, and either place the copy there or set DRAWBAR_SHIP_CONFIG to point at it."; exit 1; }
CONFIG_REAL=$(readlink -f "$CONFIG") || { echo "FATAL: cannot resolve $CONFIG to a real path — refusing."; exit 1; }
git -C "$(dirname "$CONFIG_REAL")" ls-files --error-unmatch "$CONFIG_REAL" >/dev/null 2>&1 \
  && { echo "FATAL: $CONFIG is tracked by git — a committed ship config is never trusted. Untrack it (git rm --cached) and keep it out of version control."; exit 1; } \
  || true

# MUST-CHECK r3-must-not-source-project-dir-from-pasted-run-state: the trust root is this FRESH
# validate, run in this block. Never `jq '.resolved_config' "$STATE"` and never anything else
# read out of `runs/` — the state file is agent-writable, and a `--project-dir` taken from it
# turns stack.ts's equality guard into a tautology about the attacker's own directory.
RESOLVED=$(echo "$LINEAR_FACTS_JSON" | bun run "${CLAUDE_PLUGIN_ROOT}/scripts/lib/ship-config.ts" validate --config "$CONFIG") \
  || { echo "FATAL: ship-config validation refused — see stderr above for the specific reason."; exit 1; }

# --- derive from the resolved config (§4) --------------------------------------------------
ENV_DIR=$(echo "$RESOLVED" | jq -r '.envDir // empty')
PROJECT_DIR=$(echo "$RESOLVED" | jq -r '.projectDir // empty')
REPO=$(echo "$RESOLVED" | jq -r '.repo // empty')
BASE_BRANCH=$(echo "$RESOLVED" | jq -r '.baseBranch // empty')
for v in ENV_DIR PROJECT_DIR REPO BASE_BRANCH; do
  eval "val=\${$v}"  # eval, not bash-only indirect expansion: the Bash tool may run zsh; v is one of the literal names in this loop
  [ -n "$val" ] && [ "$val" != "null" ] || { echo "FATAL: $v is empty or null after validation — refusing."; exit 1; }
done
# --- end derive from the resolved config (§4) ----------------------------------------------
STATE="$ENV_DIR/.drawbar/runs/$ARG.json"

# Check 1 of 3 — chain integrity. `--project-dir` is the operator-authored trust root, taken
# from the fresh validate above, never from the state file's own `resolved_config` copy.
# `assert-chain` judges stack[0] against `refs/remotes/origin/$BASE_BRANCH` and never fetches, so fetch it
# here. A failed fetch (offline, auth) REFUSES: judging the chain on a stale trunk ref would pass a
# story whose work already landed on the trunk. Local `$BASE_BRANCH` is deliberately not consulted.
git -C "$PROJECT_DIR" fetch --quiet origin "+refs/heads/${BASE_BRANCH}:refs/remotes/origin/${BASE_BRANCH}" \
  || { echo "NO_PR: could not fetch origin/$BASE_BRANCH — refusing rather than judge the chain on a stale trunk; park the story."; exit 1; }
CHAIN_JSON=$(bun run "${CLAUDE_PLUGIN_ROOT}/scripts/lib/stack.ts" assert-chain --state "$STATE" --project-dir "$PROJECT_DIR")
CHAIN_OK=$(printf '%s' "${CHAIN_JSON:-null}" | jq -r 'if (type=="object" and .ok==true) then "true" else "false" end' 2>/dev/null)
# Echo the verdict's `.reason` and NOTHING else. `.detail` carries absolute paths and the real
# repo slug, this repo is public, and the Hard rules require refusal text be paraphrased rather
# than pasted into `parked_reason`, the §5 comment, or a KB entry.
[ "$CHAIN_OK" = "true" ] || { CHAIN_REASON=$(printf '%s' "${CHAIN_JSON:-null}" | jq -r '.reason // "unreadable-verdict"' 2>/dev/null); echo "NO_PR: assert-chain refused ($CHAIN_REASON) — park the story; paraphrase, never paste, the detail on stderr."; exit 1; }

# Check 2 of 3 — the base. Locked A: `resolve-base` is the only producer of this value.
BASE_JSON=$(bun run "${CLAUDE_PLUGIN_ROOT}/scripts/lib/stack.ts" resolve-base --state "$STATE" --story "$STORY" --project-dir "$PROJECT_DIR")
BASE=$(printf '%s' "${BASE_JSON:-null}" | jq -r 'if (type=="object" and .ok==true) then .base else empty end' 2>/dev/null)
[ -n "$BASE" ] && [ "$BASE" != "null" ] || { BASE_REASON=$(printf '%s' "${BASE_JSON:-null}" | jq -r '.reason // "unreadable-verdict"' 2>/dev/null); echo "NO_PR: resolve-base refused ($BASE_REASON) — park the story; paraphrase, never paste, the detail on stderr."; exit 1; }

# Check 3 of 3 — open it. Every story opens through `gh pr create` from the text the reader review
# stamped. The reader gate (a PreToolUse hook) reads the exact title and body BEFORE this block runs,
# so `--title` is the literal the review script printed as `PR_TITLE_LITERAL:` (its shape was gated
# by the review script) and `--body-file` is a relative path to the file the gate hashed. Neither is built at run
# time, because the gate cannot see a value that is. `gh` is the command word of each line below, not
# the inside of a `$(...)`, so the gate sees every call. Replace `<PR_TITLE_LITERAL>` in the two
# places it appears with that exact printed title, in the single quotes shown, and change nothing else.
# A story whose base is the trunk (`$BASE` equals `$BASE_BRANCH`) is the first member of the run. A
# story whose base is a PREVIOUS story's branch is a stacked member, and the default for shipping a
# dependent-PR stack is Graphite: `gt track` records the real parent so the stack tool knows the
# chain, `gh pr create` opens the PR against that parent, and `gt submit --update-only` links the open
# PR into the stack. `gt submit` never runs without `--update-only`: for a branch with no PR it would
# write the PR text from a commit message nobody reviewed, and the gate refuses it.
if [ "$BASE" != "$BASE_BRANCH" ]; then
# `gt` operates on the repo at its own cwd, not on a `-C`/`--repo` flag, so its calls run in a
# subshell `cd`'d into `$PROJECT_DIR` — the same validated trust root every other call in this
# fence uses, never `$PWD` on its own. On this stacked path `$BASE` is a previous story's branch;
# `assert-chain` above already confirmed that branch exists and is an ancestor link in the chain,
# so `gt track` is only ever told a parent this fence has already verified. (For stack[0] it
# checks the remote-tracking trunk, not local `$BASE_BRANCH`; this branch is never taken for it.)
# Tracking happens BEFORE the PR exists, so a refusal here is still Outcome A: nothing is open.
git -C "$PROJECT_DIR" checkout "$BRANCH" >/dev/null 2>&1 \
  || { echo "NO_PR: could not check out $BRANCH to track it with Graphite — park the story; paraphrase, never paste, the detail on stderr."; exit 1; }
( cd "$PROJECT_DIR" && gt track --parent "$BASE" ) \
  || { echo "NO_PR: gt track refused — park the story; paraphrase, never paste, the detail on stderr."; exit 1; }
fi
gh pr create --repo "$REPO" --base "$BASE" --head "$BRANCH" --title '<PR_TITLE_LITERAL>' --body-file .drawbar/tmp/ship/body >/dev/null \
  || { echo "NO_PR: gh pr create failed — park the story; paraphrase, never paste, the detail on stderr."; exit 1; }
if [ "$BASE" != "$BASE_BRANCH" ]; then
# `gt submit --update-only` (checked against `gt submit --help` on the real CLI, version 1.8.6) only
# pushes branches and updates PRs that already exist, and takes no `--title` or `--body-file`. The PR
# is open from here on, so every refusal below is PR_UNRECORDED (Outcome C), never NO_PR.
( cd "$PROJECT_DIR" && gt submit --update-only ) \
  || { echo "PR_UNRECORDED: gt submit --update-only failed after gh pr create opened the PR — the PR is open; park the story with that reason (Outcome C) and repair the run state by hand."; exit 1; }
# Graphite can write its own description into the PR AFTER `gt submit` returns (observed twice: it
# overwrote the body this fence had just set), so the check is a loop, not one read. `gh pr edit`
# returning success is not proof its write landed with this exact content, and a later Graphite write
# can undo it. So the edit AND the read-back repeat as one unit, up to four attempts, waiting 2, 4
# then 8 seconds between them (14 seconds in all: long enough for an asynchronous Graphite sync to
# finish, short enough not to stall an unattended run). The edit passes the same stamped title and
# body file, so the reader gate allows it. An attempt succeeds only when the body read back EQUALS the
# body file (so it holds every `Review provenance:` line the file holds, wherever they sit) and the
# title read back equals the title file, AND they still do after a 5 second settle and a second read: a
# match straight after the edit proves nothing if Graphite's write lands a moment later, and running
# on with Graphite's description is worse than parking. 5 seconds is a few times the latency of one
# `gh` call, enough to catch a sync that trails the edit, and it is spent only after a match. A
# mismatch on either read fails the attempt and the loop re-applies. Worst case is about 34 seconds of
# waiting (4 settles of 5 plus 2, 4 and 8 of backoff), plus the `gh` calls. Only after the last attempt
# does the fence refuse. `$(...)` strips trailing newlines from both sides of each comparison, so a
# final newline that GitHub adds or drops is not a mismatch.
PR_BODY_WANT=$(cat "$PR_BODY_FILE")
PR_TITLE_WANT=$(cat "$PR_TITLE_FILE")
PR_BODY_ATTEMPTS=4
PR_BODY_SETTLE=5
PR_BODY_TRY=1
PR_BODY_WAIT=2
PR_BODY_OK=false
while [ "$PR_BODY_TRY" -le "$PR_BODY_ATTEMPTS" ]; do
gh pr edit "$BRANCH" --repo "$REPO" --title '<PR_TITLE_LITERAL>' --body-file .drawbar/tmp/ship/body \
  && PR_BODY_CHECK=$(gh pr view "$BRANCH" --repo "$REPO" --json title,body -q '.title + "\n" + .body') \
  && [ "$PR_BODY_CHECK" = "$PR_TITLE_WANT"$'\n'"$PR_BODY_WANT" ] \
  && sleep "$PR_BODY_SETTLE" \
  && PR_BODY_SETTLED_CHECK=$(gh pr view "$BRANCH" --repo "$REPO" --json title,body -q '.title + "\n" + .body') \
  && [ "$PR_BODY_SETTLED_CHECK" = "$PR_TITLE_WANT"$'\n'"$PR_BODY_WANT" ] \
  && PR_BODY_OK=true
[ "$PR_BODY_OK" = "true" ] && break
if [ "$PR_BODY_TRY" -lt "$PR_BODY_ATTEMPTS" ]; then sleep "$PR_BODY_WAIT"; PR_BODY_WAIT=$((PR_BODY_WAIT * 2)); fi
PR_BODY_TRY=$((PR_BODY_TRY + 1))
done
[ "$PR_BODY_OK" = "true" ] \
  || { echo "PR_UNRECORDED: the PR is open but its title and body could not be confirmed to equal the stamped text after $PR_BODY_ATTEMPTS attempts — the PR is open; park the story with that reason (Outcome C) and repair the run state by hand."; exit 1; }
fi
# `gh pr create` printed its URL to /dev/null above so the gate sees a plain `gh` command line; the
# URL is read back with `gh pr view`, the same way for both paths. This is the PR-number read-back
# gate's input either way.
PR_URL=$(gh pr view "$BRANCH" --repo "$REPO" --json url -q .url) \
  || { echo "PR_UNRECORDED: gh pr create opened the PR but it could not be read back — the PR is open; park the story with that reason (Outcome C) and repair the run state by hand."; exit 1; }

# --- pr number shape gate --------------------------------------------------------------------
# Never `basename "$PR_URL"`: unvalidated, and `isValidStackEntry` requires a positive INTEGER.
PR=$(gh pr view "$PR_URL" --repo "$REPO" --json number -q .number) || { echo "PR_UNRECORDED: the PR opened above left no readable PR number — the PR is open; park the story with that reason (Outcome C) and repair the run state by hand."; exit 1; }
case "$PR" in ''|*[!0-9]*) echo "PR_UNRECORDED: PR number is not digits-only — the PR is open; park the story with that reason (Outcome C) and repair the run state by hand."; exit 1;; esac
[ "$PR" -gt 0 ] || { echo "PR_UNRECORDED: PR number is not a positive integer — the PR is open; park the story with that reason (Outcome C) and repair the run state by hand."; exit 1; }
# --- end pr number shape gate -----------------------------------------------------------------

# --- stack entry -------------------------------------------------------------------------------
# run-state.ts's `isValidStackEntry` requires `pr` to be a positive integer and `flagged` a
# strict boolean. Bash produces strings, and a string in either field makes `parseRunState`
# reject the WHOLE file on the next read — stack.ts then writes its usage error to stderr with
# EMPTY stdout, so the operator sees a bare `refused ()` and the state file is permanently
# unreadable by its own tooling. Hence `--argjson` for those two, never `--arg`.
case "$FLAGGED" in true|false) ;; *) echo "PR_UNRECORDED: FLAGGED must be the JSON literal true or false — the PR is open; park the story with that reason (Outcome C) and repair the run state by hand."; exit 1;; esac
ENTRY=$(jq -nc --arg story "$STORY" --arg branch "$BRANCH" --argjson pr "$PR" --arg base "$BASE" --argjson flagged "$FLAGGED" '{story:$story,branch:$branch,pr:$pr,base:$base,flagged:$flagged}') || { echo "PR_UNRECORDED: could not build the stack entry — the PR is open; park the story with that reason (Outcome C) and repair the run state by hand."; exit 1; }
# --- end stack entry ----------------------------------------------------------------------------

NEXT_STATE=$(jq -c --argjson entry "$ENTRY" '.stack += [$entry]' "$STATE") || { echo "PR_UNRECORDED: could not append the stack entry to the run state — the PR is open; park the story with that reason (Outcome C) and repair the run state by hand."; exit 1; }
printf '%s\n' "$NEXT_STATE" > "$STATE.tmp" && mv "$STATE.tmp" "$STATE" || { echo "PR_UNRECORDED: could not write the run state — the PR is open; park the story with that reason (Outcome C) and repair the run state by hand."; exit 1; }

# Round-trip what was just written through `parseRunState` — `assert-chain` parses the state
# with it and re-verifies the chain including the entry appended above. A wrong JSON type is
# caught HERE, in the step that wrote it, instead of bricking every later read.
git -C "$PROJECT_DIR" fetch --quiet origin "+refs/heads/${BASE_BRANCH}:refs/remotes/origin/${BASE_BRANCH}" \
  || { echo "PR_UNRECORDED: could not fetch origin/$BASE_BRANCH for the round-trip check — the PR is open; park the story with that reason (Outcome C) and repair the run state by hand."; exit 1; }
VERIFY_JSON=$(bun run "${CLAUDE_PLUGIN_ROOT}/scripts/lib/stack.ts" assert-chain --state "$STATE" --project-dir "$PROJECT_DIR")
VERIFY_OK=$(printf '%s' "${VERIFY_JSON:-null}" | jq -r 'if (type=="object" and .ok==true) then "true" else "false" end' 2>/dev/null)
[ "$VERIFY_OK" = "true" ] || { VERIFY_REASON=$(printf '%s' "${VERIFY_JSON:-null}" | jq -r '.reason // "unreadable-verdict"' 2>/dev/null); echo "PR_UNRECORDED: the recorded stack entry did not round-trip ($VERIFY_REASON) — the PR is open; park the story with that reason (Outcome C) and repair the run state by hand."; exit 1; }

echo "PR_OPENED: $PR_URL (base $BASE)"
```

**These three outcomes differ in kind, not merely in degree — the header below names which one
you're in; never file this under one shared "satisfied if any of the following" list.** Each
one has its own prefix in the fence's output, and every refusal carries exactly one of them:
`NO_PR:` is Outcome A, `PR_UNRECORDED:` is Outcome C, `PR_OPENED:` is Outcome B.

**Outcome A — no PR could be opened (halt, distinct from flagged).** A refusal at any of the
three required checks — assert-chain refusing, resolve-base refusing, or the PR-opening call
itself failing (`gh pr create`, or `gt track` for a stacked story based on a previous story's
branch, which runs before the PR exists) — means the chain has no anchor to stack the
next story on. A second `READER_FAIL` from the reader review, or a `reader-review` that cannot run,
is also Outcome A: no PR was opened and none may be opened from unreviewed text. This is never the
flagged case: go to *Parking a story*, with `parked_reason` naming which call refused, or which
reader-standard rule numbers failed (never the quoted text).

**Outcome B — the PR opened.** Record `{story, branch, pr, base, flagged}` in the run state's
`stack` array — `pr` as a JSON number (a positive integer, never the string form) and
`flagged` as a JSON boolean — which is what the fence's `jq --argjson` builds and what its
closing `assert-chain` re-read proves round-trips, then continue to §5.

**Outcome C — the PR opened but the run state does not record it (halt).** Every refusal after
the PR-opening call returns (including `gt submit --update-only` failing, or the title and body not
reading back equal to the stamped text) — an unreadable or non-integer PR number, a `FLAGGED` that is not a
JSON literal, an entry that cannot be built, appended, or written, or a round-trip that fails — is
prefixed `PR_UNRECORDED:` and leaves a real pull request open with nothing in the `stack` array
pointing at it. It is not Outcome A: no `NO_PR:` line is printed, because a PR exists. Go to
*Parking a story*, and make `parked_reason` say that the PR is open and unrecorded, with its
URL. **Never re-run this step for that story** — the identical head+base pair is exactly the
422 collision this section's opening paragraph warns about — and never hand-edit the `stack`
array during the run: the repair belongs to the operator's morning review.

## 5. Post the summary comment, leave In Progress

Post a `save_comment` on the story: what shipped, the PR link, the stack position (this
story's place in the run's stack, e.g. "position 3 of the run, based on `<BASE>`"), the
sub-issues filed in §3, and the story-lead's `mutation_pairs`.

**Carry the report's `false_claims` into that comment too, under their own heading**, or say plainly that there were none. Each one is a place the brief asserted something the code contradicts — a defect in drawbar's own research rather than in the diff, and the only signal that ever corrects it. It reaches nobody from inside the report alone: unlike `findings` and `out_of_scope`, nothing files it as a sub-issue, so this comment is where it becomes visible.

**Lead with the correction, and never quote a false claim as a bare statement.** Write each as `what is actually true (file and symbol) — an earlier brief wrongly asserted: "<claim>"`, correction first and the claim clearly subordinate to it. `/drawbar-work` instructs a lead to read this story's comments, so anything posted here is re-read by a later session — a bare quote of a false claim is indistinguishable from a statement of fact by the time it is recalled, which is exactly the failure this whole story exists to stop. The same rule the report contract states: a claim is a signal about our research, not a fact about the code, and it never earns the phrasing of one.

**Leave the story `In Progress`. No status transition of any kind** — never `Done`, `Ready
for QA`, `Ready for Rollout`, `Rolled Out`, or any completed-type status. The operator's own
review and merge is the only thing that ever moves it past `In Progress`; this step never
does.

## 6. Capture and sync knowledge

Inline KB writes made mid-run by the story-lead (`drawbar-kb add`; the implementer writes none in a ship run, it returns its lessons in its report) are **not**
waited for or batched here — they are already on disk by the time this step runs. This step
commits whatever is on disk (inline writes included) plus the report's own `lessons[]`,
tolerantly retries against a concurrent push, and halts loud on genuine exhaustion rather than
continuing silently (F8: the old loop's `break` fired only on success, so total failure once
printed nothing and execution continued anyway).

```bash
: "${CLAUDE_PLUGIN_ROOT:?CLAUDE_PLUGIN_ROOT must be set}"

# --- the trust root, re-derived here (separate Bash invocation from Preflight's — no shell
# --- state survives across tool calls, so $CONFIG must be re-declared, not remembered) -------
#
# $CONFIG is re-resolved from $PWD here, so BOTH of Preflight's guards run again, verbatim —
# MUST-CHECK cross-invocation-guard-applies-per-variable-not-per-fence: the re-declare-AND-assert
# discipline applies to every variable a later fence re-derives, and $CONFIG's assertion IS the
# tracked-config refusal. §6 runs AFTER §4/§5's branch work, so "Preflight already checked" does
# not cover a `.drawbar/ship.config.json` that appears mid-run, and this fence's $PWD need not be
# Preflight's. Dropping the guards lets a branch under review plant a config and feed its own
# `envDir` into `--env-dir` and `git -C`; an equality guard does not help, because both sides then
# agree — on the attacker's directory. (The tracked-config refusal keeps Preflight's
# `&& { ... } || true` shape deliberately: it is the same guard, not a reworded copy of it, and it
# is asked about the symlink-resolved path for the reason Preflight's copy spells out.)
#
# Cross-reference: this fallback duplicates ship-config.ts's `resolveConfigPath` and Preflight's
# own copy of it — keep all three in sync if the default location or the env-var name changes.
# If DRAWBAR_SHIP_CONFIG is used at all it must be EXPORTED, not merely set in this fence:
# kb-sync.ts re-derives the same default from the environment IT inherits and refuses a
# `--config-path` that disagrees.
CONFIG="${DRAWBAR_SHIP_CONFIG:-$PWD/.drawbar/ship.config.json}"
[ -f "$CONFIG" ] || { echo "FATAL: no config at $CONFIG — copy .drawbar/ship.config.example.json, fill in real values, and either place the copy there or set DRAWBAR_SHIP_CONFIG to point at it."; exit 1; }
CONFIG_REAL=$(readlink -f "$CONFIG") || { echo "FATAL: cannot resolve $CONFIG to a real path — refusing."; exit 1; }
git -C "$(dirname "$CONFIG_REAL")" ls-files --error-unmatch "$CONFIG_REAL" >/dev/null 2>&1 \
  && { echo "FATAL: $CONFIG is tracked by git — a committed ship config is never trusted. Untrack it (git rm --cached) and keep it out of version control."; exit 1; } \
  || true

RESOLVED="<Preflight's resolved_config JSON>"     # re-declared for the same reason
ENV_DIR=$(echo "$RESOLVED" | jq -r '.envDir // empty')
[ -n "$ENV_DIR" ] && [ "$ENV_DIR" != "null" ] || { echo "FATAL: ENV_DIR is empty or null after validation — refusing."; exit 1; }
# The non-emptiness check above is a typo guard, NOT a security boundary, and this fence no
# longer pretends otherwise. `$RESOLVED` is a prose placeholder THIS MODEL fills in from its own
# context, so `$ENV_DIR` is agent-held mutable state, and it reaches `git -C` inside kb-sync.ts —
# an arbitrary-code-execution sink (git reads the named directory's own repository config, which
# supplies `core.sshCommand` on a pull and a `reference-transaction` hook on a successful push). What
# actually contains that is `--config-path` below: kb-sync.ts parses $CONFIG_REAL with
# ship-config.ts's `parseShipConfig` and REFUSES unless the config's `envDir` equals the
# `--env-dir` it was handed. That equality is only worth anything because the module also pins
# WHICH file may vouch — it must be the one this environment's own $DRAWBAR_SHIP_CONFIG/$PWD
# resolve to, and it must not be tracked by git — so naming a planted config as its own trust root
# no longer works. The guards above are this fence's half of that: they refuse a tracked config
# before it is ever passed, and they are the reason a `--config-path` reaching the module has
# already been checked twice.
KB="$ENV_DIR/.drawbar/memory"
STORY="<TEAM>-####"      # the story this iteration shipped

# The report's `lessons` array, as JSON — the same shape `drawbar-kb add` accepts per entry,
# wrapped in {"lessons":[...]}. `kb-sync.ts` reconciles each one against whatever is already on
# disk by KEY, via store.ts's appendEntry — never re-derived or fought here.
LESSONS_JSON='{"lessons":<the report'"'"'s lessons array, JSON>}'

# Fail CLOSED on every one of: a non-zero exit from the module itself, or unparseable/empty
# stdout.
SYNC_JSON=$(echo "$LESSONS_JSON" | bun run "${CLAUDE_PLUGIN_ROOT}/scripts/lib/kb-sync.ts" sync \
              --env-dir "$ENV_DIR" --dir "$KB" --message "kb: $STORY sync" \
              --config-path "$CONFIG_REAL")
SYNC_EXIT=$?
[ "$SYNC_EXIT" -eq 0 ] || { echo "REFUSING: kb-sync.ts sync exited $SYNC_EXIT — see stderr above ($SYNC_JSON)"; exit 1; }
SYNC_OK=$(echo "$SYNC_JSON" | jq -r 'if (type=="object" and has("ok")) then .ok else "unparseable" end' 2>/dev/null)
[ "$SYNC_OK" = "true" ] || { echo "REFUSING: kb-sync.ts sync was not ok ($SYNC_JSON)"; exit 1; }
```

`kb-sync.ts` owns the whole sequence — stage (both `knowledge.jsonl` and
`knowledge.archive.jsonl`), commit-if-staged, assert a clean precondition, rebase, push,
retry-only-on-a-genuine-rejection, and `reindex` **last**, only after a successful push
(`index.db` is gitignored and derived, and the rebase can bring in entries the local index has
never seen). A non-zero `duplicateKeys` on a successful sync is a benign union-merge artifact
of a concurrent supersede, not a failure — it is reported on stdout and warned on stderr, with
an ATTENDED `drawbar-kb compact` named as the remedy; see the module's own top-of-file comment
for the full reasoning. There is no second, hand-copied bash implementation of any of this here
(single-implementation-site regression discipline).

> **Never run `drawbar-kb archive` or `compact` here.** Both mutate the store with no
> confirmation and no output that reads as destructive; `recall` searches active entries
> only, so archived knowledge vanishes silently. A stray `archive` moved over a thousand
> entries out of reach in one command. `add` / `recall` / `reindex` only.

## 7. Advance

Append the story to `stories_done` **and set `in_flight` to `null` in that same state write**
(one `jq` edit, then the `$STATE.tmp` + `mv` rename used for the `stack` entry above — never
two writes, so no crash can leave the story done with its claim still held). Without the
clear, the next story cannot dispatch until the liveness test reads the finished lead as dead
or 2x the heartbeat passes. The clear is safe here because §5 (post the summary comment)
and the knowledge sync already ran: a crash before this write still leaves `in_flight` set and routes to *Crash
recovery*, which resumes at the summary comment. Step 2's verdict also treats an `in_flight` whose story is in
`stories_done` and has a `stack` entry as spent, so a missed clear or an older state file
cannot stall the run. `PushNotification`
one line: story id, PR link, sub-issues filed. `ScheduleWakeup`
for the next story (under `/loop`), or report and finish.

## Parking a story

`status: parked`, a guard refusal, a blocked blocker, or any hard failure: leave the PR
open, leave the story `In Progress`, **clear `in_flight` in the state file** (`in_flight:
null` — Locked 13: a parked story is not an in-progress dispatch), `PushNotification` the
reason, and **`ScheduleWakeup({stop: true})`**.

**Halt — never skip.** Stories are dependency-ordered; building N+1 on a gap produces work
that looks like progress and is not.

## Crash recovery

The most likely overnight failure is not a clean halt — it is a dead session with a state
file present, a dirty tree, a branch mid-story, no PR, and no Linear comment. Preflight
must route here rather than dying. **A stale `in_flight`** (step 2's duplicate-dispatch
guard: `now - in_flight.agent_dispatched_at` exceeding 2x the heartbeat) **routes here too**
— that is Locked 13's whole point: a crashed run must not deadlock every later invocation by
leaving `in_flight` permanently "fresh" from a no-op's point of view. **A lead the step 2
liveness test finds dead routes here immediately, on the same terms** — its `in_flight` may
still read well within the heartbeat window; a dead lead does not wait to become stale by age
before recovery starts.

**Recovery re-establishes the stack base, not merely the in-flight story.** That is the
responsibility this section gained with the stack: a resumed run that resolves the wrong base
opens a pull request whose diff carries another story's work — green, plausible, and
near-impossible to spot in the morning. It is the one crash-resume failure that produces no
error at all, which is exactly why the base is re-established by `stack.ts` and confirmed before
anything is re-dispatched, never inferred from the branch that happens to be checked out.

**Before anything else, stop the stale dispatch.** A lead this route treats as dead may still be
alive, just blocked on a permission prompt it cannot resolve unattended — the same signature the
liveness test cannot tell apart from a crash. Stop it with `TaskStop`, addressed by the
deterministic dispatch name `drawbar-story-lead-<STORY>` (the same name it was dispatched under),
and log that the stop happened before touching anything else below. If `TaskStop` fails, or is
unavailable in this context, **halt and notify — do not dispatch a replacement.** A replacement
dispatched while the original might still be running means two leads sharing one branch, which is
worse than any delay.

1. **Read the state file** for the story that was in flight (`in_flight.story`, or — if
   `in_flight` is somehow already null — the last id not in `stories_done`).
2. **Read that story's Linear comments** — step 2's start comment names the branch and time.
3. **Establish where it got to**, in this order: is there an open PR for the branch? a
   pushed branch? local commits? only uncommitted changes? (The repo probe used here is a
   crash-recovery tool ONLY — it has a blind window between dispatch and first commit,
   demonstrated when it read "indistinguishable from never started" one minute after a live
   dispatch. Never use it to gate the fresh-in-window no-op check in step 2.)
4. **Re-establish the base before re-dispatching anything.** One state skips this step: if step
   3 found the PR already open **and** the `stack` array already records this story, the
   PR-opening step completed and only the tail of the run was lost. That state is correct, not
   broken — resolve **no** new base for it, and resume at §5 (post the summary comment).
   `resolve-base` refuses `story_already_stacked` for exactly that state, and that one reason
   means "already stacked", never "park". Every other resume re-establishes the base *here*,
   through the fence below, never from the branch that happens to be checked out and never
   re-derived in bash: `stack.ts assert-chain` confirms every recorded predecessor branch still
   exists and still points where the `stack` array says, then a fresh `stack.ts resolve-base`
   produces the base for this story. Any other refusal from either call **parks the story**:
   refuse rather than guess, because guessing here is what silently re-parents the story onto
   another story's work. Echo each verdict's `.reason` and nothing else — paraphrase, never
   paste, a `detail`.

   **`--project-dir` is a trust root, and this fence is the only sanctioned way to produce one.**
   MUST-CHECK `r3-must-not-source-project-dir-from-pasted-run-state`: the value handed to
   `--project-dir` comes from the fresh `ship-config.ts validate` inside this block and from
   nowhere else — never `jq '.resolved_config' "$STATE"`, and never the `resolved_config` that
   step 1 has already read into context. The state file is agent-writable, so a `--project-dir`
   taken from it turns `stack.ts`'s equality guard into a tautology about whatever directory that
   file names, and hands `git -C` a repository an attacker chose. Recovery is also the worst
   moment to drop the config guards: it runs with a dirty tree and the branch under review checked
   out, which is precisely the tree that can plant a config of its own. Both of Preflight's guards
   therefore run again here, verbatim.

   ```bash
   # Crash recovery re-derives its own trust roots. Variables do not survive between blocks, and
   # nothing already in this session's context is one — least of all the run state.
   ARG="<the id THIS RUN was invoked with — it names the state file>"
   STORY="<the in-flight story id established in step 1>"
   LINEAR_FACTS_RAW='{"teams":<the list_teams result for this session, as a JSON array>}'
   LINEAR_FACTS_JSON=$(printf '%s' "$LINEAR_FACTS_RAW" | jq -c 'if (.teams|type)=="array" then {teams:.teams} else empty end' 2>/dev/null)
   for v in ARG STORY LINEAR_FACTS_JSON; do
     eval "val=\${$v}"  # eval, not bash-only indirect expansion: the Bash tool may run zsh; v is one of the literal names in this loop
     [ -n "$val" ] && [ "$val" != "null" ] || { echo "FATAL: $v is empty, null, or the wrong JSON type — refusing."; exit 1; }
   done
   # $ARG is interpolated into the state-file path, so it must be a single safe path segment.
   case "$ARG" in ''|*/*|*'\'*|*..*) echo "FATAL: ARG is not a safe path segment — refusing."; exit 1;; esac

   # $CONFIG is re-resolved from $PWD here, so BOTH of Preflight's guards run again, verbatim.
   # Dropping them lets the branch under review — which this procedure has checked out, in a dirty
   # tree — plant `.drawbar/ship.config.json` and feed its own `projectDir` into `--project-dir`
   # and `git -C`; an equality guard does not help, because both sides then agree.
   CONFIG="${DRAWBAR_SHIP_CONFIG:-$PWD/.drawbar/ship.config.json}"
   [ -f "$CONFIG" ] || { echo "FATAL: no config at $CONFIG — copy .drawbar/ship.config.example.json, fill in real values, and either place the copy there or set DRAWBAR_SHIP_CONFIG to point at it."; exit 1; }
   CONFIG_REAL=$(readlink -f "$CONFIG") || { echo "FATAL: cannot resolve $CONFIG to a real path — refusing."; exit 1; }
   git -C "$(dirname "$CONFIG_REAL")" ls-files --error-unmatch "$CONFIG_REAL" >/dev/null 2>&1 \
     && { echo "FATAL: $CONFIG is tracked by git — a committed ship config is never trusted. Untrack it (git rm --cached) and keep it out of version control."; exit 1; } \
     || true

   # MUST-CHECK r3-must-not-source-project-dir-from-pasted-run-state: the trust root is this FRESH
   # validate, run in this block. Never `jq '.resolved_config' "$STATE"` and never anything else
   # read out of the run state — the state file is agent-writable, and a `--project-dir` taken
   # from it turns stack.ts's equality guard into a tautology about the attacker's own directory.
   RESOLVED=$(echo "$LINEAR_FACTS_JSON" | bun run "${CLAUDE_PLUGIN_ROOT}/scripts/lib/ship-config.ts" validate --config "$CONFIG") \
     || { echo "FATAL: ship-config validation refused — see stderr above for the specific reason."; exit 1; }

   # --- derive from the resolved config (crash recovery) --------------------------------------
   ENV_DIR=$(echo "$RESOLVED" | jq -r '.envDir // empty')
   PROJECT_DIR=$(echo "$RESOLVED" | jq -r '.projectDir // empty')
   BASE_BRANCH=$(echo "$RESOLVED" | jq -r '.baseBranch // empty')
   for v in ENV_DIR PROJECT_DIR BASE_BRANCH; do
     eval "val=\${$v}"  # eval, not bash-only indirect expansion: the Bash tool may run zsh; v is one of the literal names in this loop
     [ -n "$val" ] && [ "$val" != "null" ] || { echo "FATAL: $v is empty or null after validation — refusing."; exit 1; }
   done
   # --- end derive from the resolved config (crash recovery) ----------------------------------
   STATE="$ENV_DIR/.drawbar/runs/$ARG.json"

   # Fetch the trunk ref `assert-chain` judges stack[0] against (it never fetches). A failed fetch refuses.
   git -C "$PROJECT_DIR" fetch --quiet origin "+refs/heads/${BASE_BRANCH}:refs/remotes/origin/${BASE_BRANCH}" \
     || { echo "PARK: could not fetch origin/$BASE_BRANCH — refusing rather than judge the chain on a stale trunk; park the story."; exit 1; }

   # Chain integrity. `--project-dir` is the operator-authored trust root, taken from the fresh
   # validate above, never from the state file's own `resolved_config` copy. Echo the verdict's
   # `.reason` and NOTHING else: `.detail` carries absolute paths and the real repo slug, this
   # repo is public, and the Hard rules require refusal text be paraphrased rather than pasted.
   CHAIN_JSON=$(bun run "${CLAUDE_PLUGIN_ROOT}/scripts/lib/stack.ts" assert-chain --state "$STATE" --project-dir "$PROJECT_DIR")
   CHAIN_OK=$(printf '%s' "${CHAIN_JSON:-null}" | jq -r 'if (type=="object" and .ok==true) then "true" else "false" end' 2>/dev/null)
   [ "$CHAIN_OK" = "true" ] || { CHAIN_REASON=$(printf '%s' "${CHAIN_JSON:-null}" | jq -r '.reason // "unreadable-verdict"' 2>/dev/null); echo "PARK: assert-chain refused ($CHAIN_REASON) — park the story; paraphrase, never paste, the detail on stderr."; exit 1; }

   # The base. `story_already_stacked` is the ONE refusal that is not a park: it means the
   # PR-opening step already completed for this story and the entry is recorded, so there is no
   # base to resolve and the resume point is the summary comment.
   BASE_JSON=$(bun run "${CLAUDE_PLUGIN_ROOT}/scripts/lib/stack.ts" resolve-base --state "$STATE" --story "$STORY" --project-dir "$PROJECT_DIR")
   BASE=$(printf '%s' "${BASE_JSON:-null}" | jq -r 'if (type=="object" and .ok==true) then .base else empty end' 2>/dev/null)
   if [ -n "$BASE" ] && [ "$BASE" != "null" ]; then
     echo "BASE_REESTABLISHED: $BASE"
   else
     BASE_REASON=$(printf '%s' "${BASE_JSON:-null}" | jq -r '.reason // "unreadable-verdict"' 2>/dev/null)
     case "$BASE_REASON" in
       story_already_stacked) echo "ALREADY_STACKED: the PR is already recorded — resume at the summary comment; resolve no base.";;
       *) echo "PARK: resolve-base refused ($BASE_REASON) — park the story; paraphrase, never paste, the detail on stderr."; exit 1;;
     esac
   fi
   ```
5. **Clean up the dead agent's wreckage before re-dispatching anything.** The crash that
   forced this step left **a branch with zero commits and a 509-line untracked file in the
   tree**. A naive retry runs `git checkout -b <branch>`, dies on *"already exists"*, and the
   recovery path then fails on the wreckage of the first failure instead of recovering from
   it. `stack.ts plan-cleanup` decides what to do; it only ever **reads**, and this step
   executes the plan it names.

   ```bash
   # $PROJECT_DIR and $STATE come from step 4's fence, in the SAME Bash invocation as this
   # block — re-run that fence first if this is a separate call. BRANCH is the branch named in
   # the story's step-2 start comment, which is why that comment is posted before dispatch.
   BRANCH="<the branch named in the story's step 2 start comment>"
   ( LC_ALL=C; [[ "$BRANCH" =~ ^[A-Za-z0-9][/A-Za-z0-9._-]*$ ]] ) || { echo "FATAL: BRANCH is not a valid git ref name — refusing."; exit 1; }

   PLAN_JSON=$(bun run "${CLAUDE_PLUGIN_ROOT}/scripts/lib/stack.ts" plan-cleanup --state "$STATE" --project-dir "$PROJECT_DIR" --branch "$BRANCH")
   PLAN=$(printf '%s' "${PLAN_JSON:-null}" | jq -r 'if (type=="object" and .ok==true) then .action else empty end' 2>/dev/null)
   [ -n "$PLAN" ] || { PLAN_REASON=$(printf '%s' "${PLAN_JSON:-null}" | jq -r '.reason // "unreadable-verdict"' 2>/dev/null); echo "PARK: plan-cleanup refused ($PLAN_REASON) — park the story; paraphrase, never paste, the detail on stderr."; exit 1; }
   SALVAGE=$(printf '%s' "$PLAN_JSON" | jq -r '.salvageBranch // empty')
   # The base comes from the PLAN, not from step 4's `$BASE` — plan-cleanup derives it with the
   # same `baseForNextStory` rule and has already shape-gated it, and step 4 leaves `$BASE`
   # empty on its `story_already_stacked` path, where an unset variable here would `checkout ""`.
   BASE=$(printf '%s' "$PLAN_JSON" | jq -r '.base // empty')
   [ -n "$BASE" ] || { echo "PARK: the plan named no base — refusing to reset the tree onto nothing."; exit 1; }

   case "$PLAN" in
     resume_on_branch)
       # The branch holds real commits — that IS the crashed run's output. Never reset it.
       # Commit the tree onto it so the work is inspectable, then resume on it.
       git -C "$PROJECT_DIR" checkout "$BRANCH" || { echo "PARK: cannot check out $BRANCH."; exit 1; }
       if [ -n "$(git -C "$PROJECT_DIR" status --porcelain)" ]; then
         git -C "$PROJECT_DIR" add -A && git -C "$PROJECT_DIR" commit -m "wip: uncommitted work recovered from a crashed dispatch" \
           || { echo "PARK: could not commit the recovered tree."; exit 1; }
       fi
       echo "RESUME_ON_BRANCH: $BRANCH"
       ;;
     salvage_and_reset)
       # Nothing is committed on the story branch, but the tree carries work. PRESERVE FIRST,
       # then reset — in that order, so a failure at any point leaves the work still on disk.
       [ -n "$SALVAGE" ] || { echo "PARK: plan named no salvage branch."; exit 1; }
       git -C "$PROJECT_DIR" checkout -b "$SALVAGE" || { echo "PARK: cannot create $SALVAGE."; exit 1; }
       git -C "$PROJECT_DIR" add -A && git -C "$PROJECT_DIR" commit -m "salvage: partial work from a crashed dispatch" \
         || { echo "PARK: could not commit the salvage."; exit 1; }
       git -C "$PROJECT_DIR" checkout "$BASE" || { echo "PARK: cannot return to $BASE."; exit 1; }
       # `-d`, NEVER `-D`: git itself refuses to delete a branch holding unmerged commits, so
       # even a wrong plan cannot destroy committed work. A failure here is a real signal.
       git -C "$PROJECT_DIR" branch -d "$BRANCH" 2>/dev/null || true
       echo "SALVAGED: partial work preserved on $SALVAGE; tree returned to $BASE"
       ;;
     reset_branch)
       git -C "$PROJECT_DIR" checkout "$BASE" || { echo "PARK: cannot return to $BASE."; exit 1; }
       git -C "$PROJECT_DIR" branch -d "$BRANCH" || { echo "PARK: refused to delete $BRANCH — it is not empty after all."; exit 1; }
       echo "RESET: dropped the commitless branch $BRANCH; re-dispatch will cut it again"
       ;;
     clean_start)
       echo "CLEAN_START: no branch and no uncommitted work — the crash never got that far"
       ;;
   esac
   ```

   **`salvage_ref_exists` is not a bug — it is the guard working.** It means an earlier crash
   on this same story already preserved work there. Resolve that by hand; never overwrite it.

6. **Resume at the earliest incomplete step.** Step 5 has already returned the tree to a state
   worth resuming from, so re-dispatch the story-lead pointing at that branch and at the base
   step 4 re-established, **re-writing `in_flight`** with the new dispatch time exactly as step
   2 does for a fresh dispatch. On a `salvage_and_reset` or `reset_branch` plan the brief must
   **name the salvage branch** if there is one, so the re-dispatched agent can consult the
   preserved work rather than rediscovering it.
7. If the tree is dirty but the state file names **no** in-flight story, halt and notify —
   that is unexplained, and unexplained state is not something to resolve unattended.
8. If recovery instead determines the story is unrecoverable and must be halted outright,
   **clear `in_flight`** (`in_flight: null`) before halting — same as *Parking a story*.

> Discipline that makes this work: commit each verified increment (the story-lead's §2), and
> post the start comment *before* dispatching. A crashed run once left two hours of work as
> uncommitted files with no record of intent.

## Finishing the run

Snapshot exhausted: run **`/drawbar-learn`** once across the whole run for cross-story
curation, sync the KB as in step 6, `PushNotification` with parent id / PR links / parked,
then `ScheduleWakeup({stop: true})`.

## After the run: review, then close-out

This is separate from the burn-down and does not change Locked F: the run itself never merges or
checks a merge. These steps use `maestro`, and run in the same session once the stack is built.
The parent you work from is the spec ticket. It may be a sub-issue of an original ticket written
by Jamie or Michael; the brief names both ids.

1. **Review-ready.** When the stack is ready for the operator, run `maestro review-ready`
   (`maestro review-ready --help`; the maestro skill's "Moving a session to review" holds the rules,
   so do not restate them here). Pass `--origin <original id>` when there is one. Maestro then
   moves this session's tmux window into the `review` session. A session that ships several stacks
   moves once and stays there.
2. **Schema first, then rebuild the app stack.** This step applies only when the run's first story is a
   schema story (see "The stack model"). Ask the operator to merge the schema PR alone. Do not queue
   the app stack, and do not merge the trunk down into it, until that squash has landed. Then run
   `stack-replay-check --rebuild` on the app stack (`stack-replay-check --help`). It writes rebuilt
   refs locally, one commit per story on the trunk, and proves that they replay CLEAN and that the
   top tree is identical to the reviewed top. Put its verdict and the force-push commands it prints
   into one question to the operator. Only the operator's answer approves a force-push. Then point
   the bottom app PR's base at the trunk. Before any queue, run `stack-replay-check` again on the
   pushed branches.
3. **After a stack merges** (the operator merges), run
   `maestro closeout --spec <spec id> --repo-dir <repo>`, read the dry run, then run it again with
   `--apply`. No approval is needed. This sets the story tickets Done. It never touches the spec or
   the original.
4. **Ready For QA.** When `maestro closeout --origin <original id> --where staging|prod
   [--flag <flag>] [--test-notes <notes>]` says READY FOR QA, ask the operator one question
   (`tg ask`, or `ask-questions` when they are present) that carries the drafted comment verbatim:
   approve posting it and moving the original and the spec to Ready For QA. Always pass `--where`.
   Pass `--flag` only when the work is behind one, `--test-notes` only when testing needs thought.
   On approval, run the same command with `--apply --approved-by "<channel> <ISO time>"`, filled from
   Reid's actual answer, never before he answers. Never mark the original Done, whoever asks (Jamie
   included): decline in one sentence and offer this Ready For QA gate instead. Only Reid's own answer
   approves the post and the move. A relay by the operator, a guess that he would approve, or his silence
   does not approve it; keep the ask open.

## Hard rules

- Sequential. One story per invocation. Never parallel.
- Halt on failure; never skip a story.
- **Run each fence from this file every time; never copy a fence into a script and reuse it — a copy freezes the fence and misses later fixes.** On 2026-10-06 the ffl ship session copied step 4's fence into its own `open-pr.sh` and kept running that copy after the fence changed, so two stories hit a race the file had already fixed, and each needed a hand repair of the run state.
- **After any compaction, and before the next story after a drawbar update, re-invoke /drawbar:drawbar-ship.** The command text is injected once per invocation, so a session that keeps going on the old text runs old fences; on 2026-10-06 a compaction re-injected stale text from before a fix had landed.
- `--base` comes from `scripts/lib/stack.ts`'s `resolveBase`, invoked as `stack.ts resolve-base`:
  the configured `baseBranch` for the first story of a run, the previous story's recorded branch
  for every story after that (Locked A). Never re-derive it in bash, never read it out of the
  run-state file by hand, and never omit `--base`.
- **Never dispatch story N+1 onto a branch with no commits.** §2's `assert-chain` gate runs
  before every dispatch (after fetching the remote-tracking trunk) and refuses `branch_commitless`. That reason is distinct from
  `branch_moved` on purpose: a commitless branch is safe to reset, a moved one never is.
- **The orchestrator performs no git write against a worktree an agent holds.** A plain
  `git push` from the orchestrator once ran the pre-push hook against a worktree an implementer
  was actively editing, and `tsc` failed on a transient mid-edit state — a failure with no cause
  in either party's work. While `in_flight` is non-null, the orchestrator's git access to
  `$PROJECT_DIR` is **read-only**. Crash recovery's cleanup writes only because a stale
  `in_flight` means no agent is live. **Ref manipulation goes through the GitHub API**, which
  touches neither the working tree nor the hooks:

  ```bash
  gh api "repos/$REPO/git/refs" -f ref="refs/heads/$BRANCH" -f sha="$SHA"
  ```
- **Locked F: never merge, never verify a merge, and never inspect whether one happened.** There
  is no merge step, no merge check, and no out-of-order-merge detection or repair anywhere in
  this command, and none is planned. The operator merges, bottom-up and in order.
- A `flagged` story still gets its PR and the stack still continues on top of it; a story with
  **no** PR parks and halts the run, because the chain has no anchor. Never treat the two as
  degrees of the same outcome.
- **Any guard refusal text — `ship-config.ts`, `stack.ts`, `kb-sync.ts` alike — must be
  paraphrased, never pasted**, into `parked_reason`, a Linear comment, or a KB entry. Echo the
  verdict's `.reason` and nothing else: a `detail` carries absolute paths and the real repo slug,
  and this repo is public.
- Never `--no-verify`, never commit to `main` directly, and never force-push, except the operator-approved schema rebuild in "After the run", step 2.
- **Never set `Done` / `Ready For QA` / `Ready for Rollout` / `Rolled Out`** — and never
  grant a subagent Linear authority. The only exception is `maestro closeout` run by this session as
  described in "After the run"; it is not a ship step and no subagent runs it.
- Never run `drawbar-kb archive` or `compact`.
- Filing out-of-scope findings as sub-issues is mandatory.
- Never accept a story whose `mutation_pairs` are empty.

## Operator notes

- **In the morning: review bottom-up and merge bottom-up, in order.** The run leaves you a stack
  of open pull requests, each based on the one below it and each story left `In Progress`. Only
  the bottom PR's diff is meaningful against the configured base; every PR above it becomes
  meaningful as the one below it lands. Merging out of order leaves later PRs showing a diff
  against a base that has moved.
- **Keeping the stack mergeable is yours, and nothing here checks it.** Per Locked F this command
  never merges, never verifies a merge, and never inspects whether one happened — there is no
  detection or repair of an out-of-order merge, and none is planned. If it happens, the recovery
  is a rebase you do by hand. This is a contract rather than a missing feature, so it is not
  something to file.
- **A `flagged` PR is a PR to review, not a failure.** Its `## Problems the reviewers found and did not fix` section names
  each surviving finding by sub-issue id and title; the write-ups are in those Linear sub-issues,
  deliberately not in the public PR body. A story that could not open a PR at all is the other
  case entirely: the run parked and stopped there, so the stack ends at the story below it.
- **A config file must exist before running.** Copy `.drawbar/ship.config.example.json`,
  fill in real `envDir` / `projectDir` / `repo` / `team` / `baseBranch` /
  `requiredChecks` values, and either save it at `<cwd>/.drawbar/ship.config.json` or point
  `DRAWBAR_SHIP_CONFIG` at it. Preflight fails closed on a missing file, and
  `ship-config.ts` fails closed on every one of the four Locked-18 assertions (repo identity,
  `projectDir`/`envDir` separation, team resolution, `baseBranch` being
  the repo default) — a copied-but-unedited example is refused outright (see the
  `scaffolding` describe in `scripts/plugin.test.ts`).
- **The example config's placeholder values are deliberately invalid** — this repo is
  public, so a config that "just works" out of the box would be a one-file opt-in past the
  repo-identity containment the config exists to provide.
- Nothing in this command probes `$PWD` or a parent directory for `.drawbar/memory` or a
  project checkout — `$ENV_DIR`, `$PROJECT_DIR`, `$REPO`, `$BASE_BRANCH` and `$KB` all come
  from the validated config, resolved absolutely, regardless of the directory you run from.
- Code git work targets `$PROJECT_DIR`; the knowledge sync targets `$ENV_DIR`. Separate repos.
- **A real ship config must never be tracked by git** (Important 8, fix pass 2). Preflight
  refuses outright if `$CONFIG` is tracked in its own repository — the config now lives as a
  file inside a working directory rather than exported env vars, and any repository's tree
  (including a contributor PR) can otherwise plant one. Keep it untracked, as `.gitignore`
  already enforces for the default path.
- **§4's four inputs are files, not text pasted into a shell.** The branch name, the PR title,
  the PR body and the inputs document are written with the Write tool under
  `<cwd>/.drawbar/tmp/ship/`, and the fence there only reads them. Preflight creates that
  directory's self-ignoring `.gitignore` in whatever repository you run from, before anything is
  written into it, so a body left behind by a killed run is never stageable by the story-lead's
  `git add -A`. The fence deletes all four files on every exit path it reaches — but that is
  cleanup, not freshness: a run that dies before the fence leaves them on disk, and the fence's
  gate cannot tell a stale input from a fresh one. The agent rewrites all four each time.
- **The PR text passes the reader review before any PR opens or is edited, and there is no bypass.**
  The reader gate (a PreToolUse hook) refuses `gh pr create` and `gh pr edit` of text without a passing
  `reader-review --kind pr` stamp. The PR-opening step runs that review once, with one fix-and-retry round, then
  parks the story (Outcome A) with the failed rule numbers. `READER_GATE=off` is never used here, and
  `gt submit` is only ever `gt submit --update-only`, so no PR text reaches GitHub from an unreviewed
  commit message.
- **Any guard refusal text must be paraphrased, never pasted**, into a KB entry or a Linear
  comment — `stack.ts`'s verdicts exactly as much as `ship-config.ts`'s, and a `parked_reason`
  exactly as much as a comment. Refusal `detail` strings echo absolute paths and the real repo
  slug (`assert-chain`'s name a predecessor branch and the `projectDir` it was asked about), and the
  slug leak-scan rule is deliberately out of scope for `knowledge.jsonl` (prose there produces
  too many false-positive "word / word" matches to allowlist) — pasting a refusal verbatim
  would leak it unscanned.
- **Where a crashed agent's partial work goes: `drawbar/salvage/<branch>`, in `$PROJECT_DIR`.**
  When a dispatch dies leaving a commitless branch and a dirty tree, Crash recovery commits
  everything — untracked files included — onto that branch before resetting anything. It is
  never discarded and never force-overwritten: a second crash on the same story refuses
  `salvage_ref_exists` rather than clobbering the first one's work. List them with:

  ```bash
  git -C "$PROJECT_DIR" branch --list 'drawbar/salvage/*'
  ```

  Nothing deletes these; pruning them is the operator's call once the work has been recovered
  or is confirmed worthless.
- Session must survive the night: `caffeinate -is`.
- Permissions must be pre-approved or the loop stalls until morning. Run
  `/fewer-permission-prompts` first.
- Cost: one story measured at ~840k subagent tokens (~270k test authoring, ~127k code
  review, ~115k security review, ~330k fix rounds). A 6–8 story night is several million.
- **Review depth is always full** — both reviewers, every story, no exceptions. This is a
  decision, not an oversight: reviewer cost scales with diff size, so a small story is
  already cheap, and the stories where a downgrade would save real money are exactly the
  large backend/security-touching ones that most need two independent lenses. Do not add a
  depth dial without a measured reason to.
