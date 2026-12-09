# Telegram AI Appointment Assistant

## Project Overview
An AI-powered Telegram assistant designed to handle appointment booking through text and voice interactions.

## Key Features
- Text-based conversations using AI Agents.
- Voice message transcription.
- AI-generated voice responses.
- Google Calendar integration for appointment scheduling.
- Google Sheets integration for appointment data management.
- Automated Telegram replies.

## Technologies
- n8n
- Telegram Bot API
- OpenRouter
- Google Gemini
- Google Calendar
- Google Sheets
- HTTP Request API
- JavaScript

## Workflow Architecture
1. Telegram receives a text or voice message.
2. A Switch node routes the message based on its type.
3. Text messages are processed by an AI Agent.
4. Voice messages are downloaded and transcribed.
5. AI Agents process the message and can use Calendar and Sheets tools.
6. Text or generated voice responses are sent back through Telegram.

## Project Status
**Prototype – Under Development**

The workflow demonstrates an AI-powered appointment assistant with text and voice processing, calendar integration, and spreadsheet connectivity.

## Setup Notes
- Import the workflow JSON into n8n.
- Configure your own Telegram, OpenRouter, Google Gemini, Google Calendar, and Google Sheets credentials.
- Add your own business information to the AI Agent system prompts.
- Configure the text-to-speech API securely using your own Google API key.

## Security
The public workflow export excludes credentials, API keys, webhook IDs, personal account identifiers, and private business information.

---

**Developed by:** Ebrahim Ghnam  
**Field:** AI Automation Development
