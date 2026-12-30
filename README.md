# stilltrying.io

Source for Deven Mistry's personal website, published at [stilltrying.io](https://stilltrying.io/) and built with [Quarto](https://quarto.org/).

## Structure

- `about.qmd` — Bio and links
- `projects.qmd`, `projects/` — Public tools, web apps, and experiments
- `publications.qmd`, `publications/` — Papers and preprints
- `blog.qmd`, `index.qmd`, `posts/` — Blog posts
- `til.qmd`, `TIL/` — Today I Learned notes
- `ejs/`, `styles.css` — Custom listing templates and light/dark styles (`flatly` / `darkly`)

## Local development

Install [Quarto](https://quarto.org/docs/get-started/), then run:

```bash
quarto preview   # live preview on http://localhost:3000
quarto render    # build static site into _site/
```

## Deployment

Pushes to `master` trigger `.github/workflows/publish.yml`, which renders the site with Quarto and publishes `_site/` to the `gh-pages` branch.

## License

Licensed under [MITNC-1.0](LICENSE).
