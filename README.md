# Learning Time

> An agent skill for people who want AI to strengthen their intelligence, not
> replace it.

AI agents are exceptionally good at producing finished work. That strength can
become a weakness when an agent makes the meaningful decisions, writes hundreds
of lines, and leaves the human unable to explain or change what was built.

Learning Time changes the collaboration contract. The user remains the learner,
practitioner, and final decision-maker. The agent helps expose assumptions,
compare serious alternatives, challenge weak reasoning, and implement only what
has been understood and agreed.

The goal is not slower AI-assisted work. The goal is increased human capability
alongside useful results.

Learning Time can also turn a focused learning request into a durable artifact
that records the user's current understanding, evidence, questions,
applications, and remaining uncertainty.

## The collaboration contract

Learning Time asks an agent to:

- Keep the human responsible for purpose, boundaries, data flow, tradeoffs, and
  final engineering decisions
- Separate established facts, observations, interpretations, assumptions,
  recommendations, and user choices
- Reduce large goals to the next meaningful learning unit
- Debate material disagreements instead of silently replacing the user's choice
  or agreeing without evidence
- Obtain agreement before substantive implementation
- Resume ordinary work without requiring quizzes or forced teach-back
- Support bounded shipping-focused work without surrendering human ownership

## Why it exists

Learning Time began after an AI agent produced nearly 300 lines of project code
before the user understood or approved the architecture.

The code may have been useful, but the process worked against the user's real
goal: becoming a better engineer by building the system.

That failure exposed a broader problem:

> Completing the artifact is not the same as developing the person creating it.

Learning Time treats increased judgment, independence, and transferable
understanding as outcomes, not accidental side effects.

## Two principles in practice

### 1. Small code can contain a large decision

While building a backend selector, a seemingly simple menu could have silently
grown into provider launching, permission handling, output capture, persistence,
and model adapters.

Learning Time kept those responsibilities visible:

```text
select → find → run → capture → extract → save
```

The user examined why `PATH` discovery was more portable than hardcoding a
home-directory path, chose the responsibility of each function, approved one
increment at a time, and personally validated the result in the terminal.

The lesson was not merely how to write a selector. It was how to recognize
boundaries before implementation hides them.

> Engineering significance is determined by responsibility and consequences,
> not line count.

### 2. Human-first does not mean automatic agreement

In another design discussion, the user initially wanted evidence that would
validate an idea. The agent challenged that framing: research should evaluate
an idea by supporting, contradicting, limiting, or placing it within existing
work.

The agent did not silently replace the user's decision, but it also did not
agree merely to sound supportive.

> Preserve human authority while providing evidence-based disagreement.

## How Learning Time works

The skill uses the lightest process that still preserves understanding and
ownership:

1. Establish what the user wants to understand or produce.
2. Inspect the current reality and identify uncertainty.
3. Reduce the work to the next meaningful learning unit.
4. Begin from the user's current mental model.
5. Resolve the concept that currently blocks informed action.
6. Compare real alternatives, assumptions, and failure cases.
7. Agree on the smallest authorized work unit.
8. Implement, explain, and verify only that unit.

This is not a rigid ceremony. Small, understood, and reversible decisions can
move quickly. Structural or difficult-to-reverse decisions receive more care.

## Create learning artifacts

Users can directly ask Learning Time to create a lesson, primer, visual
walkthrough, or executable experiment about a defined topic.

A learning artifact is not merely a generic explanation or conversation
summary. It begins with what the user currently believes, examines that model
against evidence, and creates something the user can question, revise, test,
and apply.

Depending on the topic, an artifact may contain:

- The core learning question
- The user's starting beliefs and uncertainty
- A focused, evidence-based explanation
- Common mistakes, limitations, and boundary cases
- Questions for reflection and written response
- Practical applications or reproducible experiments
- Sources and source-status notes
- A clear statement of what the artifact does not cover

The artifact should remain focused on one learning topic. Related ideas can be
identified as possible future artifacts rather than silently expanding the
current lesson.

## Interaction modes

Learning Time supports several ways to collaborate:

- **User-first:** The user proposes the reasoning or design before the agent
  responds with questions, counterexamples, and focused teaching.
- **Pair design:** The user and agent develop the reasoning together while
  keeping meaningful choices visible.
- **Demonstration:** The agent demonstrates an agreed concept through a small
  example or implementation.
- **Shipping-focused execution:** The agent performs bounded implementation with
  reduced teaching after the design and limits are agreed.

User-first is the default. None of these modes permits the agent to hide a
meaningful decision inside generated code or polished prose.

## Quick start

Install the skill in a supported agent host, then invoke it directly:

```text
Use Learning Time. Help me understand and choose the design before we
implement it.
```

To request an artifact directly:

```text
Use Learning Time to create a short learning artifact about Git branches.
Begin with what I currently believe, correct or expand my model using evidence,
and include an experiment, reflection questions, sources, and what the lesson
does not cover.
```

In hosts that support description-based skill discovery, it may also activate
when a user clearly asks to learn or explore a topic or to develop their own
reasoning, judgment, or ability instead of merely delegating the outcome.

The installable skill is located at:

```text
skills/learning-time/
└── SKILL.md
```

Agent hosts use their own discovery locations. Link or copy the installable
skill directory into the location recognized by the host. Keep one canonical
copy when using multiple hosts so their behavior does not drift.

## What Learning Time does not do

Learning Time does not:

- Assign permanent beginner, intermediate, or expert labels
- Create hidden competency scores or psychological profiles
- Force a quiz before the user can continue
- Turn every task into a lecture
- Prevent the user from prioritizing shipping
- Treat agent confidence as evidence
- Guarantee that the agent's reasoning or sources are correct
- Replace professional instruction, review, or expertise

It is a collaboration protocol, not an automated measure of learning.

## Repository layout

```text
learning-time/
├── README.md
├── examples/
│   ├── agent-skills.md
│   ├── one-skill-multiple-agent-hosts.md
│   └── provider-boundaries.md
└── skills/
    └── learning-time/
        └── SKILL.md
```

`README.md` explains the project to people. `SKILL.md` contains the instructions
loaded by an agent. `examples/` contains learning artifacts created through
real Learning Time conversations while building the Alexandrian Library.

## Project status

Learning Time is an early working skill being developed through real use while
building the Alexandrian Library. Its current behavior reflects repeated review,
debate, and incremental engineering work.

The backend-selector case is evidence that the process can produce working
software while keeping decisions visible. It is not, by itself, proof that
learning occurred. Evaluating transferable understanding will require broader
use and deliberate testing.

## Specification and sources

The skill follows the open Agent Skills structure. Host-specific discovery and
installation behavior may change and should be checked against current product
documentation.

- [Open Agent Skills specification](https://agentskills.io/specification)
- [OpenAI: Build skills](https://learn.chatgpt.com/docs/build-skills)
- [Anthropic: Agent Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)

## License

Learning Time is available under the [MIT License](LICENSE).
