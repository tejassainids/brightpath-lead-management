# BrightPath AI-Powered Lead Management & Qualification System

## Project Overview

BrightPath AI-Powered Lead Management & Qualification System is a prototype automation workflow that captures leads via Google Forms, enriches them using Google's Gemini AI model, and routes qualified "Hot" leads via Gmail notification. The system demonstrates an end-to-end AI-powered lead qualification pipeline using n8n as the automation orchestrator.

This is a working prototype designed to showcase lead qualification automation capabilities. No API keys, credentials, or personal data are included in this repository.

## Business Problem

Modern sales teams struggle with manually qualifying leads from form submissions. Without automated qualification, leads languish in unprioritized queues, resulting in missed opportunities and delayed follow-ups. The process of extracting lead data, running AI analysis, and notifying sales representatives is time-consuming and prone to human error when handled manually.

## Proposed Solution

An automated workflow that captures new lead submissions, enriches each lead using Gemini AI for quality assessment, updates the lead record with AI-generated insights, and automatically notifies the sales team when a lead meets the "Hot" qualification threshold. The system operates on a trigger-condition-action pattern with minimal manual intervention.

## Features

- **Automated Lead Capture**: Google Forms integration captures lead submissions in real-time
- **AI-Powered Qualification**: Google Gemini model analyzes and scores each lead based on defined criteria
- **Data Enrichment**: Original lead data merged with AI analysis results for comprehensive lead profiles
- **Smart Routing**: Automatic "Hot" lead detection with Gmail notification to sales team
- **No-Code Orchestration**: n8n workflow for visual workflow design and deployment
- **Transparent Processing**: All transformations logged in Google Sheets for audit and debugging

## Technology Stack

- **n8n Cloud**: Workflow automation engine and orchestrator
- **Google Gemini**: Large language model for AI lead qualification and analysis
- **Google Forms**: Lead capture frontend
- **Google Sheets**: Data storage, trigger point, and audit trail
- **Gmail**: Email notification for qualified leads

## Workflow Explanation

The automation workflow follows a linear progression:

1. **Google Forms** - Lead submitter provides company name, contact information, industry, company size, and specific requirements
2. **Google Sheets Trigger** - New form submission triggers the n8n workflow
3. **Gemini Message a Model** - Gemini AI analyzes the lead data and generates a qualification score and rationale
4. **Code (JavaScript)** - Parses and merges original lead data with AI analysis output, ensuring data integrity
5. **Google Sheets Update Row** - Updated lead record (with AI insights) written back to Sheets
6. **IF (lead_category = Hot)** - Decision node routes based on qualification category
7. **Gmail notification (True branch)** - Email sent to sales team when lead_category equals "Hot"
8. **False branch** - No action; lead remains in queue for manual follow-up

## Installation and Setup

1. **Prerequisites**:
   - n8n Cloud account (free tier acceptable)
   - Google Workspace account with Google Forms, Sheets, and Gmail access
   - Google Gemini API key (obtain from Google AI Studio)

2. **Workflow Setup**:
   - Import this repository's structure to your n8n instance
   - Configure Google Forms connection with lead capture form
   - Set up Google Sheets with columns: Full Name, Email, Company, Industry, Company Size, Lead Requirements, lead_category, AI Analysis, Created At
   - Configure Gemini node with your API key
   - Set up Gmail credentials in n8n for notification emails

3. **Google Sheets Configuration**:
   - Create a new Google Sheet
   - Set up headers matching the column names above
   - Share the sheet with n8n service account if required

4. **Form Configuration**:
   - Create a Google Form collecting: name, email, company, industry, company size, lead requirements
   - Link form to the Google Sheet

5. **Test the Workflow**:
   - Submit the Google Form with test data
   - Verify lead appears in Sheets with AI analysis
   - Check for Gmail notification if lead_category = "Hot"

## Example Input

**Google Forms Submission:**

| Field | Value |
|-------|-------|
| Full Name | Sarah Johnson |
| Email | sarah.johnson@techstartup.com |
| Company | TechStartup Inc. |
| Industry | Software |
| Company Size | 15-50 employees |
| Lead Requirements | Looking for AI-powered lead qualification automation |

**Raw Google Sheets Row (before processing):**
```
Sarah Johnson | sarah.johnson@techstartup.com | TechStartup Inc. | Software | 15-50 employees | Looking for AI-powered lead qualification automation
```

## Example Output

**Updated Google Sheets Row (after AI processing):**
```
Sarah Johnson | sarah.johnson@techstartup.com | TechStartup Inc. | Software | 15-50 employees | Looking for AI-powered lead qualification automation | 85 | TechStartup Inc. shows strong potential for AI-powered lead qualification with automated scoring and routing capabilities. Target decision-maker identified. Engineering team pain points align with automation solution. | 2024-01-15 10:30:00
```

**AI Analysis JSON (from Gemini):**
```json
{
  "lead_id": "L001",
  "qualification_score": 85,
  "lead_category": "Hot",
  "analysis": "TechStartup Inc. shows strong potential for AI-powered lead qualification with automated scoring and routing capabilities. Target decision-maker identified. Engineering team pain points align with automation solution.",
  "key_factors": [
    "Clear need for automation",
    "Appropriate company size for solution",
    "Specific pain points identified",
    "Budget awareness implied"
  ],
  "recommended_action": "Immediate sales outreach recommended"
}
```

**Gmail Notification (sent when lead_category = Hot):**
```
Subject: [Hot Lead] TechStartup Inc. - Qualification Score: 85

Hello Sales Team,

A new hot lead has been identified:

- Name: Sarah Johnson
- Company: TechStartup Inc.
- Email: sarah.johnson@techstartup.com
- Qualification Score: 85/100
- Category: Hot

Analysis: TechStartup Inc. shows strong potential for AI-powered lead qualification with automated scoring and routing capabilities. Target decision-maker identified. Engineering team pain points align with automation solution.

Recommended Action: Immediate sales outreach recommended.

Please review the lead in the Google Sheet and initiate contact.

Best regards,
BrightPath AI Lead Qualification System
```

## Limitations

- Workflow depends on consistent Google Forms data structure
- AI qualification quality depends on Gemini model's training and prompt design
- False branch has no automated action; manual follow-up required for non-hot leads
- Rate limits apply on Google Sheets trigger and Gemini API calls
- No cold lead automation; only "Hot" category triggers notifications
- Requires stable internet connectivity for n8n cloud and Google API access

## Future Improvements

- Add cold lead nurturing workflow with automated email drip campaigns
- Implement lead scoring history and trend analysis in Google Sheets
- Add Slack notification alternative to Gmail
- Integrate calendar scheduling for meeting booking with hot leads
- Create dashboard for lead qualification metrics and team performance
- Add multi-language support for global lead capture
- Implement webhook notifications for external CRM integration
- Enhance Gemini prompts with industry-specific qualification criteria