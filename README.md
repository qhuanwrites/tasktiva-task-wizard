# TaskTiva design task — Task wizard: post a task in 4 steps

A single self-contained screen for a marketplace like TaskTiva: a poster posts a task in four
steps — Title, Brief, Price, Review — with errors and going back.

## Files

- `index.html` — the wizard. Inline CSS, inline SVG and a small inline script; no outside files.
- `wizard-1280-step1.png`, `wizard-1280-step4.png` — 1280 px screenshots (step 1 and step 4).
- `wizard-390-step1.png`, `wizard-390-step4.png` — 390 px screenshots.
- `wizard-1280-step4-dark.png` — dark theme screenshot.

Open `index.html` in any browser (no server, no network). `#step4` opens the review step;
`?theme=dark` starts in the dark theme.

## What it shows

- A stepper: 1 Title · 2 Brief · 3 Price · 4 Review (aria-current="step").
- Step 1: task title, with a hint.
- Step 2: the brief and the checks the reviewer will make (checklist).
- Step 3: reward in OUSD (1–500) and a time limit.
- Step 4: review of title, brief, checks, price and time limit, then "Post task".
- Errors: an error summary (role="alert") lists what to fix before you can continue.
- Going back: Back buttons keep every value; the stepper marks completed steps.

## Accessibility

- Contrast meets WCAG 2.2 AA in light and dark. Measured ratios:

  | Pair | Light | Dark |
  |---|---|---|
  | Body text on page | 17.82:1 | 15.70:1 |
  | Muted text on page | 7.56:1 | 8.79:1 |
  | Accent link on page | 8.04:1 | 8.78:1 |
  | Button text on accent | 8.04:1 | 8.33:1 |
  | Error text | 6.94:1 | 7.92:1 |
  | Text on panel | 16.32:1 | 13.97:1 |

- Keyboard: a skip link, a visible 3 px focus outline, native `button`, `input`, `textarea`,
  `select` and `details/summary` controls; the theme toggle is a real button with `aria-pressed`.
- The theme follows `prefers-color-scheme` by default and can be switched with the button.
- The logo SVG has `role="img"` and an `aria-label`; other marks are text.
- The status message uses `role="status"` and `aria-live="polite"`.

## Licence

All drawings are original (the check-mark logo). No third-party assets.
