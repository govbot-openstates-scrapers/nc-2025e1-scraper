# North Carolina legislature: 2026 Extra Session 1, raw scrapes (archived)

**Archived. Nothing runs here.** This repo holds the raw output of Govbot's daily OpenStates scrapes of this
finished session, 2026-11-28 to 2026-12-09, after the session had ended. It is not the data most
people want: **for the bills, votes and text, use [`govbot-archive/nc-2025e1`](https://github.com/govbot-archive/nc-2025e1)**, which was formatted from
these scrapes. Its README lists what is missing; its [PROVENANCE.md](https://github.com/govbot-archive/nc-2025e1/blob/HEAD/PROVENANCE.md) says
how they were run, formatted and checked.

## What this repo is
- The scrapes: 11 daily runs, 2026-11-28 to 2026-12-09, on GitHub-hosted runners through Govbot's proxy: OpenStates'
  `nc` scraper, `bills`. The last, run [48371077112](https://github.com/govbot-archive/nc-2025e1-scraper/actions/runs/48371077112), wrote commit [`751147f8`](https://github.com/govbot-archive/nc-2025e1-scraper/tree/751147f82e715ee3bfdad077b0d9158e5b83f12f); nothing was scraped after it.
- It was `govbot-openstates-scrapers/nc-2025e1-scraper` until 2026-12-10, when it moved here with the data repo.
  Its workflows were removed before the move; they stay in the git history.
- Kept as the source the data repo was built from, so the formatting can be checked or redone.

## Layout
- `_data/nc/`: the scraper's JSON files, as OpenStates wrote them (one file per bill, vote event and so on).
- `.windycivi/`: the pipeline's own bookkeeping from the scrapes (warning history).

Part of [Govbot](https://github.com/chihacknight/govbot) (Chi Hack Night).
