---
name: obsidian-cli
description: Work in an Obsidian vault. Read and write notes and canvases as files; use the official `obsidian` CLI for what needs the app - moving or renaming notes, backlinks and unresolved links, properties, daily notes, file history, Excalidraw drawings, plugins. Use when the task reads, searches, creates, edits or reorganizes vault content.
---

# Obsidian

A vault is a folder of files that the Obsidian app watches: it picks up
changes made on disk. Use whichever path fits the operation.

| Operation | Use |
|---|---|
| Read, search text, create or edit a note, frontmatter included | File tools on the vault folder. No need to start the app. |
| Create or edit a `.canvas` | File tools; it is JSON Canvas. Check it with `jq -e .` afterwards. |
| Move or rename a note | CLI, with the link check below. |
| Backlinks, unresolved links, orphans, tags, tasks and properties across the vault | CLI: it reads the app's index. |
| Daily note location | CLI: `daily:path`. |
| Undo a bad write | CLI: `history`, `diff`, `history:restore`. |
| Excalidraw drawing | CLI `eval` with the plugin API; read [references/excalidraw.md](references/excalidraw.md) first. |

Before creating a file, check that the path is free. If reading a file fails
with `Resource deadlock avoided`, iCloud has not downloaded it: read it with
the CLI, which makes the app fetch it.

## Calling the CLI

`obsidian help` and `obsidian help <command>` are the source of truth for the
installed build; look commands up there instead of guessing.

```bash
obsidian vault=<name> backlinks path="Projects/Plan.md" counts
obsidian vault=<name> rename path="Projects/Old.md" name="New"
obsidian vault=<name> move path="Projects/Plan.md" to="Archive/Plan.md"
obsidian vault=<name> property:set path="Projects/Plan.md" name=status value=active type=text
```

- **`vault=<name>` goes first.** Anywhere else it is silently ignored and
  another vault may be used.
- **Unknown or misspelled parameters are ignored without an error.** Check the
  result, not just the exit.
- Use `path=` (exact, vault-relative) rather than `file=` (resolved like a
  wikilink). `files` filters with `folder=`, not `path=`.
- `template:insert` and `base:views` act on the active file.

## Moving and renaming

Links are updated for you only when the vault setting is on:

```bash
obsidian vault=<name> eval code='app.vault.getConfig("alwaysUpdateLinks")'
```

Unless it prints `true`, do not rely on it: list `backlinks` before the move,
then check those notes afterwards and fix the links that broke. Either way,
compare `unresolved` before and after.

## Writing through the CLI

Prefer file tools for content. When a CLI write is needed:

- `content=` always turns a literal `\n` into a newline and `\t` into a tab,
  which corrupts LaTeX (`\theta`, `\nabla`), code and JSON strings.
- `create` on an existing path does not fail: it writes `Name 1.md` and prints
  that path. Replacing a note takes the `overwrite` flag.
- `delete` moves to trash; `permanent` skips it. Use `permanent`, bulk moves,
  and plugin or theme changes only when the user asked for them.

## When the CLI does not answer

- `unable to find Obsidian`: the app is not running. Start it (macOS:
  `open -g -a Obsidian`) and retry a cheap command for up to a minute.
- `Vault not found.` on every command, even `help`: no vault window is open.
  Pass `vault=<name>`, which opens one.
- `Command "..." not found.` right after a window opens: retry once.
- After a cold start, `search` and other index commands can hang for minutes.
  Run them under `timeout 60`; if a write timed out, read the file before
  retrying.
- If it still does not answer, continue with the parts file tools can do and
  tell the user what is left. Do not move or rename notes on disk instead
  unless you also fix their links.
