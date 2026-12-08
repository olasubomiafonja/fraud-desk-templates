# Investigation SOP

**Purpose:** every fraud case is handled the same way, quickly enough to stop losses, and documented well enough to stand up to an audit, a regulator or a court.

**Applies to:** fraud analysts, transaction monitoring staff and anyone who works fraud alerts or complaints at `[Organisation]`.

**Owner:** `[Head of Fraud / Fraud Lead]` · **Review:** every 12 months, or when regulation changes.

---

## 1. Case sources

A case can start from any of these. Each must be logged before any work starts.

| Source | Example |
|---|---|
| Monitoring alert | A transaction rule fires |
| Customer complaint | "I didn't make this transfer" |
| Interbank request | Another bank asks you to freeze or recall funds |
| Industry watchlist | A customer appears on a fraud watchlist |
| Internal referral | Customer service, collections or another team spots something |
| Law enforcement or regulator request | A formal request for information |

## 2. Triage (target: within `[15 minutes]` for high severity)

1. **Log the case** with a unique ID, source, time received and customer ID.
2. **Set severity:**

| Severity | When | Target first action |
|---|---|---|
| High | Funds still on the platform and at risk, or an active account takeover | `[15 minutes]` |
| Medium | Funds already moved, or an identity concern with no money at risk yet | `[4 hours]` |
| Low | Information request, pattern review, historical case | `[2 working days]` |

3. **Separate fraud from non-fraud.** Many complaints are erroneous transfers, disputes or service issues. Route those to the right team and close them as "not fraud" with a reason.
4. **Assign an owner.** One analyst owns each case from start to finish.

## 3. Contain (high severity first)

Before investigating in depth, stop the loss from growing:

- Place a temporary restriction (for example, Post No Debit) on accounts holding suspected fraud proceeds.
- Hold pending outbound transfers or loan disbursements on the affected account.
- Escalate to the receiving bank immediately if funds have left the platform.
- Record every containment action with the time and reason.

Restrictions must be proportionate and reviewed. Don't leave a genuine customer restricted longer than needed.

## 4. Investigate

Work through these steps and record what you find at each one.

1. **Timeline:** account opening, KYC, devices, logins, profile changes, loans and transactions in time order.
2. **Identity:** do the selfie, ID and BVN/NIN details belong to the same person? Are there other selfies on the account?
3. **Links:** other accounts sharing the face, device, phone, email, payout account or beneficiaries.
4. **Money trail:** where funds came from and where they went, including onward transfers.
5. **External checks:** watchlists, previous cases, interbank reports, credit bureau where relevant.
6. **Customer contact:** reach the customer through a verified channel, never a contact detail that changed during the incident.
7. **Typology:** classify the case (see the [fraud typology playbook](https://github.com/olasubomiafonja/fraud-typology-playbook)).

**Confidentiality:** never tell a customer or third party that a suspicious transaction report is being considered or has been filed.

## 5. Decide

Choose one outcome and record the reason:

| Outcome | Typical actions |
|---|---|
| Confirmed fraud | Keep or upgrade restrictions, close or block account, recover funds, report |
| Suspected, not confirmed | Keep monitoring, apply limits, review again on `[date]` |
| Not fraud (genuine) | Lift restrictions, apologise if appropriate, record as false positive |
| Not fraud (other issue) | Route to the right team: disputes, erroneous transfer, service |

Decisions to close or block an account, or to lift a restriction on a high-severity case, need `[second-person approval]`.

## 6. Act and report

- **Recovery:** pursue funds through interbank recall and the receiving institution.
- **Regulatory reporting:** file an STR/SAR where the facts meet the threshold for suspicion, within the required timeline (see the [STR narrative guide](str-narrative-guide.md)).
- **Watchlists:** report confirmed fraudsters to industry watchlists where the scheme allows.
- **Customer outcome:** tell the customer the outcome they are entitled to know, in line with confidentiality rules.

## 7. Close

A case can only be closed when:

- [ ] The case write-up is complete (see [case write-up](case-write-up.md))
- [ ] All restrictions are either justified and recorded, or lifted
- [ ] Recovery attempts are recorded
- [ ] Any required report is filed and its reference recorded
- [ ] The case is tagged with its typology and outcome for monthly reporting

## 8. Quality assurance

- `[Team lead]` reviews a sample of `[5–10%]` of closed cases every month against this SOP.
- Findings feed into weekly team training and rule improvements.
- Every confirmed fraud case is checked for "what control would have stopped this?"
