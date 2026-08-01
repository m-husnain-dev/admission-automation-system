# Admission Automation System (Private)

A complete 3-workflow n8n automation that handles the full admission 
funnel — inquiries, application collection, document checklists, and 
status notifications — end to end.

**Status: Private / Not for public distribution.** Built as a 
proprietary automation product for client engagements.

## Overview

Three connected workflows:

1. **Inquiry & Application Agent** — AI-powered chat agent (webhook-based) 
   that answers student questions using FAQ data, remembers conversation 
   context per session, and conversationally collects application details 
   once a student decides to apply.

2. **Document Checklist Sender** — Runs every 30 minutes, finds newly 
   submitted applications, and emails each applicant the required 
   documents for their specific program.

3. **Status Update Notifier** — Runs hourly, detects status changes 
   (Accepted/Rejected) on applications, and automatically emails the 
   applicant — no manual follow-up needed.

## Tech Stack

- **n8n** (self-hosted locally)
- **Groq (Llama 3.3 70B)** — via HTTP Request node, for conversational AI
- **Google Sheets** — data store (FAQ, Applications, Documents, Conversations)
- **Gmail** — outbound notifications

## Google Sheet Structure

- `FAQ`: question, answer
- `Applications`: application_id, student_name, cnic, program, 
  contact_email, education, status, documents_sent, notified
- `Documents`: program, required_documents
- `Conversations`: session_id, history_json

## Setup

1. Import all 3 JSON files into n8n
2. Connect Google Sheets credential to every Sheets node
3. Replace `PUT_YOUR_SHEET_ID_HERE` with the actual Sheet ID in every node
4. Add Groq API key in the "Call Groq" HTTP Request node's header
5. Connect Gmail credential to both Gmail nodes
6. Activate all 3 workflows

## Result (from test run)

- AI agent correctly handled inquiries and saved completed applications
- Document checklist emails sent automatically per program
- Status change emails sent automatically on update
## Execution Screenshots

   ![Inquiry Agent](1-inquiry-agent-execution.png)
   ![Status Notifier](2-status-notifier-execution.png)
   ![Document Checklist](3-document-checklist-execution.png)
   
## Notes

- Memory is session-based via the Conversations sheet — production use 
  should consider a proper database (Postgres/Redis) instead of Sheets 
  for scale.
- Client-facing case study lives on the portfolio site and LinkedIn — 
  this repo is implementation only, kept private.
