# Visual DNA Skills

[中文](README.md) | [English](README.en.md)

视觉 DNA 提取与视觉生产的 Codex Skills 库。默认展示中文版。

## 核心运行方式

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

## 安装

将两个 skill 目录复制到 Codex skills 目录：

```bash
cp -R skills/visual-dna-system ~/.codex/skills/
cp -R skills/visual-design-producer ~/.codex/skills/
```

安装后开启新的 Codex 会话，让 skill metadata 刷新。

## 单独调用 `visual-dna-system`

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

## 单独调用 `visual-design-producer`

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

## 联合调用两个 skills

用于先提取视觉 DNA，再立即生产新产物。

```text
调用视觉提取之后进行生产：先从这个网站提取视觉 DNA，然后用提取出来的 DNA 生产一个 landing page。
```

```text
先做 visual-dna-system，再把结果交给 visual-design-producer，生成一个 AI 产品官网。
```

## 品牌模式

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

## 产物边界

`visual-dna-system` 只负责提取，不生产最终网站、dashboard、deck、海报、App UI 或 prototype。

`visual-design-producer` 默认输出 HTML，并在交付前检查：

- 是否遵守 `Producer Handoff -> Visual DNA -> standalone brief` 输入优先级
- 是否读取了用户提供的真实目标上下文
- 是否避免复制源品牌身份
- 是否正确处理 `brandless` / `brand-on`
- 是否遵守 HTML engineering spec
- 是否避免假数据、无意义装饰和常见 AI 视觉套路

## 仓库结构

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
