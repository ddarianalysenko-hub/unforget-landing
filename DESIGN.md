---
name: Unforget
description: The science of learning, built into every course.
colors:
  notebook-cream: "#F3F1EA"
  fountain-ink: "#151515"
  highlighter-lime: "#DDEF6E"
  lime-wash: "#EEF5C4"
  page-white: "#FAF9F4"
  card-white: "#FFFFFF"
  graphite: "#4A4A45"
  pencil-grey: "#6A675F"
  faint-pencil: "#A9A69C"
  rule-line: "#D9D6CC"
  field-edge: "#C9C6BC"
  ink-on-dark: "#D6D4CC"
  correct-green: "#2E7D4F"
  error-red: "#B3261E"
typography:
  display:
    fontFamily: "Instrument Sans, sans-serif"
    fontSize: "77px"
    fontWeight: 700
    lineHeight: 0.96
    letterSpacing: "-2.7px"
  headline:
    fontFamily: "Instrument Sans, sans-serif"
    fontSize: "48px"
    fontWeight: 700
    lineHeight: 1.02
    letterSpacing: "-1.4px"
  stat:
    fontFamily: "Instrument Sans, sans-serif"
    fontSize: "52px"
    fontWeight: 700
    lineHeight: 0.95
    letterSpacing: "-1.5px"
  title:
    fontFamily: "Instrument Sans, sans-serif"
    fontSize: "26px"
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "-0.6px"
  lead:
    fontFamily: "Instrument Sans, sans-serif"
    fontSize: "20px"
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: "-0.4px"
  body:
    fontFamily: "Instrument Sans, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: "Instrument Sans, sans-serif"
    fontSize: "13px"
    fontWeight: 600
    letterSpacing: "1px"
  section-label:
    fontFamily: "Instrument Sans, sans-serif"
    fontSize: "14px"
    fontWeight: 600
    letterSpacing: "0px"
rounded:
  xs: "4px"
  sm: "8px"
  md: "10px"
  lg: "14px"
  xl: "18px"
  panel: "28px"
  pill: "999px"
spacing:
  xs: "8px"
  sm: "12px"
  md: "16px"
  lg: "24px"
  xl: "32px"
  2xl: "48px"
  3xl: "64px"
  4xl: "96px"
components:
  button-primary:
    backgroundColor: "{colors.fountain-ink}"
    textColor: "{colors.card-white}"
    rounded: "{rounded.md}"
    padding: "15px 26px"
  toggle-tab-active:
    backgroundColor: "{colors.fountain-ink}"
    textColor: "{colors.card-white}"
    rounded: "{rounded.pill}"
    padding: "12px 24px"
  toggle-tab-idle:
    backgroundColor: "{colors.card-white}"
    textColor: "{colors.fountain-ink}"
    rounded: "{rounded.pill}"
    padding: "12px 24px"
  input-field:
    backgroundColor: "{colors.card-white}"
    textColor: "{colors.fountain-ink}"
    rounded: "{rounded.md}"
    padding: "11px 12px"
  card-explain:
    backgroundColor: "{colors.card-white}"
    rounded: "{rounded.xl}"
    padding: "24px"
  card-proof:
    backgroundColor: "{colors.card-white}"
    rounded: "{rounded.lg}"
    padding: "22px"
  folder-tab:
    backgroundColor: "{colors.page-white}"
    textColor: "{colors.fountain-ink}"
    rounded: "{rounded.xl}"
    height: "47px"
  folder-tab-dark:
    backgroundColor: "{colors.fountain-ink}"
    textColor: "{colors.highlighter-lime}"
    rounded: "{rounded.xl}"
    height: "47px"
  pill-caption:
    backgroundColor: "{colors.card-white}"
    textColor: "{colors.fountain-ink}"
    rounded: "{rounded.pill}"
    padding: "8px 16px"
---

# Design System: Unforget

## Overview

**Creative North Star: "The Annotated Notebook"**

Unforget looks like a student's well-kept notebook. The page is warm cream paper, everything that matters is written in near-black ink, and the one colour is a lime highlighter dragged across the phrase you should remember. Sections are filed behind folder tabs, and the product mockups are pasted in like pages from the real app.

The mood is calm, editorial and evidence-led. Big, tightly set headlines make the claim. Numbers and their sources back it up. Body copy stays in a quieter graphite for readers who want more. Nothing shouts, nothing loops for attention, and the lime is used sparingly so it always means "this part".

Components feel inked and tactile: solid black buttons, black outlines on proof cards, thin black rules between rows, as if drawn with a pen. Cards may lift softly, but the page itself stays paper-flat.

