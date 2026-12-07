# dotagents

Personal configuration for various LLM coding agents.

[`AGENTS.md`](AGENTS.md) holds the instructions every agent follows in every project. It is plain Markdown with nothing specific to one tool.

## Setup on a new machine

Clone the repository:

```sh
git clone git@github.com:kylebarron/dotagents.git ~/github/kylebarron/dotagents
```

### Claude Code

Claude Code reads global instructions from `~/.claude/CLAUDE.md`. Make that file import `AGENTS.md`:

```sh
mkdir -p ~/.claude
echo '@~/github/kylebarron/dotagents/AGENTS.md' > ~/.claude/CLAUDE.md
```

Use an import, not a symlink: Claude Code's edit tools refuse to write through a symlink, so an agent could not save a new rule.

To pull changes at the start of every session, add this hook to the `hooks` object in `~/.claude/settings.json`:

```json
"SessionStart": [
  {
    "hooks": [
      {
        "type": "command",
        "command": "git -C ~/github/kylebarron/dotagents pull --ff-only --quiet >/dev/null 2>&1 || true",
        "timeout": 10
      }
    ]
  }
]
```

If `SessionStart` already has entries, add this one to its list.

### Codex

Codex reads global instructions from `~/.codex/AGENTS.md`:

```sh
mkdir -p ~/.codex
ln -s ~/github/kylebarron/dotagents/AGENTS.md ~/.codex/AGENTS.md
```

## Changing the instructions

Agents change `AGENTS.md` on a branch and open a pull request. A merged change reaches each machine at its next Claude Code session through the `SessionStart` hook.

## Keeping it public

The repository is public. `AGENTS.md` tells agents to write only public information in it, and GitHub push protection rejects pushes that contain known kinds of secrets.
