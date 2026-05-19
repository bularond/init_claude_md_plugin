---
name: lang
description: Initialize a language-specific CLAUDE.md in the current working directory by copying from a prebuilt template. Use when the user types `/lang <lang_name>` (e.g. `/lang python`, `/lang test`).
---

# /lang — initialize language-specific CLAUDE.md

When invoked with `/lang <lang_name>`, copy the template `templates/<lang_name>.md` (relative to this SKILL.md) to `./CLAUDE.md` in the current working directory.

## Steps

1. Resolve the template path: `<this-skill-dir>/templates/<lang_name>.md`. The skill directory is the directory containing this SKILL.md file.
2. If `<lang_name>` was not provided, list the available templates (filenames in `templates/` without the `.md` extension) and ask the user which one to use.
3. If the template file does not exist, list the available templates and tell the user that `<lang_name>` is not available yet.
4. If `./CLAUDE.md` already exists in the current working directory, ask the user before overwriting it.
5. Copy the template to `./CLAUDE.md` (use the `cp` shell command or read+write).
6. Confirm to the user which template was used and the destination path.

## Arguments

- `<lang_name>` — the language name. Must match a template filename in `templates/` without the `.md` extension. Examples: `test`, `python`, `rust`.
