# Compatibility

Humanizer Plus uses one core skill for all hosts. The following installation routes depend on the agent’s version and configuration; they are not claims of completed runtime testing.

## Native Agent Skills

Use `npx skills add arhassan98/humanizer-plus --skill humanizer-plus` after the repository is published. Select your agent in the installer. To select a single agent, use `-a` followed by its identifier; add `-g` for a user-level installation. Consult the current [agent list](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) for paths and supported identifiers.

| Agent | Installer identifier |
| --- | --- |
| OpenAI Codex | `codex` |
| Claude Code | `claude-code` |
| Cursor | `cursor` |
| GitHub Copilot | `github-copilot` |
| Gemini CLI | `gemini-cli` |
| Windsurf | `windsurf` |
| OpenCode | `opencode` |
| Cline | `cline` |
| Roo Code | `roo` |
| Antigravity | `antigravity` |

Other agents listed by the installer can use the same skill. For manual installation, copy the folder named `humanizer-plus`, including its `references/` directory, into the documented skill directory. The optional `agents/openai.yaml` provides Codex-specific interface metadata; other hosts can ignore it.

## Claude web and desktop

Package the skill folder as a ZIP and use Claude’s [custom skill upload](https://support.claude.com/en/articles/12512180-use-skills-in-claude), subject to account capabilities. The archive must contain a `humanizer-plus/` folder with `SKILL.md` inside it.

## Prompt-based agents

For ChatGPT, Gemini chat, Grok, DeepSeek, Perplexity, Microsoft Copilot chat, Mistral Le Chat, Qwen, local LLMs (Ollama, LM Studio), or custom API agents, use [PROMPT.md](PROMPT.md) as instructions. Paste the source separately and identify it as material to edit. For an API agent, put the instructions in the appropriate system or developer instruction field and supply source text as user data. If a host has its own skill loader, consult its documentation for native installation.

Prompt-based use requires only a model capable of following instructions. The skill cannot grant file access, change platform settings, or force automatic activation. The user must authorize any file edits through the host.

## Maintenance

`SKILL.md` and the writing guides in `references/` are the source of truth. Regenerate `PROMPT.md` when they change so chat-based agents receive the same guidance. The regression cases are separate maintenance material.
