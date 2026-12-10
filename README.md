# Box reader

An [Agent Skill](https://agentskills.io) that reads a [Souvenance](https://sunshine-it.eu/souvenance/) Box and answers from it. It tells the agent
how a Box says things ("is a", "is a kind of", values, relation words, sentences and rules), and what to trust: a fact
with a source, a thing a person checked, and a thing whose **Checked** is no, which a model wrote from memory.

It goes with [box-maker](../box-maker), which makes a Box, and with [box-cli](../box_cli), whose `mcp` command gives
the agent the tools to look things up in one. To try it, ask about one of the Boxes in [box-examples](../box-examples).

## Install

Copy this folder, keeping its name `box-reader`, to where your agent looks for skills, then start a new session and ask
about a Box.

| Agent | Every project | One project |
|---|---|---|
| Copilot, OpenCode, Cursor | `~/.agents/skills/` | `.agents/skills/` |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |

- **Claude apps (claude.ai, desktop):** zip the folder and upload it under Settings › Capabilities › Skills.
- **Another agent:** if it does not read skills, tell it in its instructions file (often `AGENTS.md`) to read
  `box-reader/SKILL.md` before answering about a Box.

The skill is one file and needs nothing. It reads best with `box-cli` on the path (`pip install box-cli`) or the Box
tools below. Without either it reads the `.mem` as the zip it is.

`mcp` needs box-cli 0.1.3 or later (`pip install -U box-cli`). The skill describes a Box as Build 131 of the app
writes it.

## The Box tools (MCP)

The server is `box-cli mcp <folder>`, where the folder holds `.mem` files or unpacked Boxes (not the app's own boxes
folder). Give the folder as a full path: `~` is not expanded in a config file.

- **Claude Code:** `claude mcp add boxes -- box-cli mcp ~/Boxes`. For Claude Desktop, see box-cli's README.
- **Cursor** (`~/.cursor/mcp.json`) and **Copilot CLI** (`~/.copilot/mcp-config.json`):

  ```json
  {"mcpServers": {"boxes": {"type": "stdio", "command": "box-cli", "args": ["mcp", "/Users/you/Boxes"]}}}
  ```

- **Copilot in VS Code** (`.vscode/mcp.json`):

  ```json
  {"servers": {"boxes": {"type": "stdio", "command": "box-cli", "args": ["mcp", "/Users/you/Boxes"]}}}
  ```

- **OpenCode** (`opencode.jsonc`; versions before 2 leave out the `servers` level):

  ```json
  {"mcp": {"servers": {"boxes": {"type": "local", "command": ["box-cli", "mcp", "/Users/you/Boxes"]}}}}
  ```

## What is in it

| File | What |
|---|---|
| `SKILL.md` | How to look, what a thing is, facts, sentences and rules, what to trust, how to answer, the files |

The format it describes is [`box-fixtures/Format.md`](../box-fixtures/Format.md); where the two differ, that one is right.
The terms a Box adds to schema.org in its RO-Crate are defined at <https://w3id.org/souvenance/ns>.
