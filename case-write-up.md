# Case Write-up Template

Use this for every case that isn't closed at triage. Someone who has never seen the case should be able to read it and understand exactly what happened and why you decided what you did.

**Writing rules:** facts first, then analysis. Use times and amounts. Say where each fact came from. Keep opinions to the "Analysis" section.

---

## Case summary

| Field | Entry |
|---|---|
| Case ID | `[FC-0000]` |
| Opened / closed | `[date, time] / [date, time]` |
| Source | `[Alert / complaint / interbank / watchlist / referral / request]` |
| Severity | `[High / Medium / Low]` |
| Owner | `[Analyst]` · Approver: `[Name]` |
| Customer(s) | `[Customer IDs only]` |
| Typology | `[e.g. Account takeover, Mule account]` |
| Amount involved | `₦[ ]` · At risk: `₦[ ]` · Recovered: `₦[ ]` |
| Outcome | `[Confirmed fraud / Suspected / Not fraud]` |

## 1. What triggered the case

`[One or two sentences: what was received or detected, when, and from where.]`

> Example: On 3 March at 10:21, the rapid in-and-out rule fired on customer C1693 after 16 inbound transfers totalling ₦900,000 between 10:02 and 10:19, followed by an outbound transfer attempt of ₦898,000.

## 2. Timeline

| Date & time | Event | Source |
|---|---|---|
| `[ ]` | Account opened, KYC tier `[ ]` | Customer profile |
| `[ ]` | `[Login from new device / change of phone / loan / transfer]` | `[Logs / transaction history]` |
| `[ ]` | `[Rule fired / complaint received]` | `[Alert / ticket]` |
| `[ ]` | `[Containment action taken]` | Case notes |

## 3. Evidence

- **Identity:** `[selfie and ID review, BVN/NIN match, other faces on the account]`
- **Devices and links:** `[shared devices, payout accounts, beneficiaries, linked accounts]`
- **Money trail:** `[sources of funds, destinations, onward transfers]`
- **External:** `[watchlist hits, interbank reports, previous cases]`
- **Customer contact:** `[date, channel, what the customer said]`

Attach or reference screenshots and exports. Don't paste unmasked personal data into free-text fields.

## 4. Analysis

`[Why the evidence does or doesn't add up to fraud. Name the typology. Note anything that points the other way, and why you weighed it as you did.]`

## 5. Decision and actions

| Action | Done by | Date | Reference |
|---|---|---|---|
| `[Restriction placed / lifted]` | `[ ]` | `[ ]` | `[ ]` |
| `[Interbank recall requested]` | `[ ]` | `[ ]` | `[Recall ref]` |
| `[STR/SAR filed]` | `[ ]` | `[ ]` | `[Filing ref]` |
| `[Watchlist report]` | `[ ]` | `[ ]` | `[ ]` |
| `[Customer informed]` | `[ ]` | `[ ]` | `[ ]` |

## 6. Lessons

- **Could a control have stopped this earlier?** `[Yes/No, which one]`
- **Rule or process change suggested:** `[ ]`
- **Training point for the team:** `[ ]`

---

**Reviewed and approved by:** `[Name, role, date]`
