# Contaply

**A free CRM for small businesses and NGOs, in English and Arabic.**

[Website](https://contaply.com) · [Open the app](https://app.contaply.com) · [User guide](https://contaply.com/docs)

> This repository is a public overview of the product and its architecture. The source code is private.

## What it does

- **Contacts, notes and follow-ups.** A directory with filters, saved views, bulk tagging, CSV and Excel import/export, duplicate merge, and a timeline per contact.
- **Capture on a phone, even offline.** A phone-first form with a live duplicate check. Records queue on the device and sync when back online.
- **Consent built in.** Who agreed to WhatsApp, SMS or email, when and how. Campaigns only reach people who said yes, with at most one message per person.
- **Events and RSVPs.** A calendar with repeating and online events, plus signed RSVP links that need no login.
- **Campaigns.** A wizard with an audience funnel, per-contact previews in English and Arabic, and type-to-confirm sending.
- **Teams and organisations.** Each organisation has its own members, roles, branding and settings, with an audit log of every change.
- **Bilingual and installable.** Full right-to-left Arabic, light and dark themes, and an installable PWA.

## Architecture

```mermaid
flowchart LR
    U["Browser or installed PWA<br/>(React + Vite)"] --> CF["Cloudflare DNS"]
    CF --> WEB["CloudFront + S3<br/>static PWA"]
    CF --> GW["API Gateway HTTP API<br/>JWT authorizer"]
    GW --> API["Lambda<br/>Hono router"]
    API --> DB[("DynamoDB<br/>single-table, per-org partitions")]
    API --> Q["SQS"]
    Q --> W["Send worker Lambda"]
    W --> SES["Amazon SES (email)"]
    W --> TW["Organisation's own Twilio / Meta<br/>(SMS, WhatsApp)"]
    U -. sign-in .-> COG["Cognito<br/>Google, Microsoft, email codes"]
```

Key design decisions:

- **Serverless and pay-per-use.** One Lambda serves the API, which means fewer cold starts and far less infrastructure code than one function per route. Sending is moved off the request path into an SQS-driven worker.
- **Single-table DynamoDB.** Every organisation's data sits under its own partition prefix, and one person can belong to several organisations with a different role in each.
- **Organisations bring their own messaging accounts.** SMS and WhatsApp go through the organisation's own Twilio or Meta account, so they pay the provider directly. Their credentials are encrypted per organisation with KMS.
- **Passwordless sign-in.** Cognito with Google, Microsoft (through a small OIDC proxy) or one-time email codes.
- **Infrastructure as code.** AWS CDK in TypeScript, deployed by GitHub Actions through OIDC to one AWS account per stage, with no long-lived keys.

## Stack

TypeScript · React · Vite · Tailwind · Hono · AWS Lambda · API Gateway · DynamoDB · SQS · SES · Cognito · CloudFront · S3 · KMS · AWS CDK · GitHub Actions · Cloudflare

## Author

Built and run by [Nafsin Vattakandy](https://www.linkedin.com/in/nafsin).
