# Anti-Slop Quality Gate

Run this gate before delivering output from `visual-design-producer`.

## Required Checks

The output must:

- Use visual DNA abstractly rather than copying the source.
- Avoid source logos, source brand assets, proprietary components, protected layouts, and exact copy.
- Include target brand elements only when `brand-on` is active.
- Run in `brandless` mode when no brand context exists.
- Avoid filler content, fake data, unnecessary icons, and decorative clutter.
- Avoid generic AI visual tropes such as aggressive gradients, random emoji, meaningless glass cards, and invented stats.
- Have clear hierarchy, spacing, scale, rhythm, and alignment.
- Fit the requested artifact type and channel.
- Be visually original.

## Content Rules

- Use supplied copy and data when available.
- If content is missing, use clearly marked placeholders rather than fake claims or fake metrics.
- Ask before adding major sections, pages, or content not implied by the brief.
- Every element must serve information, navigation, emphasis, interaction, or visual rhythm.

## Visual Rules

- Prefer design-system colors or the extracted color roles.
- Do not invent colors that conflict with the DNA or provided brand context.
- Use typography hierarchy deliberately; avoid default-looking type stacks when a stronger direction is needed.
- Keep spacing and density consistent with the intended medium.
- Use images, icons, and illustrations only when they serve the artifact.

## Originality Check

Before delivery, answer internally:

- Could a viewer mistake this for the source sample or source brand?
- Did any exact source layout, asset, copy, or proprietary component survive?
- Does the output solve the new brief rather than display the old reference?
- Does the artifact still work if no brand context exists?

If any answer exposes a risk, revise before delivering.
