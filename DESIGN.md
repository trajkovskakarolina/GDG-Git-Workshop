---
version: alpha
name: Student Portfolio
description: A multi-page personal portfolio for a Computer Science or Bioinformatics student, published on GitHub Pages. The visual concept comes from the student's own field and interests.
colors:
  light:
    primary: "#2F6FDB"
    background: "#F7F7F5"
    surface: "#FFFFFF"
    text: "#1D1F24"
    text-muted: "#5C6270"
    border: "#E3E4E8"
  dark:
    primary: "#7AA7FF"
    background: "#14161B"
    surface: "#1C1F26"
    text: "#ECEEF2"
    text-muted: "#A3A9B6"
    border: "#2C303A"
typography:
  h1:
    fontFamily: Inter, system-ui, sans-serif
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.1
  h2:
    fontFamily: Inter, system-ui, sans-serif
    fontSize: 28px
    fontWeight: 650
    lineHeight: 1.2
  body:
    fontFamily: Inter, system-ui, sans-serif
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.6
  code:
    fontFamily: JetBrains Mono, ui-monospace, monospace
    fontSize: 14px
    fontWeight: 500
rounded:
  sm: 6px
  md: 14px
  full: 999px
spacing:
  sm: 8px
  md: 16px
  lg: 32px
  xl: 72px
  container: 960px
components:
  theme-toggle:
    rounded: "{rounded.full}"
    padding: 8px
  project-card:
    backgroundColor: "{colors.light.surface}"
    borderColor: "{colors.light.border}"
    rounded: "{rounded.md}"
    padding: 20px
---

# DESIGN.md – Student portfolio

> The colours and fonts above are **safe defaults**. Replace them to fit your concept (see Overview).
> This is an example. Write your own DESIGN.md with the prompt in the Path B guide, or fill in everything in [square brackets] here.

## Overview

A personal portfolio website for **[your name]**, a **[Computer Science / Bioinformatics]** student at **[university]**.
Its readers are internship recruiters, professors and classmates, who spend under a minute on it.

**The design itself should tell the visitor who this person is and what they do – before they read a word.**
The whole page follows one visual concept that the student comes up with themselves, from their field, their interests or their personality. It should not look like a generic template.

- **My concept:** [describe it in one or two sentences]

The concept should be clear but not get in the way: text stays readable and the page still works as a normal portfolio.

## Colors

- Choose a palette that fits the concept.
- **Both light and dark mode are required.** Follow the visitor's system setting (`prefers-color-scheme`) and add a small toggle button (sun/moon) in the top corner.
- One main accent colour; other colours only for small highlights.
- Text contrast at least WCAG AA in both modes.

## Typography

- One readable family for body text. A display or monospace font is fine for headings if it fits the concept.
- One large `h1` for the student's name.
- Body text at least 16px, line length at most about 70 characters.

## Layout

Three pages with a shared navigation bar (name on the left, page links and the theme toggle on the right). Max content width 1100px.

1. **Home** (`index.html`) – where the concept is strongest: name, a one-sentence intro, links (GitHub, LinkedIn, Email; optional ORCID or Google Scholar), two or three highlights (e.g. featured project, current focus), and a prominent **Download CV** button linking to `cv.pdf`.
2. **Projects** (`projects.html`) – 3–6 project cards (one column on phones). Each card: title, one-line description, technologies, link, and a line labelled **"What my teammate says:"** (a classmate fills it in later through a pull request).
3. **About** (`about.html`) – a short story (what they study, what excites them, what they love outside class), skills, and **Looking for** (optional): e.g. "I'm looking for a summer internship or student job in [field] from [month]."

Footer on every page: email link and copyright line.

## Elevation & Depth

Flat or very light shadows. Depth, if any, comes from the concept, not from heavy drop shadows.

## Shapes

Shapes follow the concept. Stay consistent across the page.

## Motion & Micro-interaction

Subtle only: hover states on links and cards, a smooth light/dark switch, at most one small animation in the hero. Respect `prefers-reduced-motion`.

## Voice & Content Strategy

- First person, friendly and factual: "I built…", "I'm learning…".
- Short sentences, no buzzwords, no exaggeration.
- **Use placeholder text such as "[Project title]" instead of inventing projects, grades, employers or numbers.** The student replaces every placeholder with real information.
- Never include a phone number or home address – on the page or in the published CV.

## Components

- **Theme toggle** – icon button that switches light/dark and remembers the choice.
- **Link buttons** – for external profiles.
- **Skill tags** – small labels, styled to fit the concept.
- **Project card** – title, description, tech line, link, teammate line.
- **Download CV button** – the most prominent button on the page when the Looking for section is used; links to `cv.pdf` with the `download` attribute.

## Do's and Don'ts

- Do make the Home page understandable in under a minute; it should impress, not overwhelm.
- Do make the concept visible at first glance, in both light and dark mode.
- Do use plain HTML and CSS (Tailwind from a CDN is fine); plain JavaScript only for small interactions (theme toggle, menu on phones, subtle animations).
- Do use semantic HTML (`header`, `section`, `footer`, headings in order) and alt text on images.
- Don't use stock photos of people, fake logos or lorem ipsum.
- Don't link to external images that may disappear; draw shapes with CSS or inline SVG.
- Don't let the concept make text hard to read.
