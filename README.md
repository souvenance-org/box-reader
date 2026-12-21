# Box reader

An [Agent Skill](https://agentskills.io) that reads a [Souvenance](https://sunshine-it.eu/souvenance/) Box and answers from it. It tells the agent
how a Box says things ("is a", "is a kind of", values, relation words, sentences and rules), and what to trust: a fact
with a source, a thing a person checked, and a thing whose **Checked** is no, which a model wrote from memory.
Cite as: Bas Meijer, *box-reader*, Zenodo, [doi:10.5281/zenodo.25503478](https://doi.org/10.5281/zenodo.25503478) (all versions).

It goes with [box-maker](../box-maker), which makes a Box, and with [box-cli](../box_cli), whose `mcp` command gives
the agent the tools to look things up in one. To try it, ask about one of the Boxes in [box-examples](../box-examples).

## Install

### With Claude

**[Add box-reader and box-maker to Claude](https://claude.ai/new?q=Install%20the%20box-reader%20and%20box-maker%20skills%20from%20https%3A%2F%2Fgithub.com%2Fsouvenance-org%2Fbox-reader)**

The link opens Claude with the request written for you. Send it, and Claude puts both skills up for you to save.
Nothing is added to your account until you save it. [box-maker](../box-maker) makes a Box about a topic: the two go together.

If the link does not fill in the request, send Claude this:

> Install the box-reader and box-maker skills from https://github.com/souvenance-org/box-reader

If your Claude cannot read GitHub or offer skills, install by hand.

### By hand

Copy this folder, keeping its name `box-reader`, to where your agent looks for skills, then start a new session and ask
about a Box.

| Agent | Every project | One project |
|---|---|---|
| Codex, Copilot, OpenCode, Cursor | `~/.agents/skills/` | `.agents/skills/` |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |

- **Claude apps (claude.ai, desktop):** zip the folder and upload it under Settings › Capabilities › Skills.
- **ChatGPT:** Plugins › Skills › Add › Upload from your computer. Skills are on the Business, Enterprise, Healthcare
  and Edu plans, and a workspace's admin can switch uploading off. Not tried there yet.
- **Another agent:** if it does not read skills, tell it in its instructions file (often `AGENTS.md`) to read
  `box-reader/SKILL.md` before answering about a Box.

The skill is one file and needs nothing. It reads best with `box-cli` on the path (`pip install box-cli`) or the Box
tools below. Without either it reads the `.mem` as the zip it is.

`mcp` needs box-cli 0.1.3 or later (`pip install -U box-cli`); its `show` and `path` tools need 0.2.0 or
later. The skill describes a Box as Build 131 of the app writes it.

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

More for developers: <https://sunshine-it.eu/souvenance/developers/>
