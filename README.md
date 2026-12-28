# Microsweeper catalog

A public, read-only sweepstakes catalog for Micro Sweeper.

## Use it

Micro Sweeper checks this community feed through Discovery. Use **Find new sweepstakes now** to refresh. If you need to set a custom catalog URL back to the community feed, use the following address.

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

New listings must pass a no-submission browser audit using invented values. An entry field must be fillable, and the sponsor's rules must establish the free route, eligibility, deadline or ongoing status, and entry limits. The client separately checks each person's eligibility and approvals. A listing never authorizes entering a promotion.

## Catalog agents

- **Sweepstakes Scout** looks for new offers across prize categories, follows sponsor links and checks the rules and entry form.
- **Catalog Keeper** checks deadlines, recurring promotions and duplicate links. Unreachable pages are retried. Three consecutive daily failures cause quarantine for review. A missing deadline alone does not mean a promotion is ongoing.

The Agents tab offers both profiles for on-demand research. Access to web pages depends on the agent environment. Scheduled checks run separately in the publisher's private GitHub Actions workflow. Private review reports and retirement history stay with the publisher.

The optional `categories.json` companion file has the same catalog version and record checksum as `catalog.json`. Each item is keyed by its canonical entry URL. It can have several prize categories. Entry frequency, recurring drawings, instant wins and ongoing status are separate. A null verification time marks a provisional label for an older listing. The client ignores mismatched companion files and can still read the original catalog. Prize labels never override official rules.

## What is deliberately not in here

- Scraped page HTML and form-field structures
- Email-entry recipient, subject, and body, which are composed per person
- Any postal address, phone number, date of birth, or consumer mailbox

The generator strips those, drops any free-text field that reads as captured
personal content, and refuses to write the file at all if a personal identifier
survives. Corporate contact addresses printed in official rules are kept.

## Updating

Use the publisher's validation and audit workflow to regenerate both public files together. If a run would remove more than a quarter of the catalog, review its proposed changes manually. Empty results must never replace the catalog. Preserve the source name, record checksum and the existing download address.
