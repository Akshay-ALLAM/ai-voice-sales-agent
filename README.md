# AI Voice Sales Agent

An n8n automation that monitors new customer feedback, checks consent and qualification rules, starts an AI voice follow-up call through Retell, and writes the outcome back to a CRM or spreadsheet.

> Built with n8n - Retell AI - Google Sheets or CRM - consent-aware automation

## Project Assets

- [n8n workflow export](workflow/workflow.json) - sanitized public workflow template
- [Setup guide](docs/SETUP.md) - import and configuration instructions
- [Security notes](docs/SECURITY.md) - public-sharing and credential checklist
- [Demo video](demo/ai-voice-sales-agent-demo.mp4) - full workflow demonstration
- [Demo GIF](demo/ai-voice-sales-agent-demo.gif) - quick repository preview
- [Walkthrough video, English](demo/ai-voice-sales-agent-walkthrough-en.mp4) - narrated with an AI voice
- [Walkthrough video, French](demo/ai-voice-sales-agent-walkthrough-fr.mp4) - narrated with an AI voice (Voix IA)
- [Workflow screenshot](screenshots/n8n-workflow-overview.png) - visual canvas overview
- [Sample feedback data](sample-data/feedback-example.csv) - fabricated test input

> Workflow note: `workflow/workflow.json` is a scrubbed public export. Replace the `YOUR_...` placeholders with your own Retell, CRM, and n8n credentials after importing.

## What It Does

This workflow turns a feedback record into a controlled voice follow-up:

    Scheduled trigger
      -> Read new feedback rows
      -> Ignore records already processed
      -> Check rating and customer consent
      -> Start Retell AI voice call for eligible records
      -> Mark call started, call failed, or not called
      -> Continue processing the next record

## Problem

Teams often receive more feedback and inbound interest than a sales or customer-success team can follow up with consistently. Manual review is slow, consent checks are easy to miss, and unprocessed records can remain invisible in a spreadsheet or CRM.

## Solution

This automation creates a controlled voice follow-up layer:

1. Read new feedback or lead records from a CRM or spreadsheet.
2. Ignore records that already have a processing status.
3. Check the rating and explicit calling consent.
4. Start an AI voice call only for eligible contacts.
5. Update the source record with a clear outcome.

## Use Case

The pattern is universal for sales, customer success, feedback recovery, qualification, and follow-up operations.

| Business | Example use |
| --- | --- |
| SaaS and software | Follow up with satisfied users about upgrades or demos |
| Real estate | Qualify new enquiries and schedule a sales conversation |
| Healthcare and clinics | Contact opted-in patients for service follow-up |
| Education | Follow up with student or parent enquiries |
| Hospitality | Recover service feedback and invite repeat visits |
| E-commerce and retail | Contact high-value customers after delivery or support interactions |
| Financial services | Route consented leads to a qualified advisor |
| Agencies and consultants | Automate first-touch qualification for inbound prospects |

If a business has structured feedback, lead, or customer-success records and a compliant calling process, this workflow can be adapted to it.

## Workflow Export

Full public-safe n8n export:

- [workflow.json](workflow/workflow.json)

The export preserves the routing logic while replacing Retell keys, CRM credentials, phone numbers, spreadsheet IDs, tab IDs, and n8n identifiers with `YOUR_...` placeholders.

## Workflow Overview

![n8n workflow overview](screenshots/n8n-workflow-overview.png)

The workflow runs on a schedule, reads new rows, filters out completed records, checks rating and consent, then branches into an outbound call or a safe no-call status update.

```text
Schedule trigger
      |
Read CRM or spreadsheet feedback
      |
Filter new rows with no status
      |
Check rating threshold and consent
      |---------------------------|
Eligible                    Not eligible
      |                           |
Retell AI call          Mark not called
      |
Mark call started or failed
```

## Evidence

### Static Workflow Canvas

![n8n workflow canvas](screenshots/n8n-workflow-overview.png)

The screenshot shows the schedule trigger, source read, new-row filter, consent gate, Retell HTTP request, and status update branches.

## Business Rules

- A record must be new and have no existing status.
- The rating must meet the configured threshold.
- Explicit consent must equal `yes`.
- Eligible records are sent to the Retell call endpoint.
- Every branch writes a final status for traceability.
- Failed call requests are marked instead of silently disappearing.

## Data Contract

```text
customer_name, phone, email, rating, comment,
consent, company_name, product_description, offer, status
```

Google Sheets is only the current demo data source. The same contract can be mapped to HubSpot, Salesforce, Zoho, Pipedrive, Airtable, or another CRM.

## Output Statuses

| Status | Meaning |
| --- | --- |
| `call started` | Retell accepted the call request |
| `call failed` | The request returned no call ID or failed |
| `needs product improvement` | Rating was below the calling threshold |
| `no consent - not called` | Consent was not present or did not match |

## Workflow Logic

| Step | Node | Purpose |
| --- | --- | --- |
| 1 | Schedule Trigger | Runs the workflow at a defined interval |
| 2 | Read Feedback rows | Reads the source CRM or spreadsheet records |
| 3 | Only new rows | Prevents already processed records from running again |
| 4 | Rating and consent check | Applies the safety and qualification rule |
| 5 | Retell - Start Call | Sends the approved contact to the voice agent |
| 6 | Mark call started | Stores a successful call request status |
| 7 | Mark not called | Records why a contact was not called |

## Important Design Decision

The workflow does not call every record automatically. It requires both a rating threshold and explicit consent before making the outbound request. This keeps the automation useful for prioritization and follow-up while reducing the risk of unwanted calls. A human or compliance owner should still review the production policy, opt-out process, and regional calling requirements.

## Setup

### Requirements

- n8n Cloud or self-hosted n8n
- Retell AI account and calling configuration
- Google Sheets or a CRM with equivalent fields
- Permission to contact customers under applicable laws and company policy

### Import

1. Open n8n and create a new workflow.
2. Import `workflow/workflow.json`.
3. Add Retell and data-source credentials in n8n.
4. Replace every `YOUR_...` placeholder with environment-specific values.
5. Map the feedback fields to your Google Sheet or CRM.
6. Test with fabricated records before enabling the schedule.
7. Confirm consent, opt-out, recording, and regional calling requirements before production use.

See the detailed [setup guide](docs/SETUP.md).

## Security Notes

- The public workflow contains placeholders, not live API keys.
- Do not commit Retell keys, CRM tokens, phone numbers, customer emails, spreadsheet IDs, or exported credentials.
- Demo data is fabricated and should remain synthetic when sharing publicly.
- Review screenshots and videos before every public update.
- Run a secret scan before pushing changes.

See [docs/SECURITY.md](docs/SECURITY.md).

## What This Project Demonstrates

- Scheduled n8n workflow orchestration
- Consent-aware branching before outbound calling
- Retell AI API integration through an HTTP Request node
- CRM or spreadsheet status synchronization
- Retry handling and explicit failure states
- Reusable data contracts for different industries
- Public-safe workflow publishing with credential placeholders

## Roadmap

- Add native HubSpot, Salesforce, and Pipedrive adapters
- Add call outcome and transcript callbacks
- Add opt-out and do-not-call suppression lists
- Add timezone-aware scheduling and retry windows
- Add human handoff for high-value leads
- Add analytics for contact rate, conversion, and follow-up outcomes

## License

MIT - free to use, modify, and share.

## Author

Built by Akshay ALLAM.
