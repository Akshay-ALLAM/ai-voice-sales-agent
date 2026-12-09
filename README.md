# AI Voice Sales Agent

Universal AI voice follow-up automation for customer feedback, sales outreach, and qualification calls.

This workflow reads new feedback records, checks rating and consent, starts an outbound Retell call for eligible contacts, and updates the CRM record with the call status. Google Sheets is used only as the demo data source; the same pattern can be connected to HubSpot, Salesforce, Zoho, Pipedrive, Airtable, or another CRM.

## Demo

![Workflow demo](demo/ai-voice-sales-agent-demo.gif)

## Workflow

1. Read new CRM or spreadsheet feedback rows.
2. Ignore records already processed.
3. Check rating and consent before calling.
4. Start a voice call for eligible contacts.
5. Mark the record as `call started`, `call failed`, or `not called`.

## Public-safe export

The workflow export in `workflow/workflow.json` contains placeholders for all credentials, identifiers, phone numbers, and private endpoints. Add credentials through n8n after importing.

## Setup

See [docs/SETUP.md](docs/SETUP.md).

## Security

See [docs/SECURITY.md](docs/SECURITY.md). Never commit API keys, phone numbers, customer data, CRM IDs, or exported credentials.

## License

MIT. Built by Akshay ALLAM.
