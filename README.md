# Learning Time

Recently I realized I was getting pretty good at making projects with AI without always being able to explain exactly why the system worked.

I've made one-shot projects, agent orchestrations, and larger systems built over long sessions. The problem is once the projects get more complex, I need to know whether the system is actually working or if I'm just looking at convincing outputs.

So I made Learning Time.

Instead of only prompting an agent to do work for me, Learning Time is supposed to prompt me back.

It looks at the project I'm currently building, figures out what parts I actually need to understand, and gives me small tasks that force me to practice those concepts inside real work.

The goal is NOT to code everything by hand forever.

The goal is to understand enough that I know what should be delegated, what should be verified, and when an agent is doing something stupid.

## The basic loop

```text
build something real
        ↓
find what I don't understand
        ↓
predict what should happen
        ↓
implement or inspect it
        ↓
run it
        ↓
compare reality to my prediction
        ↓
debug / verify
        ↓
record what I actually demonstrated
        ↓
delegate more when it makes sense
```

## What I'm trying to solve

AI can make me move extremely fast.

That is useful until my ability to generate systems becomes faster than my ability to understand them.

Learning Time is my attempt to keep those two things moving together.

I don't really care if I remember the exact syntax for every API call.

I care whether I understand:

- what the data looks like
- where it is going
- why something belongs where it does
- what should happen before I run it
- why something failed
- how I can prove the system is actually doing what it says

If I understand the reasoning but need to look up syntax, that's fine.

If an agent wrote something and I can correctly inspect, test, challenge, and modify it, that can also be fine.

The important part is having evidence that I actually own the reasoning.

## Real projects are the curriculum

Learning Time isn't supposed to make me stop building projects so I can go study programming for six months.

The project creates the lesson.

For example, I'm currently building a face-tracked privacy filter for my YouTube videos.

Before I even touched facial recognition, I had to understand:

```text
video
→ frame
→ pixel array
→ coordinates
→ modifying pixels
→ saving the result
```

That led to real problems with Python paths, array mutation, OpenCV frames, and BGR vs RGB channels.

Instead of the agent building the filter for me, each failure became the next thing I needed to understand.

Once I demonstrate that I understand something, Learning Time should stop making me manually repeat it just for the sake of "learning."

That work can start going back to the agent.

## This is not anti-AI

This is probably the most important part.

The end goal is MORE delegation, not less.

I want to eventually be able to give an agent a large engineering task while still understanding the architecture, interfaces, failure cases, tests, and evidence well enough to know whether the result is good.

Basically:

```text
less understanding
→ more direct practice

more understanding
→ more agent leverage

more agent leverage
→ stronger verification becomes more important
```

I don't want AI to replace my intelligence.

I want to use AI to improve it.

The question I'm ultimately interested in is pretty simple:

**Can the same agents we use to automate our work also help create human self-improvement loops?**

[View the Learning Time skill](./SKILL.md)

## License

Learning Time is available under the [MIT License](LICENSE).
