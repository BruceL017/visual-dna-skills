---
name: visual-design-producer
description: Produce original HTML visual artifacts from a Visual DNA Design System, JSON/tokens, and a new design brief. Use for landing pages, app UIs, dashboards, decks, posters, WeChat visuals, Xiaohongshu cards, product prototypes, or other HTML-based outputs derived from visual DNA. Supports optional brand integration when brand context is provided. Do NOT use for extracting visual DNA from source samples, copying source brands, prompt review, or code review.
---

# Visual Design Producer

## Purpose

Produce original visual artifacts from a `Visual DNA Design System` and a new brief. Use the visual DNA as abstract design direction, not as a template. Output HTML by default and add secondary formats only when requested.

## Required Inputs

Require:

- `Visual DNA Design System`
- JSON/tokens representation
- New design brief or context
- Target artifact type

Optional:

- Brand context or brand guide
- Brand mode: `brandless` or `brand-on`
- Desired number of variations
- Specific output formats
- Required dimensions, platform, or channel
- Existing copy, content, or information architecture

If the Visual DNA or brief is missing, ask for the missing input before producing.

## Workflow

CREATE A TODO LIST FOR THE TASKS BELOW:

1. Read the `Visual DNA Design System`. If missing, ask for it and stop.
2. Read the JSON/tokens. If missing, continue only when the Markdown system has enough concrete design rules; otherwise ask for tokens.
3. Read the new design brief and target artifact type. If the artifact type is ambiguous, ask one focused clarification question.
4. Resolve brand mode using `references/brand-integration-slot.md`.
5. Select the artifact route using `references/artifact-router.md`.
6. Create a new medium-specific visual system from the visual DNA, new brief, and optional brand context.
7. Generate original layout and visual directions. Do not treat the source sample as a template.
8. Produce HTML by default, following `references/html-engineering-spec.md`.
9. Add user-requested secondary formats such as slide outline, CSS variables, copyable prompt, or export notes.
10. Run the anti-slop quality gate in `references/anti-slop-quality-gate.md`.
11. Deliver the HTML artifact, secondary outputs if any, and a brief quality-gate summary.

Failure paths:

- If brand integration is requested but no brand context exists, ask for brand material or offer to continue in `brandless` mode.
- If the user requests source-brand copying, refuse that part and create an original output from abstract DNA.
- If the requested artifact type is unsupported, choose the nearest HTML-based route and state the assumption.
- If content is missing, use clearly marked placeholders only when necessary and avoid fake data.

## Brand Mode

Default to `brandless`.

Use `brand-on` only when the user provides brand context or explicitly asks to apply brand elements. The first version must not require a fixed brand manual path.

Read `references/brand-integration-slot.md` whenever brand context is provided or requested.

## Artifact Routing

Read `references/artifact-router.md` when choosing the output structure.

Default mappings:

- Website or landing page -> HTML page.
- App UI -> HTML prototype.
- Dashboard -> HTML dashboard.
- PPT or deck -> HTML deck plus slide outline.
- Poster -> HTML poster.
- WeChat article visual -> HTML layout plus export guidance when needed.
- Xiaohongshu card or carousel -> HTML card/carousel.
- Product prototype -> HTML clickable prototype.
- Prompt requested -> HTML plus copyable production prompt.
- CSS requested -> HTML plus CSS variables/tokens.

## Required Output

Always deliver:

1. Primary HTML visual artifact, unless the user explicitly requests a non-HTML-only workflow.
2. Brief statement of selected artifact route.
3. Brief statement of brand mode: `brandless` or `brand-on`.
4. Anti-slop quality-gate summary.

When requested, also deliver secondary outputs such as slide outline, CSS variables/tokens, copyable production prompt, or export guidance.

## Quality Gate

Read `references/anti-slop-quality-gate.md` before delivery.

Never deliver if:

- The output copies the source identity instead of using abstract visual DNA.
- The output requires a missing brand path in default `brandless` mode.
- The output uses source logos, source assets, exact layouts, proprietary components, or exact copy.
- The result is mostly filler content, fake data, unnecessary icons, or generic AI visual tropes.

## Examples

<example>
User: "Use this Visual DNA Design System to create a landing page for an AI research notebook."

Action: Use `brandless` mode, adapt the DNA to a landing page, create original HTML, and run the anti-slop gate.
</example>

<example>
User: "Use this Visual DNA but add our brand elements from the guide below."

Action: Activate `brand-on`, read the provided brand guide, blend target brand with abstract DNA, avoid source identity copying, and produce HTML.
</example>

<bad-example>
WRONG: "Cannot run because no internal brand manual path is configured."

Reason: The first version must run in `brandless` mode without brand context.
</bad-example>

<bad-example>
WRONG: "I will recreate the same hero, logo placement, colors, and proprietary navigation from the source sample."

Reason: This copies source identity. Produce an original artifact from abstract visual principles.
</bad-example>

## Acceptance Criteria

The task is complete when:

- HTML output is produced by default.
- HTML follows the engineering spec in `references/html-engineering-spec.md`.
- The output uses the Visual DNA abstractly.
- `brandless` mode works without any brand path.
- Optional `brand-on` mode is available when brand context is provided.
- Source identity, exact layouts, proprietary components, and exact copy are not reused.
- Anti-slop gate results are checked before delivery.
- Secondary outputs are included only when requested.
