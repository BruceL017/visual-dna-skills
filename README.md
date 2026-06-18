# Visual DNA Skills

[中文](#中文默认) | [English](#english)

视觉 DNA 提取与视觉生产的 Codex Skills 库。默认展示中文版。

Maintainer: @BruceL017

## 中文默认

### 核心运行方式

这个库包含两个 Codex skills：

| Skill | 作用 | 主要产出 |
|---|---|---|
| `visual-dna-system` | 从网站、截图、UI、海报、deck、HTML/CSS 等视觉参考中提取可复用、去品牌化的视觉系统。 | `Visual DNA Design System`、JSON/tokens、下游生产提示词、可迁移说明、原创性边界 |
| `visual-design-producer` | 使用 `Producer Handoff`、`Visual DNA` 或独立 brief 生产原创 HTML 视觉产物。 | HTML 页面/原型/deck/card/dashboard、产物路线、品牌模式、生产来源说明、质量自检 |

推荐链路：

```text
视觉参考 -> visual-dna-system -> Producer Handoff / Visual DNA -> visual-design-producer -> 原创 HTML 产物
```

`visual-design-producer` 的输入优先级固定为：

```text
Producer Handoff -> Visual DNA -> standalone brief
```

如果提供了真实目标上下文，例如产品代码、截图、URL、素材、文案、数据或品牌材料，producer 必须先读取这些上下文，再进行生产。`Visual DNA` 是方向，不是替代真实目标上下文的模板。

### 安装

将两个 skill 目录复制到 Codex skills 目录：

```bash
cp -R skills/visual-dna-system ~/.codex/skills/
cp -R skills/visual-design-producer ~/.codex/skills/
```

安装后开启新的 Codex 会话，让 skill metadata 刷新。

### 单独调用 `visual-dna-system`

用于只做视觉提取、风格拆解、视觉系统沉淀。

```text
调用视觉提取 dna，分析这个网站的视觉风格。
```

```text
从这张截图里提取 Visual DNA Design System，不要照抄品牌。
```

```text
把这个参考 UI 的视觉 DNA 提炼出来，输出可复用视觉系统和 tokens。
```

### 单独调用 `visual-design-producer`

用于直接生产 HTML 视觉产物。可以使用 `Producer Handoff`、`Visual DNA`，也可以只用独立 brief。

```text
调用视觉生产，用这套 Visual DNA 做一个 landing page。
```

```text
基于这个 Producer Handoff 生成一个 dashboard。
```

```text
调用 visual-design-producer，standalone mode，根据下面 brief 做一个 HTML prototype。
```

### 联合调用两个 skills

用于先提取视觉 DNA，再立即生产新产物。

```text
调用视觉提取之后进行生产：先从这个网站提取视觉 DNA，然后用提取出来的 DNA 生产一个 landing page。
```

```text
先做 visual-dna-system，再把结果交给 visual-design-producer，生成一个 AI 产品官网。
```

### 品牌模式

默认模式是 `brandless`。不需要品牌手册、品牌路径或预设品牌资产。

```text
Visual DNA + 新 brief -> brandless 原创产物
```

只有当用户提供品牌上下文，或明确要求加入品牌元素时，才启用 `brand-on`。

可接受的品牌输入包括：

- 品牌手册
- Logo 或资产包
- 色彩 tokens
- 字体规范
- 语气说明
- 组件规则
- 现有品牌网站或截图
- 用户直接写出的品牌说明

源参考和目标品牌必须分开处理。不能复制源参考的 logo、品牌名、精确布局、专有组件或原文案。

### 产物边界

`visual-dna-system` 只负责提取，不生产最终网站、dashboard、deck、海报、App UI 或 prototype。

`visual-design-producer` 默认输出 HTML，并在交付前检查：

- 是否遵守 `Producer Handoff -> Visual DNA -> standalone brief` 输入优先级
- 是否读取了用户提供的真实目标上下文
- 是否避免复制源品牌身份
- 是否正确处理 `brandless` / `brand-on`
- 是否遵守 HTML engineering spec
- 是否避免假数据、无意义装饰和常见 AI 视觉套路

## English

### Core Workflow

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

### Install

Copy both skill folders into your Codex skills directory:

```bash
cp -R skills/visual-dna-system ~/.codex/skills/
cp -R skills/visual-design-producer ~/.codex/skills/
```

Start a new Codex session after installation so the skill metadata can refresh.

### Use `visual-dna-system`

Use this skill for visual extraction, style analysis, and reusable system distillation.

```text
Use $visual-dna-system to extract a reusable Visual DNA Design System from this reference without copying the source brand.
```

```text
Extract the visual DNA of this SaaS landing page and produce JSON tokens plus a downstream production prompt.
```

### Use `visual-design-producer`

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

### Use Both Skills Together

Use both skills when you want to extract visual DNA first, then immediately produce a new artifact.

```text
First use $visual-dna-system to extract the visual DNA from this reference, then use $visual-design-producer to create an original landing page.
```

```text
Extract a de-branded Visual DNA Design System from this screenshot, then produce an original HTML dashboard from it.
```

### Brand Modes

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

### Output Boundaries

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
