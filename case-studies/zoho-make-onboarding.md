# Zoho CRM and Make Onboarding Demo

## Summary
A Closed Won-to-invoice demonstration showing how a sale can move from Zoho CRM into Make for the onboarding handoff, with a sample two-line invoice and PDF illustrating the intended billing output.

## Problem solved
A sale is not really finished if the invoice, welcome steps, and kickoff prep still depend on someone remembering to do them. A workflow should make the handoff visible and repeatable.

## What I built or led
I mapped the automation path from closed-won to the next internal actions, defined the guardrails for missing information and duplicates, and structured the workflow so it can be reviewed before publication or live use.

## Workflow example
This demonstration uses a closed-won trigger and a simple handoff pattern:

1. A deal moves to closed-won.
2. Zoho checks that the contact, company, and owner are present.
3. Make creates the internal onboarding tasks.
4. The workflow creates or drafts the invoice step.
5. A sample two-line invoice and PDF show the intended billing output.
6. A kickoff brief is drafted for human review.
7. Duplicate runs are blocked.
8. Failures are surfaced so the handoff can be checked.

## What was tested
Only the confirmed demo steps are listed here:
- Closed-won trigger detection
- Required-field checks
- Task creation
- Duplicate-run prevention

## Evidence I can share
- The draft workflow notes and the preview file.
- The structure of the Zoho/Make demo, including the sample invoice and PDF output.
- Verification notes showing which steps still need confirmation before publication.

## Internal links
- [CRM Setup for Service Businesses](crm-setup.md)
- [What Should I Automate? Presentation](../projects/what-should-i-automate-presentation.md)

## CTA
Discuss one recurring handoff worth automating.

## Verification note
This page is a demonstration draft. Confirm the exact Zoho/Make demo behavior before using it for publication.
