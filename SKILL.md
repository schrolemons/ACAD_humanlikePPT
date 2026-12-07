---
name: acad-humanlike-ppt
description: "Create or revise source-faithful PowerPoint presentations for paper reading, technical explanations, work progress, results, and conclusions with a reusable, extensible layout library. Use when the user invokes $acad-humanlike-ppt, selects ACAD_humanlikePPT, asks to build a PPT from source documents without inventing content, or requires careful handling of multi-chapter structure, progressive navigation, multi-point, image, table, source-footer, and speaker-note pages."
---

# ACAD_humanlikePPT

Create a traceable presentation under the shared [source-fidelity](references/core/source-fidelity.md), [notes-and-sources](references/core/notes-and-sources.md), and [visual-QA](references/core/visual-qa.md) contracts. Use [module-registry.json](module-registry.json) for discovery and [module-interface.md](references/module-interface.md) for connection and maintenance fields.

For a lab meeting, paper reading group, or a request to remove “AI 味”, read the [组会汇报制作规范](references/core/group-meeting-style.md). Use the [ACN参考版式套件](references/core/acn-layout-suite.md) for new decks without a designated master, across paper reading, technical explanations, business reviews, project progress, and decisions. Preserve a supplied or existing master when required. Each content subheading summarizes a point and its adjacent text explains it. For academic decks, prioritize legible source figures and a short reading cue. Apply the [原图优先与中文阅读](references/core/acn-layout-suite.md#原图优先与中文阅读) profile to figure slides, agendas, and data displays. For mixed evidence pages, use the ready-to-copy complex pages 25–32, their notes, and the paired filled preview in the same layout suite. Use the reusable asset directly and preserve the evidence roles, spacing, and text groups.

## Architecture

Structural modules are the upper orchestration layer, not peers of content modules. They freeze and maintain the `structure-map`, insert orientation pages at narrative boundaries, and apply page spans and navigation state. Content modules are the source-faithful page units they organize; structure modules do not rewrite content-module fields or claims.

The required multi-chapter sequence is:

`封面 → 全局总览 → 第一章目录 → 第一章内容 → 第二章目录 → 第二章内容…`

Never stack all chapter-directory pages together. Treat user- or source-defined subparts separated by enumeration commas, commas, semicolons, or numbering as independent `section_id` units unless the user or source explicitly combines them.

## Workflow

1. Read the designated material and preserve the specified order. For a logicalPPT handoff, keep its approved screen text, figure files, and evidence bindings. See [输入与交接](references/core/acn-layout-suite.md#输入与交接). Other sources enter the same structure and module workflow directly.
2. Load only `deck-structure-planner` and freeze the `structure-map` before layout work.
3. Insert structural modules at their narrative positions: whole-deck overview after the cover, each chapter agenda immediately before that chapter's content, and progressive navigation on the content it governs.
4. Identify each content page's job and supporting material, then route each content unit to exactly one content module in the registry.
5. After any content split, recalculate directory page ranges, navigation page ranges, active states, page numbers, and transitions.
6. Run per-module QA and then whole-deck structure, source, Notes, overflow, rendering, and template-fidelity QA.

After structure planning, read only the references for the modules selected by the frozen `structure-map`; do not load every module reference by default. Use each selected module's independent PPTX asset for its content contract, or its corresponding ACN layout for styling. Keep all claims inside the core evidence boundary.

When explaining repository code structure, training structure, or evaluation structure, also read [code-structure](references/core/code-structure.md). Present module composition before internals, distinguish assembly from execution order, and carry the user's annotations into readable module blocks.

## Template placeholder state

Treat reusable module PPTX files as field-contract templates, not as miniature sample reports. Their replaceable visible text must use semantic guidance labels such as `章节标题`, `分组标题`, `要点标题`, `要点说明`, `输入`, `处理`, `输出`, and `来源页码`; do not populate those slots with a particular paper, model, conclusion, experiment, or robot. Keep the labels specific enough to reveal hierarchy and reading order, but never add instructions such as “请替换” to the visible slide.

When producing an actual report, replace the guidance labels in retained fields with readable source-faithful wording from the designated documents. Remove optional fields and their visual containers when they add no page-specific information. Preserve required source, navigation, and content fields and the relationships needed to understand them.

## Unmatched page needs

If a page need has no matching registry entry, follow the candidate approval gate in [module-interface.md](references/module-interface.md#candidate-extension-gate): build and show an isolated candidate under the task workspace, preserve the formal registry and module assets until the user explicitly approves that exact layout, then register one independent module.
