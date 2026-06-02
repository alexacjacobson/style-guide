# PRD: Alexa Jacobson — Personal Style Guide Site
**Assignment 0 | Module 2 Deadline**

---

## Overview

A personal design system documentation site that articulates Alexa Jacobson's visual language as a product designer. The site functions as both a deliverable for class and a living artifact that could live alongside her portfolio. It should feel like an editorial design object — precise, personal, and unmistakably hers.

**Design mantra:** *"Systems thinker. Story designer."*

**Illustration style:** Hand-drawn and clean-sketchy using a wavy pen tool — intentionally imperfect, meant to evoke feeling and tell stories rather than be perfectly polished.

**Core tension to hold:** Playful precision. The warmth and story-first thinking of a human-centered designer, expressed through a controlled, editorial visual system.

---

## Goals

- Document Alexa's design aesthetic in a structured, referenceable format
- Demonstrate her design voice *through* the site itself — the medium is the message
- Build something deployable (Vercel, Netlify, or GitHub Pages via Claude Code)
- Earn an A by exceeding the minimum 6-section requirement with thoughtfulness and craft

---

## Design Direction

### Aesthetic
**"Editorial Warmth"** — light and airy base with confident color moments. Think a well-designed health magazine meets a design system doc. Clean enough to be taken seriously; expressive enough to be remembered.

### Color System
All colors sourced directly from Alexa's bloom illustration files. Finalized and locked.

| Token | Name | Hex | Role |
|---|---|---|---|
| `--color-base` | Blush White | `#FAF5F8` | Page background |
| `--color-primary` | Deep Pink | `#D45FA8` | Primary accent — CTAs, section numbers, active nav, key links |
| `--color-petal` | Petal | `#FFB8E7` | Tint surface — tag fills, card backgrounds, hover states |
| `--color-orange` | Marigold | `#FF6E48` | Energy accent — "new" tags, hover on project cards, case study numbers. Never in large blocks. |
| `--color-aqua` | Aqua | `#79DAE3` | Cool accent — data elements, health-tech nod, counterpoint to pink |
| `--color-green` | Forest | `#067A42` | Surprise accent — dividers, icons, small labels. Earns its place by appearing rarely. |
| `--color-ink` | Ink | `#1A1A1A` | Body text, headings |

**Usage rule:** Pink leads, orange punctuates. Someone scanning the page should feel pink immediately and notice orange with delight. Aqua and forest are supporting cast — used with restraint.

### Typography
Finalized and locked.

- **Display / Headlines:** *Cormorant Garamond* — high-contrast editorial serif with ultra-thin hairline strokes. Use italic in `#D45FA8` for personality moments (the pink italic half of paired headlines). Use upright for authority. Available free via Google Fonts. This is in the same visual family as high-fashion editorial serifs (Canela, Editorial New) but more literary and timeless — distinctly Alexa, not trend-chasing.
- **Body / UI:** *Plus Jakarta Sans* — geometric sans that reads as warm and precise. Used for all body copy, navigation, labels, captions, and functional UI text.
- **Mono:** *JetBrains Mono* — for hex values, code snippets, and technical labels in the style guide.

**Pairing logic:** The contrast between Cormorant's delicate high-contrast serifs and Jakarta's clean geometry mirrors the core tension of the brand — systems precision + organic warmth.

**Portfolio headline (finalized):**
> Product Designer — *systems thinker,* story maker

"Product Designer" in Cormorant upright; "systems thinker," in Cormorant italic `#D45FA8`; "story maker" in Cormorant upright. This replaces the current "Product Designer shaping design solutions and visual stories."

### Layout Principles
- Loose doc-site structure: fixed left sidebar navigation, main content scrolls right
- Sections are clearly delimited but the layout *within* each section can break the grid — asymmetric pairings, overlapping elements, large pull quotes
- Generous white space as the default; color and density used for emphasis
- Section numbers (01, 02...) as structural anchors — nod to existing portfolio pattern
- Max content width ~800px; sidebar ~220px

