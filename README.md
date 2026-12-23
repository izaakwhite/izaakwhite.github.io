# izaakwhite.github.io

Personal portfolio of Izaak W. White, styled as a retro terminal. Live at https://izaakwhite.github.io/.

Plain HTML, CSS and JavaScript. There is no build step and nothing to install.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | All page content and sections |
| `styles.css` | All styling |
| `script.js` | Navigation, clock, IP lookup and the home-page shell |
| `game.js` | Space Invaders |
| `wordle.js` | Wordle, using `assets/wordlist.js` and `assets/answers.js` |
| `mips.js` | MIPS assembler and CPU simulator |
| `assets/` | Resume, icons, word lists, fonts and the social preview image |

## Run locally

```sh
python3 -m http.server
```

Then open http://localhost:8000/.

## Publish

Pushing to `main` publishes the site through GitHub Pages.

When you change a CSS or JS file, bump the `?v=` number on its link in `index.html` so browsers fetch the new version.

## Old portfolio

The site at [/old-portfolio/](https://izaakwhite.github.io/old-portfolio/) lives in its own repo, [izaakwhite/old-portfolio](https://github.com/izaakwhite/old-portfolio).
