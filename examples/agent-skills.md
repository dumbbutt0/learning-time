# Concept Primer: Agent Skills

**Project:** Alexandrian Library

**Why this appeared:** You are creating `Learning Time`, a reusable agreement-first
engineering workflow, and want it to work beyond one model or coding agent.

## Your starting model

You already understand the central idea: a skill is a durable set of rules that
changes how an agent works with you.

The open questions were:

- What is YAML?
- Do skill names and rule order matter?
- What does it mean to expose a skill?
- Can one skill work with Codex, Claude, and Ollama?
- Does learning calibration create a new skill file for every question?

## The core mental model

An Agent Skill is a small instruction package. It is not the model itself.

```text
Skill package              Agent host                  Model
rules and resources  →  finds and loads skill  →  follows instructions
```

These are three separate responsibilities:

- The **skill** describes a reusable workflow.
- The **agent host** discovers the skill, decides when to load it, and provides
  tools.
- The **model** interprets the loaded instructions during the conversation.

This distinction explains why the same skill content can be portable while its
installation location varies between products.

## What is inside a skill?

The minimum standard structure is:

```text
learning-time/
└── SKILL.md
```

A larger skill may optionally contain:

```text
learning-time/
├── SKILL.md
├── references/
├── scripts/
└── assets/
```

`SKILL.md` has two parts:

```md
---
name: learning-time
description: Guide engineering through user-first reasoning and agreement.
---

# Learning Time

The actual workflow instructions begin here.
```

The text between the `---` markers is **YAML frontmatter**. YAML is simply a
structured way to write labels. Here it gives the agent:

- `name`: the skill's stable identifier
- `description`: what the skill does and when it should be considered

The Markdown below the labels contains the full rules.

## How loading works

Skills use progressive disclosure:

```text
Agent starts
    ↓
Reads skill name and description
    ↓
User request matches the description
    ↓
Reads the full SKILL.md
    ↓
Reads optional references only if needed
```

This is why the description matters so much: it is the agent's first clue that
the skill is relevant.

### Weak and strong descriptions

A description can be broad across fields while remaining specific about its
behavior and trigger.

Weak:

```yaml
description: Helps users learn.
```

This does not tell the host what the skill actually does or when it should be
used.

Stronger and still domain-neutral:

```yaml
description: Guide users through active learning by identifying their current
  mental model, separating facts from interpretations and choices, and using
  the simplest useful explanation or exercise. Use when a user wants to build
  understanding while working through a real problem in engineering, science,
  literature, or another field.
```

The stronger version is not limited to one subject. It is specific about the
learning behavior and the situation that should activate it.

A reusable pattern is:

```text
Guide [audience] through [method] by [important behaviors].
Use when [recognizable trigger or situation].
```

## Do naming and order matter?

### Naming

Separate the kinds of claims being made:

- **Required by the open specification:** Use a skill directory containing
  `SKILL.md`, include valid `name` and `description` metadata, and match the
  `name` to the directory.
- **Recommended for portability:** Follow the open specification even when a
  particular host provides additional defaults or extensions.
- **Chosen by this project:** Keep the model-neutral source under
  `skills/learning-time/`.
- **Host-specific:** Place or reference the skill in a directory that the
  intended host discovers.

### Order

Rule order is not executable like Python statement order, but it affects
clarity and consistency.

A useful order is:

```text
Identity and purpose
    ↓
Non-negotiable rules
    ↓
Adaptation and defaults
    ↓
Workflow
    ↓
Exceptions and optional branches
    ↓
Failure patterns and success criteria
```

Put an exception beside the rule it modifies. Use numbered steps only when
sequence matters, and bullets for choices or signals.

## What does “expose the skill” mean?

Expose means **make the skill discoverable to an agent host**. It does not mean
publish it online.

### Host-specific discovery

The paths below reflect currently documented product behavior. They may change
independently of the portable Agent Skills format.

Different hosts scan different project locations:

| Host | Project discovery location |
|---|---|
| Codex | `.agents/skills/learning-time/SKILL.md` |
| Claude Code | `.claude/skills/learning-time/SKILL.md` |
| Ollama alone | No automatic Agent Skills project folder |

Your model-neutral source can remain:

```text
skills/learning-time/SKILL.md
```

Codex and Claude can receive a link or synchronized copy in the location each
host scans. A custom application using Ollama would read the canonical skill
and include its instructions when starting the conversation.

Ollama is primarily a model runtime. If Codex, Claude Code, or another agent
host runs an Ollama model, the host—not Ollama—can manage the skill.

## Where does learning calibration live?

The skill file contains the stable **rules for calibration**. It should not
change after every question.

```text
SKILL.md
“Make estimates visible, concept-specific, and user-correctable.”
                    ↓
Current conversation
“Files seem familiar; streaming seems new. Is that accurate?”
```

The working estimate lives in the conversation. It is formed from:

- What the user explicitly says
- What the user can currently explain, predict, or apply
- A visible assumption from the model
- The user's correction or confirmation

It is not a permanent grade. It should not silently create a new file, score,
or psychological profile.

If persistent learning history becomes valuable later, that would be a
separate, user-approved project feature—not another copy of the skill.

## Example and counterexample

### Good use

The user asks where a transcript-reading function should live. `Learning Time`
causes the agent to discuss responsibilities and tradeoffs before writing code.
The user approves one function, and the agent implements only that unit.

### Counterexample

The agent sees `Learning Time`, decides the user is a permanent beginner, asks
for a quiz before every change, and creates a new competency file after each
answer.

That violates the skill. The goal is adaptive collaboration, not automated
grading.

## Optional prediction question

Imagine the canonical skill changes, but Claude Code still uses an old copied
version under `.claude/skills`.

Before reading further, predict the failure.

<details>
<summary>Reveal</summary>

Claude and Codex may follow different versions of the supposedly shared
workflow. This is configuration drift. A link or deliberate synchronization
process prevents it.

</details>

## Return to the project

Your current design separates:

1. The portable `Learning Time` rules
2. Product-specific discovery locations
3. Temporary, user-correctable calibration during a conversation
4. Any future persistent learning system

That separation lets the learning contract remain stable while models, agent
hosts, and project features evolve independently.

## What this primer does not cover

- Installing the skill into Codex or Claude Code
- Designing the future provider adapter
- Persisting a learner profile
- Evaluating how consistently different models follow the skill

Those are separate engineering decisions.

## Source status

- Skill structure and naming claims come from the open Agent Skills
  specification.
- Host discovery paths come from current Codex and Claude Code documentation.
- The canonical `skills/` directory is an Alexandrian Library project choice.
- Host-specific behavior should be reverified before installation is automated
  or published.

**Last verified:** 2026-07-25

## Sources

- [Open Agent Skills specification](https://agentskills.io/specification)
- [OpenAI: Build skills](https://learn.chatgpt.com/docs/build-skills)
- [Anthropic: Agent Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
- [Ollama: Modelfile reference](https://docs.ollama.com/modelfile)
