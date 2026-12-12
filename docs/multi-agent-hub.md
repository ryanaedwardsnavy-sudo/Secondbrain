# Multi-agent hub setup

How to make the MacBook (M3, 16 GB) the home base where Claude, Codex, ChatGPT, and Gemini all read and write this one vault. The models run in the cloud; the Mac just holds the files and a small connector. Rules for the agents live in [`AGENTS.md`](../AGENTS.md).

```text
                ┌──────────── MacBook ────────────┐
Claude Code ──▶ │                                  │
Codex CLI   ──▶ │  ~/Secondbrain  (this repo)      │ ◀── Obsidian (you)
Gemini CLI  ──▶ │                                  │
                │  mcpvault (MCP) ◀── Claude Desktop, ChatGPT Desktop
                └──────────────┬───────────────────┘
                               │ Obsidian Git (auto commit + push)
                               ▼
                    GitHub: Secondbrain  ◀── @claude on your phone
```

Two kinds of access:

- **CLI agents** (Claude Code, Codex, Gemini CLI) run *in* the vault folder and read files directly. They pick up `CLAUDE.md`, `AGENTS.md`, and `GEMINI.md` on their own. No connector needed.
- **Desktop chat apps** (Claude Desktop, ChatGPT Desktop) can't see your disk, so they go through an MCP server, [mcpvault](https://github.com/bitbonsai/mcpvault), running locally.

## 1. Put the vault on the Mac

```bash
cd ~
git clone https://github.com/ryanaedwardsnavy-sudo/Secondbrain.git
```

Open `~/Secondbrain` as a vault in Obsidian. Install the community plugin **Obsidian Git** and set auto commit-and-sync to every 10 minutes, with pull on startup. That's what keeps GitHub, your phone, and every agent on the same copy.

Install Node.js 18 or later (`brew install node`); the connector and CLIs need it.

## 2. Claude Code

```bash
npm install -g @anthropic-ai/claude-code
cd ~/Secondbrain && claude
```

It reads `CLAUDE.md` automatically. Optional, so Claude Code can reach the vault from other project folders too:

```bash
claude mcp add obsidian --scope user -- npx -y @bitbonsai/mcpvault@latest ~/Secondbrain
```

## 3. Claude Desktop

Edit `~/Library/Application Support/Claude/claude_desktop_config.json` (Settings → Developer → Edit Config):

```json
{
  "mcpServers": {
    "obsidian": {
      "command": "npx",
      "args": ["-y", "@bitbonsai/mcpvault@latest", "/Users/YOUR_USERNAME/Secondbrain"]
    }
  }
}
```

Restart Claude Desktop. Use a full path; `~` doesn't expand here.

## 4. OpenAI Codex

```bash
npm install -g @openai/codex
cd ~/Secondbrain && codex
```

Codex reads `AGENTS.md` automatically. To reach the vault from other folders, add to `~/.codex/config.toml`:

```toml
[mcp_servers.obsidian]
command = "npx"
args = ["-y", "@bitbonsai/mcpvault@latest", "/Users/YOUR_USERNAME/Secondbrain"]
```

## 5. Gemini CLI

```bash
npm install -g @google/gemini-cli
cd ~/Secondbrain && gemini
```

It reads `GEMINI.md`, which points to `AGENTS.md`. To reach the vault from other folders, add to `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "obsidian": {
      "command": "npx",
      "args": ["-y", "@bitbonsai/mcpvault@latest", "/Users/YOUR_USERNAME/Secondbrain"]
    }
  }
}
```

## 6. ChatGPT Desktop

MCP connectors in ChatGPT need developer mode, and mcpvault's docs say that's limited to Team, Enterprise, and Education plans, not Plus. On Plus, use Codex (step 4) as your OpenAI agent. On a qualifying plan, add the connector under Settings → Connectors → Advanced → Developer mode.

## 7. First run for each agent

Paste this into each one the first time:

> Read AGENTS.md and CLAUDE.md in this vault. You're `<name>`. Then read wiki/index.md and every inbox. Tell me in three lines what you now know and where you'll write.

## 8. Phone

The GitHub flow in [`iphone-setup.md`](iphone-setup.md) already works: open an issue mentioning `@claude`. A laptop-only MCP server isn't reachable from claude.ai on mobile; that would need the vault served from a host on the internet, which is a later step and a bigger security decision.

## Checklist

- [ ] Vault cloned to `~/Secondbrain` and opened in Obsidian
- [ ] Obsidian Git installed with auto commit and sync on
- [ ] Node 18+ installed
- [ ] Claude Code runs in the vault
- [ ] Claude Desktop config added and restarted
- [ ] Codex runs in the vault
- [ ] Gemini CLI runs in the vault
- [ ] ChatGPT: Codex instead, or a connector on a qualifying plan
- [ ] First-run prompt pasted into each agent
- [ ] Re-read the boundaries in `AGENTS.md` §6: no work or government material
