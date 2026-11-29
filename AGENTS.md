# AGENTS.md

## Repository overview

GAA Pitch Finder is a static website and public dataset for GAA pitches. The
site is deployed to GitHub Pages from `site/`; Python scripts build the site and
derived data, while JavaScript and Playwright tests cover browser behavior.

Before changing code or data, check `README.md` for the current data model,
build flow, and source/licensing notes.

## Source of truth and generated files

- `gaapitchfinder_data.csv` is the canonical base dataset. Treat it as
  read-only input to scripts unless the task explicitly changes the dataset.
- Hand-authored HTML belongs in `templates/static/`; do not edit the matching
  generated files in `site/` directly.
- Shared page chrome and rendering behavior belongs in
  `scripts/site_builder/` and `scripts/site_build_utils.py`.
- Generated site data belongs in `site/data.json`, `site/downloads/`,
  `site/clubs/`, and `site/counties/`. These paths are normally ignored and
  should be regenerated rather than hand-edited.
- Durable enrichment and coverage outputs belong in `data/derived/`.
- Analysis reports and charts belong in `output/`.
- Keep secrets out of the repository. In particular, never commit a CARTO
  basemap key; production receives it through the `CARTO_BASEMAP_KEY` GitHub
  Actions secret.

If a generator changes tracked output such as `README.md`, `site/*.html`, or
`site/data-quality.json`, review the diff and commit the generated result when
the repository convention expects it.

## Local setup

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
npm ci
```

Use Python 3.12 and Node 20 when reproducing CI locally. Existing `venv/` and
`node_modules/` directories may be reused.

## Build and test workflow

For changes affecting the dataset, generators, templates, or public site, run
the relevant commands from the repository root. The normal full build order is:

```bash
python3 scripts/validate_dataset.py
python3 scripts/generate_static_pages.py
python3 scripts/generate_public_metadata.py
python3 -m unittest discover -s tests
node --test tests/*.js
python3 scripts/generate_map_data.py
python3 scripts/generate_dataset_downloads.py
python3 scripts/generate_data_quality.py
python3 scripts/generate_club_pages.py
python3 scripts/audit_site.py
```

For browser-facing changes, also run:

```bash
npx playwright install --with-deps chromium  # first run or missing browser
npm run test:browser
```

The browser tests serve `site/` at `http://127.0.0.1:4173`. Generate the site
data and pages before running them. CI runs the Python tests, Node tests, site
audit, and Playwright regression suite.

## Coding and content conventions

- Prefer small, deterministic changes that preserve the existing build flow.
- Keep Python scripts importable and put filesystem writes in `main()` or the
  relevant explicit build function; tests often call helpers directly.
- Preserve deterministic output. Do not use current time, filesystem mtime, or
  unordered iteration where it can change generated files.
- Use the shared rendering/navigation helpers rather than duplicating site
  chrome in individual pages.
- Validate external URLs and preserve the safety rules in
  `scripts/validate_dataset.py` and `scripts/audit_site.py`.
- Preserve accessibility, SEO metadata, consent behavior, safe external links,
  and mobile layouts when editing HTML or JavaScript.
- Do not add dependencies without updating `requirements.txt` or
  `package.json` and the corresponding lock/configuration files.
- Keep dataset attribution and source metadata accurate. The dataset is CC BY
  4.0; website code is MIT-licensed.

## Data enrichment and external services

Scripts that query OpenStreetMap, Overpass, Wikipedia, Wikidata, or other APIs
may be slow and rate-limited. Use their existing limits, delays, checkpointing,
and review-first workflows. Do not turn an unreviewed suggestion into public
dataset data automatically. Read `data/derived/README.md` before refreshing
coverage or geometry outputs.

## Change checklist

Before handing off a change:

1. Confirm the working diff contains only intended files; preserve unrelated
   user changes.
2. Run the smallest relevant validation, and run the full workflow for changes
   to public data, generators, templates, or deployment behavior.
3. Inspect generated diffs for accidental data loss, stale dates, broken links,
   secrets, or unexpected large files.
4. For UI changes, run the browser tests and check both desktop and mobile
   behavior when practical.

