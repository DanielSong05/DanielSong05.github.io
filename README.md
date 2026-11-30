# Personal website

Source for Mincheol Daniel Song's personal website, built with [Quarto](https://quarto.org) for UCLA Stats 140XP.

Live site: <https://danielsong05.github.io>

The `main` branch holds the source. The rendered site is on the `gh-pages` branch, which `quarto publish gh-pages` updates.

## Build it yourself

1. Install [Quarto](https://quarto.org/docs/get-started/) (version 1.4 or later).
2. Clone this repository.
3. From the repository folder, run `quarto preview` to open the site locally, or `quarto render` to build it into `_site/`.

No R or Python packages are needed; the pages are plain Markdown.

## Files

| File | What it is |
|---|---|
| `_quarto.yml` | Site settings and navigation bar |
| `index.qmd` | Home page: photo, bio, education, experience |
| `research.qmd` | Research projects and publications |
| `leadership.qmd` | Talks, leadership roles, and awards |
| `cv.qmd` | CV page |
| `theme.scss` | Colors and a few style rules |
| `images/` | Photos |
| `files/` | CV and resume PDFs |