---

## Site Architecture

### Navigation (Fixed Left Sidebar)
```
✦ Alexa Jacobson      ← bloom mark + name, styled
──────────────────
00  Introduction
01  Color
02  Typography
03  Spacing & Layout
04  Components
05  Voice & Tone
06  Illustration
07  Image Style
──────────────────
↗ View Portfolio      ← link out to Framer portfolio
```

### Section Specifications

#### 00 — Introduction
- Short paragraph: who you are, what you design, what this document is
- Tone: first-person, warm, direct — no corporate bio language
- Include one defining phrase or design mantra (e.g. "I design for the gap between how people feel and what their body is doing" or something that captures your cross-project through-line)
- Optional: a small self-portrait illustration or abstract mark

#### 01 — Color
- Display full palette as large swatches with:
  - Name you've given each color (not just "Blue")
  - Hex value (in mono type)
  - Usage note: "Primary accent — used for key actions and highlights"
- Organize into: Primary / Secondary / Neutrals / Do Not Use (e.g. pure black, pure white)
- Live example: show a mini card component using the palette in action

#### 02 — Typography
- Show both typefaces in display: specimen-style, not just a list
- Type scale: H1 → H2 → H3 → Body → Caption → Label — with px/rem values
- Pairing rationale: 2–3 sentences on why these two faces work together
- Show italic/weight variants in context
- Live example: a mock section header styled with the full type system

#### 03 — Spacing & Layout
- Spacing scale: define your base unit (e.g. 4px or 8px) and multiples
- Show a visual grid diagram — column count, gutter, margin
- Layout principles in your own words — at minimum these five:
  1. *"Whitespace is not emptiness — it's emphasis."*
  2. *"No extra linework. Headlines carry the story. Decorative rules, dividers, and borders are clutter unless they're doing structural work. Text and imagery are enough."*
  3. *"Big headlines, clean space. Let the type do the heavy lifting."*
  4. *"Color carries meaning. Never decoration alone."*
  5. *"Two headline weights, same color family. Primary statement bold and dark; supporting thought toned down. Never two competing colors — same tone, two shades."*
- Note on principle 5: In presentations, primary headline is black `#1A1A1A`, supporting text is gray. In other artifacts, any palette color can be used — but always in two shades from the same family (e.g. `#D45FA8` + `#FFB8E7`, never `#D45FA8` + `#79DAE3` in the same headline pair).
- Note that principle 2 applies across all contexts — UI, case studies, presentations. It's a named aesthetic decision, not a default.
- Show a before/after example: a layout with unnecessary linework vs. the same layout stripped clean

#### 04 — Components
Six components, all live-coded. For each: rendered example, name + usage context, annotated design decisions.

**Component 1 — Button system** *(finalized)*
- Style: full pill shape (`border-radius: 100px`), 2.5px stroke, Plus Jakarta Sans 500
- Three variants: Primary (filled `#D45FA8`), Secondary (outlined `#D45FA8`), Ghost (outlined neutral)
- The pill shape deliberately echoes the bloom illustrations — organic roundness carried into UI
- Used for all CTAs, project links, and actions across portfolio and style guide

**Component 2 — Phase / status pill**
- Color-coded label with dot indicator and short text
- Palette-mapped: each phase/status gets a specific system color
- Pulled from Stella (cycle phases) — demonstrates color as meaning, not decoration
- Reusable for any categorical status label across projects

**Component 3 — Data card with trend**
- Stat value + label + directional trend vs. baseline
- Upward trend in Forest `#067A42`, downward in Deep Pink `#D45FA8`, stable in neutral
- Pulled from Emma's Twin health metrics
- Demonstrates health-data design thinking and baseline-relative communication

**Component 4 — Input field**
- Pill-shaped to match button system (`border-radius: 100px`)
- Two states: focused (2px `#D45FA8` border), default (neutral border)
- Consistency between inputs and buttons is a named design decision — same shape language throughout

