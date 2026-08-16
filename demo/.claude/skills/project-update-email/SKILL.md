---
name: project-update-email
description: Writes a weekly project status update email to the team, pulled live from Notion project and task data. Use this whenever the user asks for a weekly update, status email, or project summary for the team.
---

# Weekly Project Update Email

## Where the data lives
This skill reads live from Notion via the connected Notion tools —
it does not use static context files. Each run should reflect whatever
is currently true in the workspace, not a cached summary.

## Steps
1. Search Notion for the Projects database and the Tasks database
   (search terms: "projects", "tasks").
2. Fetch the Projects database to get the list of active projects.
3. For each active project, query its Tasks view, filtered to items
   updated or due in the last 7 days.
4. Group findings per project into: what shipped, what's in progress,
   what's blocked, what's due next week.
5. Draft the email using the format below.
6. If a project has no activity in the last 7 days, say so in one line
   rather than omitting it — silence reads as "nobody checked."

## Email format
- Subject line: "Weekly Update — [date range]"
- Opening line: one-sentence overall status, no filler ("Hi team, hope
  you're well" etc. — go straight to substance).
- One section per project, in this order: Shipped / In Progress /
  Blocked / Next.
- Blockers get their own visible line, never buried in a paragraph —
  a blocker that's easy to skim past doesn't get solved.
- Close with the single most important thing you need from the reader
  (a decision, an unblock, a review) — not a generic sign-off.
- Plain, direct, internal-team tone — no marketing voice here.

## Guardrail
Only report what's actually in Notion. If a project or task's status
is unclear or contradictory, flag it as "needs clarification" rather
than guessing what it means.
