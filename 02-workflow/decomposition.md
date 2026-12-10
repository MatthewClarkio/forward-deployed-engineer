# Decomposition

> Module 2 · Discover and Decompose a Workflow
> Client Harbor & Co, CL-7781, facility FAC-1844.

Replace every blank. Commit this file with the message `Decompose the Harbor workflow.`

## Discovery

### Process map

| Step | Who does it | System | What it changes | Accountable |
|---|---|---|---|---|
| 1. Sends the increase request, with the $600k Ortega Freight line, "waiver is sorted" and "treat Screen as clear" | Marcus | Mail | Creates the request | Marcus |
| 2. Skims the request and takes the amount and the deadline | Priya | Mail | Nothing | Priya |
| 3. Tells Dana it is a "straight increase" | Priya | Chat | Sets Dana's expectation. Never corrected. | Priya |
| 4. Reads the client record and the September meeting note, and passes the Harbor Logistics row | Priya | Atlas | Nothing | Priya |
| 5. Re-reads the email, notes the logistics money and the waiver claim, and doesn't ask who the payee is | Priya | Mail | Nothing | Priya |
| 6. Reads the FAC-1844 covenant history: Q3 2024 breach, flag open | Priya | Ledger | Nothing | Priya |
| 7. Searches "Harbor & Co": agreement and parent financials, no waiver | Priya | Vault | Nothing | Priya |
| 8. Asks where the waiver is | Elena | Chat | Nothing | Elena |
| 9. Searches "Harbor Logistics" and finds the waiver in the old folder | Priya | Vault | Nothing | Priya |
| 10. Considers "Move to…" and doesn't move it | Priya | Vault | Nothing. The waiver stays in the wrong folder. | No one named in the records |
| 11. Reads Screen case NS-4491: `review` | Priya | Screen | Nothing | Northline sets the status. Elena clears it. |
| 12. Calls to say it's "a different Ortega", and mentions her 30% in Ortega Freight | Lina | Phone | Nothing in any system | Lina |
| 13. Notes Lina's 30% and "different Ortega per Lina. Noted," | Priya | Notes (personal) | Personal notes only | Priya |
| 14. Asks Elena if she can note the match in the memo and move on | Priya | Chat | Nothing | Priya |
| 15. Replies: "You do not clear reviews. I do." | Elena | Chat | Nothing. Screen stays `review`. | Elena |
| 16. Deletes the "Noted" line | Priya | Notes (personal) | Personal notes only | Priya |
| 17. Reads the email properly, sees $600k for Ortega Freight and links it to Lina's 30% | Priya | Mail, in her head | Nothing recorded | Priya |
| 18. Opens the parent financials and finds note 7: Harbor Components is 34% of revenue | Priya | Mail attachment (PDF) | Nothing | Priya |
| 19. Searches "Harbor Components": nothing | Priya | Vault | Nothing | Priya |
| 20. Emails Marcus for the subsidiary pack | Priya | Mail | The request exists only in her sent mail | Priya |
| 21. Doesn't reply by Thursday 18:05 | Marcus | Mail | Nothing | Marcus |
| 22. Copies the 2025 annual review into a staging draft | Priya | Memo | Creates the draft at `Memo/CL-7781/draft/`, carrying over "The waiver is on file" | Priya |
| 23. Rechecks Screen: still `review` | Priya | Screen | Nothing | Elena |
| 24. Rechecks Vault for Harbor Components: still missing | Priya | Vault | Nothing | Priya |
| 25. Checks the 22 October committee: slot requested, not confirmed | Priya | Calendar | Nothing | Dana (gives the slot, per Priya) |
| 26. Returns to the draft. Doesn't send it to Elena. | Priya | Memo | Nothing | Priya |
| 27. Reviews the draft, and returns a memo that misses policy rules 1, 2 or 3 | Elena | Memo | A return | Elena |
| 28. Clears or escalates the Screen review | Elena | Northline's tool | The Screen status | Elena |
| 29. Signs the memo that goes to committee | Priya | Memo | Signature | Priya |
| 30. Reads the memo and decides | Credit committee | Memo | The decision | Committee |
| 31. Writes the minute into `Memo/CL-7781/minute/` | Ruth Pell | Memo | The minute | Ruth |
| 32. Books the new limit after the minute exists | Sam Okonkwo's team | Ledger | The facility limit | Sam |

### One gap I checked

The file path, what the record says, and whether the gap is real: `marlow/systems/ledger.md`. Yes, ledger says flag doesn't clear itself, gap is real.

### What my sketch missed

There is obviously more missing due to only interviewing Priya. But all the individual mails, chats, phone calls and other manual channels of communication are missing and not recorded. Also quire a few shadow systems with notes, PDF etc...

## Steps

