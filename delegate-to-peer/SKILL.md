---
name: delegate-to-peer
description: >-
  Hand a task to the peer (agy/Antigravity by default, Codex when named) as a
  general-purpose subagent: it writes code, researches a codebase,
  investigates a bug or runs commands, while the host briefs it, checks its
  work and reports back. Only when the user explicitly asks to hand work over
  ("让 agy 去做", "交给 agy", "让 codex 去排查", "delegate this to agy"). Not for
  "和 agy 一起完成" (with-peer) or for a review or advice such as "让 agy 看看怎么修"
  (peer-second-opinion). Requires peer-second-opinion.
harnesses: [antigravity, claude-code, codex]
---

# Delegate to Peer

The peer does the work — code changes, research, investigation, measurements —
and the host stays the lead: it writes the brief, checks the result, sends
feedback and reports to the user. Nothing the peer reports counts as done until
the host has checked it.

**Do not ask the peer to review its own work**, in the same session or a fresh
one. If the user also wants an independent review, run peer-second-opinion's
review mode with a different model from the one that did the work.

The command is the `task` mode of `peer.mjs`, in the
[peer-second-opinion](../peer-second-opinion/SKILL.md) directory. Read its
[running.md](../peer-second-opinion/references/running.md) first — in each
session, and again after the context was compacted. It covers picking the peer,
launching, output and exit codes; the rest of that skill is not needed here.
**Never hand-roll the CLI.**

```
peer.mjs <codex|agy> task [--repo DIR] [OPTIONS] [--] TASK
peer.mjs <codex|agy> task [--repo DIR] --resume ID [OPTIONS] [--] FEEDBACK
```

## Workflow

1. **Brief.** The peer has none of this conversation. Say what to achieve,
   which files, machines or areas matter, the constraints, what "done" looks
   like (for example, which tests must pass) and what to report back. TASK is
   one argument; a long brief goes in a file outside the repository, with TASK
   pointing at its absolute path. Tell it not to commit or push unless the
   user asked for that.
2. **Choose where it works.** `--repo` (default: the current directory) is its
   working directory. When the user has other changes in progress, or tasks
   run in parallel, create a worktree and pass it as `--repo`; two tasks in
   one directory collide. Otherwise note `HEAD` and `git status` first.
3. **Run** `peer.mjs` itself as the host's background task, one task per run,
   never detached and never polled. The default timeout is 7200 s; raise
   `--timeout` up front for longer work.
4. **Check.** For code, read the diff against the starting point and run the
   relevant tests yourself. For research or measurements, verify the claims
   that carry the conclusion. A report that it ran something is not proof: the
   `log:` file holds what each command returned.
5. **If the check fails or the run is cut short** (exit `4`/`5`), feed back in
   the same session — the last `resume:` line plus `-- "concrete feedback"` —
   then repeat steps 3–4.
   - **Cut short:** the work so far is on disk, and a `partial:` file, when
     printed, holds the peer's text up to the failure. Have the peer check the
     current state first: a step may be half done, and a killed local `ssh`
     does not prove the remote command stopped.
   - **No usable `resume:`:** nothing is rolled back. Inspect the directory
     for partial edits, then start a fresh task whose brief says what is done
     and where it failed.
   - **Not transient** (usage limit, content refusal): do not rerun; report
     what `partial:` and the working tree show is done.
   - **Stop** after three follow-up runs and tell the user what is left.
6. **Report** what was done, where (`workdir:`), what you checked and how, and
   what is still open. Report a worktree's path and branch, and leave merging
   and removing it to the user unless they asked.

The host may fix small things itself instead of another round; say so in the
report.

## Permissions

**A task runs with full access**: the peer can edit files, use the network and
run any command with the user's own permissions, not only inside `workdir`. The
user's normal CLI setup and the repository's `AGENTS.md` steer it, so delegate
only in repositories the user trusts. Delegation grants no new authority: keep
pushing, publishing, deploying and messaging out of the brief unless the user
asked for them.
