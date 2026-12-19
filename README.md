# Jay Lord Ibe · Portfolio

The personal site of Jay Lord Ibe, Lead Software Engineer. Live at <https://jaylordibe.github.io>.

The page is built as a station departures board. The hero is a working split-flap board that flips into place. Each featured project is a "departure", with its architecture drawn as a transit route. Public open-source projects are ruled rows, each a link to its repository. The skill set is a network of five lines: Languages, Backend, Frontend, Data, and Cloud & DevOps.

## Stack

Plain HTML, CSS and JavaScript. There is no build step and there are no runtime dependencies.

- `index.html`: content and structure
- `styles.css`: design tokens (`:root`), layout and motion
- `script.js`: split-flap engine, scroll reveals, section signage, Manila clock, copy-email button
- `fonts/`: self-hosted Big Shoulders Display, Barlow and Barlow Condensed (SIL Open Font License)

The design rules and tokens are in [`DESIGN.md`](DESIGN.md); the audience and voice in [`PRODUCT.md`](PRODUCT.md).

Motion respects `prefers-reduced-motion`: boards render settled, and routes and lines render already drawn. Without JavaScript, every board falls back to plain text.

## Run locally

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Deploy

GitHub Pages serves the `master` branch, so pushing to it publishes the site.

## Editing content

- **Board text:** the hero has two boards, `board-wide` and `board-narrow`, with different line breaks. Change the text in both, in each row's `data-flap` and in its `.flap-fallback` span (the no-JavaScript copy). Text is uppercased and cut at the row's `data-length`; a character outside the `CHARS` set in `script.js` shows as a blank tile.
- **Projects:** each `<article class="dep">` has a code, description, stack and sector, plus an `<ol class="route">` with exactly six stops (the route is a six-column grid).
- **Open source:** each `<li class="repo">` has a three-letter code, a name linked to the repository, a description and a stack line. List only public repositories with a description, a license, tests and CI.
- **Skills:** each `.line` in the network section is a list of stops.
- **Career:** each `<li class="station">` in `#career` is one role, with a years flap of `data-length="8"`.
- **New section:** give it a `data-station` value; that is the name the sticky signage shows.
