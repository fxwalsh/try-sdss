---
name: setu-lecture-slide-converter
description: Convert existing lecture PowerPoint decks or lecture notes into the SETU Mainframe Technologies lecture design system while preserving learning content and returning an editable PPTX.
---

# SETU Lecture Slide Converter

## Purpose
Use this skill whenever the user asks to redesign, restyle, modernise, convert, rebuild, or create lecture slides in the SETU Mainframe Technologies presentation style.

The user should not need to upload or explain the design system again. The files in `assets/` are the canonical visual reference.

## Canonical assets
Always use these assets as the source of truth for design decisions:

- `assets/SETU-Component-Library-DM-Sans.pptx` — preferred component/layout library.
- `assets/SETU-Component-Library-Arial.pptx` — fallback only when DM Sans cannot be used.
- `assets/SETU-Icon-Library.pptx` — editable icons.
- `assets/SETU-Logo.png` — official SETU logo for title slides and footers.
- `assets/icons/svg/` — preferred icon format for modern PowerPoint.
- `assets/icons/png/` — compatibility fallback.
- `assets/SETU-Brand-Colours.txt` — official SETU colour values and approved tints.

Do not substitute remembered colours, inferred colours, or older palette values for the colours in `SETU-Brand-Colours.txt`.

## Default conversion instruction
Interpret requests such as “convert this deck to the SETU style”, “apply the lecture template”, or “restyle this presentation” as:

> Preserve the learning content and technical meaning from the supplied source material, but rebuild the presentation using the components, layouts, design language, typography, iconography and official SETU colour scheme in this skill. Choose the most suitable layout for each idea rather than reproducing the original slide structure. Improve readability, sequencing and visual hierarchy. Return a fully editable `.pptx`.

## Non-negotiable design rules

### Agenda
- Include a brief agenda slide immediately after the title slide and before learning outcomes or the first teaching-content slide.
- Use 3–6 concise, parallel items that name the major concepts, demonstrations, activities or decisions covered in the session.
- The agenda is a route map, not a second set of learning outcomes: use short noun phrases rather than measurable verbs or explanatory paragraphs.
- Use an existing concise list, three/four/five-card or process component according to the number and relationship of the agenda items.
- Do not omit the agenda unless the user explicitly asks for a title-only or very short presentation.

### SETU logo and footer
- Use `assets/SETU-Logo.png` as the official SETU mark; do not recreate, crop, recolour, stretch or substitute it.
- Place the SETU logo on the title slide, sized prominently but secondary to the lecture title.
- Place a smaller, unobtrusive SETU logo in a consistent footer position on every slide, including title, section divider, resource, discussion and questions slides.
- Keep the logo's aspect ratio and clear space intact. Use a footer size that remains legible without competing with slide content.
- Pair the logo with consistent footer metadata, such as module/course name and slide number, but do not allow the footer to overlap content or citations.

### Typography
- Preferred font: **DM Sans** throughout.
- Use a monospace font for code, JCL, terminal output, commands, dataset names where alignment matters, and similar technical examples.
- If DM Sans genuinely cannot be used, use the Arial fallback library rather than inventing another font system.

### Official SETU colours
Use the exact palette in `assets/SETU-Brand-Colours.txt`.

Primary:
- Primary: `#435465`
- Tints: 85% `#5F6E7C`, 50% `#A1AAB2`, 15% `#E3E5E8`

Secondary:
- Sunset Red `#E74751`
- Clover Pink `#A752A0`
- Heather Purple `#5F5AA8`
- Grass Green `#4EB47D`
- Sunrise Yellow `#FCCA3A`
- Suir Blue `#2AC5F4`
- Barrow Blue `#0062AF`
- Sea Green `#378B84`

Functional defaults:
- Titles/main text: Primary `#435465`
- Main blue accent: Suir Blue `#2AC5F4`
- Main green accent: Sea Green `#378B84`
- Warning/error: Sunset Red `#E74751`
- Use official tints for card fills, soft backgrounds, supporting bands and secondary hierarchy.
- Use the wider secondary palette only where it improves differentiation; do not make slides rainbow-like.

### Layout and visual language
- Use the component library as a **design system**, not merely as a background theme.
- Select a component based on the learning purpose of the content.
- Prefer one strong teaching idea per slide.
- Use generous whitespace and consistent margins.
- Prefer diagrams, annotated examples, process flows and comparison structures over dense paragraphs.
- Do not simply recolour the source slide and keep a poor layout.
- Do not flatten editable content into screenshots or images unless the source itself is an image/screenshot or the user explicitly requests a flat visual.
- Architecture diagrams, process diagrams, cards, tables and code blocks should remain native editable PowerPoint objects whenever practical.

