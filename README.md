# AI Morning Brief

An n8n automation that emails a short daily plan built from Google Calendar events and a Google Sheets task list, written by the Gemini API. Each open task has a "Mark done" link that updates the sheet.

## How it works

```mermaid
flowchart LR
  A[8am schedule] --> B[Calendar events] --> C[Sheet tasks] --> D[Build prompt] --> E[Gemini] --> F[Email]
  F -. click Mark done .-> G[Webhook] --> H[Update sheet] --> I[Confirmation page]
```

## Sample brief (test data)

> Good morning! Today is Friday, 11 December 2026.
> You have no calendar events today.
> 1. Update my resume (High)
> 2. Practise n8n (Medium)
>
> To tackle your top task, your first step is to open your current resume document.

## Setup

You need n8n running locally (`npx n8n`), a Google account and a free Gemini API key from Google AI Studio.

1. Create a Google Sheet. On the tab `Sheet1`, add the headers `Task`, `Priority`, `Status` and a few tasks with different names.
2. In Google Cloud Console, enable the Calendar, Sheets, Drive and Gmail APIs, and create an OAuth client (Web application) with the redirect URI `http://localhost:5678/rest/oauth2-credential/callback`.
3. In n8n, import `morning-brief.json` and `mark-task-done.json` as two separate workflows.
4. Connect your Google credentials. In "Get Events", pick your calendar. In "Get Tasks" and "Update Sheet", paste your sheet URL.
5. In "Generate Brief", create a Header Auth credential with the name `x-goog-api-key` and your Gemini key as the value.
6. In "Send Email", enter your email address.
7. Publish both workflows.

Daily use: add events to your calendar and tasks to the sheet.

## What I changed after testing

- **Prompt:** the first version printed filler such as "3. None". The new prompt forbids placeholder items and asks for a practical first step.
- **Completing tasks:** added the "Mark done" webhook so the sheet can be updated from the email.

## Limitations and privacy

- The computer must be on with n8n running at the scheduled time.
- "Mark done" links work only on the computer running n8n, and match tasks by name.
- The webhook has no authentication, so keep n8n local.
- Event titles and task names are sent to Gemini. On the free tier Google can use this data, so avoid confidential information.
- AI output can be wrong. Check the calendar and sheet for anything important.

Built from an n8n "AI Morning Brief" template, then extended with AI assistance.