**Component 5 — Toggle switch**
- On state: `#D45FA8` track, white thumb
- Off state: neutral track, white thumb
- Used in Stella and Emma's Twin settings flows

**Component 6 — Progress dots with label**
- Active state: elongated pill in `#D45FA8`
- Inactive: small circle in `#FFB8E7`
- Includes optional section label in pink next to active dot (e.g. "01 — Research")
- No linework — shape and color do all the work
- Navigation between case study chapters or onboarding steps

**Navigation pattern — text + arrow**
- Previous: neutral text + left arrow
- Next: `#D45FA8` text + right arrow
- No borders, no pill wrappers — type only
- Consistent with no-linework principle

#### 05 — Voice & Tone

**Three principles:**

**01 — Every project leads with a story**
Before the brief, the problem, or the solution — there's a person. A context. A reason it matters. The story isn't decoration; it's the argument for why the design exists. The specs follow.

**02 — Short sentences that land, then breathe**
When something is important, it gets its own line. No padding, no connector words, no burying the point in a paragraph. Write until the idea is complete — then stop. The white space after a strong sentence is part of the sentence.

**03 — Direct and genuine — never corporate**
Write how you talk. Honest, warm, specific. No jargon, no passive voice, no buzzwords dressed up as insights. A section called "The Vibes" communicates more than "Moodboard Exploration." Your voice is a design choice too — own it.

**Word bank:**

Reach for: `intentional` `honest` `clear` `bold` `purposeful` `relevant` `systems` `direct` `thoughtful` `kind` `genuine` `real` `alive` `story`

Avoid: `robust` `user-centric` `frictionless` `leverage` `innovative` `optimize` `stakeholder` `deliverable` `synergy`

**Tone by context:**
- **Case study** — story first. Lead with the human, then the problem, then the work. Data supports — it never leads.
- **UI copy** — warm and direct. Conversational without being cutesy. "How are you feeling?" not "Input mood data."
- **Presentations** — one idea per slide. Big headline IS the argument. Two headline weights, same color family — primary bold/dark, supporting toned down.
- **Bio / intro** — first person, honest, specific. Belief over credentials. Architecture background up front — it's the differentiator.

#### 06 — Illustration & Mark-Making *(core section — not optional)*
Your hand-drawn, sketchy illustration style is one of the most distinctive things about your work. This section names and codifies it so it can be used consistently across the style guide site itself and in future projects.

**The style itself**
- Organic, imperfect linework — strokes that don't fully close, overlapping marks, visible hand
- Loose fill areas that don't stay inside the lines (intentional, not sloppy)
- Multi-layered paths giving depth without shading
- The blooms are the clearest example: same shape rendered in every palette color, used as a flexible visual motif
- Feeling it creates: approachable, alive, personal — the opposite of sterile

**Where it appears in your work**
- Emma's Twin: hand-drawn device sketches and system diagrams alongside clinical data UI
- BPM microscope illustrations — organic form meeting scientific context
- The blooms, used decoratively in your portfolio header

**Rules to codify:**
1. **Illustration for concept, UI for function** — sketchy style appears in diagrams, annotations, empty states, and decorative moments. Never in functional UI components.
2. **Palette-matched always** — any illustration uses your system colors only. The blooms are the template: same mark, different color, infinite flexibility.
3. **Scale with intention** — large illustrations anchor hero moments; small spot illustrations add personality to transitions and empty states.
4. **Never generic** — illustrations should feel drawn for this context. The sketchiness only works if it looks intentional.

**On the style guide site itself**
- Bloom SVGs used as decorative elements — section dividers, sidebar accents
- A single bloom as the favicon / nav logo mark
- Section headers may include a small hand-drawn accent or underline stroke
- Sketchy style does NOT apply to navigation or functional icons — keep those clean

