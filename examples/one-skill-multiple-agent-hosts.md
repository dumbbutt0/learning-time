# Concept Primer: One Skill, Multiple Agent Hosts

**Project:** Alexandrian Library

**Why this appeared:** You want `Learning Time` to guide Codex now without
making Codex, Claude, Ollama, or any future model the owner of the learning
process.

## Your starting model

Your central idea is sound:

> Write the learning rules once, then make different AI systems use them.

The unresolved part is how that one set of rules reaches systems that search
different folders or do not search for Agent Skills at all.

This is not mainly a model problem. It is a boundary problem between:

- The instructions your project owns
- The software that loads those instructions
- The model that follows them

## Learning goal

After this lesson, you should be able to explain:

- Why a canonical skill is different from a discoverable skill
- The difference between discovery, activation, and injection
- How copying creates configuration drift
- When a link is enough and when an adapter becomes useful
- Why a global hook is not a universal solution

## The core mental model

```text
Project-owned workflow
skills/learning-time/SKILL.md
              ↓
Host-specific delivery
link, copy, generated file, or runtime injection
              ↓
Agent host
Codex, Claude Code, or a custom application
              ↓
Model
interprets the instructions during the conversation
```

The model does not normally search your filesystem by itself. The **host** does
that work.

Codex and Claude Code are agent hosts: they manage conversations, tools,
permissions, files, and skill discovery. Ollama is primarily a model runtime.
A program using Ollama must decide what instructions to send to the model.

## Three actions that sound similar

### Discovery

Discovery means the host finds a skill and learns that it exists.

Usually, the host initially exposes only lightweight information such as the
skill's name and description.

### Activation

Activation means the host loads the full `SKILL.md` because the user requested
the skill or the description matched the task.

This is progressive disclosure: the complete rules consume conversation space
only when they are relevant.

### Injection

Injection means an application directly places instructions into a model's
conversation context.

Injection matters when the host has no automatic Agent Skills discovery. A
custom Ollama application, for example, could read the canonical skill and send
its instructions as system context.

These are separate operations:

```text
Discovery asks: “Does this workflow exist?”
Activation asks: “Should it be used now?”
Injection asks:  “How do its instructions reach the model?”
```

## Separate the claims

### Established by the open Agent Skills specification

- A skill is a directory with a required `SKILL.md`.
- The file contains metadata and instructions.
- `name` and `description` identify the skill and when it applies.

These claims describe the portable skill format.

### Current host-specific behavior

- Codex searches repository `.agents/skills` locations.
- Claude Code searches project `.claude/skills` locations.
- Current Codex and Claude Code documentation both describe support for
  symlinked skill directories.
- Ollama's Modelfile supports a `SYSTEM` instruction, but Ollama's documentation
  does not define automatic Agent Skills folder discovery.

These facts can change as the products change.

### Recommendation

Maintain one model-neutral skill as the source of truth. Add the smallest
host-specific mechanism needed to deliver it.

This is an architectural recommendation, not a rule in the Agent Skills
specification.

### Alexandrian Library project choice

The current canonical location is:

```text
skills/learning-time/SKILL.md
```

We chose this location because it does not belong to one provider. Neither the
open specification nor an agent host requires the project to use it.

## What each host currently needs

| Host | Automatic project discovery | Possible delivery |
|---|---|---|
| Codex | `.agents/skills/<name>/SKILL.md` | Link or copy the canonical skill |
| Claude Code | `.claude/skills/<name>/SKILL.md` | Link or copy the canonical skill |
| Custom Ollama application | Defined by the application | Read and inject the canonical instructions |

The portable content may remain the same even though delivery differs.

This is why replacing Codex with another host should not require rewriting the
learning philosophy. It should require changing the delivery boundary.

## Three filesystem strategies

### 1. Independent copies

```text
skills/learning-time/SKILL.md
.agents/skills/learning-time/SKILL.md
.claude/skills/learning-time/SKILL.md
```

**Makes easier:**

- Understanding the folder layout
- Supporting hosts that cannot follow links
- Giving each host a completely different file

**Makes harder:**

- Knowing which copy is authoritative
- Keeping edits synchronized
- Proving that every host follows the same rules

The common failure is configuration drift:

```text
Canonical skill: version 3
Codex copy:      version 3
Claude copy:     version 1
```

Claude is not confused about which file to read. It confidently reads the old
file in the location it discovers. The humans are confused because they believe
all three files represent the same workflow.

### 2. Links to one canonical directory

```text
skills/learning-time/
              ↑
    ┌─────────┴──────────┐
.agents/skills/      .claude/skills/
learning-time        learning-time
```

Both discovered paths lead to the same directory. Editing the canonical
`SKILL.md` therefore changes what both hosts discover.

**Makes easier:**

- Maintaining one source of truth
- Reviewing one meaningful diff
- Preventing ordinary copy drift

**Makes harder:**

- Moving the canonical directory without breaking links
- Using environments where link handling differs
- Adding different host-specific contents to the same linked skill

For this project, which currently runs inside WSL, links are a reasonable
candidate. If the repository must also work through native Windows tooling,
link behavior should be tested in that environment before it becomes a project
requirement.

