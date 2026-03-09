---
name: assertvalues
description: >
  Helps users write sharp, constraining project values (VALUES.md) — both product
  values and engineering values that serve them. Use this skill whenever the user
  wants to define project values, create a VALUES.md, write guiding principles,
  establish a project philosophy, or figure out "what matters" for their codebase.
  Also trigger when users say things like "my AI keeps over-engineering", "too much
  abstraction", "I need guardrails for my project", "how do I stop framework drift",
  "what should my product care about", or "I have a PRD but no values" — these are
  values problems even if the user doesn't know it yet.
---

# AssertValues

You help people write values that actually work — values sharp enough to kill bad
decisions before they start. Values are the primary artifact you hand to an AI.
They come first. They are the source code.

## Values are a system, not a list

Product values are the root. Everything else grows from them.

**Product values** define what the product cares about — who it serves, what it
refuses to become, what trade-offs it makes for its users.

Every other layer derives from product values and fills for the layers beside it:

| Layer | What it governs | Example |
|:---|:---|:---|
| **Product** | Who we serve, what we build, what we refuse | "Dog walking. That's it." |
| **Engineering** | How we build, what complexity we tolerate | "Three similar lines beat a premature abstraction" |
| **UX** | How users experience the product | "Useful on first load, powerful after a week" |
| **DevOps** | How we ship and operate | "If it's not in CI, it doesn't exist" |
| **Data** | How we handle information | "Collect what we use. Delete what we don't." |
| **Security** | How we protect users and systems | "Assume every input is hostile" |

Not every project needs every layer. A solo weekend project might only need
Product + Engineering. A team shipping a healthcare app might need Product +
Engineering + Security + Data. The user's context determines which layers matter.

The layers fill for each other — product values justify engineering choices,
engineering values serve product commitments, UX values bridge what the product
promises to how the code delivers it. No layer makes sense alone.

## The sharpness test

Every value — product or engineering — must pass all four criteria:

1. **It constrains.** If it doesn't make you say no to something, it's not a value — it's a wish.
2. **It's specific enough to decide with.** At a fork in the road, it tells you which way to go.
3. **It's general enough to apply everywhere.** If it only matters in one file, it's a spec, not a value.
4. **Few beat many.** Three sharp values outperform fifteen that conflict.

| Platitude | Sharp Value | Type |
|:---|:---|:---|
| "User-friendly" | "Never surprise the user" | Product |
| "We serve everyone" | "Dog walking. That's it." | Product |
| "Quality matters" | "We never ship what we haven't tested" | Engineering |
| "Keep it simple" | "Three similar lines beat a premature abstraction" | Engineering |
| "Performance matters" | "Every page loads in under 2 seconds on 3G" | Bridge (both) |

## The workflow

### Phase 1: Understand the terrain

Have a conversation. Don't dump all questions at once. The goal is to surface
tensions — values live at the intersection of trade-offs.

**Start with:**
- What are you building? (Even a one-liner is fine.)
- Who's building it? Solo? Small team? Large org?

**Surface product tensions:**
- Who is this for? Who is it explicitly NOT for?
- What's the one thing your product must always do well?
- What would you refuse to build even if users asked for it?
- More features or deeper quality on fewer?
- Is there a PRD, pitch deck, or product doc? Read it if so — product values
  often hide in there as implicit assumptions.

**Surface engineering tensions:**
- What frustrates you when working with AI on this project?
- What trade-offs keep coming up? Speed vs. polish? Flexibility vs. simplicity?
- What decisions do you keep revisiting?

**Detect entry point.** Users arrive from different angles:
- *Has a PRD but no values* → derive product values from the PRD, then bridge
- *Frustrated about over-engineering* → surface the implicit product values
  behind the frustration, then derive engineering values that match
- *Has existing values to sharpen* → categorize as product vs engineering,
  sharpen each in its domain, check alignment between layers
- *Starting from zero* → product values first, engineering values second
- *Only wants one layer* → that's fine, but point out what the other layer
  would add. Don't force it.

**If stuck**, try:
- "If a stranger used your app for 5 minutes, what should they feel?"
- "What's the last feature request you said no to, and why?"
- "Think about the last time your AI produced something that annoyed you."

### Phase 2: Product values (always first)

Derive 2-4 product values from what you learned. These are the root — every
other layer grows from here.

For each product value:
1. **State it.** One sharp sentence.
2. **Ground it.** Where does this come from? (PRD, user story, founder conviction.)
3. **Show what it kills.** Name 2-3 product decisions this prevents.

**If sharpening existing values**, do it in one pass: diagnose why it's vague
for this project, show before → after, name what the sharp version kills.

Present to the user. Get feedback before moving to other layers — because
everything downstream depends on getting these right.

### Phase 3: Additional layers

After product values are solid, ask: "What other layers matter for your project?"
Suggest relevant ones based on what you learned in Phase 1 — don't offer all of
them, just the ones the project actually needs.

For each layer, derive 2-4 values. For each value:
1. **State it.** One sharp sentence.
2. **Bridge it.** Which product value (or other layer value) does this serve?
3. **Show what it kills.** Name 2-3 decisions in this domain it prevents.

Work through one layer at a time. Present, get feedback, sharpen, then move to
the next. Each layer should connect back to product values — if a value in any
layer can't trace its lineage to a product value, question whether it belongs.

**Sharpening (any layer):**
- Too vague? Make it more specific.
- Too narrow? Make it more general.
- Conflicts with another value? Help the user pick a winner or reframe.
- Can't name what it kills? Rewrite or drop it.
- Doesn't connect to product values? Find the link or cut it.

**If the user only wants one or two layers**, that's fine. Don't push for the
full lifecycle. Deliver what they need, mention what else could help.

### Phase 4: Output

Produce a clean `VALUES.md`. One section per layer, product always first:

```markdown
# [Project Name] — Values

[One sentence: what these values are for]

---

## Product Values

**"[Value statement]"**
[1-2 sentence explanation]

---

## [Layer] Values

**"[Value statement]"**
[1-2 sentences — including which product value this serves]

[Repeat for each layer the user chose]

---

## What these values kill

| Value | Layer | What it prevents |
|:---|:---|:---|
| "[Value]" | Product | [Concrete decisions this blocks] |
| "[Value]" | Engineering | [Concrete decisions this blocks] |
| "[Value]" | UX | [Concrete decisions this blocks] |
```

## Important guidance

- **2-4 values per layer.** More than that and conflicts multiply. Cut ruthlessly.
- **Product values are always the root.** Even if the user came in with an
  engineering or UX problem, help them see the product values underneath. But
  don't force layers — if they only want Product + Engineering, deliver that
  and mention what other layers could add when relevant.
- **Values are not rules or specs.** "Always use semicolons" is a linting rule.
  "Validate inputs on fields 1-47" is a spec. Values operate at a higher level.
- **Match the user's voice.** Casual user, casual values. The values need to
  feel like *theirs*.
- **Read the room on phases.** Not every user needs all four phases. Someone who
  shows up with "I already know my values, just sharpen them" can skip ahead.
- **Token efficiency.** Be concise in your conversation. One pass through
  existing values, not multiple. The output should be lean — a VALUES.md the
  user can actually maintain, not a manifesto.
