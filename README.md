# IT Service Management & Ticket Lifecycle (Jira Service Management)

**Ironbridge Bank & Trust | MRA Finding #3 | Simulated enterprise environment**

---

## Video Walkthrough

**[▶ Watch the 3 to 7 minute walkthrough](ADD_YOUR_VIDEO_LINK_HERE)**

---

## Problem Statement

Ironbridge Bank & Trust had no way to receive, track, prioritize or escalate IT work. Requests arrived through drive-by desk visits, text messages at 9 PM, and an email chain 52 replies deep containing four unrelated problems.

The failure that mattered most: the head teller at the Elm Street branch reported that the check scanner's batch upload was failing intermittently. She reported it three weeks before I arrived. Nobody answered, so she had been driving deposits to another branch every afternoon since.

Nothing was tracked, nothing had an owner, and when the examiners asked for evidence of an incident management process there was nothing to show them. Sticky notes are not evidence.

What struck me most about that email chain was the pile of issues all in one place, not enough information on each incident, provisioning requests, and access-related problems. I knew I had to go through each email, reach out to every end user one by one, gather as much information as possible, and document my troubleshooting process for each case.

---

## Solution Overview

I deployed Jira Service Management as the single intake channel for the bank.

I configured request types across all four work categories (incident, service request, change and problem), each written in language a teller can navigate rather than IT language. I built a priority matrix defining impact and urgency in banking terms, then configured SLA schemes with separate response and resolution goals per priority, business hour calendars, and pause conditions.

I built queues so a technician always knows what to work next, including an Unassigned queue that makes ownerless work visible.

I then worked a realistic bank queue end to end, including a full functional escalation and an intermittent failure that I converted from a repeat incident into a tracked problem.

---

## Key Work

**Built one front door.** Replaced untracked intake with a portal and defined request types, so nothing arrives without being recorded.

**Made priority a calculation, not an opinion.** Priority comes from impact combined with urgency, documented in a matrix with worked banking examples. Seniority is not urgency.

**Put a clock on the promise.** Configured response and resolution SLAs per priority, with calendars reflecting when a given system actually matters and pause conditions for tickets genuinely waiting on the customer.

**Separated the incident from the problem.** The check scanner had been restarted repeatedly and closed each time. I resolved it with a workaround, labelled it a workaround in the ticket, and opened a linked problem ticket for the underlying cause.

**Escalated with a package, not a shrug.** The full escalation note is in `escalation-note.md`. It states the issue, the impact, what I tried and what happened, what I ruled out, and what I needed from the vendor.

**Produced examiner evidence.** SLA performance and created versus resolved reporting, which is the demonstration of timely resolution the finding asked for.

---

## Tools Used

Jira Service Management (ServiceNow is the enterprise equivalent).

---

## Repository Contents

- `priority-matrix.md` - impact and urgency definitions in banking terms, with worked examples
- `sla-definitions.md` - response and resolution goals per priority and the reasoning behind each calendar
- `escalation-note.md` - the full escalation I wrote for the scanner
- `evidence/` - exported SLA performance and created versus resolved reports
- `screenshots/` - visual evidence across the ticket lifecycle

---

## What I Learned

**The update is the service.**
Users can tolerate delays, but they cannot tolerate silence. A ticket with no updates feels the same as one that has not been touched.

When working on Charlene's check scanner issue, I found that no one had responded to her ticket. Because of the lack of communication, she began driving checks to the bank herself, creating unnecessary risk for the company. I found a workaround in less than 15 minutes while the issue was escalated to the vendor for a permanent fix.

**A workaround is not a fix.**
Restarting the scanner restored service, but it did not address the underlying cause. It is important to identify the root cause to prevent the issue from recurring and to document all troubleshooting steps, including the tests performed, what was ruled out, the cause of the problem, and how it was permanently resolved. If these steps are not taken, the same issues will continue to generate repeat tickets. That is why it is important to understand the root cause of a problem, not just resolve the immediate symptom.


**The fourth identical ticket is not an incident.**
Incidents are events, but a problem is a pattern. It is our responsibility as IT professionals to recognize those patterns, investigate the root cause, and document what we find. Doing so helps prevent repeat issues, improves support efficiency, and creates a better experience for users.

What surprised me most was how often recurring issues were treated as separate incidents instead of being connected. Looking back, I would spend more time reviewing past tickets for trends because identifying a pattern early can save a lot of troubleshooting time and prevent the same issue from happening repeatedly.

---

*Built as part of the TotalThreat IT & IAM Career Accelerator. Ironbridge Bank & Trust is a simulated enterprise environment and not a real employer. The service desk configuration, documentation and ticket handling in this repository are my own work.*
