# Case 01 — Windows sign-in triage

## Timeline

| Time (local), 2 December 2026 | Event | Finding |
|---|---|---|
| 21:33:38 | 4625 | Failed interactive sign-in. Substatus `0xC000006A` indicated an incorrect password. |
| 21:33:47 | 4624 | Successful interactive sign-in for the same local account, nine seconds later. |

## Analysis

I matched the target account in the failed event to the account under **New Logon** in the successful event. Both records showed Logon Type `2` and the loopback address `127.0.0.1`. The sequence was consistent with a password typo followed by a successful retry.

## Triage decision

For a confirmed lab test, I would close the case as expected activity. In a real ticket, I would check whether the user recognises the successful sign-in. If they denied making it, I would escalate with the timeline and account details for further investigation.
