# skills

Personal skills defined by the [Agent Skills
specification](https://agentskills.io/specification).

## Installation

Clone the repository into its own directory, then run the installer:

```bash
git clone https://github.com/eljpsm/skills.git \
  ~/.agents/repositories/eljpsm-skills
~/.agents/repositories/eljpsm-skills/scripts/install
```

The installer links each skill into `~/.agents/skills`, and makes them available
to Claude Code through `~/.claude/skills`. These skills install alongside skills
from other sources: the installer never replaces an existing skill with the same
name. It is safe to run again.

Pull updates and link any new skills with:

```bash
~/.agents/repositories/eljpsm-skills/scripts/update
```

## Supported clients

- [Codex](https://developers.openai.com/codex/skills) reads user skills from
  `~/.agents/skills` and follows symlinked skill directories.
- [Claude Code](https://code.claude.com/docs/en/skills) reads personal skills
  from `~/.claude/skills`.
- [OpenCode](https://opencode.ai/docs/skills) reads global skills from both
  `~/.agents/skills` and `~/.claude/skills`.
- [pi](https://pi.dev/docs/latest/skills) reads global skills from
  `~/.agents/skills` and `~/.pi/agent/skills`, and follows symlinked skill
  directories.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).