### 3. Generated host files

A future tool could read the canonical skill and produce host-specific output:

```text
canonical skill
      ↓ generator
Codex form + Claude form + application prompt
```

**Makes easier:**

- Adding host-specific metadata
- Checking generated files for consistency
- Supporting hosts with incompatible formats

**Makes harder:**

- Building and maintaining the generator
- Deciding when regeneration occurs
- Preventing people from editing generated output

Generation becomes valuable when real incompatibilities appear. Building it
before those differences exist would add machinery without solving a current
problem.

## A link is not the same as an adapter

In this project, **host adapter** can mean any thin boundary that translates
project-owned instructions into something a host understands.

That term is our vocabulary, not a standard Agent Skills term.

A link is the simplest possible adapter because it translates only a location:

```text
“Codex, look here” → canonical skill directory
```

A more complex adapter might translate metadata, invocation syntax, or runtime
messages. We do not need that complexity merely because another model exists.
We need it only when another host requires different behavior.

## Portable core versus host extension

Consider a Claude-specific skill setting:

```yaml
context: fork
```

Claude Code documents this as a way to run a skill in a forked subagent. That
does not make it part of the portable core.

A weak design assumes every host will interpret the field identically.

A stronger design separates:

- **Portable intent:** Use `Learning Time` to preserve user reasoning.
- **Host extension:** Claude may run a particular task in a forked context.
- **Project decision:** Whether that host-specific behavior is desirable.

The portable skill should contain behavior every intended host can understand.
Host-only extensions should be isolated when the project actually needs them.

## Why a global hook does not solve portability

A hook reacts to an event in a particular host. The event names, configuration
files, inputs, and outputs belong to that host.

There is no single hook file that every agent system is required to execute.

For static instructions that should appear in every session:

- Codex provides `AGENTS.md`.
- Claude Code provides `CLAUDE.md`.
- A custom Ollama application controls its own initial context.

Hooks are more appropriate when something must happen at a lifecycle event,
such as collecting dynamic context or enforcing a command policy.

Using separate global hooks to load the same static skill would move the
portability problem into several hook configurations. It would not eliminate
the problem.

## Weak and strong ownership

### Weak ownership

```text
Codex owns one learning prompt.
Claude owns another learning prompt.
The Ollama model contains a third prompt.
```

Changing providers now changes the project's learning behavior.

### Stronger ownership

```text
Alexandrian Library owns Learning Time.
Each host owns only the method used to receive it.
Models remain replaceable workers.
```

This is the same separation you want for the larger Library: your research and
learning process should survive changes in model providers.

## Current recommendation for review

For the present project:

1. Keep `skills/learning-time/` canonical and model-neutral.
2. Use host-supported directory links when you decide to expose the skill to
   Codex or Claude Code.
3. Do not build a generator until a real host incompatibility requires one.
4. Treat Ollama support as a future application-integration decision, not as
   another folder to create now.
5. Keep hooks outside this decision unless a concrete lifecycle action must be
   enforced.

This is a recommendation for discussion. No exposure paths, links, hooks, or
generators have been created.

## Optional prediction question

Suppose the canonical skill stays provider-neutral, but later you want Claude
to add dynamic context before the lesson begins.

Where should that new behavior belong?

<details>
<summary>Reveal one defensible answer</summary>

Keep the learning rules in the canonical skill. Put the dynamic-context
mechanism in a Claude-specific adapter or configuration because the mechanism
belongs to that host.

The purpose may remain portable even when the mechanism is not.

</details>

## Questions for your review

- Do you agree that Alexandrian Library, rather than an agent host, should own
  the canonical learning process?
- For the current WSL project, do links provide enough portability, or do you
  value ordinary copied files more than automatic synchronization?
- What real host difference would be serious enough for you to approve a
  generated adapter?

You do not need to answer all three before returning to the main Library work.

## What this primer does not cover

- Creating `.agents/skills` or `.claude/skills`
- Testing links across Windows, WSL, and Git
- Writing a host adapter or generator
- Designing the Library's future provider interface
- Comparing model quality or instruction-following reliability
- Installing, publishing, or distributing the skill

Those are separate decisions.

## Source status

- The portable structure claims are based on the open Agent Skills
  specification.
- Codex and Claude Code discovery and link behavior are based on current
  official product documentation.
- Ollama behavior is based on its current Modelfile reference.
- `skills/learning-time/` and the term “host adapter” are Alexandrian Library
  project choices.
- Host behavior should be reverified before exposure or automation is
  implemented.

**Last verified:** 2026-07-25

## Sources

- [Open Agent Skills specification](https://agentskills.io/specification)
- [OpenAI: Build skills](https://learn.chatgpt.com/docs/build-skills)
- [OpenAI: AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- [Anthropic: Extend Claude with skills](https://code.claude.com/docs/en/skills)
- [Anthropic: How Claude remembers your project](https://code.claude.com/docs/en/memory)
- [Anthropic: Hooks reference](https://code.claude.com/docs/en/hooks)
- [Ollama: Modelfile reference](https://docs.ollama.com/modelfile)
