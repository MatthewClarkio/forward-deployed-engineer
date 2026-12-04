# Pitch drafts

> Module 1, Lab B. Working drafts of the six pitch sections, to copy into the Lab Guide.

## 1. The problem or the use case

"It takes too long, and it comes back": files take a median of 11 days, and avoidable compliance returns create rework that keeps clients waiting (marlow/engagement.md). I'd start with pre-compliance file readiness checks on Harbor & Co, targeting the four known causes of compliance returns in a repeatable workflow. Using read-only access, the system would review the existing draft memo and supporting documents, flag missing documentation, incorrect legal entities, unresolved Screen checks, and undisclosed related-party use of proceeds, then stop and let a person take it from there. Catching these issues earlier should reduce median cycle time from 11 to 5 days or fewer and eliminate returns for those four reasons across 15 consecutive files by December 18.

## 2. How the work is done today

Marcus requests → Priya builds → Elena reviews → Committee decides → Ruth records → Sam books; if compliance identifies an issue, the file returns to Priya for correction before proceeding. Ledger tracks facilities, balances and covenants; Atlas holds legal entity details, relationship ownership and meetings; Vault stores supporting documents that are often filed in incorrect folders; Screen tracks sanctions and KYC status and is operated by Northline; and Memo contains the credit memo and committee minute (marlow/README.md).

## 3. A rough system sketch

```mermaid
flowchart TD
    B([Priya completes draft memo])
    R[/Reads, read only:<br/>Memo, Vault, Atlas, Screen, Ledger/]
    C[Readiness checks<br/>Flag and report on the four return reasons]
    D{Outstanding issues?}
    P([Priya resolves flags<br/>with the responsible owner])
    E{Elena<br/>Compliance review}
    F([Priya signs memo])
    G{Credit Committee decides}
    H([Ruth records minute,<br/>Sam's team books facility])

    B --> C
    R -.-> C
    C --> D
    D -- Yes --> P -- Rerun checks --> C
    D -- "No: readiness report,<br/>not clearance" --> E
    E -- Returns --> B
    E -- Clears --> F --> G
    G -- Approves --> H

    classDef system fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef person fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef input fill:#f1f5f9,stroke:#64748b,color:#334155
    class C,D system
    class B,P,E,F,G,H person
    class R input
```

The system stops after reporting findings. It never writes the memo, modifies source records, clears compliance, submits to committee, approves credit or books facilities.

Design decisions:

- The system reviews the draft memo rather than writes it.
- The decision question checks for outstanding issues rather than granting compliance approval. A clean readiness report is not compliance clearance.

## 4. How we will know it works

Cycle time: calendar days from receipt of the client's request to when the committee pack is ready. Compliance returns: files returned for missing documentation, incorrect legal entities, unresolved Screen checks or undisclosed related-party use of proceeds; only failures within the pilot's permitted checks count toward the acceptance target. Last quarter, the desk processed 118 files, with a median cycle time of 11 days and an average of 2.3 compliance returns per file (marlow/desk-sample.md). 15 consecutive facility opens or increases, beginning with Harbor; no cherry-picking; both targets must be achieved across the same cohort. Sam's onboarding operations team owns the measurement log, and Elena confirms the reasons for compliance returns.

## 5. What we don't know yet

| What don't I know? | Why does it matter? | Who would I ask or observe? |
|---|---|---|
| Where do files actually get delayed during the current workflow? | 5-day median: Compliance rework may not be the primary cause of delays. | Shadow Priya working on Harbor. |
| Who resolves each flagged issue, how are exceptions escalated, and how is resolution recorded? | 5-day median and zero returns: External dependencies could create delays the system cannot control. | Priya, Elena and Sam. |
| Are cycle time timestamps and compliance return reasons recorded consistently, and are days measured as calendar or business days? | 5-day median and zero returns: Unreliable data could invalidate the baseline and pilot results. | Sam and Elena. |
| Will enough eligible files pass through the desk before December 18? | December 18 deadline: Insufficient volume could prevent validation across 15 consecutive files. | Sam; review the upcoming pipeline. |
| Can two of Sam's analysts independently run the workflow using a four-page handover? | Handover to Sam: The solution could meet performance targets but fail operational acceptance. | Sam and his two designated analysts; observe independent execution. |

Highest-priority unknown: Where files actually get delayed. Until I observe Priya working on Harbor, I cannot confidently promise that pre-compliance readiness checks alone will reduce the median from 11 days to 5.

## 6. The ask

| Who | What I'm asking for | By when |
|---|---|---|
| Dana, sponsor | Approve the proposed pilot scope and sponsor read-only system access through Sam's team. Confirm availability of Priya, Sam and Elena. | Week one, before Harbor's October 23 board. |
| Sam, future owner | Provide last quarter's file-level data, measurement definitions, timestamp sources and upcoming eligible file pipeline. Identify two analysts and agree on the four-page handover requirements. | Week one, before establishing the baseline or implementing changes. |
| Elena, compliance | Provide 30 minutes to confirm the four return reasons, required evidence, remediation ownership, escalation paths and what she expects to see in a draft memo. | Before Harbor reaches compliance. |
| Priya, relationship manager | Allow me to shadow her working on Harbor, identify actual bottlenecks and review the supporting documents and draft memo. | Before Harbor's October 23 board. |

Immediate priority: Secure read-only access, shadow Priya, and validate the four readiness checks with Elena before Harbor reaches compliance. Notify Dana immediately if Harbor's board deadline is at risk.

Already agreed: Dana has committed to sponsoring access and arranging time with all three individuals. The remaining sponsor decision is approval of the proposed pilot scope.
