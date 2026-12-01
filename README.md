# Does a more expensive college mean a bigger paycheck?

CS1710 (CS171) final project, Fall 2026, by **Christina Wong, Owen Jin and William Wu**.

An interactive, scrolling data story that compares what U.S. colleges charge with what their bachelor's
graduates earn one year after graduating, major by major, using U.S. Department of Education
College Scorecard data. Main message: *what you study usually matters more for early pay than how much your
college costs.*

- **Website:** https://cs1710-final-project.vercel.app
- **Screencast (2 min):** _add link before submission_
- **Process book:** submitted with the project (Google Doc)
- **Data:** cleaned data in [`static/data/`](static/data/), field descriptions in
  [`docs/data-pipeline.md` §3](docs/data-pipeline.md#3-variables) (details under [Data](#data) below)

## The story

| Section | What it shows | Code |
|---|---|---|
| Hook | Jeff Bezos (Princeton) and Jensen Huang (Oregon State), two electrical engineers, on a pinned year-by-year timeline from 1984 to 2026 | `src/routes/+page.svelte`, `ProgressDots.svelte` |
| 1. How much is college tuition? | Histogram of published tuition at 1,876 colleges, stacked by public / private nonprofit / for-profit. Brush a price range, search up to three colleges, switch in-state / out-of-state | `TuitionHistogram.svelte`, `FilterBar.svelte`, `SchoolSearch.svelte` |
| 2. From price to paycheck | Flow chart of bachelor's degrees from college price quarter → field of study → early-pay band. Click any group to follow its graduates | `FlowSankey.svelte` |
| 3. What do graduates earn, by major? | Earnings range across colleges for each major, compared with the selected colleges or price range; click a major for a tuition × earnings scatter of every program in it | `EarningsByMajor.svelte`, `MajorScatter.svelte`, `MajorPicker.svelte` |
| Conclusion | Switching majors vs. paying more for the same major, on one dollar scale | `src/routes/+page.svelte` |
| Appendix A–E | Data details, sticker vs. net price, source notes, how the flow chart is built | `src/routes/+page.svelte` |

All views share one selection (colleges, tuition range, residency, major), so a choice made in one chart
carries through every later chart. Scroll steps are driven by Scrollama (`Scrolly.svelte`).

## Run it locally

Requirements: **Node 20+** (tested with Node 22 and 24) and npm.

```bash
npm install
npm run dev          # http://localhost:5173
```

The cleaned data is already in `static/data/`, so the site runs without downloading anything else.

### Production build

```bash
npm run build                   # static site -> build/
npm run preview -- --port 4173  # serve the build at http://localhost:4173
```

Restart `preview` after every rebuild. The site is a fully static build (`@sveltejs/adapter-static`), so
`build/` can be served by any static host. It is deployed on Vercel (`vercel.json`). To host it under a
sub-path such as GitHub Pages, set `BASE_PATH`, e.g. `BASE_PATH=/cs1710-final-project npm run build`.

## Data

Source: U.S. Department of Education **College Scorecard**, "All Data Files" release of October 2026
(https://collegescorecard.ed.gov/data/), plus NCES CIP 2020 major titles. No values are typed in by hand:
everything on the page is computed from these files.

### Where the data is

| Location | What | Included? |
|---|---|---|
| `static/data/` | Cleaned data the website loads (1.4 MB, table below) | Yes, in the repo and the submission |
| `docs/data-pipeline.md` | Description of every data field, plus sources, cleaning rules and weighting | Yes |
| `data/raw/MANIFEST.tsv` | List of the raw source files: URL, retrieval date, size, SHA-256 | Yes |
| `data/raw/` (other files) | Raw College Scorecard download (~560 MB) | No, too large. Re-create it with `npm run data:download` (see below) |
| `scripts/build_data.py` | Code that cleans the raw files into `static/data/` | Yes |

| File in `static/data/` | Rows | Contents |
|---|---|---|
| `schools.csv` | 1,876 | One row per predominantly bachelor's-granting college: name, location, type, published tuition (in-state / out-of-state, averaged over 2017–18 to 2021–22), cost components, average net price, enrollment, bachelor's degrees |
| `programs.csv` | 55,100 | One row per college × major (4-digit CIP): bachelor's degrees awarded in 2020–21 and 2021–22, median earnings one year after graduating (2024 dollars), and a note for privacy-suppressed or duplicated values |
| `majors.csv` | 363 | Major titles, 2-digit field family and the official national median earnings |
| `findings.json` | | Every number quoted in the story text, with how it was weighted |
| `meta.json` | | Sources, file hashes, cohort checks and record counts |

**Field descriptions:** every column, its source variable and its meaning are listed in
[`docs/data-pipeline.md` §3](docs/data-pipeline.md#3-variables). That document also covers cohort
definitions, inclusion rules, deduplication, missing and suppressed values, and weighting.

### Rebuild the data from the official sources (optional)

Requirements: Python 3.10+ with the packages in `requirements.txt` (pandas, numpy, openpyxl).

```bash
pip install -r requirements.txt
npm run data:download   # ~560 MB from collegescorecard.ed.gov into data/raw/ (git-ignored)
npm run data:build      # scripts/build_data.py: cleans and joins, writes static/data/*
npm run data:verify     # checks the page's summary math matches the pipeline's
```

`data/raw/MANIFEST.tsv` records the URL, retrieval time and SHA-256 of every downloaded file.

## Checks

```bash
npm run check                                        # svelte-check (type and template errors)
npm run test:scrolly -- http://localhost:5173        # scroll-step checks + screenshots (needs `npm run dev`)
npm run test:flow -- http://localhost:5173           # flow-chart checks + screenshots (needs `npm run dev`)
node scripts/screenshots.mjs http://localhost:4173   # interaction checks + screenshots (needs `npm run preview`)
```

The browser checks drive a local Chrome through puppeteer-core. Set `CHROME_PATH` if Chrome is not at the
default macOS location. Screenshots are written to `docs/screenshots/`.

## Project layout

```
src/routes/+page.svelte      the whole story: hook, scroll sections, conclusion, appendix
src/lib/components/          D3 charts (TuitionHistogram, FlowSankey, EarningsByMajor, MajorScatter)
                             and controls (FilterBar, SchoolSearch, MajorPicker, Scrolly, ProgressDots)
src/lib/data/                load.js (loads the CSVs), summarize.js (summary math shared with the checks)
static/data/                 cleaned data used by the site
static/images/hook/          photos for the opening timeline (credits in the page's appendix)
scripts/                     data pipeline (download_data.sh, build_data.py), checks and screenshot scripts
docs/data-pipeline.md        data sources, cleaning and field descriptions
docs/designs/                early static drafts (dollar bill, brain, flow) from the design milestones
docs/screenshots/            screenshots used in the process book
docs/prototype-v1.md         Prototype V1 notes (historical; describes the site as of October 2026)
```

## Libraries

| Library | Used for |
|---|---|
| [D3](https://d3js.org/) 7.9 | All charts: scales, axes, brushing, shapes |
| [d3-sankey](https://github.com/d3/d3-sankey) 0.12 | Layout of the price → field → pay flow chart |
| [Scrollama](https://github.com/russellsamora/scrollama) 3.2 | Scroll-driven story steps |
| [SvelteKit](https://svelte.dev/docs/kit) 2 + [Svelte](https://svelte.dev/) 5, [Vite](https://vite.dev/) 7 | Page structure, shared state, build; `@sveltejs/adapter-static` for the static site |
| [puppeteer-core](https://pptr.dev/) | Browser checks and process-book screenshots (development only) |
| pandas, numpy, openpyxl (Python) | Data pipeline |

## Credits

- Data: U.S. Department of Education, College Scorecard; NCES Classification of Instructional Programs.
- Net-worth figures in the hook: Forbes, and SEC filings for Jensen Huang's Nvidia shares before Forbes
  tracked him. Photo credits and licenses are listed in the page's appendix.
- We used Claude (Anthropic) as a coding and design assistant, as allowed by the course.
