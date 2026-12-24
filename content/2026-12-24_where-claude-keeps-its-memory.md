Title: Where Claude Code keeps its memory
Date: 2026-12-24 10:00
Modified: 2026-12-24 10:00
Category: posts
Tags: dotfiles, Claude Code, AI, automation, hooks, bash
Slug: where-claude-keeps-its-memory
Authors: Jitse-Jan
Summary: My hooks and my assistant's running state now travel between machines, but only one of them went into the public dotfiles repo. The other lives in the client's own notes folder, linked in, so it leaves when the engagement does.

My [last post](/company-agnostic-claude-code-setup.html) split my global Claude Code instructions into a public layer in dotfiles and a private layer that never leaves the machine. It ended on a loose end:

> The instructions travel now, but my hooks do not. `~/.claude/settings.json` holds the statusline and ten hook definitions, and `~/.claude/hooks/` holds the scripts they call, and both are still untracked.

They travel now. Only one of them went into dotfiles, and working out why took longer than writing either.

## The obvious fix was wrong

The obvious fix is to track `~/.claude/hooks/` in dotfiles like everything else. That works for one of my two hooks. The other one keeps the client's notes current: it injects their status page at the start of a session, nags me when the day's log has gone stale, and refuses to write personal data into the notes. To do any of that it has to know where the work repos are, where the notes live, and which names must never appear in them.

That is the same problem the instructions post solved, one directory over. Track it, and a public repo holds a client's paths and a list of real people. Leave it untracked, and a new laptop gets my rules and none of my automation.

## Three stores, split by lifetime

What finally made this easy was sorting by how long each thing stays true, rather than by what kind of file it is.

| What | Lives |
|---|---|
| Rules that outlive every job | Public dotfiles, symlinked to `~/.claude/CLAUDE.md` |
| This employer's facts | `~/.claude/local.md`, untracked, seeded at bootstrap |
| This engagement's automation and running state | The engagement's own notes folder, linked into `~/.claude` |

The first two were the last post. The third is the new one, and the useful realisation is that the engagement's automation belongs with the engagement's content, not with my tools. The hook and the notes it maintains are one thing. They are written together, they change together, and they should disappear together.

My notes are an Obsidian vault that syncs across machines, so a folder inside it is already a synced store with no extra moving parts. The client folder has a `_setup/` directory holding the hook, the skills that are specific to that work, and an installer.

## Linking, never copying

`_setup/install.sh` runs after the dotfiles bootstrap. It links rather than copies, so the vault stays the one source and an edit on either machine is the same edit:

```bash
link() {
  local src="$1" dest="$2"
  if [[ -L "$dest" && "$(readlink "$dest")" == "$src" ]]; then echo "  = $dest"; return; fi
  if [[ -e "$dest" || -L "$dest" ]]; then
    local bak="$CLAUDE/backups/$(date +%Y%m%d-%H%M%S)"
    mkdir -p "$bak"; mv "$dest" "$bak/"; echo "  ! moved existing $dest to $bak/"
  fi
  ln -s "$src" "$dest"; echo "  -> $dest"
}
```

Anything in the way is moved to a timestamped backup rather than deleted, and the backup goes outside `skills/`, because a copy left in that folder loads as a second skill with the same name.

`settings.json` is the awkward one. It is a single file holding hooks from both layers, so neither layer can own it. The installer merges its three hook definitions in, skipping any that are already there, and keeps a backup when it writes. Running it twice does nothing the second time.

## The state the model does not keep

This is the part that changed how I work, more than any instruction file.

A session starts knowing nothing. If the state of the work lives only in my head, I spend the first ten minutes of every session re-explaining it, and badly. So the state lives in the notes, and a `SessionStart` hook puts it in front of the model before I type anything:

```bash
ctx() { jq -n --arg e "$1" --arg c "$2" \
  '{hookSpecificOutput:{hookEventName:$e,additionalContext:$c}}'; }
```

The context it passes is the first eighty lines of the status page and the last twenty-five lines of the most recent daily log, under one instruction: read this instead of guessing. A `UserPromptSubmit` hook adds a line when today's log is missing or more than an hour old, so the notes get written while the work is fresh rather than reconstructed at the end of the week.

The notes stopped being documentation I keep meaning to update. They are the thing the assistant reads first, which turns out to be a much stronger reason to keep them current than discipline ever was.

## Finding the vault without naming it

A hook that hardcodes a vault path works on exactly one machine. Since the real file lives in the vault and `~/.claude/hooks/` only holds a link to it, the hook can work out where it is by resolving itself:

```bash
self="$(python3 -c 'import os,sys;print(os.path.realpath(sys.argv[1]))' "${BASH_SOURCE[0]}")"
NOTES="${WORK_NOTES:-$(cd "$(dirname "$self")/../.." && pwd)}"
[ -d "$NOTES" ] || exit 0
```

Two levels up from the hook is the client folder. Nothing is hardcoded, an environment variable still wins, and a missing folder exits quietly instead of failing every prompt. One line above that, the hook exits unless the session's working directory is under the work tree, so none of this fires on personal projects.

## A seatbelt, not a guarantee

The notes are explicitly pointer-only: roles, channels and links, no surnames, no record-level data. A `PreToolUse` hook on Write and Edit scans anything headed for the notes against a pattern list and blocks a match before it is written.

It is a denylist, which means it catches what I thought of. It will not catch a name I have not listed or an address in a format I did not expect. It is worth having precisely because the assistant is fast and I am not reviewing every line it writes, but it belongs in the same category as a spell checker: it lowers the rate, it does not change the rule.

## What is still missing

`settings.json` itself is still untracked. The installer merges into it, so a new machine gets the hooks wired up, but my statusline and the rest of my settings are still something I rebuild by hand. The names list and `local.md` hold personal data, so they come from my password manager, by hand, deliberately.

The test I actually care about is offboarding. When this engagement ends, I remove one folder from the vault and the symlinks pointing into it. The hook goes, its skills go, the state goes. The public layer, the rules I want to keep forever, is untouched and never held a single thing about the client. That is the whole point of sorting by lifetime, and it is the part I got wrong the first time by reaching for the repo I already had.
