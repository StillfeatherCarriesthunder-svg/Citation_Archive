# Collection rules

Read this file first, every session. It overrides any older instruction in README.md.

## Inputs

- `topics.csv`: the topic list, 22 categories with an ID, name and scope. It is private. Do not publish it or quote it outside this repo.
- `yellowhead-resources.json`: the Yellowhead library index, 366 listings, collected 2026-11-08. Listing metadata only.

## Two jobs. Keep them separate.

**Job A: Coverage map.** Record every library listing. Use listing metadata only. Do not read full text.
**Job B: Provider mining.** Read papers one at a time for cited source providers. Follow README.md's selection rules.

## Job A: coverage map

Output file: `coverage/<library>.csv`, one file per library.

Columns:
library, id, title, url, date, date_basis, type_raw, type, category_raw, topics, scrape_date, note

- `type_raw`: the library's own type label, copied exactly.
- `type`: map it to one of: brief, report, commentary, data, other. Match labels without regard to case.
  - Yellowhead: policy brief → brief; report → report; factsheet and infographic → data; toolkit, video and audio → other.
- `category_raw`: the library's own topic or category label, copied exactly. Leave blank if it has none.
- `topics`: topic IDs from `topics.csv`, separated by semicolons. Put the main topic first.
  - Tag a topic only if a main subject of the paper falls inside that topic's `scope` in `topics.csv`. A passing mention is not enough.
  - Do not tag from `category_raw` alone. The library's categories are not ours.
  - If no topic fits, write NONE. Do not invent a topic. NONE rows are kept; they show what the library covers that the topics list does not.
- `date`: the publication date, as YYYY-MM-DD, or YYYY if only the year is known. Leave it blank if nothing shows it.
- `date_basis`: where the date came from: `page`, `url-year`, or blank.
  - Yellowhead's index has no date field. Many URLs carry the year (`/2026/`). Use it and write `url-year`. Do not guess a year for URLs without one.
- `scrape_date`: the date the data was collected. For Yellowhead, the index's `collected` field (2026-11-08).
- `note`: anything that doesn't fit a column. If two entries have the same title, keep both rows and write `DUPLICATE?` in the second row's note. Do not merge them.

Use these rules for every library. A new library gets its own CSV and a raw index file named `<library>-resources.json`.

## Job B: provider mining

Output file: `providers.csv`, with the same columns as the master ledger in README.md.

- Keep a count of papers reviewed in a row that added no new provider.
- Stop Job B for a library when 10 papers in a row add no new provider. Record the stop in README.md.

## Every session

- End with one line in README.md: what was done, and the next item.
- Count with code, not by hand.
