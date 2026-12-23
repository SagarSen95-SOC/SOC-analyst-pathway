# Security Analyst Intro

**Platform:** TryHackMe (SOC Level 1 path)
**Room link:** https://tryhackme.com/room/securityanalystintroda
**Completed:** 23/12/2026
**Difficulty/time:** Easy, about 10 minutes.

## What the room covered
 An introduction to how a Security Operations Center (SOC) works and what
a security analyst does day to day. It had three parts: 
meeting the people in a SOC, following an analyst through a typical shift, and a
hands-on exercise where I handled a live-style alert from start to finish.

## Key concepts I learned
- A SOC is a team with different roles: the analyst (first line, watches
  and investigates alerts), the SOC engineer (keeps the security tools
  working), the SOC manager (runs the team), and the incident responder
  (called in for serious incidents).
- An analyst's day is mostly working through a queue of alerts, staying
  aware of new threats and attack techniques, and working with other
  teams when an issue affects them.
- Defenders do not "hack back"; the job is to detect, investigate,
  contain and report.
- Handling an alert follows a clear flow: find the important alert,
  gather the indicator (the IP address), check it with a lookup tool,
  escalate to the right person, and contain the threat by blocking it.
- One thing that stood out to me is the ease of using the SOC dashboard; 
  based on the severity, the IP address can be put in the blocked list.
  
## Hands-on exercise
I identified the key alert, took the source IP address and checked its
reputation with the room's IP lookup tool. I then escalated the alert
to the correct team member and blocked the IP address while the
investigation continued.

## How this connects to my background
In my support roles, I triaged tickets, verified identities, worked to
SLA targets and escalated issues to Tier 2. The SOC workflow is similar:
review the alert, decide how serious it is, document it, and escalate.
The new skills I'm building are the security tools and investigation
techniques.

## What I'll practice next
- TryHackMe SOC Level 1 path: next rooms on SIEM and alert triage
- Reading Windows and Linux logs for failed logins
