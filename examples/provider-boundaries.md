# Concept Primer: Responsibility Boundaries in an AI Provider Interface

**Project:** Alexandrian Library

**Why this appeared:** A three-option backend selector grew into program
discovery, process execution, structured output capture, provider-specific
event parsing, error handling, and terminal display.

## Your starting model

You began with a direct and useful idea:

```text
1 = Codex
2 = Claude
3 = Ollama
```

A Python script could store the selected backend in a variable, find the
corresponding program, and run it.

That model was not wrong. It was the smallest useful starting point.

The important discovery was that "choose a backend" hides several decisions
that may change for different reasons:

```text
select
  ↓
find
  ↓
build command
  ↓
run
  ↓
capture events
  ↓
extract response
  ↓
display or save
```

The engineering question is no longer only how to make this sequence work. It
is how to keep one changing decision from spreading into every step.

## Core learning question

> Where should knowledge about a specific AI provider or agent host begin and
> end?

This is a question about **responsibility boundaries**.

A responsibility is a reason for a piece of the system to exist. A boundary
separates that responsibility from others so each can be understood and
changed without requiring knowledge of the whole system.

The significance of a boundary does not depend on how many lines of code it
contains. A three-line function can still decide something important about the
architecture.

## Why this is easy to get wrong

Code often begins in execution order:

```text
ask user → launch program → read output → print answer
```

Execution order explains what happens next. It does not automatically reveal
which decisions should change together.

For example:

- Adding a fourth menu option changes selection.
- Renaming an executable changes discovery.
- Changing a Claude CLI flag changes command construction.
- Changing a Codex event type changes Codex extraction.
- Adding timestamps to every saved turn changes persistence.

Those changes occur at different boundaries even though they participate in
one execution sequence.

David Parnas's classic modularity paper argues that the effectiveness of a
decomposition depends on the criteria used to divide the system. Its central
lesson for this project is that modules should hide decisions likely to change,
not merely mirror the chronological steps of processing.

## Current project reality

The current `backend_selector.py` already makes several responsibilities
visible through functions:

| Responsibility | Current function or data |
|---|---|
| Present supported choices | `BACKENDS` and `select_backend()` |
| Locate an executable | `find_backend_program()` |
| Launch an interactive backend | `run_backend()` |
| Build a capture command | `build_capture_command()` |
| Decode JSON Lines events | `parse_json_events()` |
| Interpret Codex events | `extract_codex_message()` |
| Interpret Claude events | `extract_claude_message()` |
| Coordinate one captured turn | `capture_backend_response()` |
| Display terminal sections | `display_chat_section()` |

This table does not prove that every boundary is final. It shows that the
current script is already more than a menu and that the design can be examined
one responsibility at a time.

## The central distinction

The selector should answer:

> Which backend did the user choose?

Provider-specific integration should answer:

> How is this backend invoked, and how is its result interpreted?

Conversation handling should eventually answer:

> What provider-neutral information should the Library retain?

Keeping these questions separate leads to a useful mental model:

```text
User choice
    ↓
Provider-neutral orchestration
    ↓
Provider-specific command and event knowledge
    ↓
Provider-neutral result
    ↓
Display, transcript, or research extraction
```

The middle boundary protects the rest of the Library from knowing every Codex
or Claude output detail.

## Provider, model, and harness are not identical

The current menu uses the word `backend` because it is a useful project-level
label. The selected programs do not all provide the same kind of system.

- Codex and Claude Code are agent hosts. They manage models, tools,
  permissions, sessions, and structured events.
- Ollama is primarily a model runtime. A custom application must provide more
  of the surrounding agent behavior.
- A model is the component generating responses inside one of these larger
  systems.

This difference matters because interchangeability does not mean pretending
the systems are identical. It means defining which differences the Library
will accept and where those differences will be translated.

Calling that translation boundary a **provider adapter** is a reasonable
Alexandrian Library term. It is a design choice, not a Python requirement or a
universal Agent Skills convention.

## What should remain stable?

Before designing an adapter, identify what the rest of the Library actually
needs.

A future provider-neutral result might need some combination of:

- Final visible assistant text
- Structured research events
- External command results
- Source references
- Error information
- Provider and model identity
- Timing or usage information

This list is not an approved schema. It exposes a decision.

If the common result contains only assistant text, integration is simple but
useful research activity may be lost. If it stores every raw event, little is
lost but the Library becomes coupled to provider-specific noise.

The correct boundary depends on what later research and book extraction
actually require.

## Weak and stronger ownership

### Weak ownership

```text
selector
  knows menu labels
  knows executable paths
  knows every CLI flag
  knows every event shape
  knows transcript format
  knows how books will use the transcript
```

Changing one provider can now force changes throughout the selector.

### Stronger ownership

```text
selector
  chooses a backend

provider integration
  finds, invokes, and interprets that backend

conversation layer
  stores the information shared across backends

research layer
  decides which captured information is book-worthy
```

Stronger ownership does not require four classes or four files today. It
requires the responsibilities to be visible enough that new code is placed
intentionally.

## One file is not automatically one responsibility

A common mistake is to treat file boundaries as architecture by themselves.

