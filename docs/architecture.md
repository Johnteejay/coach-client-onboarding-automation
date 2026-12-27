# Architecture

## Systems

| System | Role |
| --- | --- |
| Intake form | Captures client details and goals, starts the workflow |
| CRM | Pipeline record, contact data, tasks, stage tracking |
| Email automation | Welcome sequence and step reminders |
| Booking tool | First-session scheduling, calendar sync, reminders |
| E-signature tool | Agreement sending and completion status |

## Data flow

1. Intake form submission creates or updates the CRM contact and opens an
   onboarding pipeline record at stage **Intake Received**.
2. CRM workflow sends the welcome sequence and the booking link, and
   triggers the agreement for signature.
3. Booking confirmation and signature completion each report back to the
   CRM (native integration or webhook) and advance the pipeline stage.
4. Overdue steps create a reminder to the client, then a personal task
   for the coach if still incomplete.
5. When every checklist item is complete, the record moves to
   **Onboarding Complete** and the client joins the active-client pipeline.

## Design principles

- The CRM is the single source of truth for onboarding status.
- Steps are trigger-based: completion of one step starts the next.
- Automation handles logistics; personal touchpoints stay with the coach.
