# 53639sweeper

A public, read-only sweepstakes catalog for Micro Sweeper.

## Use it

In Micro Sweeper open **Settings → LLM provider → Catalog URL**, paste the
address below, save, then click **Update catalog** in the navigation bar.

```
https://raw.githubusercontent.com/bseedx/53639sweeper/main/catalog.json
```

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

Review the diff, then commit and push.
