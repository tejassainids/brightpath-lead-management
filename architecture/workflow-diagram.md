# Workflow Architecture Diagram

```mermaid
flowchart TD
    %% Nodes - Shapes and Colors
    classDef google fill:#4285F4,color:#fff,stroke:#333,stroke-width=2px
    classDef ai fill:#FF5F00,color:#fff,stroke:#333,stroke-width=2px
    classDef sheets fill:#0F9D58,color:#fff,stroke:#333,stroke-width=2px
    classDef n8n fill:#E0E0E0,color:#000,stroke:#333,stroke-width=2px
    classDef gmail fill:#EA4335,color:#fff,stroke:#333,stroke-width=2px
    classDef decision fill:#9C27B0,color:#fff,stroke:#333,stroke-width=2px
    classDef code fill:#4CAF50,color:#fff,stroke:#333,stroke-width=2px

    %% Google Forms
    GF[Google Forms]:::google
    GS[Google Sheets]:::sheets

    %% n8n Workflow
    N8N_START[n8n: Workflow Trigger]:::n8n
    N8N_GEMINI[n8n: Gemini - AI Qualification]:::ai
    N8N_CODE[n8n: JavaScript - Data Parsing & Merging]:::code
    N8N_UPDATE[n8n: Google Sheets - Update Row]:::sheets
    N8N_IF[n8n: IF - lead_category = Hot]:::decision
    N8N_GMAIL[n8n: Gmail - Notification]:::gmail

    %% Connections
    GF -->|Form Submission| GS
    GS -->|New Row Trigger| N8N_START
    N8N_START --> N8N_GEMINI
    N8N_GEMINI --> N8N_CODE
    N8N_CODE --> N8N_UPDATE
    N8N_UPDATE --> N8N_IF
    N8N_IF -->|True| N8N_GMAIL
    N8N_IF -->|False| NF[No Action - Lead in Queue]
    N8N_GMAIL -->|Email Sent| NF

    %% Styling
    class GF,GS,NF google
    class N8N_START,N8N_GEMINI,N8N_CODE,N8N_UPDATE,N8N_IF,N8N_GMAIL,n8n n8n
    class N8N_GEMINI,ai
    class N8N_UPDATE,N8N_IF,sheets
    class N8N_GMAIL,gmail
    class N8N_IF,decision
    class N8N_CODE,code
```

## Workflow Node Descriptions

| Node | Component | Description |
|------|-----------|-------------|
| **Google Forms** | Frontend | Captures lead data: name, email, company, industry, company size, lead requirements |
| **Google Sheets** | Data Store | New form submission triggers workflow; updated records stored for audit |
| **n8n: Workflow Trigger** | Orchestrator | Entry point; listens for new rows in Google Sheets |
| **Gemini: AI Qualification** | LLM | Google Gemini model analyzes lead data and outputs qualification score, category, and analysis |
| **n8n: JavaScript - Data Parsing & Merging** | Code | Parses Gemini JSON output and merges with original lead data from Sheets; ensures type consistency and field mapping |
| **n8n: Google Sheets - Update Row** | Integration | Writes enriched lead record (original + AI analysis) back to Google Sheet; updates lead_category and AI analysis fields |
| **n8n: IF - lead_category = Hot** | Decision | Routes based on qualification: if lead_category equals "Hot", proceeds to notification; otherwise ends |
| **n8n: Gmail - Notification** | Email | Sends hot lead alert to sales team with lead details, qualification score, and AI analysis |
| **No Action (False Branch)** | — | Lead remains in queue for manual follow-up; no automated notification sent |

## Technical Diagram Notes

- The workflow is linear with a single decision point
- False branch intentionally has no action per the specified requirements
- All data transformations occur in the Code node to maintain data integrity between Google Sheets and Gemini AI output
- The Gemini model receives the original lead data context for accurate qualification scoring