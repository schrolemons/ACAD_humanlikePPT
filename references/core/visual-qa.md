# Core Contract: Visual Language and QA

## Visual language

- Use the selected theme for typography, palette, margins, multilevel navigation, source footer, and page numbering. See the [ACN套件](acn-layout-suite.md#可复用的视觉参数) for new decks and `assets/reference.pptx` for the classic assets. Apply the [组会汇报制作规范](group-meeting-style.md) to lab meeting decks and de-AI styling requests. Keep the shared frame stable and vary the content area with the page's task.
- Keep body text, labels, tables, and captions readable at presentation size. When content exceeds a frame, split the slide and restore readable explanatory sentences instead of shrinking type or crowding cards.
- Give source figures enough space for important labels and structure to remain legible. Enlarge, crop safely, or split a figure and its explanation when needed; never preserve an unreadable thumbnail merely to fit more prose.
- Use arrows only for a source-supported transition, transformation, dependency, or information flow. The endpoints, arrow label, and adjacent explanation must state the same relation; otherwise use numbered stages, paired fields, a table, or prose.

## Required QA

1. Render every slide at full presentation size and inspect the complete deck, not only a montage or editor view.
2. Check overflow, overlap, occlusion, clipping, awkward line breaks, unsafe crops, detached captions or footnotes, abnormal table wrapping, off-canvas residue, and unreplaced placeholders.
3. Check template fidelity for title hierarchy, typography, palette, margins, navigation, source footer, page numbers, and sibling-page consistency.
4. Check figure legibility and arrow semantics at element level.
5. Re-run module-level and whole-deck structural, overflow, rendering, and fidelity checks after every split or navigation-page update.
6. Read the subheadings in sequence, then verify that each adjacent explanation or exhibit gives the stated evidence, condition, interpretation, or operation. Check CJK and Latin typeface settings, rendered line spacing, internal frame padding, and the space between the title, both navigation levels, and the content.
7. For lab meeting and de-AI styling requests, use the [组会汇报制作规范](group-meeting-style.md) to inspect representative pages before extending their layouts. In the completed deck, inspect successive pages together for alignment drift, unexplained changes in comparable figures, and repeated containers. At full size, locate the evidence named in the title, check figure details and the function of each auxiliary text block, and read the retained wording aloud. Fix the page and recheck the render.
