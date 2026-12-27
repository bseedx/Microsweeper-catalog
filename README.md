# Microsweeper catalog

A public, read-only sweepstakes catalog for Micro Sweeper.

## Use it

In Micro Sweeper open **Settings → LLM provider → Catalog URL**, paste the
address below, save, then click **Update catalog** in the navigation bar.

```
https://raw.githubusercontent.com/bseedx/Microsweeper-catalog/main/catalog.json
```

This repository was called `53639sweeper` until 26 December 2026. GitHub still
answers at that address, and installs from before the change still use it, so
never create another repository with the old name: that would cut them off.

## What is in here

`catalog.json` is a `MicroSweeper` catalog document: `formatVersion`, `source`,
`catalogVersion`, `publishedAtUtc`, a SHA-256 `checksum` over the records, and a
`sweeps` array. Micro Sweeper verifies the checksum before applying anything.

`source` must be exactly `MicroSweeper`. The client compares it before it reads
anything else, so a wrong value is not a cosmetic label — the whole document is
rejected, and the only fallback is a cache a fresh install does not have. This
file said `MoeSweeper` from its first publish until 2026-09-09, so every install
fetched all 426 records and used none of them. Never hand-edit the field to
correct a mismatch: rebuild, so the `checksum` and the data stay reproducible.

Each record carries sweepstakes metadata only — name, entry URL, official rules
URL, frequency, entry limits, and audit notes.

Only links where an entry form was actually found are published, less any the
owner judges not worth keeping. Until 2026-09-14 the list held all 426 sweeps
ever recorded. A drive could queue 195 of them, and most of those were rules
pages, dead pages, promotions that had ended, or sweepstakes entered by email. A
drive that ran them all watched a browser window open for each one and nothing
get typed into any of them.

A record now stays only if an audit that runs Micro Sweeper's entry engine
against the live page, and submits nothing, filled a field of an entry form
there. Deleting is the default: a record nobody audited is deleted too, because
an old link is far likelier dead than live, and a good one that was dropped can
simply be submitted again. Inactive and review-held records are not published
either; a drive could never queue them. A record removed here becomes inactive
on a drive at its next refresh, with its history kept.

## What is deliberately not in here

- Scraped page HTML and form-field structures
- Email-entry recipient, subject, and body, which are composed per person
- Any postal address, phone number, date of birth, or consumer mailbox

The generator strips those, drops any free-text field that reads as captured
personal content, and refuses to write the file at all if a personal identifier
survives. Corporate contact addresses printed in official rules are kept.

## Updating

From a Micro Sweeper checkout:

```sh
npm run build
npm run build:catalog -- <path-to-export.json> catalog.json
```

Then audit it and keep what can be entered. The audit opens every link in a
real browser, so run it under a display (`xvfb-run` on a server); it blocks
every request that would send a form, and its profile is invented.

```sh
xvfb-run -a node scripts/audit-catalog.mjs --app . --catalog catalog.json --out audit.json
node scripts/prune-catalog.mjs catalog.json audit.json catalog.json
```

Review the diff, then commit and push. Pages change and promotions end, so a
list that is not re-audited decays back into the one described above.
