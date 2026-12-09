# Multi-Agent AI Assistant

An AI-powered multi-agent automation system built with n8n. It uses a central Manager Agent to coordinate specialized AI agents and handle tasks across email, calendar, and contacts.

## Project Overview

The system allows users to interact with one central AI assistant. The Manager Agent analyzes each request and delegates tasks to the appropriate specialized agent.

## Key Features

- **Manager Agent:** Understands user requests and coordinates tasks.
- **Email Agent:** Handles Gmail operations, including searching, reading, sending, replying to, and deleting emails.
- **Calendar Agent:** Manages Google Calendar events, availability, updates, and deletions.
- **Contact Agent:** Searches, creates, updates, and deletes Google Contacts.
- **Shared Memory:** Maintains conversational context across agents.
- **Planning Tool:** Helps the Manager Agent organize complex tasks and dependencies.
- **Arabic & English:** Designed to respond in the user's language.

## Workflow Architecture

User Input → Manager Agent → Task Analysis & Planning → Specialized Agent → External Service → Response

The Manager Agent coordinates three specialized agents:

1. Email Agent — Gmail
2. Calendar Agent — Google Calendar
3. Contact Agent — Google Contacts

## Technologies Used

- n8n
- AI Agents
- Google Gemini
- OpenRouter
- Gmail API
- Google Calendar API
- Google Contacts API
- AI Memory
- Tool Calling

## Security & Configuration

The public portfolio export is sanitized to exclude personal identifiers, credential IDs, webhook IDs, and private account information.

To use this workflow:

- Configure your own n8n credentials.
- Replace placeholder calendar identifiers.
- Review and configure the AI model connections.
- Test each agent before activating the workflow.

Never publish API keys, OAuth credentials, or personal account information.

## Project Status

**Prototype — Under Development**

The workflow architecture is implemented, but integrations and model configurations require further testing before production use.

---

Developed by **Ebrahim Ghnam** | AI Automation Development
