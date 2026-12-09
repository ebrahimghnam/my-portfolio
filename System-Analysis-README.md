# System Analysis – Multimodal AI Telegram Bot

## Project Overview
System Analysis is an AI-powered Telegram bot designed to process different types of user input, including text messages, images, and voice recordings.

The workflow uses AI models to process incoming messages and generate responses through Telegram.

## Key Features
- **Text Processing:** Processes text messages using AI language models.
- **Image Analysis:** Uses Google Gemini to analyze submitted images.
- **Voice Processing:** Uses speech transcription to convert voice recordings into text.
- **Automated Responses:** Delivers responses directly through Telegram.

## Technologies & Tools
- n8n
- Telegram Bot API
- Google Gemini
- OpenRouter
- AI / LLM Chains
- Workflow Automation

## Workflow Architecture
1. Telegram Trigger receives incoming messages.
2. Switch node identifies the input type.
3. Each input type follows a dedicated processing path.
4. AI models process the incoming content.
5. Edit Fields nodes prepare the response.
6. Telegram sends the final response to the user.

## Project Status
**Prototype – Under Development**

The workflow structure is available for demonstration. Some processing paths require further testing and refinement.

## Important Note
Credentials and personal account references have been removed from the public workflow export. Users importing the workflow must configure their own API credentials.

---

**Developed by:** Ebrahim Ghnam  
**Field:** AI Automation Development
