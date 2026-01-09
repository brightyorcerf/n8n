# AI-Powered Customer Support Automation

![architecture](architecture.jpg)
An n8n workflow that automatically handles customer support emails using AI classification and intelligent responses powered by Google Gemini and vector search.

## What it does

When a new email arrives, this workflow springs into action. It first classifies whether the email is a genuine customer support request or just spam and noise. For real support emails, an AI agent kicks in, searches through your FAQ and policy documents stored in Pinecone, and crafts a friendly, helpful response. The email gets starred for your records, and the customer receives an answer without you lifting a finger.

## What you need

To run this workflow, you'll need accounts and API credentials for:

- n8n (self-hosted or cloud)
- Gmail (OAuth2 credentials)
- Google Gemini API
- Pinecone vector database

## Setup

1. Import the workflow JSON into your n8n instance
2. Configure your credentials by replacing the placeholder IDs:
   - YOUR_GMAIL_CREDENTIAL_ID
   - YOUR_GOOGLE_GEMINI_CREDENTIAL_ID
   - YOUR_PINECONE_CREDENTIAL_ID
3. Set up your Pinecone index and populate it with your FAQ and policy documents
4. Update the AI agent's system message to match your brand voice
5. Activate the workflow

## Customization

The AI agent is currently set to sign off as "tuff baby from scrunchy berry" - you'll probably want to change that in the AI Agent node's system message. You can also adjust the polling frequency, modify the classification categories, or change which label gets applied to processed emails.

## Tech stack

- n8n workflow automation
- Google Gemini for AI classification and response generation
- Pinecone for vector similarity search
- Gmail API for email handling

## Notes

This workflow uses pinned test data for development. Remove the pinData section before deploying to production. The workflow is set to inactive by default, so remember to activate it when you're ready to go live.