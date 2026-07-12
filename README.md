# BrainBoost IQ — Low-Fidelity Wireframe Set

Nine grayscale wireframes covering the full user flow, built at desktop width
(1440px) so proportions match the existing high-fidelity screens.

| File | Screen |
|---|---|
| `01-login.svg` | Login |
| `02-signup.svg` | Create Account |
| `03-landing.svg` | Landing / Home |
| `04-faq.svg` | FAQ |
| `05-results.svg` | IQ Score Results |
| `06-dashboard.svg` | Test Categories Dashboard |
| `07-test-details.svg` | Full Test Details |
| `08-complete-assessment.svg` | Complete IQ Assessment overview |
| `09-quiz-question.svg` | Test-taking / Question screen |
| `10-color-theory.svg` | Color theory reference — brand palette, semantic colors, tint/shade ramp, contrast pairs, 60/30/10 balance |
| `11-typography-topology.svg` | Type scale, card title/body contrast fix, 8px spacing scale, text-box anatomy |
| `12-box-topology.svg` | Component anatomy — card, button (states), input, chip, icon+label row |

## Importing into Figma

**Fastest — drag and drop**
1. Open a Figma file.
2. Drag all nine `.svg` files from this folder straight onto the canvas.
3. Each lands as a single vector object. Select it and press **Shift+A** to
   convert it to an Auto Layout frame, or right-click → **Frame Selection**
   to turn it into a proper top-level Frame you can rename per the label in
   the corner of each wireframe.

**Cleaner — Outline/detach then rebuild with real components**
Because these ship as flat SVG (grouped paths/rects), Figma won't treat the
header, buttons, or cards as separate layers automatically. For a wireframe
you plan to keep iterating on:
1. Import the SVG.
2. Right-click → **Ungroup** once or twice to expose the individual
   rectangles and text nodes.
3. Rename layers and swap the placeholder rectangles for real Figma
   components (buttons, inputs) as you refine the design.

**Alternative — paste as SVG code**
Copy the contents of any `.svg` file and paste directly onto the Figma
canvas (Cmd/Ctrl+V) — Figma parses raw SVG markup the same way.

## Conventions used

- Dark gray bars = headings; light gray bars = body copy/line placeholders.
- Bordered boxes with an "X" = image/illustration placeholders.
- Filled dark buttons = primary actions; outlined buttons = secondary actions.
- Circles = icons, avatars, or logo marks.
- The purple/violet accent blocks in the hi-fi screens are represented here
  as mid-gray blocks — this set intentionally carries no color so it reads
  as structure only.

Each screen is self-contained at its own height — treat them as separate
Figma frames in a single "Wireframes" page, laid out left-to-right in flow
order (Login → Signup → Landing → Dashboard → Quiz → Results → Test Details
→ FAQ → Complete Assessment).

## Reference sheets (10–12)

These three aren't screens — they're a mini design-system page meant to sit
alongside the flow and answer the polish items flagged in the design audit:

- **Color theory** gives the semantic-color legend the Results page is
  missing, a tint/shade ramp for the primary purple, and flags the
  placeholder-gray-on-white pairing that's likely failing WCAG AA.
- **Typography topology** shows the before/after fix for the card
  title-vs-body contrast issue, plus a locked 8px spacing scale so future
  screens stay on-grid.
- **Box topology** documents the recurring card/button/input/chip anatomy
  so new components are built from the same measurements instead of
  redrawn from scratch each time.

Import these the same way as the screens (drag-and-drop or paste-as-SVG),
and pin them to their own "Foundations" page in Figma so they're easy to
reference while building out real components.