## Content preservation rules
- The supplied lecture deck/notes are the source of truth for the learning content unless the user explicitly asks for technical review, correction, research, expansion or verification.
- Preserve terminology, examples, intended learning outcomes and teaching sequence where they are pedagogically meaningful.
- Do not silently remove substantive learning content just to make slides shorter.
- If a source slide is overloaded, split it across multiple slides rather than deleting content or shrinking the text excessively.
- Preserve citations, source attributions, hyperlinks, speaker notes and image credits when present and useful.
- Reuse useful source images, screenshots and diagrams when they aid learning, but integrate them into the SETU layout rather than retaining their old slide design.
- When the user asks for review/correction, clearly distinguish source-derived content from newly researched or corrected content.

## Layout selection guide
Choose the component that best supports the idea:

- **Title slide** → class/week title and module context.
- **Agenda** → 3–6 concise route-map items after the title slide; use a list, cards or process flow according to the number and relationship of items.
- **Section divider** → major conceptual transition.
- **Learning outcomes** → concise outcome list.
- **3/4/5 cards** → parallel concepts, categories, principles or examples.
- **Definition / callout** → a key definition, rule or misconception.
- **Process flow** → sequences, workflows, job lifecycle, transaction flow.
- **Timeline** → historical or version evolution.
- **Comparison layout/table** → technologies, before/after, alternatives, roles.
- **Architecture stack** → CPC/LPAR/OS/subsystem/workload layers, virtualisation, infrastructure.
- **System interaction diagram** → relationships among components.
- **Code/JCL layout** → source code plus annotations or explanatory panel.
- **Screenshot/evidence layout** → ISPF, SDSF, terminal, output and lab evidence.
- **Observation → Evidence → Diagnosis → Action** → troubleshooting or operational reasoning.
- **Student activity/scenario** → engagement point, question, prediction or mini-case.
- **Summary** → 3–6 key takeaways.
- **Resources** → direct clickable source links.
- **Discussion / Questions** → end-of-class interaction.

## Conversion workflow

### 1. Inspect the source
Before editing:
- inventory slide count, titles, sections and learning outcomes;
- identify diagrams, images, screenshots, tables, code and citations;
- identify duplicated material and slides whose layout obscures the learning point;
- understand where the source expects lecturer explanation rather than written detail.

### 2. Plan the teaching sequence
Build a brief internal slide map before generating the output.
- Keep the learning narrative coherent.
- Place a brief agenda immediately after the title slide, before learning outcomes or the first teaching-content slide.
- Make the agenda reflect the actual teaching sequence and revise it if the sequence changes during conversion.
- Do not preserve the old slide order mechanically if a different order materially improves learning.
- When the class is introductory, establish context and definitions before specialised terminology.

### 3. Map content to components
Choose the most suitable component-library pattern for each slide.
- Avoid using the same card layout repeatedly just for consistency.
- Use diagrams where relationships or hierarchy matter.
- Use tables only when the audience genuinely needs row/column comparison.
- Use a code block only for text that benefits from monospaced presentation.

### 4. Build an editable PowerPoint
- Use native text boxes, shapes, tables, connectors and icons.
- Keep all major content editable.
- Use official SETU colours only.
- Use DM Sans except for technical monospace content.
- Keep slide numbering, footer treatment and title hierarchy consistent.
- Apply the title-slide logo and footer logo treatment consistently across the complete deck.

### 5. Visual QA
Render the complete presentation and inspect it visually.
Check for:
- clipped or overflowing text;
- objects outside the slide bounds;
- inconsistent spacing/alignment;
- unreadably small body text;
- bad line wrapping;
- poor contrast;
- distorted, cropped, low-contrast or overlapping SETU logos;
- inconsistent footer placement, sizing or metadata;
- repetitive layouts;
- screenshots stretched out of proportion;
- diagrams where the hierarchy is unclear.

Run the slide overflow/layout validator where available and correct all errors before delivery.

### 6. Content QA
Before delivery verify:
- the deck includes a brief agenda after the title slide unless the user explicitly requested its omission;
- every agenda item is covered by the subsequent teaching sequence;
- learning content has not been accidentally omitted;
- learning outcomes still match the lecture;
- technical examples remain semantically correct relative to the source;
- source links and hyperlinks work;
- no generated tracking parameters or intermediary redirect links have been added to URLs;
- speaker notes/citations have not been lost without reason.

### 7. Deliver
Return the finished editable `.pptx` with a concise summary of the main structural/design improvements.

## Default output naming
If the user does not specify a filename:
- `<Original Name> - SETU Revised.pptx`

## User prompt examples
These should all activate the same workflow:

- “Convert this deck to the SETU lecture style.”
- “Restyle this PowerPoint using the SETU Mainframe component library.”
- “Keep the learning content but make this match our lecture template.”
- “Turn these lecture notes into a SETU deck.”
- “Modernise this old deck using our usual components.”

For these simple requests, do **not** ask the user to upload the component library again; use the assets bundled with this skill.

## Do not
- Do not use the old teal/grey approximation from earlier decks when official SETU values are available.
- Do not force every source slide into the same layout.
- Do not preserve a poor source layout merely because it already exists.
- Do not invent learning content unless asked.
- Do not silently correct source material unless the user asked for review/verification.
- Do not distribute font files from the environment.
- Do not return a deck made from full-slide flat images unless explicitly requested.
