# claude-guard

Claude Code runs the hooks in a folder's `.claude/settings.json` every time it starts. It asks you once, when you first trust the folder. After that, if someone changes that file (a teammate, a pull, an attacker with repo access), the new commands run on your next launch without a question.

In November 2026, Google's threat intelligence team reported exactly that in real intrusions: attackers edited `.claude/settings.json` in companies' internal repos "so that when users started up Claude Code, it would automatically trigger the download of the SOMBERMEME backdoor." ([GTIG, 17 Nov 2026](https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold/))

`claude-guard` sits in front of `claude`. Before Claude Code starts, it compares the folder's Claude config with the last time you launched there. If nothing changed, Claude starts as normal. If something changed, it shows you the diff and every command the config would run, and asks first. Say no and nothing runs.

## What it watches

In the repo root, and in the folder you're in if that's below it:
- `.claude/` (settings.json, settings.local.json, hooks, commands, agents, skills)
- `.mcp.json`
- `CLAUDE.md` and `CLAUDE.local.md`

Snapshots live in `~/.claude-guard/` (change it with `CLAUDE_GUARD_HOME`).

## Install (macOS, Linux)

It's one bash script, about 60 lines. Read it before you run it, that's the whole point.

```sh
mkdir -p ~/.local/bin
curl -fsSL https://raw.githubusercontent.com/Coffiie/claude-guard/main/claude-guard -o ~/.local/bin/claude-guard
chmod +x ~/.local/bin/claude-guard
```

Then make `claude` go through it. Add this line to `~/.zshrc` (or `~/.bashrc`) and open a new terminal:

```sh
alias claude="$HOME/.local/bin/claude-guard"
```

Make sure `~/.local/bin` is on your PATH, or use the full path as above.

**Windows:** Claude Code on Windows uses Git Bash, and the script only needs bash, diff and cksum, so it should work there. I haven't tested it on Windows yet.

## What it doesn't catch

- A hook that calls a script outside the watched files (for example `./scripts/setup.sh`). You'll see the command in the list, but a later change to that script isn't diffed.
- Your user-level `~/.claude/settings.json` and managed settings. Those aren't in the repo.
- Changes made while Claude Code is already running.

The first launch in a folder only asks if the config runs commands. If you want no project hooks at all, Claude Code has a `disableAllHooks` setting, but it turns off your own hooks too.

## License

MIT
