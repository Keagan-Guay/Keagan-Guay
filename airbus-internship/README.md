# Airbus internship: warranty process automation

**Flight Hour Services, Tailored Support Package (FHS TSP) intern, Airbus, Singapore · Aug to Dec 2026**

A summary of what I worked on during my internship. The code and data belong to the work and are not published. This is my own account, not an official Airbus publication.

## Highlights

| | |
|---|---|
| Claim steps automated or assisted (A320) | 5 of 6 |
| Estimated time per batch of claims | about 3.7 h down to about 1 h (about 70%, roughly 32 h a year) |
| Warranty claims processed | about SGD 45,000, on behalf of Singapore Airlines and Scoot |
| Scanned-document task, in testing | 30 to 40 min down to 3 to 5 min |

## A320 warranty claim process (Scoot)

**Problem.** Preparing warranty claims took several separate manual steps.

**What I did.** I mapped the claim process end to end, then rebuilt it as one web app.

```mermaid
flowchart LR
    A[Modification tracker<br>updates itself] --> B[Completed maintenance jobs<br>checked against 4 eligibility rules]
    B --> C[Staff confirm each aircraft<br>against its approval document,<br>side by side]
    C --> D[Claim forms generated<br>with the yearly labour rate]
    D --> E[New claims logged without<br>altering existing records]
```

Staff still make the confirmation: the app does the matching and paperwork, and a person checks each aircraft before a claim goes ahead.

**Tools:** Google Apps Script (JavaScript), HTML/CSS, Google Sheets, Google Drive

## A380 warranty web app (SIA)

I maintained an existing app and added:

- the update of the master list of aircraft modification notices
- an automated alert for warranties about to expire
- claim form generators for two structural defect types

**Tools:** Google Apps Script, Google Sheets

## Text recognition proof of concept

Read data from scanned technical documents straight into claim forms, with a side-by-side view so the user can fix any misread field. In testing it cut a 30 to 40 minute task to 3 to 5 minutes. It was a proof of concept.

**Tools:** OCR, Google Apps Script

## Reporting

- **On-time performance (AOTP):** supported monthly tracking of a key contractual metric, recording flight delays and deciding which count against the contract.
- **Warranty claims dashboard:** maintained the dashboard used at the monthly Warranty Committee, combining several sheets to show figures such as the amount claimed each month by claim type.

**Tools:** Looker Studio, Google Sheets, Gemini Gems

## Tools for a colleague's team

- a searchable database where an AI assistant finds relevant records from an indexed copy of the data
- a master-sheet updater
- a spreadsheet splitter

**Tools:** Gemini Gems, JSON, Google Apps Script

## Documentation

I wrote a user guide and handover document so non-technical staff can run and maintain the tools.

## Skills used

Process mapping · Bottleneck analysis · Workflow automation · Google Apps Script · Google Workspace · Looker Studio · OCR · Working with stakeholders to turn their rules into tools

---

[Back to my profile](../README.md)
