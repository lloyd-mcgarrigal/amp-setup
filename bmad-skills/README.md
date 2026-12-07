# BMAD skills for Amp

26 BMAD skills and their two `bmod-*` metadata directories, vendored from
[BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) revision
`61e01f82644c4bb533750cfa0d6d61ab61d2cc9b` (Method and Core Tools modules).

Install each skill directory, plus `BMAD-LICENSE` and `BMAD-TRADEMARK.md`, at the
root of your Amp personal skills repository (`amp clone user-skills`). Keep the
original directory names: BMAD uses them as runtime identifiers.

Local changes from upstream:

- Each skill's `description` asks agents to load it only when the user explicitly
  asks for it, instead of upstream's general task triggers.
- Each skill has an `AMP.md` integration note, and its `SKILL.md` points to it.
- The Method module's minimum hub version is `6.13.0-next`, matching the hub in
  the same revision.

Upstream runtime code is unchanged. `BMAD-LICENSE` and `BMAD-TRADEMARK.md` keep
the upstream legal notices.
