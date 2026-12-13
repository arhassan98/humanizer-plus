# Humanizer Plus

Humanizer Plus is a writing skill for AI agents. It edits prose that sounds stiff, repetitive, or overly polished while keeping the writer’s meaning and voice. Use it for emails, articles, academic writing, documentation, or everyday messages.

The skill follows the [Agent Skills standard](https://agentskills.io/specification). It has no model-specific dependencies. You can install it in an agent that supports skills, or use its standalone instructions in an ordinary chat or API-based agent.

It includes guidance for English, German, and Arabic (including Egyptian Arabic), and adapts to other languages. Give it a sample of your writing if you want it to match your style.

## Install

### Coding agents

If you have Node.js, use the [skills CLI](https://github.com/vercel-labs/skills) to install it from GitHub:

```sh
npx skills add arhassan98/humanizer-plus --skill humanizer-plus
```

Choose the agents and installation scope when prompted. Add `-g` for a user-level installation. See the [installer’s agent list](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) for supported tools and directories.

This works with skill-aware versions of Codex, Claude Code, Cursor, GitHub Copilot, Gemini CLI, Windsurf, OpenCode, Cline, Roo Code, Antigravity, Kiro, and other supported agents. You can also copy the entire skill folder into your agent’s documented skills directory without using Node.js.

### Claude on web or desktop

Download the repository ZIP from GitHub, extract it, and rename the extracted folder to `humanizer-plus` if necessary. ZIP that folder and upload it using Claude’s custom skill settings. See [Claude’s instructions](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### ChatGPT, Gemini, Grok, DeepSeek, local models and custom agents

Open [PROMPT.md](PROMPT.md) and paste its contents into the conversation before supplying your text. You can also put the instructions in a custom assistant, project, or API instruction field if your platform supports it. The standalone prompt includes the editing guidance and does not rely on access to other files.

This is prompt-based use, not a claim that every chat app supports native skill installation. File editing and automatic activation depend on the host. See [COMPATIBILITY.md](COMPATIBILITY.md) for details.

## Use it

Ask your agent:

```text
Use Humanizer Plus to make the following email sound natural.
Preserve the meaning and return only the final text.

[Paste your email here]
```

In Codex, you can invoke `$humanizer-plus` explicitly. Other skill-aware agents may use a different command or load the skill automatically.

| Mode | When to use it |
| --- | --- |
| Light | The draft needs a few edits. |
| Standard | The writing feels generic or awkward. |
| Deep | Whole paragraphs need restructuring. |
| Audit | You want suggestions without changing the source. |
| Voice match | You want the result to follow your own writing style. |

## Examples

**English**

Before: The team conducted a comprehensive investigation, ultimately identifying an issue that could potentially cause delayed uploads in some cases.

After: The team investigated and found an issue that could delay some uploads.

**German**

Before: Hiermit möchte ich höflichst um die Mitteilung bitten, ob bezüglich meiner Bewerbung bereits neue Informationen vorliegen.

After: Ich möchte mich erkundigen, ob es Neuigkeiten zu meiner Bewerbung gibt.

**Arabic**

Before: أود أن أتقدم إليكم باستفسار حول ما إذا كانت هناك أي مستجدات بشأن طلبي.

After: أود الاستفسار عن أي مستجدات بشأن طلبي.

## How it works

The agent reads the source, identifies passages that could be clearer, rewrites them, and checks the result against the original. The skill covers 26 writing patterns, including needless introductions, exaggerated claims, repetitive sentences, and unnecessary formatting.

It preserves names, dates, figures, citations, quotations, and the degree of certainty in the original. When file editing is available, it leaves code, commands, URLs, and other protected content intact. A sentence that already works can stay exactly as it is.

The aim is better writing for readers. Humanizer Plus does not promise AI detector results or invent personal experiences, sources, or evidence.

## Files

- [SKILL.md](SKILL.md): instructions for agents that support skills.
- [PROMPT.md](PROMPT.md): self-contained version for chat apps and other models.
- [COMPATIBILITY.md](COMPATIBILITY.md): installation and usage by platform.
- [references/patterns.md](references/patterns.md): writing patterns and editing moves.
- [references/language-and-genre.md](references/language-and-genre.md): language and genre guidance.
- [references/evaluation.md](references/evaluation.md): 15 regression test cases and a scoring rubric.
- [agents/openai.yaml](agents/openai.yaml): optional Codex interface metadata.

The test cases are included for future evaluation. They have not yet been run as a cross-model behavioral benchmark. Results will vary with the model, its available tools, and the source text.

## Credits

Inspired by [blader/humanizer](https://github.com/blader/humanizer), an MIT-licensed project. Humanizer Plus is an independent implementation with its own guidance and examples, rather than an official version of that project.
