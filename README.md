# Visual DNA Skills

Maintainer: bittaso001@gmail.com

This repository contains two Codex skills for extracting visual DNA from references and producing original visual artifacts from that DNA.

## Skills

### `visual-dna-system`

Use this skill when you want to extract a reusable, de-branded visual system from a visual reference.

It outputs:

- `Visual DNA Design System`
- JSON/tokens
- Downstream production prompt
- Transferability notes
- Originality guardrails

### `visual-design-producer`

Use this skill when you have a `Producer Handoff`, a `Visual DNA Design System`, or a standalone production brief and want to produce an original HTML artifact.

It supports:

- Landing pages
- App UIs
- Dashboards
- HTML decks
- Posters
- WeChat article visuals
- Xiaohongshu cards/carousels
- Product prototypes

Default brand mode is `brandless`. Brand integration is optional and can be activated later by providing a brand guide, tokens, assets, or inline brand notes.

## Install Locally

Copy both skill folders into your Codex skills directory:

```bash
cp -R skills/visual-dna-system ~/.codex/skills/
cp -R skills/visual-design-producer ~/.codex/skills/
```

Start a new Codex session after installing so the skills list can refresh.

## Call `visual-dna-system` Alone

Use this when the task is only visual extraction or style-system distillation.

Chinese examples:

```text
调用视觉提取 dna，分析这个网站的视觉风格。
```

```text
从这张截图里提取 Visual DNA Design System，不要照抄品牌。
```

```text
把这个参考 UI 的视觉 DNA 提炼出来，输出可复用视觉系统和 tokens。
```

```text
分析这个 landing page 的视觉风格，区分可迁移元素和不可迁移元素。
```

English examples:

```text
Use $visual-dna-system to extract a reusable Visual DNA Design System from this reference without copying the source brand.
```

```text
Extract the visual DNA of this SaaS landing page and produce JSON tokens plus a downstream production prompt.
```

## Call `visual-design-producer` Alone

Use this when a `Visual DNA Design System` already exists and the task is production.

Chinese examples:

```text
调用视觉生产，用这套 Visual DNA 做一个 landing page。
```

```text
基于这个 Visual DNA Design System 生成一个 dashboard。
```

```text
用下面的视觉 DNA 做一个小红书卡片。
```

```text
用这套 tokens 生产一个 HTML prototype，默认 brandless。
```

English examples:

```text
Use $visual-design-producer to produce an original HTML landing page from this Visual DNA Design System and brief.
```

```text
Use this Visual DNA and JSON tokens to create a dashboard in brandless mode.
```

```text
Use $visual-design-producer in standalone mode to create an HTML landing page from this brief.
```

Input priority:

```text
Producer Handoff -> Visual DNA -> standalone brief
```

## Call Both Skills Together

Use this when you want to extract visual DNA first, then immediately produce a new artifact from it.

Chinese examples:

```text
调用视觉提取之后进行生产：先从这个网站提取视觉 DNA，然后用提取出来的 DNA 生产一个 landing page。
```

```text
先做 visual-dna-system，再把结果交给 visual-design-producer，生成一个 AI 产品官网。
```

```text
先提取这个参考图的视觉 DNA，不复制品牌；然后基于提取结果生产一个 dashboard。
```

```text
从这个 UI 中提取可复用视觉系统，再用它做一组小红书卡片。
```

English examples:

```text
First use $visual-dna-system to extract the visual DNA from this reference, then use $visual-design-producer to create an original landing page.
```

```text
Extract a de-branded Visual DNA Design System from this screenshot, then produce an original HTML dashboard from it.
```

## Brand Modes

### `brandless`

Default mode. Use only:

```text
Visual DNA Design System + new brief
```

This mode does not require a brand guide or configured brand path.

### `brand-on`

Use when brand context is provided or explicitly requested:

```text
Use this Visual DNA but add our brand elements from the guide below.
```

Accepted brand inputs include:

- Brand guide
- Logo package
- Color tokens
- Typography rules
- Voice and tone notes
- Component rules
- Existing brand website or screenshots
- Inline brand notes

The target brand and the source reference are separate. Never copy the source reference's identity, logo, exact layout, proprietary components, or exact copy.

## Tested Trigger Phrases

These smoke-test phrases were verified locally with `codex exec`:

```text
调用视觉提取 dna：从这个描述里提取视觉 DNA。
```

Result:

```text
SKILL_USED=visual-dna-system
```

```text
调用视觉提取之后进行生产：先从这个描述提取视觉 DNA，然后用提取出来的 DNA 生产一个 AI 研究笔记产品的 landing page。
```

Result:

```text
EXTRACT_SKILL_USED=visual-dna-system
PRODUCER_SKILL_USED=visual-design-producer
BRAND_MODE=brandless
CHAIN_OK=true
```

## Repository Layout

```text
README.md
visual-dna-skills-optimization.md
skills/
  visual-dna-system/
    SKILL.md
    agents/openai.yaml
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