**Icon system**
- Use a clean geometric icon set (Lucide, Tabler, or Phosphor — all free) for all functional UI icons
- Reserve illustration for decorative, expressive, and conceptual moments
- The contrast between clean icons and organic illustration is itself a named design decision

#### 07 — Image Style
- Photography tone: warm natural light for lifestyle/product; clinical precision for health data — you use both intentionally
- UI mockups: device frames used sparingly, prefer edge-to-edge or floating compositions over heavy chrome
- GIFs and motion: used deliberately to show interaction, never as decoration — each GIF earns its place by demonstrating something static can't
- Show 3–4 example image types with annotation: bloom illustration, hand-drawn sketch, UI mockup, data visualization

---

## Technical Spec

### Stack
- **HTML + CSS + Vanilla JS** (preferred for Claude Code simplicity and fast deployment)
- OR **React** if interactivity warrants it
- No build tools required — single `index.html` or simple multi-file structure
- Deploy to **Vercel** (drag-and-drop or GitHub integration) or **Netlify**

### Key Behaviors
- Fixed sidebar with active section highlighting (scroll-spy)
- Smooth scroll to section on nav click
- Responsive: sidebar collapses to top nav or hamburger on mobile
- Color swatches: click to copy hex value to clipboard
- All fonts loaded via Google Fonts CDN or similar

### File Structure
```
style-guide/
├── index.html
├── style.css
├── script.js
├── assets/
│   ├── fonts/        (if self-hosted)
│   └── images/
└── README.md
```

---

## Content To-Dos (Before Building)

These are things Alexa needs to decide/write before or during build:

- [ ] ~~Finalize exact hex values for the 5-color palette~~ ✅ Done
- [ ] ~~Choose final display and body typefaces~~ ✅ Cormorant Garamond + Plus Jakarta Sans
- [ ] ~~Write the Introduction paragraph~~ ✅ Done

**Introduction paragraph (finalized):**
I came to product design through architecture — where I fell in love with a simple truth: *design doesn't decorate life, it shapes it.* That truth drives everything I make. I think in systems, design for real people, and stay close to the gap between how life is and how it could be. As an endurance athlete, I know firsthand what it means to push toward your best self — and I've made that the center of my work. I believe the most meaningful thing design can do is help people *make the most of being alive* — and I'm here to spend my career telling those stories.
- [ ] ~~Write the design mantra / defining phrase~~ ✅ "Systems thinker. Story designer."
- [ ] ~~Draft Voice & Tone word bank and principles~~ ✅ Done — 3 principles, word bank, tone by context
- [ ] ~~Decide names for each color swatch~~ ✅ Done
- [ ] ~~Choose which 2–3 components to build live~~ ✅ Button system, Phase pill, Data card, Input field, Toggle, Progress dots + Text/arrow nav
- [ ] ~~Decide which bloom SVGs to use on the site and where~~ ✅ Pink bloom as favicon + nav logo mark. All blooms used together in falling flowers animation for portfolio/style guide hero moments.
- [ ] ~~Decide on icon library~~ ✅ Lucide

---

## Success Criteria

The site succeeds if:
1. Someone who has never met Alexa can look at it and accurately describe her design sensibility
2. The site itself is an example of her aesthetic — not a generic doc template
3. Every section has at least one *live* example (not just text description)
4. It is deployed and accessible via a public URL
5. It holds the tension between editorial refinement and genuine warmth — **playful precision**

---

## What to Build First (Claude Code Session Plan)

**Session 1:** Scaffold + layout
- Fixed sidebar, scroll-spy active states, section structure, typography loaded, color variables set

**Session 2:** Sections 00–02
- Introduction, Color swatches with copy-to-clipboard, Typography specimen

**Session 3:** Sections 03–04
- Spacing diagram, 3 live-coded components

**Session 4:** Sections 05–06 + polish
- Voice & Tone, Image Style, responsive behavior, micro-interactions

**Session 5:** Deploy
- Final review, Vercel deploy, submit URL
