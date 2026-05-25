# Privacy

AdPages Lead Attribution Kit for Zoho CRM is a local-only planning kit.

## Data Processed

The sample mapper reads local JSON files that you provide:

- Field mapping configuration.
- Sample form, campaign, contact, and page context.
- Sample lead-quality context.

The included examples use fictional data.

## Network Behavior

This kit does not make network calls. It does not call Zoho CRM, send lead or deal records, fetch landing pages, load remote scripts, run analytics, or contact any AdPages service.

## Credentials

This kit does not require Zoho OAuth credentials, client secrets, refresh tokens, browser cookies, webhook secrets, API tokens, or CRM user credentials.

## Storage

The kit returns local JavaScript objects and reads only local example/config files during checks. It does not create a database, background process, hosted backend, cloud storage bucket, or external log.

## Manual Zoho CRM Use

Any Zoho CRM fields, layouts, assignment rules, workflows, leads, deals, contacts, or accounts must be created manually by the user in Zoho CRM. This kit only generates planning and QA reference data.

## Future Changes

If future versions add hosted services, Zoho CRM API calls, automatic lead creation, browser capture, analytics lookups, or credential handling, those features need a separate privacy review and updated documentation before release.
