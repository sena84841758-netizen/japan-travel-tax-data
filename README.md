# Japan travel tax data

Machine-readable records of Japan's consumption tax rules for foreign travellers. Each record carries the Japanese primary source it comes from, the question number inside that source, and the date it was last checked against it.

## Why this exists

English-language guidance on Japan's tax-free shopping scheme contradicts itself. The refund method changed on 1 November 2026, a great deal of what is published online predates that change, and the authoritative text exists only in Japanese.

This repository records what the Japanese sources actually say, one statement at a time, so that each statement can be checked against the document it came from.

It does not try to be complete. See **Coverage** below.

## Files

- `data/tax-free.json` — 29 rules on the tax-free shopping scheme
- `data/fees.json` — departure tax

## Schema

```json
{
  "lastVerified": "2026-11-10",
  "rules": [
    {
      "id": "one-missing-item-fails-receipt",
      "statement": "If even a single item on one receipt is not with you, every item on it fails, including the ones you still have.",
      "source": {
        "name": "National Tax Agency, Q&A on the export goods sales place system (refund method), July 2026",
        "url": "https://www.nta.go.jp/publication/pamph/shohi/menzei/201805/pdf/0026006-152_01.pdf",
        "question": "Q37"
      },
      "verified": "2026-11-10"
    }
  ]
}
```

`lastVerified` at the top of the file is the oldest `verified` date among the rules. Each rule carries its own.

Each `statement` is written to stand on its own, so it may be worded differently from the sentence on the site that it corresponds to. The claim itself is unchanged.

## Sources

Three documents. The names below are copied exactly from the data files.

- **National Tax Agency, Q&A on the export goods sales place system (refund method), July 2026** — the Q&A for tax-free shops. Most records in `tax-free.json` come from here.
- **National Tax Agency, FAQ on the online export confirmation at departure** — the departure-side procedure.
- **National Tax Agency, Q&A on the International Tourist Tax (revised April 2026)** — the source for `fees.json`.

No English-language source was used at any point. Hedged wording in these records — "may not be able to" rather than "will not" — is preserved rather than hardened into a definite statement.

## Coverage

These records cover the airport confirmation step, what may and may not be used before departure, the per-receipt rule, and the refund procedure.

They deliberately leave out:

- **Any minimum-spend threshold.** None of the sources read so far states one in a form that could be recorded as a single statement.
- **Statements that rest on several documents at once.** Where a claim is supported by two sources together and neither alone, it is not recorded, because the schema attributes one source per statement.
- **Traveller reports.** First-hand accounts of fees and timing are not rules and are not here.
- **Operator material.** Airport refund machines and company terms are not official rules.
- **Sentences with no cited source.**

## Where this comes from

These records back the reference pages at [japan-trip-guide.com](https://japan-trip-guide.com/reference/), which explain the same rules in context, with the traveller reports that the data here excludes.

## Corrections

If a statement is wrong or out of date, open an issue with the source document and question number. Please do not open an issue based on another English guide.

## Licence

CC BY 4.0. The underlying facts are published by Japan's National Tax Agency and are not owned by this project. The English statements, the identifiers and the structure are.
