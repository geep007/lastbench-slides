# Design System — "Editorial Blue"

Deck: **Code as a Design Medium** · Geet / Atomic Designz for LastBench Studios
Density: **Low / speaker-led**. Stage: fixed **1920×1080**, scaled uniformly.

Editorial, type-led, ornament-free. No gems, brush swipes, ghost numbers, or glyph
decorations — the deck carries itself on typography, whitespace, and one blue.

---

## 1. Palette

| Token | Hex | Use |
| --- | --- | --- |
| `--blue` | `#2540E6` | Dominant near-royal blue. Accents, section panels, italics on white. |
| `--ink` | `#141416` | Headlines + body text. |
| `--paper` | `#FFFFFF` | Default slide ground. |
| `--cream` | `#EDF0FF` | Text on blue panels. |
| `--chartreuse` | `#EAF0A6` | Rare accent — italics + email on blue panels only. |

EdelGive ripple palette (slide 7 only): `#BFE9F2` → `#5FC7D6` → `#2E9FB8` → `#1E7A8C` → `#14584F`.

## 2. Typography — editorial two-voice

| Role | Font | Where |
| --- | --- | --- |
| **Display** | **Fraunces** (high-contrast serif), 400, title case | All headlines, cover, panel titles, principles, card titles. |
| **Accent** | **Fraunces italic**, blue (or chartreuse on panels) | Accent words / section subtitles — replaces any script font. |
| **Structural** | **Archivo**, uppercase, `.3em` tracking, 600 | Eyebrows, labels, chip text, footer, page number. |
| **Body** | **Archivo** 400 | Sublines, card copy, captions. |

Roman + italic of the *same* serif is the whole personality — do not reintroduce a
brush/script face. Scale: display 100–184px · principles 72px · body 30–32px · label 22px.

## 3. Layout rules

- Left-anchored, asymmetric, generous whitespace. Cover and content slides start hard-left.
- Numbered items = italic serif numeral + title-case serif label. No boxes, no icons.
- **Full-color blue panels reserved for section transitions + close only** (slides 3, 6, 11).
- Watercolour bleed (`feTurbulence`+`feDisplacementMap`) kept ONLY on blue panels + the ripple
  slide, at low opacity (~0.4). It is the deck's water theme, not decoration.
- Photography rare + duotone (grayscale + blue multiply), full colour on hover (slides 6–8).
- Copy stays terse: one idea per slide, ≤2 short sentences of body.

## 4. Motion

Single staggered `.reveal` rise per slide (0.08–0.54s). Interactive slides (5 Playground,
7 Ripple) respond to cursor. Ripple rAF runs only on its own slide. Honors `prefers-reduced-motion`.

## 5. Interactive brush layer

A full-stage canvas (`#brushLayer`, `mix-blend-mode:multiply`, `pointer-events:none`) sits
over every slide. Press-and-drag paints a blue brush ribbon (parallel translucent strands +
dry-brush speckle) using the deck's generative technique. It clears on every slide change and
never starts on UI controls or the ripple/motif demos. Same painterly DNA as the ripple and
motif marks — the whole identity is one generative move.

## 6. Slide map (12)

1. Cover · 2. Opening statement · 3. **Panel** "01 Small tools" · 4. Tools trio ·
5. **Playground** (interactive — generative *Folk Cricket* poster maker: parametric radial folk
   ornament + bold type, tuned by art-form / cricketer / symmetry / complexity / warp) ·
6. **Panel** "02 Be Water · EdelGive" · 7. **Ripple** (interactive) ·
8. **Generative motifs** (interactive — procedural LastBench mark field) ·
9. Showcase (duotone) · 10. Principles · 11. Invitation · 12. **Panel** Close
