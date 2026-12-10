# Copilot instructions

## Project

- This is a dependency-free, single-page space quiz. The complete application is in `index.html`; open it directly or serve the repository root with a static HTTP server.
- Preview locally with `python3 -m http.server 4173`, then visit `http://127.0.0.1:4173/`.
- There is no package manifest, build step, test suite, or configured linter.
- Embedded JavaScript syntax can be checked with:
  `node -e "const fs=require('fs'),s=fs.readFileSync('index.html','utf8'),m=s.match(/<script>([\s\S]*?)<\/script>/); new Function(m[1]);"`

## Architecture

- `index.html` contains all markup, styles, question data, and application state.
- The quiz is rendered by `renderQuestion()` from the `questions` array.
- `chooseAnswer()` applies the selected/correct/wrong state, updates the score, and advances after a short feedback delay.
- `showResults()` switches to the results panel and computes its emoji and message from the final score.
- The restart button resets `index` and `score`, then calls `renderQuestion()`.

## Conventions

- Keep the project single-file and avoid adding dependencies or build tooling unless the user explicitly requests them.
- Preserve the existing data shape: each question includes `question`, `answers`, and a zero-based `correct` index.
- Keep CSS theme values in the `:root` variables and the `prefers-color-scheme: light` overrides.
- Keep quiz feedback clear in both color and text/icon. Correct answers use green; wrong answers use orange and the mushroom-cloud animation.
- Maintain keyboard navigation and visible `:focus-visible` styles for answer and restart controls.
- Keep meaningful state updates exposed to assistive technology through existing `aria-live`, progressbar, and hidden-state patterns.
- Preserve `prefers-reduced-motion` behavior by avoiding motion-only feedback changes.
- For responsive changes, preserve the existing mobile breakpoint and two-column-to-single-column answer layout.
