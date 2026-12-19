# AGENTS.md

## What this is

The owner's personal skills, laid out by the [Agent Skills
specification](https://agentskills.io/specification). Each top-level directory
with a `SKILL.md` is one skill. [README.md](README.md) covers installation.

## Commands

[Scripts](script/) follow GitHub's "Scripts to Rule Them All" layout and can be
run from anywhere. Each script's header comment is its `-h` output, so keep it
accurate.

Tools are pinned by [mise](https://mise.jdx.dev) in `mise.toml` and `mise.lock`.
Install them once with `mise install --locked`.

- To verify a change, use `script/test`. CI and the pre-push hook run it.
- `mise exec -- passdown fix .` formats Markdown.
- `mise exec -- prek install` installs the git hooks defined in
  [prek.toml](prek.toml).

The other scripts act on the real home directory. To test them, set `HOME` to a
temporary directory.

## Skills

Follow the [specification](https://agentskills.io/specification).

- `name` matches the directory: lowercase letters, numbers and single hyphens.
- `description` says what the skill does and when to use it, in at most 1024
  characters.
- Order frontmatter fields as the specification lists them. Quote a string only
  when YAML needs it.
- Set `license: MIT` and `metadata.author: Elijah Passmore`.
- Keep `SKILL.md` short, well under 500 lines. Move detail into files one level
  below it, linked by relative path.
- Keep a skill client-neutral. When one skill needs another, write "Use the
  `skill-name` skill", never client-specific syntax such as `/skill-name`.
- End with a "Primary references" section when a skill relies on outside
  documentation: one link per bullet, to current official docs, labelled with
  the source and page title.

## Writing style

Applies to skills, code comments, commit messages, and any prose you add (docs,
READMEs, this file).

- Aim for brutal simplicity. Say the thing in the fewest words that still carry
  it. Cut any sentence that does not change what the reader does.
- Describe things in general terms. Don't list the skills, files, tools or
  scripts; lists go stale.
- No em-dashes. Use a period, a comma, or parentheses.
- Plain ASCII only. No smart quotes, no arrows, no box-drawing or decorative
  characters. A hyphen is a hyphen.
- Comment on why, not what. The code already says what it does.
- No filler. Drop "simply", "just", "basically", "of course", "note that", and
  similar throat-clearing.
- State facts flat. Skip hype words like "powerful", "seamless", "robust".
- One idea per sentence. Short sentences over long ones joined by commas.
