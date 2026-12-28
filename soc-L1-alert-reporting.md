# SOC L1 Alert Reporting

**Platform:** TryHackMe (SOC Level 1 path)
**Room link:** https://tryhackme.com/room/socl1alertreporting
**Completed:** [date]
**Difficulty/ time:** Easy, 30 minutes 

## What the room covered
This room follows on from alert triage and introduces three skills an L1
analyst needs once an alert looks real: alert reporting, escalation and
communication. I practiced them in a simulated SOC dashboard.

## The three concepts
- **Alert reporting:** formally documenting the investigation and the
  evidence, especially for true positives.
- **Escalation:** passing a true positive that needs deeper investigation
  or action to the L2 analyst on shift.
- **Communication:** contacting other teams during or after the analysis,
  for example, asking IT to confirm a privilege change or HR for details
  about a new employee.

## Why L1 analysts write reports
- **Context for L2:** a clear report saves L2 time and helps them
  understand what happened without starting the analysis again.
- **Records:** raw SIEM logs are only kept for a limited time, but alerts
  are kept much longer, so the context should be written into the alert.
  Good reports also help the team build playbooks for repeat incidents.
- **Skill building:** summarizing an alert in simple words improves both
  report writing and investigation skills.

## Report format: the 5 Ws
- **Who:** the user who logged in, ran the command or downloaded the file.
- **What:** the exact action or sequence of events.
- **When:** when the suspicious activity started and ended.
- **Where:** the device, IP address or website involved.
- **Why:** the reasoning behind my verdict. This is the most important one.

In the simulation, I wrote an analyst comment for a medium-severity alert
using this format.

## When to escalate
- The alert points to a major attack that needs deeper investigation.
- Remediation is needed, such as malware removal, host isolation or a
  password reset.
- Customers, partners, management or law enforcement may need to be told.
- I do not fully understand the alert and need senior help. Asking for
  help is better than closing an alert I do not understand.

## How to escalate
1. Move the alert to In Progress and do the analysis.
2. Write the alert report and set my verdict.
3. Assign the alert to the L2 analyst on shift, and tell them through
   the team chat or in person.
Some teams require a formal written escalation request, so the exact
method depends on the organization.

## Communication in difficult situations
- **L2 does not respond:** know where the emergency contacts are and
  follow the escalation chain.
- **The chat platform itself may be compromised:** contact the user by
  another method, such as a phone call.
- **Many alerts arrive at once:** prioritize by severity and tell the L2
  on shift what is happening.
- **I realize later that I misclassified an alert:** tell L2 immediately,
  because attackers can stay quiet for weeks before causing damage.
- **SIEM logs are not parsed properly or are hard to read:** do not skip
  the alert. Investigate what I can and report the problem to L2 or the
  SOC engineer.

## How this connects to my background
In my support roles I wrote clear case notes, escalated to Tier 2 with the
details they needed, and contacted other teams when an issue needed their
input. The SOC workflow uses the same habits with security evidence.