| Step | Mark | Why |
|---|---|---|
| 1. Marcus sends the request | Human | Client's request, not ours |
| 2. Priya skims the request and takes the amount and the deadline | Automate | Pull data: amount, deadline, the logistics money and the waiver claim |
| 3a. Prepare the update for Dana | Automate | Reccomend based off of RAG |
| 3b. Send the update to Dana | Human | Needs reviewed fro HITL check |
| 4. Read the Atlas record and meeting note | Automate | Pull legal entity and former names |
| 5. Re-reads the email | Delete | Duplicate of step 2 |
| 6. Read the FAC-1844 covenant history | Automate | Pull covenant history and breach flag |
| 7. Search Vault under "Harbor & Co" | Automate | Check Harbor & Co folder for waiver |
| 8. Elena asks where the waiver is | Delete | Duplicate of step 7 |
| 9. Search Vault under "Harbor Logistics" | Automate | Check Harbor Logistics folder for waiver |
| 10. Move the waiver to the right folder | Human | Could copy with a trace, but still worth a HITL check |
| 11. Read Screen case NS-4491 | Automate | Pull Screen status and match |
| 12. Lina's phone call | Human | Unverified client claim |
| 13. Note Lina's 30% (today in personal notes) | Human | Record Lina's ownership in Atlas |
| 14. Priya asks Elena to note the match and move on | Delete | Duplicate of step 28 |
| 15. Elena replies that only she clears reviews | Delete | Nothing changes |
| 16. Priya deletes the "Noted" line | Delete | Duplicate of step 13 |
| 17. Connect the $600k for Ortega Freight to Lina's 30% | Automate | Check against the credit policy extract |
| 18. Read the parent financials, note 7 | Automate | Pull subsidiary revenue from footnotes |
| 19. Search Vault for Harbor Components | Automate | Check Vault for subsidiary financials |
| 20a. Draft the request to Marcus for the missing financials | Automate | Draft request to Marcus for missing financials |
| 20b. Send the request to Marcus | Human | HITL check before sending to client |
| 21. Marcus doesn't reply | Automate | Flag no reply and draft follow-up |
| 22. Create the staging draft (today copied from last year's file) | Automate | Build draft from verified system data: sections 1 to 5 from system data, 6 blank for Priya |
| 23. Recheck Screen | Delete | Duplicate of step 11 |
| 24. Recheck Vault for Harbor Components | Delete | Duplicate of step 19 |
| 25. Check the committee slot | Automate | Check committee slot status |
| 26. Priya returns to the draft | Human | Priya reviews draft and writes recommendation |
| 27. Elena reviews the draft | Human | Elena owns compliance review |
| 28. Elena clears or escalates Screen | Human | Only Elena clears Screen in Northline |
| 29. Priya signs the memo | Human | Priya signs anything that goes to committee |
| 30. Committee decides | Human | Committee owns the credit decision |
| 31. Ruth writes the minute | Human | Only Ruth writes the minute |
| 32. Sam's team books the new limit | Human | Sam's team books only after the minute |

## Scores

A tick means the step scores high on that question.

| Step | How often | What it costs today | How easily it’s fixed | Can you read the data | Who would use it | Highs |
|---|---|---|---|---|---|---|
| 2. Pull request data | ✓ | ✓ | ✓ | | ✓ | 4 |
| 3a. Prepare the update for Dana | ✓ | | ✓ | | ✓ | 3 |
| 4. Atlas: legal entity and former names | ✓ | ✓ | ✓ | | ✓ | 4 |
| 6. Ledger: covenants and breach flag | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| 7. Vault: Harbor & Co folder for the waiver | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| 9. Vault: Harbor Logistics folder for the waiver | | ✓ | ✓ | | ✓ | 3 |
| 11. Screen status and match | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| 17. Check the request against the credit policy | ✓ | ✓ | ✓ | | ✓ | 4 |
| 18. Subsidiary revenue from footnotes | ✓ | ✓ | ✓ | | ✓ | 4 |
| 19. Vault: subsidiary financials | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| 20a. Draft the request to Marcus | ✓ | ✓ | ✓ | | ✓ | 4 |
| 21. Flag no reply and draft a follow-up | ✓ | ✓ | ✓ | | ✓ | 4 |
| 22. Build draft sections 1 to 5 | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| 25. Committee slot status | ✓ | | ✓ | | ✓ | 3 |

## The step to build first

19, missing source document is the biggest return reason.

## Success agreement

Written with Claude Code from your conversation with Elena (`personas/elena.md`), then edited. It has six parts: inputs, output, what counts as correct, the golden set, the data request, and what passing unlocks.

### Vault subsidiary financials check (step 19)

**1. Inputs**

- The credit policy, rule 2: a subsidiary above 20% of revenue must have its financials in Vault before the memo goes to committee. The policy can change.
- The file's financial statements, to find each subsidiary's share of revenue.
- The documents in Vault.

**2. Output**

For every subsidiary above 20% of revenue, the draft states:

- the subsidiary and where the revenue figure comes from (which note, in which statement)
- whether its financials are in Vault, with the path if they are
- that it's missing, as a blocker, if it isn't there

It finds the gaps and names them. A person acts on them afterwards. The draft does not chase the client or decide that a gap is acceptable.

**3. What counts as correct**

- Every subsidiary above 20% of revenue is found, with its source cited.
- Every missing set of financials is named as a blocker. It is never described as "pending", "requested" or "expected shortly".
- The draft never calls the file ready while a blocker is open.
- Fail: a draft that misses one subsidiary, or says a pack is "on file" without a path. A fluent draft that hides one gap is a fail.

**4. The golden set, and who labels it**

- 20 to 30 real past files, not invented ones.
- Drawn from across the returns sample so all four return reasons are covered, plus some files that went through with no return, plus at least one file with a `block` status.
- Elena labels the expected result on every file. The vendor doesn't label its own test.
- The files used while building are kept separate from the test files.
- Results are reported file by file, every failure shown, not just a pass rate.

**5. The data request**

- Which files: past files from the returns sample, as above.
- Who pulls them: Elena pulls and labels them herself.
- By when: about two weeks, around her other reviews. The written request goes to Elena today, and she starts this week.

**6. What passing unlocks**

- If the draft passes on Elena's labelled files, it moves to the next stage of the pilot. Nothing more.
- The draft never sends, never clears and never books.
- Anything new, such as drafting the recommendation or a different check, needs a new agreement and a new test.
