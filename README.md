[Read the Case 01 investigation report](./case%2001%20windows%20sign-in.md)
# SOC Home Lab | Endpoint and Network Investigations

**Status:** In progress

I’m building this home lab to practise SOC triage and Windows IT support.
My focus is on gathering evidence, explaining what it shows, and deciding
whether an issue is a routine support ticket or needs to be escalated
to security.

## Lab setup

- **Windows host** — The endpoint I’ll investigate using Windows Event Viewer.
- **Kali Linux VM** — My analyst workstation for reviewing evidence and
  examining lab traffic in Wireshark.

## Case 01 — An unrecognised Windows sign-in

A user reports a sign-in they don’t recognise. I’ll start by locking and
unlocking my Windows host at a known time. I’ll check the Security log for
a matching event and record the event ID, timestamp and logon type.

I’ll then use a simulated ticket to explain what I’d check if the user
denied making the sign-in, what evidence I’d still need, and when I’d
escalate the case.

## Network visibility test

I’ll use Wireshark on Kali to capture a controlled connection between
the Windows host and the Kali VM. I’ll record which devices communicated,
when they communicated, and what the capture can tell me. This is a
separate test from the local Windows unlock.

## Advanced phase

Once I’ve completed the first case and can explain what each evidence
source shows, I’ll extend the lab:

1. Add Wazuh for central monitoring. Check whether a Windows event is
   recorded locally, collected centrally, and surfaced as an alert.
2. Compare a known test case with routine activity. Document any monitoring
   gaps, review the configuration, and retest.
3. Add Active Directory and a domain-joined client for domain sign-in
   investigations and IT support exercises such as password resets.

## Portfolio evidence

For each completed case, I’ll publish a short report with a timeline,
sanitised screenshots or log excerpts, and the reasoning behind my
decision to close or escalate the ticket.
