# succinct-standards

# FOR HUMANS
- This exists because agents cause cognitive overload on humans. 
- We are not LLMs, we can't just tons of text on every output.
- This standard is trying to fix this behaviour and pace agentic developent correctly.

# FOR AGENTS
One instruction file, `AGENTS.md`, that gives all your AI coding agents the same global rules: short answers, sensible working habits, and clean git commits.

## Install

Works on macOS and Linux. Clone the repo somewhere permanent, because the agents will link to it:

```bash
git clone https://github.com/MuriloBelar/succinct-standards.git
cd succinct-standards
```

Read `AGENTS.md` and change anything that doesn't suit you. Then:

```bash
./install.sh --dry-run   # preview, changes nothing
./install.sh
```

**This replaces your current global instructions.** Existing files are kept as `<file>.backup-<timestamp>`; copy anything you still need into `AGENTS.md`. Existing symlinks are replaced without a backup, but the files they point to are not touched.

| Agent | Global file | How |
|---|---|---|
| Claude Code | `~/.claude/CLAUDE.md` | symlink |
| OpenAI Codex CLI | `~/.codex/AGENTS.md` | symlink |
| Gemini CLI / Antigravity CLI | `~/.gemini/GEMINI.md` | symlink |
| GitHub Copilot (VS Code agent mode, Copilot CLI) | `~/.copilot/copilot-instructions.md` | symlink |
| GitHub Copilot in JetBrains | `~/.config/github-copilot/global-copilot-instructions.md` | symlink |
| Cursor | `~/.cursor/rules/succinct-standards.mdc` | generated copy |

For these, paste the contents of `AGENTS.md` by hand:

- **Cursor:** Settings → Rules, as well as the generated file, which some versions reportedly ignore.
- **ChatGPT:** Settings → Personalization → Custom instructions.
- **Claude desktop app:** Settings → personal preferences / custom instructions.

## Customize

Edit `AGENTS.md` in your clone. Symlinked agents use the new version in their next session. For Cursor, run `./install.sh` again.

To keep your own version on GitHub, fork this repo and clone your fork instead.

## Update

```bash
git pull
./install.sh
```

## Uninstall

```bash
./install.sh --uninstall
```

This removes the links and the Cursor file. To restore your old instructions, rename the `.backup-<timestamp>` files back.

## Notes

- File locations were checked against third-party guides in December 2026. If an agent stops reading its file, check its docs, as paths change between versions.
- Project-level files, such as `CLAUDE.md` or `AGENTS.md` in a repo, still apply on top of these global rules.
