# SOC L1 Alert Triage

**Platform:** TryHackMe (SOC Level 1 path)
**Room link:** https://tryhackme.com/room/socl1alerttriage
**Completed:** 27/12/2026
**Difficulty/time:** Medium, took about an hour

## What the room covered
The room puts me in the role of a SOC intern working at a Level 1 analyst's
alert queue. It explains how an alert is created, what each part of an alert
means, how to prioritize a queue of alerts, and how to triage one from
start to finish.

## How an alert is born
1. **Event:** anything that happens on a system, such as a login or a search.
2. **Log:** the operating system, firewall or another source records the event.
3. **Shipping:** logs are sent to security tools such as a SIEM or EDR.
4. **Alert:** these tools receive huge numbers of logs every day, and most are
   harmless. An alert is raised only when something matches a detection rule.
   Analysts spend their time on alerts, not on raw logs.

## Tools where alerts appear
Alerts are reviewed in platforms such as Splunk ES, Elastic, Microsoft Defender
and CrowdStrike. Teams also use tools for automation (e.g. Splunk SOAR) and
for tracking cases (e.g. Jira). The layout differs by tool, but the core
fields are similar.

## The L1 analyst's role
Review alerts, separate real threats from false alarms, document what was
found, and escalate to L2 when a case needs deeper investigation.

## Alert properties
- **Time:** when the alert fired.
- **Name:** the detection rule that triggered it.
- **Severity:** how urgent it is (for example, medium or high).
- **Status:** where it is in the workflow (for example, awaiting action).
- **Verdict:** the analyst's conclusion, such as true positive or false
  positive.
- **Assignee:** who owns the alert, so the same work is not done twice.
- **Description:** what the rule looks for.
- **Fields:** the evidence, such as host, user, process, file and file source.

## Alert prioritization
- Work on the most critical alerts first, then high, then lower severity.
- Among alerts of the same level, handle the older ones first.
- Check the assignee, and avoid working on an alert a colleague is already
  handling.

## Alert triage
1. Move the alert to "in progress" so others know it is being handled.
2. Review the alert details and gather the evidence.
3. Use the company playbook or my own technical knowledge to judge it.
4. Set the verdict (true or false positive).
5. Fix or close it if it is within my level, or escalate to L2 depending on
   severity, with clear notes explaining why.

## Example of what I looked for
A suspicious download alert showed a file with two extensions, like a video
name ending in ".exe", which means it is really a program. Useful clues were
the user and host involved, the process that created the file, where the file
was downloaded from, and the file's hash, which can be checked in a
reputation tool such as VirusTotal.

## How this connects to my background
In my IT support roles, I prioritized tickets by urgency and SLA, checked who
owned each case, documented my actions, and escalated to Tier 2. Alert triage
uses the same workflow with security evidence.

## What I'll practice next
- The next rooms in the SOC Level 1 path (SIEM and phishing analysis)
- Writing short, clear alert notes
