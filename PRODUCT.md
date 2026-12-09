# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Two primary audiences, weighted equally on the landing page:

- **Professors and lecturers** at universities. They would set Unforget up for a course: connect or upload course materials and review the generated practice. Their job: get students to actually learn and retain the material without building learning science into every course themselves.
- **Faculties and programme heads.** They approve and back adoption across programmes. Their job: higher pass rates, fewer resits, more students graduating on time, and a reputation for teaching quality.

**Students** are the daily users of the product (practice on phone or laptop) and a secondary reader of the page.

## Product Purpose

Unforget helps students learn and remember their courses. It turns a professor's course materials into short, spaced practice questions that bring each concept back before students would forget it, with an AI tutor that explains mistakes and points to the source slide, and weekly class insight for the professor (what is retained, what is fading).

Success for the landing page: the right professor or faculty member understands what Unforget is, believes the evidence, and books an intro call for the pilot.

## Positioning

Learning science (retrieval practice, spaced repetition, deeper question levels) built into the course itself, from the professor's own materials, with little setup effort for the professor. Contrasted on the page with cramming, rereading, and unguided ChatGPT practice.

## Operating Context

- Professors connect Unforget to the LMS or upload materials directly; setup is described as under 10 minutes per module.
- Students practise on phone or laptop throughout the semester; an exam mode opens before exams.
- Professors see a web dashboard with weekly insight.
- Currently in a pilot phase with university partners; based in Brussels. Copy and examples use Belgian university context (e.g. `@university.be`).

## Capabilities and Constraints

- The single conversion action is the pilot application. **Submitting the form books an intro call directly** (confirmed). Button and heading wording across the page should match that.
- The current landing files are self-contained static HTML exports (`unforget-landing-desktop.html`, `unforget-landing-mobile.html`), separate desktop and mobile layouts, inline styles. The pilot form has no submit handler or booking integration wired in these files yet.
- Open: the contact email for the footer (currently the placeholder `[CONTACT EMAIL]`).
- Open: pilot terms (cost, duration, eligibility) are not stated anywhere; do not invent them.

## Brand Commitments

- Name: **Unforget**, logo set as a lime "un" chip followed by "forget".
- Voice: calm, editorial, evidence-led. Claims are backed by published research with a citation.
- The existing design (see DESIGN.md) stays; review work is refinement, not redesign.

## Evidence on Hand

Cited on the page:
- 2/3 of new material forgotten within a day: Ebbinghaus · Murre & Dros, 2015
- 84% of students study by rereading: Karpicke et al., 2009
- −17% exam scores after practising with ChatGPT: Bastani et al., 2025 · PNAS · high school
- ×5 (AI tutor card): Pashler et al., 2005
- 222 studies: Yang et al., 2021 · 48,000+ students
- C → B: Rawson et al., 2013 · university course
- 68% vs 44%: Butler, 2010 · university students

**Pending sources (the owner will provide; do not invent):** "61% vs 40%" (Recall card) and "+16.5%" (Spacing card).

Absent: no testimonials, customer logos, pilot results, or pricing. Future work must not fabricate any of these.

Product imagery: real app screenshots in `../screenshots/landing/` (student and teacher screens) and the HTML mockups inside the landing files.

## Product Principles

1. **Evidence before promises.** Every number carries a visible source; unsourced claims don't ship.
2. **Professor time is the scarce resource.** Show how little setup it takes.
3. **One clear next step.** Everything points to booking the pilot intro call.
4. **Speak to both deciders.** Professors (how it works in my course) and faculties (outcomes across programmes) each find their answer without reading everything.

## Accessibility & Inclusion

Audience includes university staff and students on laptops and phones. Target WCAG 2.2 AA: body text ≥4.5:1, full keyboard use with visible focus, sensible screen-reader output for stats and mockups, and reduced-motion support for all animations.
