# Collection rules

Read this file first, every session. It overrides any older instruction in README.md.

## Two jobs. Keep them separate.

**Job A: Coverage map.** Record every library listing. Use listing metadata only. Do not read full text.
**Job B: Provider mining.** Read papers one at a time for cited source providers. Follow README.md's selection rules.

## Job A: coverage map

Output file: `coverage/<library>.csv`, one file per library.

Columns:
library, id, title, url, date, type_raw, type, topics, scrape_date

- `type_raw`: the library's own label, copied exactly.
- `type`: map it to one of: brief, report, commentary, data, other.
  - Yellowhead: policy brief → brief; report → report; factsheet and infographic → data; toolkit, video and audio → other.
- `topics`: topic IDs from `topics.csv`, separated by semicolons. Put the main topic first.
  - Tag a topic only if it is a main subject of the paper. A passing mention is not enough.
  - If no topic fits, write NONE. Do not invent a topic.
- `date`: the publication date in YYYY-MM-DD. If no date is shown, leave it blank.
- `scrape_date`: the date the data was collected.
- If two entries have the same title, keep both rows and mark the second one `DUPLICATE?` in `type_raw`. Do not merge them.

Use these rules for every library. A new library gets its own CSV and a raw index file named `<library>-resources.json`.

## Job B: provider mining

Output file: `providers.csv`, with the same columns as the master ledger in README.md.

- Keep a count of papers reviewed in a row that added no new provider.
- Stop Job B for a library when 10 papers in a row add no new provider. Record the stop in README.md.

## Every session

- End with one line in README.md: what was done, and the next item.
- Count with code, not by hand.
