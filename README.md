# succinct-standards

# FOR HUMANS
- This exists because agents cause cognitive overload on humans. 
- We are not LLMs, we can't just tons of text on every output.
- This standard is trying to fix this behaviour and pace agentic developent correctly.

# FOR AGENTS
One instruction file, `AGENTS.md`, used as the global standard by every AI agent on my machine.

## Install (once per machine)

```bash
cd ~/Documents/succinct-standards
chmod +x install.sh
./install.sh --dry-run   # preview
./install.sh
```

`install.sh` links `AGENTS.md` into each agent's global location. Any existing file is backed up as `<file>.backup-<timestamp>`.

| Agent | Global file | How |
|---|---|---|
| Claude Code | `~/.claude/CLAUDE.md` | symlink |
| OpenAI Codex CLI | `~/.codex/AGENTS.md` | symlink |
| Gemini CLI / Antigravity CLI | `~/.gemini/GEMINI.md` | symlink |
| GitHub Copilot (VS Code agent mode, Copilot CLI) | `~/.copilot/copilot-instructions.md` | symlink |
| GitHub Copilot in JetBrains | `~/.config/github-copilot/global-copilot-instructions.md` | symlink |
| Cursor | `~/.cursor/rules/succinct-standards.mdc` | generated copy (re-run after edits) |

Agents with no global file (paste `AGENTS.md` once by hand):
- **Cursor:** also paste into Settings → Rules; file-based global rules are reported as unreliable in some versions.
- **ChatGPT:** Settings → Personalization → Custom instructions.
- **Claude desktop app:** Settings → personal preferences / custom instructions.

To remove the links: `./install.sh --uninstall`

## Edit

Edit `AGENTS.md` here. Symlinked agents pick up changes immediately; run `./install.sh` again to refresh Cursor.

## Publish to GitHub

With the GitHub CLI (`brew install gh`, then `gh auth login`):

```bash
cd ~/Documents/succinct-standards
git init -b main
git add .
git commit -m "Global agent standard"
gh repo create succinct-standards --public --source . --push
```

On a new machine:

```bash
git clone https://github.com/<your-user>/succinct-standards.git ~/Documents/succinct-standards
~/Documents/succinct-standards/install.sh
```

## Notes

- Locations were checked against third-party guides (December 2026). Tools change paths between versions; if an agent stops reading the file, check its docs.
- Claude Code also reads project `CLAUDE.md` files and Codex reads project `AGENTS.md` files; those add to this global file.
