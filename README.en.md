# Visual DNA Skills

[中文](README.md) | [English](README.en.md)

A Codex skills repository for visual DNA extraction and visual production.

## Core Workflow

This repository contains two Codex skills:

| Skill | Role | Main Outputs |
|---|---|---|
| `visual-dna-system` | Extract a reusable, de-branded visual system from websites, screenshots, UIs, posters, decks, HTML/CSS, or other visual references. | `Visual DNA Design System`, JSON/tokens, downstream production prompt, transferability notes, originality guardrails |
| `visual-design-producer` | Produce original HTML visual artifacts from a `Producer Handoff`, `Visual DNA`, or standalone brief. | HTML page/prototype/deck/card/dashboard, selected route, brand mode, production source, quality-gate summary |

Recommended flow:

```text
visual reference -> visual-dna-system -> Producer Handoff / Visual DNA -> visual-design-producer -> original HTML artifact
```

`visual-design-producer` follows this input priority:

```text
Producer Handoff -> Visual DNA -> standalone brief
```

When real target context is provided, such as product code, screenshots, URLs, assets, copy, data, or brand material, the producer must read it before production. Visual DNA is design direction, not a replacement for the real target context.

## Install

Copy both skill folders into your Codex skills directory:

```bash
cp -R skills/visual-dna-system ~/.codex/skills/
cp -R skills/visual-design-producer ~/.codex/skills/
```

Start a new Codex session after installation so the skill metadata can refresh.

## Use `visual-dna-system`

Use this skill for visual extraction, style analysis, and reusable system distillation.

```text
Use $visual-dna-system to extract a reusable Visual DNA Design System from this reference without copying the source brand.
```

```text
Extract the visual DNA of this SaaS landing page and produce JSON tokens plus a downstream production prompt.
```

## Use `visual-design-producer`

Use this skill to produce an HTML visual artifact from a `Producer Handoff`, `Visual DNA`, or standalone brief.

```text
Use $visual-design-producer to produce an original HTML landing page from this Visual DNA Design System and brief.
```

```text
Use this Producer Handoff to create a dashboard in brandless mode.
```

```text
Use $visual-design-producer in standalone mode to create an HTML prototype from this brief.
```

## Use Both Skills Together

Use both skills when you want to extract visual DNA first, then immediately produce a new artifact.

```text
First use $visual-dna-system to extract the visual DNA from this reference, then use $visual-design-producer to create an original landing page.
```

```text
Extract a de-branded Visual DNA Design System from this screenshot, then produce an original HTML dashboard from it.
```

## Brand Modes

Default mode is `brandless`. It does not require a brand guide, configured brand path, or preset brand assets.

```text
Visual DNA + new brief -> brandless original artifact
```

Use `brand-on` only when brand context is provided or explicitly requested.

Accepted brand inputs include:

- Brand guide
- Logo or asset package
- Color tokens
- Typography rules
- Voice and tone notes
- Component rules
- Existing brand website or screenshots
- Inline brand notes

Keep the source reference and target brand separate. Do not copy the source logo, brand name, exact layout, proprietary components, or exact copy.

## Output Boundaries

`visual-dna-system` extracts only. It does not produce final websites, dashboards, decks, posters, app UIs, or prototypes.

`visual-design-producer` outputs HTML by default and checks:

- Input priority: `Producer Handoff -> Visual DNA -> standalone brief`
- Provided real target context was read
- Source brand identity was not copied
- `brandless` / `brand-on` was resolved correctly
- HTML engineering spec was followed
- Fake data, meaningless decoration, and common AI visual tropes were avoided

## Repository Layout

```text
README.md
README.en.md
visual-dna-skills-optimization.md
skills/
  visual-dna-system/
    SKILL.md
    agents/openai.yaml
    references/example-mini-output.md
    references/output-schema.md
    references/originality-guardrails.md
  visual-design-producer/
    SKILL.md
    agents/openai.yaml
    references/artifact-router.md
    references/anti-slop-quality-gate.md
    references/html-engineering-spec.md
    references/brand-integration-slot.md
```
