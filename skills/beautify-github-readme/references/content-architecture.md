# README content architecture

## The first-screen test

Without scrolling, a new visitor should understand:

1. What is this?
2. What can it do for me?
3. What should I look at next?

The hero should answer the first two. The next module should provide proof.

## Plain-language sequence

Use this sequence unless the repository has a stronger information need:

```text
Value → Proof → Install & first use → Core outcomes
```

Do not begin with architecture, contributor instructions, a command, or a long table of contents when the project is unfamiliar.

## Editing rules

- Focus on two questions above everything else: **what this repository does for the user** and **how to install and start using it**.
- Omit by default unless the user explicitly asks for developer docs: local verification/test sections (`npm test`, check scripts), internal or AI-agent-only CLI command lists ("Common commands"), directory structure tables, flag dumps, and implementation details.
- Replace internal jargon with a concrete outcome.
- Put the shortest working install path before optional setup details.
- Keep prerequisites minimal (one short sentence when needed).
- Prefer direct, plain-language usage examples over disconnected internal snippets.
- In showcase grids, keep framing flat and open; avoid nesting cards inside outer bordered containers.
- Use “we” or direct language when it reduces distance, but do not fake community size.

## Visual-to-text division

Use visuals for hierarchy, identity, comparison, sequence, and proof. Use Markdown for explanation, commands, API details, links, compatibility, and contribution instructions.

If a sentence needs to be copied, searched, translated, or frequently updated, keep it out of SVG.
