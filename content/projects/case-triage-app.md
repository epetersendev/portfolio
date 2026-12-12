---
title: A canvas app for triaging support cases by SLA deadline
client: Personal project, synthetic data
summary: A Power Apps canvas app that gives support agents their open cases in SLA order on a tablet or phone, where they can assign, respond to, resolve and create cases. It runs on the same Dataverse tables as the report and the portal.
role: Designer and developer — app design, Power Fx, testing, and documentation
platform: [Power Apps, Canvas apps, Power Fx, Dataverse, Power Platform, GitHub]
year: "2026"
url: https://github.com/epetersendev/case-sla-insights
order: 5
---

![The queue on a tablet, soonest deadline first, synthetic data](/case-triage-queue.jpg)

## The problem

The [SLA report](/projects/case-sla-insights) shows a manager which cases are late. An agent
needs something different: a short list of what to work on next, and a quick way to act on it
without opening a full Dynamics form.

## What I built

- **A queue** of open cases, soonest deadline first, with a badge that says how long is left or
  how late the case is. Agents can filter by agent, priority and queue, and search by title.
- **A case screen** to assign the case, log the first response and resolve it. Resolve stays off
  until a first response is logged, and asks for confirmation.
- **A new case form** where the priority sets both SLA deadlines.
- **One app for tablet and phone.** The layout changes with the screen width.

![The queue and a case on a phone, synthetic data](/case-triage-phone.jpg)

## Key decisions

- **Let Dataverse do the filtering.** The search and filters run on the server with no
  delegation warnings, so the list isn't cut off at 500 rows as the case table grows.
- **Write the SLA logic once.** Two user-defined functions work out the badge text and color, so
  the queue and the case screen always agree. SLA hours and colors are named formulas.
- **Use a component where it fits.** The header, with its Back event, is a component shared by
  all three screens. The badge isn't one, because canvas components can't go inside a gallery.
- **Build in accessibility.** Inputs have labels, each case is a real button that works from the
  keyboard, and status is shown in words as well as color.

## The bug testing found

I opened one case in two windows and logged a first response in both. The second window quietly
replaced the first one's time, and that time feeds the SLA report.

Now every save reloads the case first. If someone else has changed it, the app doesn't save. It
tells the agent and shows the latest version.

## How I tested it

Run in my development environment on synthetic data, with saved results checked in Dataverse.

| Test | Result |
|---|---|
| Counts, search and filters | Pass: match Dataverse |
| Create High, Normal and Low cases | Pass: correct deadlines for each |
| Create with a required field empty | Pass: Create stays off |
| Assign, log first response, resolve | Pass: saved with correct times |
| Cancel the Resolve confirmation | Pass: case unchanged |
| Two windows change the same case | Pass after the fix: the stale window doesn't save |
| Power Apps checker, including accessibility | Pass: no findings |

## What I'd do next

Link agents to user accounts, so the app can open on "my cases" instead of a filter. I'd also
move the conflict check to the server, since two saves in the same instant could still collide.
