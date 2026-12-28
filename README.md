# Skim Mode

Answers from Claude Code and other coding agents, without the wall of text. The answer comes first, then short chunks with clear headers, status dots, small diagrams and
red and green comparisons. The work stays the same; only the way it is written changes.

## Before and after
Question: "Should I use SQLite or Postgres for my small app?" (written by hand to show the format)

**Before**

> There are several factors to consider when choosing between SQLite and Postgres. SQLite is a file-based database that requires no server,
> which makes it simple to set up, while Postgres is a full client-server database with strong support for many users writing at the same
> time. If your application is small and runs on one machine, SQLite may be enough, although you should also think about future growth...

**After**

> 💡 **TL;DR:** Start with SQLite. Move to Postgres when several servers need the same data.
>
> ### ⚖️ Trade-offs
> - 🟢 **SQLite:** one file, nothing to run, easy backups.
> - 🟡 **Its limit:** only one write at a time.
> - **Postgres:** handles many writers, but you have to run a server.

## Works with
Two versions of the same rules:

| Where | File to use |
|---|---|
| Claude Code, in a terminal or inside an editor such as PyCharm | `skim-mode.md` |
| Codex (GPT), Antigravity (Gemini), Cursor, GitHub Copilot, JetBrains Junie, opencode and other tools that read [AGENTS.md](https://agents.md) | `other-agents/AGENTS.md` |

Some AIs follow the format more closely than others. Helper agents that Claude Code starts mostly keep their own writing style.

## Get it
```
git clone https://github.com/49tabsopen/skim-mode && cd skim-mode
```

The commands below are for Mac and Linux. On Windows, copy the same files by hand: `~` is your user folder, such as `C:\Users\you`.

## Install in Claude Code
**1.** In this folder, copy the style to where Claude Code looks for it:
```
mkdir -p ~/.claude/output-styles
cp skim-mode.md ~/.claude/output-styles/skim-mode.md
```
**2.** Restart Claude Code.

**3.** Type `/output-style Skim Mode`, or pick **Skim Mode** in `/config` under **Output style**. The command needs
Claude Code 2.1.269 or later. Either way turns it on for the project you are in.

To keep it on in every project, set `"outputStyle": "Skim Mode"` in `~/.claude/settings.json`, with the same capitals.

## Install in other agents
Most read a file called `AGENTS.md`. These commands add the rules to the end of yours and keep what is already there. Run once.

**One project, any of these tools:** in this folder, with your own project's path:
```
cat other-agents/AGENTS.md >> /path/to/your/project/AGENTS.md
```
**Every project, Codex:**
```
mkdir -p ~/.codex && cat other-agents/AGENTS.md >> ~/.codex/AGENTS.md
```
**Every project, Antigravity:**
```
mkdir -p ~/.gemini && cat other-agents/AGENTS.md >> ~/.gemini/AGENTS.md
```
Then start a new session. To remove it, delete everything from `# Skim Mode style` to the end of its example.

**Chat apps such as ChatGPT:** paste the text into custom instructions. It is about 3,000 characters, so it may not fit on every plan.

## Change it
It is one text file. In Claude Code, edit `~/.claude/output-styles/skim-mode.md` and restart. Elsewhere, edit your `AGENTS.md`.
- **Fewer emoji:** remove the "Header icons" and "Bullet icons" paragraphs.
- **Shorter still:** lower the number of bullets in rule 3.
- **Turn it off:** `/output-style default`. Delete the file to remove it.

## Good to know
- Claude Code has a built-in **Concise** style. Use that if you only want less text. Skim Mode is about layout: what your eye lands on first.
- It is an instruction, not a guarantee. Any AI can drift in long chats.
- Errors, failing tests and security warnings are meant to stay complete.
- It runs no code and sends nothing anywhere.

MIT licence.
