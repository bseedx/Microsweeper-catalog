# 53639sweeper

A public, read-only sweepstakes catalog for Micro Sweeper.

## Use it

In Micro Sweeper open **Settings → LLM provider → Catalog URL**, paste the
address below, save, then click **Update catalog** in the navigation bar.

```
https://raw.githubusercontent.com/bseedx/53639sweeper/main/catalog.json
```

## What is in here

`catalog.json` is a `MoeSweeper` catalog document: `formatVersion`, `source`,
`catalogVersion`, `publishedAtUtc`, a SHA-256 `checksum` over the records, and a
`sweeps` array. Micro Sweeper verifies the checksum before applying anything.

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
