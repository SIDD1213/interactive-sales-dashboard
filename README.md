# Interactive Sales Dashboard

A single-page dashboard for a fictional coffee roastery ("Brew & Co.") built with plain HTML, CSS and JavaScript. No libraries, no build step. It uses custom visual cues to guide the viewer's attention.

## Features

- **KPI cards:** lift on hover or focus and show a tooltip with context. Trends use arrows and colour.
- **Animated bar chart:** bars grow on load, a Revenue/Orders toggle switches the metric, and clicking a bar updates the insight banner.
- **Progress bars:** regional target progress with animated fills and status shown by colour, icon and text.
- **Tooltips:** work on mouse hover, touch tap and keyboard focus.
- **Visual cues:** pulsing insight banner, best month highlighted, dashed target line, striped "at risk" bar.

## Accessibility

- Text and background colours meet WCAG AA contrast.
- Status is never shown by colour alone (icons and text are included).
- Keyboard navigable (Tab, Enter) with visible focus outlines.
- Light and dark mode via `prefers-color-scheme`.
- Animations are disabled when `prefers-reduced-motion` is set.

## Responsive design

CSS Grid with breakpoints: 4 columns on desktop, 2 on tablet, 1 on mobile. The chart redraws to fit its container.

## Run it

Open `index.html` in any modern browser. No install needed.

Live demo: add your GitHub Pages link here (Settings > Pages > Branch `main`).

## Project structure

```
index.html   # HTML, CSS and JavaScript in one file
```

## Customise

- Change the data arrays at the top of the `<script>` section (`rev`, `orders`, `regions`).
- Change colours in the `:root` CSS variables.

## Note

All data is fictional.
