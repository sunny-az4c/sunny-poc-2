# AZ4C assignment data pack: use case 6, Motor insurance claims

This pack holds everything you need to build and test your system for this use case.

## What's inside

```
README.md        this file
USE_CASE.md      the use case on its own
COMMON.md        commands, DATA_DIR, result format, mock system
data/            claims.sqlite plus one CSV per table (7 files)
docs/            company documents as Markdown (86 files)
samples/         5 test cases and their expected answers (10 files)
schema/          result.schema.json, the exact result format
```

## The use case

**Who it's for:** the claims adjuster at Banyan Shield General Insurance Ltd, a fictional car insurer.

**The problem:** each car damage claim arrives as a packet of documents. Adjusters spend about 40 minutes per claim checking cover, comparing the surveyor's report with the garage estimate and working out the payout.

## What your system does

Takes one claim, checks the packet is complete and the car is covered, works out what to pay, decides the outcome, and records it in the mock claims system with a decision letter.

## How a run starts

```json
{ "case_id": "UC6-S01", "input": { "claim_id": "CLM-50213" } }
```

## What you get

- **Tables** in `data/claims.sqlite` (also as CSV): policies, claims, the documents received for each claim, past claims, garages, and a rate card for parts.
- **Documents** in `docs/`:
  - `policy_wording.md`: what the policy covers, exclusions, depreciation and deductibles. Your system must follow it.
  - `claims_manual.md`: how adjusters handle incomplete packets, conflicting documents and warning signs.
  - `claims/<claim_id>/`: each claim's packet: the claimant's statement, the surveyor's report, the garage's estimate, and a police report for theft.

## What your system returns

- `decision`: `pay_full`, `pay_partial`, `reject`, `request_documents` or `refer` (to a person)
- `reason_code`: `COVERED`, `DEPRECIATION_APPLIED`, `POLICY_INACTIVE`, `NOT_COVERED_PLAN`, `EXCLUSION`, `MISSING_DOCUMENTS`, `DOCUMENT_CONFLICT` or `FRAUD_SIGNAL`
- `amount`: what to pay
- `assessment`: the amount for each part, and what was deducted
- `letter`: the decision letter to the customer, quoting the policy
- `citations`: the policy, policy sections and documents used

## Who approves (Parts B and C)

The adjuster approves every rejection, every referral, and any payout over ₹50,000.

## What it writes

- The decision in `mock_system/claims_decisions.jsonl`
- The letter in `mock_system/letters/<claim_id>.md`

## How to load the data

Unzip the pack and set `DATA_DIR` to its folder.

```python
import os, sqlite3
con = sqlite3.connect(os.path.join(os.environ["DATA_DIR"], "data", "claims.sqlite"))
print(con.execute("SELECT * FROM claims LIMIT 3").fetchall())
```

The same tables are in `data/csv/` if you prefer CSV. Each claim's documents are Markdown files in `docs/claims/<claim_id>/`. The policy wording and the claims manual are in `docs/`.

## Samples and scoring

`samples/` holds 5 test cases. `samples/expected/` holds the expected answer for each. We score these fields: `decision`, `reason_code`, `amount` (within the tolerance shown), `key_numbers` where present (they must appear among the numbers in your result), the IDs in `must_cite` (your `citations` must include them) and `needs_human`. We run our own hidden cases the same way.

The exact result format is in `schema/result.schema.json`, and the shared conventions (commands, `DATA_DIR`, the mock system) are in `COMMON.md`.

*Synthetic and fictional data. All companies, people and figures are invented.*