Splitting every function into a separate file can make a small project harder
to understand without reducing coupling. Keeping several clear functions in
one file can be appropriate while the design is still small.

A file split becomes easier to justify when:

- Provider-specific branches repeatedly grow
- Different providers need independent tests or dependencies
- A provider changes without the selector changing
- Several callers need the same provider integration
- The current file can no longer be understood as one coherent unit

The key question is not "How large is the file?" It is "Which decisions must
change together?"

## Evidence in the current implementation

The current code makes two grounded implementation choices:

1. `shutil.which()` searches for the selected executable using the system
   `PATH` and returns the path that would be executed.
2. `subprocess.run()` receives command arguments as a list and captures the
   child process result for non-interactive turns.

Python documents `subprocess.run()` as the recommended high-level interface for
cases it can handle, while `Popen` supports more advanced process control.
Python also recommends a fully qualified executable path for reliability and
points to `shutil.which()` when an application intentionally searches `PATH`.

These are implementation facts and recommendations from Python. Choosing them
for the Alexandrian Library is still a project decision.

The provider commands are more changeable:

- Codex currently exposes non-interactive JSON Lines events through
  `codex exec --json`.
- Claude Code currently supports print mode and `stream-json` output.

The exact flags and event shapes belong inside the provider-specific boundary
because product interfaces can evolve independently.

## A small change-impact experiment

This experiment requires no refactor.

For each proposed change, predict which current responsibility should own it.
Then inspect whether other parts of the script would also need modification.

| Proposed change | Likely primary owner |
|---|---|
| Reorder the terminal menu | Selection |
| Support a custom executable path | Discovery |
| Claude changes an output flag | Claude command construction |
| Codex renames an event field | Codex extraction |
| Add timestamps to every transcript turn | Conversation persistence |
| Display partial tokens as they arrive | Process execution and presentation |
| Preserve research commands but ignore ordinary tool noise | Capture policy |

If a change forces unrelated responsibilities to change, the boundary may be
leaking.

If one change legitimately affects several responsibilities, that does not
automatically mean the design is wrong. Some features, such as streaming, cross
multiple boundaries by nature. The experiment reveals coupling so you can
judge it rather than hiding it.

## Counterexample: premature abstraction

Seeing multiple providers can tempt an engineer to immediately create:

- A base provider class
- One subclass per host
- A registration system
- A plugin loader
- A universal event schema

Those structures may become useful, but the existence of three menu choices
does not prove they are needed.

An abstraction should protect the project from an observed difference or
repeated change. Otherwise it may only move uncertainty into more files.

The current project can first learn:

- Which operations truly differ by provider
- Which captured fields the research layer needs
- Whether sessions must stream or can complete one turn at a time
- How errors and permissions differ across harnesses

That evidence can justify the next abstraction.

## Questions for your review

1. If Claude changes its event format, which functions should change and which
   should remain untouched?
2. Should the normalized result preserve raw provider events, selected events,
   or only provider-neutral fields?
3. Is executable discovery part of each provider integration, or a shared
   service used by all integrations?
4. When Ollama gains a custom research harness, is Ollama the provider, the
   model runtime, or one dependency inside that harness?
5. What concrete change would make separate provider files easier to understand
   than the current single file?

These questions do not need final answers before the next small experiment.
They identify the architectural decisions that future implementation must not
hide.

## Return to the project

The current selector proves that Codex and Claude can be selected, launched,
and interpreted through one terminal entry point.

The next architectural lesson is not that the script must be rewritten. It is
that new work should preserve the distinction between:

1. Selecting a backend
2. Integrating with a particular backend
3. Normalizing useful conversation information
4. Persisting chats
5. Extracting research and book-worthy ideas

This separation lets provider details change without making a provider the
owner of the Alexandrian Library's learning and research process.

## What this primer does not cover

- Choosing the final provider adapter API
- Splitting `backend_selector.py` into multiple files
- Designing a persistent transcript schema
- Capturing every tool call or hidden model reasoning
- Streaming partial events
- Permission propagation through Codex or Claude Code
- Building the future Ollama research harness
- Implementing retries, timeouts, or process cancellation
- Comparing provider quality

Those are separate engineering and research decisions.

## Source status

- Responsibility-boundary principles are grounded in Parnas's modularity paper.
- Python process and executable-discovery claims come from current Python
  documentation.
- Codex and Claude command behavior comes from current official product
  documentation.
- The responsibility table is an observation of the Alexandrian Library's
  current `backend_selector.py`.
- `backend`, `provider adapter`, and any future normalized result are
  Alexandrian Library vocabulary or design choices.
- Provider flags and event formats should be reverified before their
  integrations are automated or published as stable interfaces.

**Last verified:** 2026-07-25

## Sources

- [D. L. Parnas: On the Criteria To Be Used in Decomposing Systems into
  Modules](https://doi.org/10.1145/361598.361623)
- [Python: `subprocess` process management](https://docs.python.org/3/library/subprocess.html)
- [Python: `shutil.which`](https://docs.python.org/3/library/shutil.html#shutil.which)
- [OpenAI: `codex exec`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-exec)
- [Anthropic: Claude Code CLI reference](https://code.claude.com/docs/en/cli-usage)
