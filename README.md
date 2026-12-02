# SOC Home Lab | Endpoint and Network Investigations

**Status:** In progress

I’m building this home lab to practise SOC triage and Windows IT support. I gather evidence, explain what it shows, and decide whether a ticket can be closed or needs to be escalated to security.

## Lab setup

- **Windows host** — The endpoint I investigate using Windows Event Viewer.
- **Kali Linux VM** — My analyst workstation for examining lab traffic in Wireshark.

## Case 01 — Windows sign-in triage

I reviewed a failed interactive sign-in and a successful sign-in for the same local account nine seconds later. The report explains how I matched the events and what would lead me to escalate an unrecognised sign-in.

[Read the Case 01 investigation report](./case%2001%20windows%20sign-in.md)

## Network visibility test

I captured traffic on Kali’s `eth0` interface while pinging the VM from my Windows host. Wireshark showed four ICMP Echo requests and four replies. Windows reported 0% packet loss. The capture confirmed communication in both directions.

<img width="1449" height="552" alt="windows-to-kali-icmp" src="https://github.com/user-attachments/assets/4ed7fdee-3e7c-4f89-bcd3-9d0dbe3d374e" />


## Next steps

1. Add Wazuh and verify which Windows events are collected and which generate alerts.
2. Compare test activity with routine activity, document any monitoring gaps, and retest.
3. Add Active Directory and a domain-joined client for sign-in investigations and password reset exercises.
