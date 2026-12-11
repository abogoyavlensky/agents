# Running codex finders

Read this before launching the codex finders: `X` in focused and plan mode, `XB` `XQ` `XD` `XA` in
full mode. Each one is its own `codex exec` process that gets its composed `prompt-<P>.md` on stdin,
through plain `codex exec`. Not `codex exec review`: that one uses codex's built-in review
prompt, which would ignore our lenses, severity bar and template. It also refuses a custom prompt
together with `--uncommitted` or `--commit`.

## The command

Run each finder as its own Bash call with `run_in_background: true`, all of them in the same message
as the other finders. The harness notifies you as each one exits, so do not poll. For finder `<P>`:

```bash
codex exec --skip-git-repo-check --dangerously-bypass-approvals-and-sandbox -o .tmp/review/<task>/<round>/finder-<P>.md - < .tmp/review/<task>/<round>/prompt-<P>.md > .tmp/review/<task>/<round>/codex-<P>.log 2>&1
```

In full mode that is four calls, identical except for `XB`, `XQ`, `XD`, `XA` in the three paths. Do
not chain them into one call with `&` or `;`: a single call would not start with `codex exec` for
each run, and you would get one notification for four processes.

- `-o` writes codex's final message, which is the findings, straight to `finder-<P>.md`.
- `-` reads the prompt from stdin.
- **In a separate tree** (SKILL.md, "Reviewing in a separate tree"), add `-C` with the tree's
  absolute path right after `codex exec`, and give `-o` and the prompt their absolute paths too, so
  codex reads the reviewed commit and its output still lands in the round folder.
- Leave `-m` unset. Codex uses the model in `~/.codex/config.toml`; pass `-m` only when the user asks
  for a specific model.

**Start the command with `codex` and write the paths literally.** Hosts allow this with a prefix rule
such as `Bash(codex exec:*)`, which matches only when the command *begins* with that string. Prefix it
with anything (`mkdir -p … && codex …`, `cd repo && codex …`, `TS=… codex …`) and the rule stops
matching. The call then falls through to the permission classifier, which may refuse the bypass flag,
and that refusal looks like codex being broken. Do the setup (`mkdir`, composing the prompt) in an
earlier, separate Bash call. Shell variables do not survive between Bash calls anyway, which is the
other reason for literal paths.

## Why the bypass flag, not `-s read-only`

`-s read-only` looks like the responsible choice, but on many containers it does not work. Codex
sandboxes with bubblewrap, and when `bwrap` is missing or cannot set up a network namespace, every
command codex runs fails (`bwrap: loopback: Failed RTM_NEWADDR: Operation not permitted`). The run then
exits 0 with a report saying it could not inspect anything. Codex also cannot answer an approval prompt
in a background run with no TTY, so it would hang. The bypass is safe here because the prompt forbids
writes and review is a reading task.

## Flag drift

Codex CLI flags change between versions. If a run exits 2 with "unexpected argument" or "cannot be
used with" in the log, run `codex exec --help`, fix or drop the offending flag, and relaunch **once**.
Do not keep retrying the same command. When one of the full-mode runs hits flag drift, the others
almost certainly did too: fix the flag once and relaunch every run that failed that way.

## When codex fails

A codex finder has failed when any of these holds:

- the exit code is non-zero after the one flag-drift retry (auth lapsed, network, quota)
- `finder-<P>.md` is missing or empty
- `finder-<P>.md` says codex could not read the code or run commands (the broken-sandbox case). "No
  findings." and "I could not look" are different results, and only the first is evidence. A clean
  "No findings." is a success and never triggers the fallback

Record `missing reviewer: <P> (<reason, quoted from codex-<P>.log or finder-<P>.md>)` in `merged.md`
and `report.md`, and say it in the brief. What happens next depends on the mode:

- **focused and plan**: `X` is the only finder, so launch the Opus fallback `O` with `prompt-O.md`
  (SKILL.md, Step 3) and add `· fallback: O` to the record. Do not retry codex beyond the flag-drift
  retry; a lapsed login or exhausted quota will not fix itself within the round.
- **full**: continue with the finders that reported. Opus is already one of them.

If every finder failed, the fallback included, the round is an error, not a clean review. Report it
that way.
