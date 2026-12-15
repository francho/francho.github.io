@.github/copilot-instructions.md

## Claude Code

The shared AI configuration lives in `.github/` and is used by both GitHub Copilot and Claude Code. Edit it there, never duplicate it:

- `.github/copilot-instructions.md` is imported above. Wherever it says "Copilot", it applies to Claude too.
- `.claude/skills` is a symlink to `.github/skills`.
- `.claude/rules/gatsby.md` is a symlink to `.github/instructions/gastby.instructions.md`. Its frontmatter scopes it with `applyTo` (Copilot) and `paths` (Claude); keep both in sync.

Skills use Copilot tool names. Translate them as follows:

- `fetch_webpage`: use `WebFetch` for pages. For raw JSON APIs and image downloads, use `curl` through `Bash`.
- "Use tool: `<skill-name>`": invoke that skill with the `Skill` tool.
- "Read-only subagent": use the `Explore` agent, or search directly when it only takes a few calls.
