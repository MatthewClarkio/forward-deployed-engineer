# Access boundary

> Module 3 · Design a System for the Client’s Environment
> Written for the decomposition in `02-workflow/decomposition.md`. No sixth tool.

Replace every blank. Commit this file with the message `Write the access boundary.`

The only tools are in `marlow/tools.md`.

## AI type for each automated step

Take every step you marked automate in `02-workflow/decomposition.md`, and choose the simplest type that works:

- **Deterministic:** code or rules. One right answer, and the same input always gives the same output.
- **Single model step:** one bounded reading or writing task, inside a fixed sequence of steps.
- **Agentic:** the model decides which tools to call, and in what order.

If the order of steps can be written down in advance, it is not agentic.

| Step you automated | Deterministic, single model step, or agentic | Why |
|---|---|---|
| 2. Pull request data | Can't automate with pilot tools | No tool reads Mail |
| 3a. Prepare the update for Dana | Single model step | Summarise request for Dana |
| 4. Atlas: legal entity and former names | Deterministic | Fixed fields from atlas.read |
| 6. Ledger: covenants and breach flag | Deterministic | Fixed fields from ledger.read |
| 7. Vault: Harbor & Co folder for the waiver | Deterministic | Fixed fields from vault.lookup |
| 9. Vault: Harbor Logistics folder for the waiver | Can't automate with pilot tools | No client id |
| 11. Screen status and match | Deterministic | Fixed fields from screen.status |
| 17. Check the request against the credit policy | Can't automate with pilot tools | No tool reads Mail |
| 18. Subsidiary revenue from footnotes | Can't automate with pilot tools | vault.lookup doesn't read files |
| 19. Vault: subsidiary financials | Deterministic | Priya supplies subsidiary names and percentages |
| 20a. Draft the request to Marcus | Can't automate with pilot tools | No tool writes email |
| 21. Flag no reply and draft a follow-up | Can't automate with pilot tools | No tool reads Mail |
| 22. Build draft sections 1 to 5 | Single model step | Fixed sequence writing the draft |
| 25. Committee slot status | Can't automate with pilot tools | No tool reads Calendar |

## Four questions

1. **Untrusted content.** What may be quoted, and what is not an order?
   - _____
2. **Actions, and whose identity.** Who is the actor on the draft, and who is accountable for anything that leaves staging?
   - _____
3. **Blast radius.** What can a wrong draft change before a person sees it?
   - _____
4. **Observability.** What does the trace have to show?
   - _____

## Tools

Allowed: _____

Refused: _____

## Egress

Outbound goes only to: _____

## Off switch

Who turns the draft off the same day, without the model agreeing: _____

What the relationship manager does that hour: _____

## Signers

| Decision | Signs | Does not sign |
|---|---|---|
| Screen, and the policy holes | _____ | _____ |
| The off switch | _____ | _____ |
| The spend | _____ | _____ |
