# OpenCode Skill Repos

Curated GitHub repositories that ship agent skills (`SKILL.md`) and can be used globally with OpenCode.

Verified on 2026-11-28 by counting `SKILL.md` files in each repository tree.

## Local status

No third-party skills are currently installed in this environment. The only active skill is OpenCode's built-in `customize-opencode`.

## Skill repositories

| # | Repository | SKILL.md files | Focus |
|---:|---|---:|---|
| 1 | [jshsakura/awesome-opencode-skills](https://github.com/jshsakura/awesome-opencode-skills) | 176 | OpenCode skills with auto-sync |
| 2 | [FrancoStino/opencode-skills-collection](https://github.com/FrancoStino/opencode-skills-collection) | 2449 | OpenCode plugin that downloads and updates skills |
| 3 | [harshahosur81/ag-opencode-skills](https://github.com/harshahosur81/ag-opencode-skills) | 330 | Development, security, cloud architecture |
| 4 | [wshobson/agents](https://github.com/wshobson/agents) | 185 | Portable skills, agents, commands for OpenCode/Claude/Codex/Cursor |
| 5 | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 864 | Curated Claude/OpenCode-compatible skills |
| 6 | [github/awesome-copilot](https://github.com/github/awesome-copilot) | 481 | Community skills, agents, instructions |
| 7 | [google/skills](https://github.com/google/skills) | 227 | Google products and technologies |
| 8 | [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 177 | Science, research, drug discovery |
| 9 | [anthropics/skills](https://github.com/anthropics/skills) | 20 | Official Anthropic agent skills |
| 10 | [obra/superpowers](https://github.com/obra/superpowers) | 15 | Agentic workflow methodology |
| 11 | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | 26 | Production-grade engineering skills |
| 12 | [android/skills](https://github.com/android/skills) | 42 | Android development |
| 13 | [zrt-ai-lab/opencode-skills](https://github.com/zrt-ai-lab/opencode-skills) | 30 | OpenCode skills: video/image generation, agent interop |
| 14 | [antongulin/opencode-skill-creator](https://github.com/antongulin/opencode-skill-creator) | 4 | Create, test, optimize OpenCode skills |
| 15 | [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 7 | Obsidian, Markdown, Bases, JSON Canvas |
| 16 | [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 34 | Scan skills for prompt injection and data exfiltration |
| 17 | [kedbin/opencode-skills](https://github.com/kedbin/opencode-skills) | 1 | Reusable OpenCode skills |
| 18 | [zenobi-us/opencode-skillful](https://github.com/zenobi-us/opencode-skillful) | 0 | OpenCode plugin for lazy-loading prompts |
| 19 | [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | 0 | Curated index of 1000+ agent skills |
| 20 | [malhashemi/opencode-skills](https://github.com/malhashemi/opencode-skills) | 0 | OpenCode skill collection |

## Install globally

Skill folders must contain `SKILL.md` in their own directory:

```text
~/.config/opencode/skills/<skill-name>/SKILL.md
```

Alternatively, OpenCode auto-loads external skills from:

```text
~/.claude/skills/<skill-name>/SKILL.md
~/.agents/skills/<skill-name>/SKILL.md
```

For whole repositories, clone them anywhere and register the path in `~/.config/opencode/opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "skills": {
    "paths": ["~/skills/awesome-opencode-skills", "~/skills/agent-skills"]
  }
}
```

Plugins are registered in the same file:

```json
{
  "plugin": ["FrancoStino/opencode-skills-collection"]
}
```

Quit and restart OpenCode after any config or skill change; config is loaded once at startup.

Scan third-party skills with [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) before installing them.
