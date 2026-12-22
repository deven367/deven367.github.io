# AGENTS.md

Deven Mistry's personal Quarto site, published at `stilltrying.io` / `deven367.github.io`. This is a **public** site.

## Content ownership

- **Human-written only:** `about.qmd`, `posts/`, and `TIL/`. Agents must not author or edit them unless the user explicitly asks for draft revisions or edits to a specific file.
- **Agent-maintainable:** `projects/`, `projects.qmd`, and the Projects page layout (`ejs/projects.ejs` and the Projects block in `styles.css`), plus technical site/build fixes when requested.
- Leave everything else (`index.qmd`, `blog.qmd`, `til.qmd`, `publications/`, `publications.qmd`, `ejs/publications.ejs`, `ejs/article-card.ejs`, `_quarto.yml`) alone unless asked.

## Public-only and verification rules

- Only include repos that are verified public (`gh repo view <repo> --json visibility`).
- Never mention private repos or personal details.
- Verify PyPI ownership before linking: several names collide with unrelated packages (e.g., `unhoard` → use `unhoard-cli`; `ghstreak` → use `github-streak`; the PyPI names `splitter` and `ats-resume-checker` belong to unrelated packages, so never link them).
- Verify every live URL before linking. Use `https://stilltrying.io/<repo>/` for hosted docs/apps (HTTPS, not `deven367.github.io/<repo>/`).

## Project page format

- Frontmatter: `title`, `description`, `author`, `date` (repo creation date), lowercase `categories` (used by the RSS feed only; project pages do not display them).
- Optional `kind` sets the group on the Projects page: `Web apps` or `Research & experiments`. Pages without it are listed under `Tools & libraries`.
- Optional `example` is one command copied from the page's Quick Start. A page that has it appears in the Selected tools panel instead of its group; keep that panel to about six.
- No `# H1` in the body; the title banner renders `title`.
- A links line under the frontmatter, then a short intro, `## Highlights`, and `## Quick Start` where relevant.
- Plain, factual prose. No marketing language.

## Publication page format

- One file per paper in `publications/articles/`; keep existing filenames when a preprint is published, so links keep working.
- Frontmatter: `title`, `kind` (`Conference papers`, `Journal articles`, `Preprints` or `Thesis`), `venue` (short tag shown beside the entry), `publication`, `year`, `author` (a list, full names), optional `equal` (how many leading authors contributed equally, as marked in the paper), lowercase `categories`; links as `paper`, `preprint`, `doi` (bare, without `https://doi.org/`), `materials`.
- Check authors and venue against arXiv or the publisher. Name-based indexes mix in other authors with similar names.

## Build check

Run `quarto render` and confirm it exits cleanly with no broken links before committing. `_site/` is gitignored; do not commit it.
