# Outlier Skills

Claude Code skills for the Outlier Unity project. Releases only: grab a zip from the Releases page.

## Skills

| Skill | What it does |
| --- | --- |
| `outlier-architecture` | How games are built on the shared loop, manager and formatter base classes. Read before writing a new game. |
| `outlier-migrate-intervention` | Moves an older game onto those base classes without changing what it sends or how it plays. |
| `outlier-api` | Reference for the backend routes: auth, request bodies, responses and gotchas. |
| `outlier-analytics` | Maps where each game sends analytics and where tracking can be added cheaply. |
| `outlier-docs` | Writes project docs in the house style. |
| `outlier-pr` | Writes pull request descriptions in the team format. |
| `outlier-review` | Reviews a branch or PR for this project's usual traps and reports ranked findings. |
| `outlier-verify` | Proves a change works: full compile, console checks, scene checks and a play-through. |
| `outlier-hipaa-audit` | Audits the client and backend against HIPAA technical safeguards. |

## Install

1. Download and unzip the latest release.
2. Copy the skill folders into your project's `.claude/skills/` (or `~/.claude/skills/` for all projects).
3. Restart Claude Code.

The skills assume the Outlier Unity project layout, so they are only useful inside it.
