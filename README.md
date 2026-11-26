# Simple Responsive Grid

A Filipino Institute student exercise demonstrating a basic mobile-first responsive grid built from scratch with Flexbox and CSS media queries — no framework and no JavaScript.

## What's here

- `index.html` — a full-viewport header, a content section and a footer. Content blocks use utility classes such as `col`, `col-6`, `col-12`, `col-m-4` and `col-l-3`, plus background colours (`bg-red`, `bg-green`, `bg-blue`, `bg-yellow`).
- `css/style.css` — a 12-column Flexbox grid (`.row` with `flex-wrap: wrap`). Base column widths target small screens; media queries at `min-width: 768px` (`.col-m-*`) and `min-width: 1367px` (`.col-l-*`) override them. The body background colour also changes at each breakpoint, making the active layout easy to see.

## Getting started

Open `index.html` in a browser, or serve the folder with any static file server. Resize the window to watch the columns reflow at the two breakpoints.

## Links

- Repository: https://github.com/lazean214/simple-resposive-grid
- Live demo: https://lazean214.github.io/simple-resposive-grid/
