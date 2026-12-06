<img width="1797" height="702" alt="Снимок экрана 2026-12-06 181639" src="https://github.com/user-attachments/assets/e8e49c65-d022-41d3-bf82-2371f86b8f3e" />
# Telegram AI Assistant

An AI-powered Telegram chatbot built with **n8n** and **OpenAI GPT-4o-mini**.

## About the Project

This project is a Telegram chatbot that automatically receives user messages, processes them using an AI Agent, and sends AI-generated responses directly back to Telegram.

The assistant also uses conversational memory to maintain context across messages.

## Features

- Automatic Telegram message handling
- AI-powered responses using OpenAI GPT-4o-mini
- Conversation memory (15 messages)
- Automated message processing and replies
- Cloud-based workflow execution

## Technologies Used

- **n8n Cloud** — workflow automation
- **Telegram Bot API** — messaging integration
- **OpenAI GPT-4o-mini** — language model
- **AI Agent** — response generation
- **Simple Memory** — conversational context

## Workflow Architecture

1. Telegram Trigger receives a message.
2. The AI Agent processes the incoming message.
3. OpenAI GPT-4o-mini generates a response.
4. Simple Memory provides conversational context.
5. Telegram Send Message delivers the response to the user.

## Setup

1. Import the workflow JSON file into your n8n instance.
2. Create and configure your Telegram Bot credentials.
3. Configure your OpenAI API credentials.
4. Connect the credentials to the corresponding nodes.
5. Publish the workflow.
6. Start chatting with your Telegram bot.

## Security

API keys, bot tokens, and other credentials are not included in this repository.

Never publish private credentials or access tokens.

## Project Status

**Completed — running automatically on n8n Cloud.**

## Author

Created as a personal learning project while exploring JavaScript, AI agents, and workflow automation.
