---
name: career-inbound
description: Handle inbound career and job-search messages, starting with recruiter scheduling emails. Use when the user asks about a recruiter email, latest recruiter message, career inbound, interview scheduler, Calendly/Ashby/Greenhouse-style booking link, finding a time for an interview or intro call, drafting a short booking reply, verifying a scheduler confirmation, or accepting a matching calendar invite after booking.
---

# Career Inbound

## Overview

Help the user move from a loose recruiter-email prompt to a safely prepared booking, reply, and verification pass. Keep the workflow flexible: scheduler pages vary, so rely on live Gmail, Google Calendar, and the Browser plugin instead of hard-coded click paths.

## Setup

1. Read `config.yaml` from this skill folder if present.
2. If `config.yaml` is missing, read `config.example.yaml` to understand the expected shape and ask the user for only the fields required by the current task.
3. Use configured identity and calendars directly.
4. Treat natural-language availability and email reply preferences as soft guidance.
5. For reply drafting, read `references/email-style.md` if it exists. If it does not exist, follow `references/email-style-setup.md` to help the user build one from sent Gmail examples.

## Prerequisites

Require Gmail, Google Calendar, and the Browser plugin / `browser:browser` skill for the intended workflow.

If any of these are unavailable, pause and tell the user warmly that this skill cannot do its intended job right now. Name the missing capability and ask them to reconnect or enable it before continuing.

## Workflow

### Automation Mode

When invoked by a recurring automation, scheduled scan, or a user request like "scan for recruiter emails", search inbound Gmail from the last 7 days for recruiter/job-search scheduling messages that may need action.

Filter out threads that already appear handled by checking for sent replies, scheduler confirmations, or matching calendar events. For each unhandled candidate, stop at the thread-confirmation gate: report the sender, subject, date, short excerpt, scheduling link if found, why it appears actionable, and the recommended next human gate.

Do not open scheduler pages, book meetings, submit forms, send emails, or accept calendar invites in automation mode unless the user resumes the thread and explicitly approves the next step.

### 1. Find The Candidate Email

Accept loose prompts such as "email from a recruiter", "latest recruiter email", "got an email from Jordan", or "handle this scheduler".

Search Gmail by the user's clues first, then recent recruiter/scheduling terms if needed. Do not assume the first search result is correct.

### 2. Gate: Confirm Thread

Before opening any scheduler, show the user:

- sender
- subject
- date
- short excerpt
- scheduling link, if found

Ask the user to confirm this is the right thread. If no scheduling link is present, say so and offer to draft a reply asking for a link or providing availability.

### 3. Inspect Scheduler With Browser

Use the Browser plugin / `browser:browser` skill explicitly. Use the Codex in-app browser unless Browser is unavailable after following its troubleshooting path.

Open the scheduling link and read available dates/times. It is fine to identify the scheduler type, but do not depend on scheduler-specific scripts or fixed DOM paths. Do not book yet.

### 4. Check Calendars

Check the configured primary and work calendars for the candidate scheduling window. Apply the config's availability preferences. Preserve useful context:

- user's busy blocks
- scheduler availability
- conflicts and near-conflicts
- context blocks that should not count as actual busy time when config says so

### 5. Recommend Slots

Recommend three best-fit slots when possible. Respect the user's stated preferences and the preferences in `config.yaml`.

For each recommendation, include a compact "radius":

- what is immediately before it
- what is immediately after it
- whether the day is light or packed
- whether it stacks with another interview or call
- why the slot fits

Call out meaningful tradeoffs from the calendar context rather than treating soft preferences as hard failures.

### 6. Gate: Choose Slot

Wait for the user to choose a slot or approve a recommendation.

### 7. Prepare Booking

Select the chosen slot and fill known configured identity fields. Ask for missing required fields only. Stop before the final scheduling submit button.

Entering personal contact details into a third-party scheduler transmits sensitive data. If the user has not already provided or approved the specific details for that scheduler, confirm before entering them.

### 8. Draft Reply Before Booking

Before final booking, draft the follow-up email so the user can review booking and reply together. When drafting, read `references/email-style.md` if present. If missing, follow `references/email-style-setup.md` to build it with the user.

Default to a concise reply that confirms the booking and says the user is looking forward to connecting. The current default is that the user sends the email manually.

### 9. Gate: Final Booking

Ask before clicking the final scheduling button. Do not combine final booking and email sending unless the user explicitly asks. If the user later enables combined mode, book first, then wait 20-30 seconds before sending the prepared reply.

### 10. Verify

After booking, verify read-only:

- browser confirmation
- Gmail confirmation or calendar invite
- Google Calendar event
- RSVP status
- sent reply, when applicable

Report compactly.

### 11. Gate: Accept Invite

If a matching invite exists but is pending, ask before accepting it. Match strictly on meeting time, person/sender, title or description, and scheduler context before proposing acceptance.

## References

- Read `references/email-style.md` only when drafting or revising a reply.
- Read `references/email-style-setup.md` only when `references/email-style.md` is missing or the user asks to refresh their email style examples.
