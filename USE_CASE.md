# Use case 6: Motor insurance claims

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

*Synthetic and fictional data.*
