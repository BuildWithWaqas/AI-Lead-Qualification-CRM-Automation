# AI-Lead-Qualification-CRM-Automation

An AI-powered Lead Qualification and CRM Automation system built with **n8n, OpenAI, Supabase, HubSpot, Gmail, and Slack**.

Automates the complete lead management lifecycle, from lead capture and AI qualification to CRM synchronization, sales follow-ups, and performance monitoring.

## Key Features

- **Automated Lead Capture:** Collects and validates incoming B2B leads.
- **AI Lead Qualification:** Evaluates ICP fit, buying intent, business requirements, and lead scores (0–100).
- **AI Quality Evaluation:** Reviews qualification results for accuracy and consistency.
- **CRM Automation:** Creates and updates HubSpot contacts, companies, and deals.
- **Lead Routing:** Automatically categorizes leads and applies assignment rules.
- **Email Automation:** Generates personalized Gmail drafts for human approval.
- **Slack Notifications:** Alerts sales teams about qualified leads and operational updates.
- **Reply Intelligence:** Analyzes customer replies and recommends next actions.
- **Discovery Intelligence:** Extracts business requirements and insights from meeting transcripts.
- **SLA Monitoring:** Tracks priority leads and delayed follow-ups.
- **Reporting:** Generates weekly sales performance summaries.
- **Error Recovery:** Supports controlled failure handling through a dead-letter queue.

## Workflow Architecture

![n8n AI Lead Qualification and CRM Automation Workflow](docs/assets/workflow-overview.png)

The system contains 99 n8n nodes organized into seven functional modules covering lead intake, qualification, CRM management, engagement, monitoring, reporting, and recovery.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| OpenAI | AI qualification and sales intelligence |
| Supabase | Database, operational state, and audit logs |
| HubSpot | CRM and deal management |
| Gmail | Email draft generation |
| Slack | Notifications and alerts |

## Architecture

```mermaid
flowchart TD
    A[Lead Capture] --> B[Data Validation]
    B --> C[AI Lead Qualification]
    C --> D[AI Quality Evaluation]
    D --> E[Lead Scoring and Routing]
    E --> F[HubSpot CRM]
    E --> G[Supabase Database]
    F --> H[Gmail Drafts]
    F --> I[Slack Notifications]
    G --> J[SLA Monitoring]
    G --> K[Sales Reporting]
    L[Customer Replies] --> M[AI Reply Intelligence]
    M --> F
```

## Installation

### Prerequisites

- n8n 1.117.0 or later
- Supabase account
- OpenAI API key
- HubSpot account
- Gmail account
- Slack workspace
- Node.js 20 or later

### Setup Instructions

1. Create a Supabase project.
2. Execute `supabase/schema.sql` in the Supabase SQL Editor.
3. Import `workflows/revops-ai-enterprise-control-plane.json` into n8n.
4. Configure Supabase, OpenAI, HubSpot, Gmail, and Slack credentials.
5. Update account-specific settings and workflow configurations.
6. Run the Supabase connectivity check.
7. Test all workflows with synthetic data before activation.

## Project Structure

```text
Lead-Qualification-System-And-CRM-Automation/
├── workflows/
│   └── revops-ai-enterprise-control-plane.json
├── supabase/
│   └── schema.sql
├── docs/
│   ├── assets/
│   │   └── workflow-overview.png
│   ├── ARCHITECTURE.md
│   ├── DEMO_GUIDE.md
│   ├── SETUP.md
│   └── TESTING.md
├── scripts/
│   └── validate-workflow.mjs
├── SECURITY.md
├── LICENSE
└── package.json
```

## Security & Reliability

- Secure credential management.
- Input validation and error handling.
- Duplicate prevention and idempotent execution.
- API rate-limit handling and retry mechanisms.
- Human approval for customer-facing emails.
- Audit logging and controlled failure recovery.
- Supabase Row-Level Security.

## License

Released under the MIT License.
