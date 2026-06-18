# Visual DNA Skills Optimization

## Scope

This update keeps the two-skill system lightweight while tightening the production contract for `visual-design-producer`.

## PR Strategy

Use one PR. The changes all support the same producer contract: clearer inputs, real-context reading, anti-slop checks, and lightweight validation.

## Changes

1. Producer input priority:
   - If `Producer Handoff` is present, use it as the primary production brief.
   - If absent but `Visual DNA` is present, infer production direction from Visual DNA.
   - If no Visual DNA is present, operate in standalone production mode from the user brief.
2. Read real target context first when the user provides code, screenshots, URLs, assets, copy, or product context.
3. Ask only when missing information blocks production; otherwise state assumptions and continue.
4. Keep variation output optional and only user-requested.
5. Make anti-slop rules more concrete.
6. Add lightweight pre-delivery self-checks.

## Out Of Scope

- Fixed brand-manual paths.
- Runtime verifier or screenshot automation.
- Forced multi-variant generation.
- New schema/versioning system.
