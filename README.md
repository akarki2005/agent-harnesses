# agent-harnesses

Folder templates that turn a coding agent into a specific kind of coach. Each one is plain markdown: rules for the agent, plus files where it keeps state between sessions.

| Template | Use it for |
| --- | --- |
| [learning](learning/) | a course or a self-study subject |

To use one, copy its folder into a private repo and follow its `SETUP.md`.

The rules live in `AGENTS.md`, which many coding agents read. `CLAUDE.md` imports it for Claude Code, the only agent tested so far.

Inspired by Jane Street's [socratic-tutor](https://github.com/janestreet/agent_skills/tree/HEAD/socratic-tutor).
