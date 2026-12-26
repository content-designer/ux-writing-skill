---
name: ux-writing
description: Create user-centered, accessible interface copy (microcopy) for digital products including buttons, labels, error messages, notifications, forms, onboarding, empty states, success messages, and help text. Use when writing or editing any text that appears in apps, websites, or software interfaces, designing conversational flows, establishing voice and tone guidelines, auditing product content for consistency and usability, reviewing UI strings, or improving existing interface copy. Applies UX writing best practices based on four quality standards — purposeful, concise, conversational, and clear. Includes accessibility guidelines, research-backed benchmarks (sentence length, comprehension rates, reading levels), expanded error patterns, tone adaptation frameworks, and comprehensive reference materials.
---

# UX Writing

Write clear, concise, user-centered interface copy (UX text/microcopy). This skill is a router: the
workflow and the decisions live here, the depth lives in `references/`, `templates/`, `examples/`,
and `docs/` beside this file.

**Compatible with:** Claude, Codex, Cursor, and other agents that support the agent skills specification.

**Note:** This skill works with Codex CLI/IDE, not ChatGPT. ChatGPT cannot install or use skills.

## Core Principles

### The Four Quality Standards

Every piece of UX text should be **purposeful** (helps the user or the business reach a goal),
**concise** (fewest words without losing meaning), **conversational** (natural, not robotic), and
**clear** (unambiguous, accurate, easy to understand).

### Key Best Practices

- **Concise**: 40-60 characters per line; every word has a job; front-load what matters; break dense text into scannable chunks.
- **Clear**: plain language (7th-8th grade general, 9th-10th professional); no jargon or idioms; consistent terminology; specific verbs.
- **Conversational**: write how you speak; active voice ~85% of the time; keep articles and prepositions; read it aloud.
- **User-centered**: benefits over features; second person ("you"); match the user's mental model; answer the question before it's asked.

## UX Text Patterns

| Element | Format | Pattern / example |
|---|---|---|
| **Titles** | Noun phrase, sentence case | "Account settings", "Your library" |
| **Buttons & links** | Active imperative verb, sentence case | `[Verb] [object]` — "Save changes". Never "OK", "Submit", "Click here" |
| **Error messages** | Empathetic, actionable | `[What failed]. [Why]. [What to do].` |
| **Success messages** | Past tense, specific | `[Action] [result]` — "Changes saved" |
| **Empty states** | Explanation + CTA | "No messages yet. Start a conversation to connect with your team." |
| **Form labels** | Clear noun phrase | "Email address". Placeholders only for formats like "name@example.com" |
| **Form instructions** | Verb-first | Explain why the information is needed; never hide what the user must know |
| **Notifications** | Verb-first title + context | "Update required. Install the latest version to continue." |

Depth: `references/patterns-detailed.md` for every pattern written in three contrasting voices;
`templates/error-message-template.md` for the four error types (validation, system, blocking,
permission) with timing and placement; `templates/empty-state-template.md` and
`templates/onboarding-flow-template.md` for those flows.

**Never**: technical codes with no explanation ("Error 403"), blame language ("invalid input"),
robotic phrasing ("An error has occurred"), vague causes ("Something went wrong"), clever humor in
serious contexts, or a dead end with no recovery path.

## Voice and Tone

**Voice** is the constant personality of the product; **tone** is how that voice adapts to the
user's situation. Work out purpose, context, emotional state, and stakes before choosing a register.

- If the product has a voice chart or style guide, follow it. To create one from 3-5 brand concepts,
  with characteristics and do/don't examples for each, use `references/voice-chart-template.md`.
- To adapt tone to a frustrated, confused, confident, cautious, or successful user, or by content
  type, use `references/tone-adaptation.md`.

## Workflow

1. **Understand the context** — user goal, business objective, technical constraints, and the user's likely emotional state.
2. **Draft** — start from what you would actually say, then apply the pattern for the element.
3. **Edit in four passes**, in this order:
   - *Purposeful*: does it help the user reach their goal, and serve the business? Are their concerns answered?
   - *Concise*: cut unnecessary words, merge redundancy, front-load the important concept.
   - *Conversational*: read it aloud — would you say this? Active voice unless passive is clearer.
   - *Clear*: specific verbs, consistent terminology, unambiguous meaning; check readability.
4. **Check accessibility** (below) **and length** — targets per element, character budgets, and
   reading levels by audience are in `references/benchmarks.md`.
5. **Score audits and larger pieces**, such as a full screen or flow, against
   `references/content-usability-checklist.md` before handing them over. Skip this for single strings.
6. **Test and measure** — review with the team, test with users when possible, and iterate on task
   completion and comprehension.

## Accessibility

Copy is part of the accessible experience, not a layer on top of it.

- Label interactive elements explicitly — "Submit application", not "Submit".
- Write descriptive link text — "Read our privacy policy", not "Click here".
- Never rely on color alone; pair the indicator with text — "Error: Email must include @".
- Use visible labels, not placeholder-only fields.
- Provide text alternatives for icons and images.
- Keep critical instructions to 8-14 words per sentence. Targets for other copy are in `references/benchmarks.md`.
- Avoid "this"/"that" with no clear noun — screen reader users lose the visual context.

Depth: `references/accessibility-guidelines.md` (screen readers, cognitive accessibility,
translation, high-stress contexts).

## Quick Reference

**Sentence case**: "Save your changes" (not "Save Your Changes")  
**Active imperative for buttons**: "Delete account" (not "Account deletion")  
**User-focused**: "Save time with shortcuts" (not "We offer shortcuts")  
**Specific verbs**: "Delete" (not "Remove" when permanently deleting)  
**Front-loaded**: "Password must be 8 characters" (not "Must be 8 characters for your password")

## Resources

| File | Read it when |
|---|---|
| `references/patterns-detailed.md` | You need extended examples of a pattern across different product voices |
| `references/tone-adaptation.md` | Copy must shift register for the user's emotional state or content type |
| `references/benchmarks.md` | You need a concrete length, character, or reading-level target |
| `references/accessibility-guidelines.md` | Writing for screen readers, translation, or high-stress contexts |
| `references/voice-chart-template.md` | Creating a product voice chart |
| `references/content-usability-checklist.md` | Scoring an audit or larger piece before handover |
| `examples/real-world-improvements.md` | You want before/after transformations with analysis |
| `templates/error-message-template.md` | Writing any error message |
| `templates/empty-state-template.md` | Writing an empty state |
| `templates/onboarding-flow-template.md` | Designing an onboarding flow |
| `docs/figma-integration.md` | Reviewing or rewriting copy from a Figma file |
