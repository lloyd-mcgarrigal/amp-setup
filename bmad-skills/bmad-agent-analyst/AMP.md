# BMAD in Amp

This integration note takes precedence over the upstream instructions where they differ.

## Selection and scope

Global availability is not a request to adopt the whole BMAD process. Use a relevant technique within the user's requested task; ask before introducing a broader workflow, new stages, or assumptions they have not agreed to. A skill's handoff is not authorization to expand scope, publish, deploy, or change account settings. Follow the user's communication preferences over persona defaults.

## Runtime paths

Amp serves global skills in read-only, revision-suffixed directories. BMAD requires ordinary sibling directory names for its module discovery, dependencies, and customization files. Do not execute BMAD runtime scripts against those revision-suffixed directories or modify the served cache.

Use a clean checkout of this user's Amp User Skills repository as the runtime source. The canonical checkout is `~/.cache/amp/repositories/ampcode.com-user-skills`. If absent, run `amp clone user-skills ~/.cache/amp/repositories/ampcode.com-user-skills`. Before reuse, fetch `origin` and verify the checkout is clean and at `origin/main`. Do not reset, switch, or overwrite someone's local work or unpushed commits; if it differs, clone into a fresh temporary directory with `amp clone user-skills <new-empty-directory>` and use that for this session. Report a clone/authentication failure instead of falling back to an npm installer.

Read this skill's `SKILL.md` from that checkout to ensure its instructions match its runtime. For this session, bind `{skill-root}` to `<checkout>/<frontmatter-name>`, `{skill-name}` to the frontmatter name, and BMAD's skills search `--root` to `<checkout>`. Reuse that same checkout for BMAD handoffs. These paths point to the globally installed source, not the application. Keep shell working directories and `{project-root}` on the user's actual project.

## Project initialization and updates

Global skill installation does not initialize projects. If there is no `_bmad/`, use the current project directory as the proposed project root and offer BMAD setup before a workflow requiring it. Setup writes project-local `_bmad/` configuration and runtime scripts, and uses `_bmad-output/` by default. Ask for the configuration answers requested by upstream setup; do not silently initialize every project where the skill is available.

`uv` and Python 3.11+ are required. Do not run `npx skills add`, `npx skills update`, installer scripts, or global cleanup commands from upstream instructions for this Amp-managed copy. Changes to installed skills belong in the User Skills repository and require the user's publication authorization. Read-only status checks may contact upstream to check versions; an available update is not permission to install it.

For upstream instructions that open an HTML file using a desktop command, offer the existing portal helper or the in-chat alternative in an orb; do not tell the user an orb-local file opened on their computer.
