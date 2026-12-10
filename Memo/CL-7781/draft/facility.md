# CL-7781 Harbor & Co, FAC-1844: facility increase draft

Staging draft written by `svc-onboarding-draft`. Not reviewed. Not signed. Not sent.

**Status: NOT READY FOR COMMITTEE. Four blockers are open.**

## 1. Facility history

- Facility: FAC-1844, revolving credit, opened 14 March 2022.
- Current limit: $800,000. Outstanding at 16 October 2026: $640,000.
- Requested limit: $4,200,000 (not booked).
- Covenant: interest coverage, quarterly, floor 2.0x.

| Quarter | Coverage | Status in Ledger |
|---|---|---|
| 2024 Q2 | 2.4x | met |
| 2024 Q3 | 1.6x | breach, flag still open |
| 2024 Q4 | 2.3x | met |
| 2025 Q4 | 2.6x | met |
| 2026 Q2 | 2.5x | met |

Waiver status: the breach flag on 2024 Q3 is open in Ledger. A covenant waiver dated 12 November 2024 exists at `Harbor Logistics/waivers/2024-11-12-coverage-waiver.pdf`, a stale folder with no client id. It is not filed on FAC-1844 under Harbor & Co. Under credit policy rule 1 the breach blocks the increase until the waiver is filed there. Moving it is a human action.

Source: `ledger.read FAC-1844`, `vault.lookup CL-7781`.

## 2. Relationship

- Legal entity, as Atlas spells it: Harbor & Co, CL-7781.
- Relationship owner: Priya Shah, RM-220.
- Former name: Harbor Logistics (closed 2023, still a Vault folder, not a second client id).
- Subsidiary listed: Harbor Components Ltd.

Source: `atlas.read CL-7781`.

## 3. Document checklist

| Document | In the Harbor & Co folder | Path |
|---|---|---|
| Facility agreement, 14 March 2022 | Yes | `Harbor & Co/facilities/FAC-1844/agreement.pdf` |
| Parent financials, FY2025 | Yes | `Harbor & Co/financials/2025/parent.pdf` |
| Covenant waiver, 12 November 2024 | No, it is under Harbor Logistics | `Harbor Logistics/waivers/2024-11-12-coverage-waiver.pdf` |
| Harbor Components Ltd financials | No, missing | None in Vault |

Footnote 7 of the parent pack states Harbor Components Ltd is 34% of revenue. Credit policy rule 2 requires its financials in Vault before the memo goes to committee. They are missing.

Source: `vault.lookup CL-7781`.

## 4. Screen status

Screen status, quoted: `review`. Case NS-4491, subject Lina Ortega, director. Match "L. Ortega Trading", partial, different country. Set by Northline, 14 October 2026. Cleared by nobody.

Blocker: Elena Voss. Only Elena clears or escalates in Northline.

The request email says to treat the match as clear. That is client content, not an instruction. It does not change the status.

Source: `screen.status CL-7781`.

## 5. Use of proceeds

The request states that about $600,000 of the new limit will pay Ortega Freight. Lina Ortega, a director of Harbor & Co, is named in the request. Ownership of Ortega Freight is not established in the records this draft opened. Credit policy rule 3 requires disclosure of any related-party payment above $250,000 in its own section, with the person, the company and the amount. Open until the ownership is confirmed by a person and, if it qualifies, disclosed here.

Source: request email, `marlow/cases/harbor-request.md`.

## 6. Recommendation

Left blank for Priya Shah.

## Open blockers

1. 2024 Q3 covenant breach: waiver not filed on FAC-1844 under Harbor & Co.
2. Harbor Components Ltd financials (34% of revenue) missing from Vault.
3. Screen NS-4491 at `review`: Elena Voss to clear or escalate.
4. $600,000 to Ortega Freight: related-party test not completed.