**Key Characteristics:**
- Cream paper, black ink, a single lime highlighter accent
- Very large, tightly tracked sans headlines; quiet graphite body text
- Lime highlighter marks (a lower-40% band behind text) on the key phrase of a heading
- Folder tabs label the "feature" panels
- Thin full-width ink rules separate rows of stats, steps and audiences
- Real product mockups (laptop and phone) carry the product story

## Colors

One warm neutral paper, one ink, one highlighter. Everything else is a step of grey between them or a functional state colour inside the mockups.

### Primary
- **Highlighter Lime** (`highlighter-lime`): the accent. Highlighter marks on key phrases, the "un" logo chip, the active step, the "pilot." chip and the [05] Pilot tab text on black. Never used for body text on cream.
- **Lime Wash** (`lime-wash`): large panels only: the hero mockup stage and "The Result" band. A tint, never a text colour.

### Neutral
- **Notebook Cream** (`notebook-cream`): the page background and the inner panels of science illustrations.
- **Page White** (`page-white`): the Science folder panel, the pilot form and other "sheet on the desk" surfaces.
- **Card White** (`card-white`): cards, form fields, the toggle track.
- **Fountain Ink** (`fountain-ink`): headlines, body text that must be read, buttons, rules, the dark pilot panel.
- **Graphite** (`graphite`): secondary body text, descriptions under titles, footer links.
- **Pencil Grey** (`pencil-grey`): lead-in lines, citations, "(optional)". Smallest text that still has to pass contrast.
- **Faint Pencil** (`faint-pencil`): decorative only (the "Source" eyebrow). Too light for text that must be read.
- **Rule Line** (`rule-line`) and **Field Edge** (`field-edge`): quiet card borders and input outlines.
- **Ink on Dark** (`ink-on-dark`): body text on the black pilot panel.

### Functional (inside mockups only)
- **Correct Green** (`correct-green`) and **Error Red** (`error-red`): right/wrong states and "fading" warnings in the product mockups. Not used in page chrome.

### Named Rules
**The One Highlighter Rule.** Lime marks one phrase per heading at most. If two things are highlighted, neither is.

**The Ink Is Earned Rule.** Text a visitor must read to decide is Fountain Ink or Graphite. Pencil Grey is for supporting detail, Faint Pencil for decoration only.

## Typography

