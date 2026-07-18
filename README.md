# The Attention War · Day 1 Jeopardy

A single-file Jeopardy-style classroom game board. No build step, no dependencies — just open `index.html`.

## Features

- 5 categories × 5 clues, editable in the `GAME` array at the top of the script
- Click a tile to show the clue; **Space** reveals the answer, **Esc** returns to the board
- In-memory team scoring with editable team names, add/remove teams, and a board reset

## Running locally

Open `index.html` in any browser, or serve the folder:

```sh
npx serve .
```

## Deploying

The site is fully static, so it works on GitHub Pages, Vercel, Netlify, or any static host with zero configuration.
