# DepositDay State Deposit Law Index

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25031894.svg)](https://doi.org/10.5281/zenodo.25031894)

Security deposit laws for all 50 US states and the District of Columbia, in one table: how many days a landlord has to return the deposit, the cap on the deposit, the penalty for wrongful withholding, the statute citation, a link to the official statute text and the date each row was last checked.

**Live table, state pages and deadline calculator:** [depositday.app/deposit-deadline](https://depositday.app/deposit-deadline)

| | |
|---|---|
| Rows | 51 (50 states + DC) |
| Latest check | December 8, 2026 |
| Return deadlines in the data | 14, 20, 21, 30, 31, 45, 60 days (Kentucky and Tennessee: no single number) |
| States with no deposit cap | 21 |
| DOI | [10.5281/zenodo.25031894](https://doi.org/10.5281/zenodo.25031894) (all versions) |
| Also on | [Zenodo](https://zenodo.org/records/25031895), [Hugging Face](https://huggingface.co/datasets/DepositDay/us-security-deposit-laws-by-state), [Kaggle](https://www.kaggle.com/datasets/depositday/us-security-deposit-laws-by-state) |
| License | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Files | [`data/state-deposit-law-index.csv`](data/state-deposit-law-index.csv), [`data/state-deposit-law-index.json`](data/state-deposit-law-index.json) |

## Load it

```python
import pandas as pd
url = "https://raw.githubusercontent.com/depositday/state-security-deposit-laws/main/data/state-deposit-law-index.csv"
df = pd.read_csv(url)
df[df.postal == "CA"][["deadline_rule", "deposit_limit", "penalty", "statute"]]
```

The same files are on the site: [CSV](https://depositday.app/downloads/state-deposit-law-index.csv), [JSON](https://depositday.app/downloads/state-deposit-law-index.json).

## Columns

| Column | Type | Meaning |
|---|---|---|
| `state` | string | State or district name (50 states plus the District of Columbia). |
| `postal` | string | Two-letter USPS code. |
| `deadline_days` | integer | Days the landlord has to return the deposit or send an itemized statement after move-out. Empty where the statute sets no single number (see deadline_rule). |
| `deadline_unit` | string | "days" (calendar) or "business days". |
| `deadline_rule` | string | The deadline in plain English, including triggers and exceptions. |
| `deposit_limit` | string | Statutory cap on the deposit amount, or "No cap". |
| `penalty` | string | What the tenant can recover when the deposit is wrongfully withheld or returned late. |
| `statute` | string | Statute citation. |
| `source_url` | string | Official source for the statute text (state legislature or other official publisher). |
| `source_publisher` | string | Who publishes source_url. |
| `last_checked` | date | Date (YYYY-MM-DD) the row was last read against the statute text. Empty means not yet re-checked (see check_note). |
| `check_note` | string | Caveats on how the row was checked. Empty when there are none. |
| `state_page` | string | DepositDay page for that state, with the full rules, deduction limits and a deadline calculator. |

## Method

- Each row is a plain-English summary of the state's security deposit statute, read against the statute text published by the state legislature or another official publisher (`source_url`).
- Where the official site loads its text by script or refused automated requests, the row was checked against a full-text mirror of the code, and `check_note` says so.
- 1 row is not yet re-checked: Arkansas (Arkansas Code is published through LexisNexis; text could not be opened on Nov 22, 2026). Its values come from the earlier review and match the DepositDay site.
- The files are generated from the same source file that powers [depositday.app/deposit-deadline](https://depositday.app/deposit-deadline), so this repo and the site never drift. Each release is tagged by the latest check date.
- Local ordinances (Chicago, for example) can add rules and are not covered.

## Cite it

> DepositDay. (2026, December 8). DepositDay State Deposit Law Index (Version 2026.12.08) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25031894. Live table: https://depositday.app/deposit-deadline

Bluebook: *DepositDay State Deposit Law Index*, DepositDay (Dec. 8, 2026), https://depositday.app/deposit-deadline.

GitHub's "Cite this repository" button reads [`CITATION.cff`](CITATION.cff).

## License

[CC BY 4.0](LICENSE). You can copy, adapt and use the data commercially. Credit line:

> DepositDay State Deposit Law Index, https://depositday.app/deposit-deadline

## Not legal advice

This is general information about state statutes, not legal advice. Laws change. Check the statute at `source_url` before relying on a row.

## Corrections

Found a row that doesn't match the statute? Open an issue with the citation and a link to the official text, or email help@depositday.app.

Maintained by [DepositDay](https://depositday.app/) (Steve Clune, founder).