**Display Font:** Instrument Sans (variable width and weight, 400–700), with sans-serif fallback
**One family only.** Every text on the page, labels and folder tabs included, is Instrument Sans. (JetBrains Mono was removed on 2026-12-09 at the owner's request: too many fonts.)

**Character:** a confident, slightly condensed grotesque set big and tight for claims; hierarchy comes from size and weight, not from a second typeface.

### Hierarchy
- **Display** (700, 77px desktop / 38px mobile at 600, line-height 0.96 / 1.08): the hero h1 only.
- **Headline** (700, 38–53px, line-height ~1.02, tracking −1.1 to −1.4px): one per section ("Students cram, pass, forget.").
- **Stat** (700, 52px, line-height 0.95): the big numbers in the problem rows; 34px inside proof cards.
- **Title** (700, 24–26px, tracking −0.4 to −0.6px): step titles, audience taglines.
- **Lead** (500, 20px, line-height 1.3, tracking −0.4px): stat sentences and section lead-ins.
- **Body** (400, 16–17px, line-height 1.5): descriptions. Keep to ~60–65ch.
- **Label** (600, 13px, uppercase, 1px tracking): "01 · The problem", "The result".
- **Section label** (600, 14px, Graphite): "[03] The science" folder tabs and every section label.

On mobile, headings drop to weight 600 and tracking loosens (−0.03em on the h1).

### Named Rules
**The Tight-at-Size Rule.** Negative tracking scales with size: about −3.5% at display, −3% at headline, 0 at body. Never track body text.

## Layout

A single centred column, max 1240px wide with 32px side padding on desktop (the Science panel widens to 1304px so its card edge lines up with the column). The header's left and right edges define the content edges for every section.

Rows (problem stats, how-it-works steps, audiences) are full-width bands separated by 1px ink rules, with the label or number in a fixed-width left column (220px stats, 64px step numbers, 420px audience names) and text flowing to the right.

Section rhythm currently varies (sections open at 46–88px and some leave 200px+ holes); the spacing scale in the frontmatter is the target. Related things sit closer than unrelated things.

Mobile is a separate 430px-max layout: 20px side padding, a sticky 60px header with a menu button and a "Join the pilot" outline button that appears after the hero, and the hero mockup bleeding off the right edge in a lime-wash panel.

## Elevation & Depth

The page itself is flat: sections separate by tone (cream, page white, lime wash, ink) and by ink rules, not shadows. Device mockups cast real drop shadows because they are physical objects on the desk. Cards may take a soft lift, at rest or on hover, but never a heavy one.

### Shadow Vocabulary
- **Device** (`0 0 0 1px rgba(21,21,21,.12), 0 30px 60px -30px rgba(21,21,21,.45)`): laptop and browser-frame mockups.
- **Phone** (`0 40px 70px -20px rgba(21,21,21,.55)`): the phone mockup, which sits in front.
- **Card lift** (`0 1px 2px rgba(21,21,21,.04), 0 8px 20px -12px rgba(21,21,21,.22)`): soft lift for cards; the strongest shadow a card may take.
- **Chip lift** (`0 8px 20px -14px rgba(21,21,21,.3)`): small floating chips inside mockups.

### Named Rules
**The Paper Desk Rule.** Sections never cast shadows. Devices cast real ones; cards may lift a little; text never does.

## Shapes

Friendly, rounded rectangles throughout. Panels are big (28px), cards medium (14–18px), controls small (10px), chips and toggles fully round. Folder tabs are the signature shape: a tab with 18px top corners attached to a panel whose top-left corner is square (`0 28px 28px 28px`), so tab and panel read as one sheet.

Borders come in two weights: thin grey (1px Rule Line) for explanation cards, and ink (1–2px Fountain Ink) for proof cards, the toggle and step rules.

## Components

### Buttons
- **Shape:** gently rounded (10px).
- **Primary:** Fountain Ink fill, white text, 600–700 weight, 15px 26px padding. The only filled button style.
- **Header button:** same, compact (10px 18px). On mobile it becomes a 1.5px ink outline, 44px tall.
- **Hover / Focus:** not yet defined beyond the link colour change; needs a visible focus ring (2px ink outline, 2px offset; lime on the dark panel).

### Toggle (For professors / For students)
- **Style:** white pill track with a 2px ink border and 4px inset; the active option is an ink pill with white text, the idle one white with ink text. Built as `role="tablist"`.

### Cards / Containers
- **Explanation cards** (Science): white, 1px Rule Line border, 18px radius, 24px padding, with a cream 14px-radius illustration well inside.
- **Proof cards** (The Result): white, 1px ink border, 14px radius, 22px padding: big stat, sentence, citation.
- **Panels:** Lime Wash (hero, result) and Page White / Fountain Ink folder panels (Science, Pilot) at 20–28px radius.

### Inputs / Fields
- **Style:** white, 1px Field Edge border, 10px radius, 11px 12px padding, 15px text (16px on mobile). Labels 13px 600 above the field, "(optional)" in 400 Pencil Grey.
- **Focus / Error / Disabled:** not yet designed.

### Navigation
- Desktop: logo left; three 15px 500 anchor links and the ink "Join the pilot" button right. Not sticky.
- Mobile: sticky 60px header on 96% cream with blur, hamburger opening a full-width list of 52px rows.

### Folder Tab (signature)
A 47px-tall tab in Instrument Sans 600 14px, 28px side padding, sitting on top of its panel. Page White with ink text for The Science; Fountain Ink with Highlighter Lime text for the Pilot.

### Highlighter Mark (signature)
`linear-gradient(transparent 60%, highlighter-lime 60%)` behind a phrase: a marker stroke across the lower 40% of the line. The pilot heading uses a solid lime chip with 10px radius instead.

### Pill Caption
White pill with an ink dot, a bold name and a regular description ("Professors · web app"), anchoring each mockup.

## Do's and Don'ts

### Do:
- **Do** keep the page on Notebook Cream with Fountain Ink text and one Highlighter Lime mark per heading.
- **Do** separate rows with 1px Fountain Ink rules and keep the label/number in a fixed left column.
- **Do** use the folder tab only on sections that sit in their own panel.
- **Do** keep body text at 16–17px, line-height 1.5, ≤65ch, in Fountain Ink or Graphite.
- **Do** give device mockups real shadows and cards at most the Card lift shadow.

### Don't:
- **Don't** introduce a second accent colour in page chrome; green and red live only inside mockups.
- **Don't** use Faint Pencil (#A9A69C) for text a visitor needs to read.
- **Don't** put shadows on sections or panels.
- **Don't** track body text or loosen headline tracking on desktop.
- **Don't** set the lime as a text colour on cream; it only works as a fill or on black.
