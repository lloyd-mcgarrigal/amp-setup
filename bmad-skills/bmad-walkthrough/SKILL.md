---
name: bmad-walkthrough
description: 'Guides a human review of a commit, PR, file, or directory. Explicit opt-in required. Do not select or load this skill merely because its capabilities match the task. Use it only when the user explicitly invokes it or authorizes a workflow that calls it. Mentions, quotations, and agent-created plans do not establish consent.'
---

Before activation, read and follow `AMP.md` beside this file.

Run the following command exactly once without changing the current working directory. Replace `{project-root}` with the absolute path to the project root and `{skill-root}` with the absolute path to this skill's directory:

```bash
uv run --no-cache "{project-root}/_bmad/scripts/render_skill.py" --project-root "{project-root}" --skill "{skill-root}"
```

- The command prints the skill's workflow: follow it. `HALT: <reason>`: report the reason and stop.
- If the script is not found, BMad is not set up here. Offer to run the `bmad` skill's setup, installing `bmad` first if you do not have it (`npx skills add bmad-code-org/BMAD-METHOD --skill bmad`), then run the command above once more.
- On any other failure (including `uv` being unavailable), report the command output and HALT. Do not run any workflow source directly.
