# n8n Projects

This repo contains 3 n8n projects:

- [AI LinkedIn Content Generator](#ai-linkedin-content-generator) (`ghostwriter/`)
- [AI-Powered Customer Support Automation](#ai-powered-customer-support-automation) (`support-automator/`)
- [RAG FAQ System](#rag-faq-system---n8n-workflow) (`rag-pipeline-chatbot/`)

Each project folder has its own README, architecture diagram and workflow JSON.

---

## AI LinkedIn Content Generator

![architecture](ghostwriter/architecture.jpg)

Turn random topics into executive-level LinkedIn posts with the power of AI research and ghostwriting. This workflow reads content ideas from a Google Sheet, researches them using Tavily's search API, and transforms the findings into polished, engagement-ready LinkedIn posts.

### How it works

The workflow starts with a manual trigger, giving you control over when to generate content. It queries your Google Sheet for topics marked "to do", then uses Tavily's search API to find three recent articles on that topic. These articles get passed to an AI agent powered by Google Gemini, which has been prompted to act as an expert social media strategist. The agent creates a post designed to position you as an industry thought leader, complete with a punchy hook, valuable insights, and an engaging question to spark conversation. Finally, the workflow updates your sheet with the generated content and marks it as "Created".

### What you need

- n8n (self-hosted or cloud)
- Google Sheets account with OAuth2 credentials
- Tavily API key (for web search)
- Google Gemini API credentials

### Setup

1. Create a Google Sheet with three columns: topic, status, content
2. Fill in some topics and set their status to "to do"
3. Import this workflow into your n8n instance
4. Replace the placeholder credentials:
   - YOUR_GOOGLE_SHEETS_ID (appears twice - in both Google Sheets nodes)
   - YOUR_GOOGLE_SHEETS_CREDENTIAL_ID
   - YOUR_TAVILY_API_KEY
   - YOUR_GOOGLE_GEMINI_CREDENTIAL_ID
5. Test it by clicking the manual trigger

### Customization tips

The AI ghostwriter is highly opinionated and comes with detailed instructions about tone, structure, and formatting. You can modify the system message in the AI Agent node to match your personal brand voice or adjust the post structure. You might want to change the search dates in the HTTP Request node to focus on more recent articles, or adjust the number of articles fetched for richer content.

The workflow currently looks for rows with status "to do" and updates them to "Created". You could extend this by adding a scheduling trigger to automatically generate posts daily, or add a LinkedIn posting node to publish directly instead of just drafting.

### Tech stack

- Tavily API for intelligent web search
- Google Gemini for AI content generation
- Google Sheets for content management
- n8n for workflow orchestration

### Sheet structure

Your Google Sheet should have these columns:

- topic: The subject you want to write about
- status: "to do" for pending topics, "Created" after generation
- content: Where the AI-generated post gets saved

---

## AI-Powered Customer Support Automation

![architecture](support-automator/architecture.jpg)
An n8n workflow that automatically handles customer support emails using AI classification and intelligent responses powered by Google Gemini and vector search.

### What it does

When a new email arrives, this workflow springs into action. It first classifies whether the email is a genuine customer support request or just spam and noise. For real support emails, an AI agent kicks in, searches through your FAQ and policy documents stored in Pinecone, and crafts a friendly, helpful response. The email gets starred for your records, and the customer receives an answer without you lifting a finger.

### What you need

To run this workflow, you'll need accounts and API credentials for:

- n8n (self-hosted or cloud)
- Gmail (OAuth2 credentials)
- Google Gemini API
- Pinecone vector database

### Setup

1. Import the workflow JSON into your n8n instance
2. Configure your credentials by replacing the placeholder IDs:
   - YOUR_GMAIL_CREDENTIAL_ID
   - YOUR_GOOGLE_GEMINI_CREDENTIAL_ID
   - YOUR_PINECONE_CREDENTIAL_ID
3. Set up your Pinecone index and populate it with your FAQ and policy documents
4. Update the AI agent's system message to match your brand voice
5. Activate the workflow

### Customization

The AI agent is currently set to sign off as "tuff baby from scrunchy berry" - you'll probably want to change that in the AI Agent node's system message. You can also adjust the polling frequency, modify the classification categories, or change which label gets applied to processed emails.

### Tech stack

- n8n workflow automation
- Google Gemini for AI classification and response generation
- Pinecone for vector similarity search
- Gmail API for email handling

### Notes

This workflow uses pinned test data for development. Remove the pinData section before deploying to production. The workflow is set to inactive by default, so remember to activate it when you're ready to go live.

---

## RAG FAQ System - n8n Workflow

![architecture.jpg](rag-pipeline-chatbot/architecture.jpg)

A Retrieval-Augmented Generation (RAG) system built with n8n that automatically processes documents from Google Drive and provides an AI-powered chat interface for answering questions.

Our workflow consists of two main flows:

1. Document Ingestion: Monitors Google Drive folder for new files, processes them, and stores embeddings in Pinecone
2. Chat Interface: Provides an AI agent that can answer questions using the stored documents

### Required Credentials

Before importing this workflow, set up the following credentials in your n8n instance:

1. Google Drive OAuth2
   - Node: Google Drive Trigger, Download file
   - Type: OAuth2
   - Setup: Follow n8n's Google Drive credential setup guide

2. Pinecone API
   - Node: Pinecone Vector Store nodes
   - Type: API Key
   - Required: Pinecone API key and environment

3. Google Gemini (PaLM) API
   - Node: Google Gemini Chat Model, Embeddings nodes
   - Type: API Key
   - Required: Google AI API key

### Setup Instructions

1. Import the Workflow
   1. Copy the contents of `n8n-workflow-sanitized.json`
   2. In n8n, go to Workflows → Import from File or Import from URL
   3. Paste the JSON content

2. Configure Credentials

   Replace the placeholder credential IDs with your actual credentials:
   - `YOUR_GOOGLE_DRIVE_CREDENTIAL_ID` → Your Google Drive OAuth2 credential
   - `YOUR_PINECONE_CREDENTIAL_ID` → Your Pinecone API credential
   - `YOUR_GOOGLE_GEMINI_CREDENTIAL_ID` → Your Google Gemini API credential

3. Configure Google Drive Folder
   1. Create a folder in Google Drive for document uploads
   2. Get the folder ID from the URL: `https://drive.google.com/drive/folders/FOLDER_ID_HERE`
   3. Replace `YOUR_GOOGLE_DRIVE_FOLDER_ID` in the "Google Drive Trigger" node

4. Configure Pinecone Index
   1. Create a Pinecone index (recommended: 768 dimensions for Gemini embeddings)
   2. Update the `pineconeIndex` value if not using "demo"
   3. Update the `pineconeNamespace` if not using "faq"

5. Activate the Workflow
   1. Test the workflow manually first
   2. Set `"active": true` to enable automatic monitoring
   3. The webhook will be generated automatically for the chat interface

### Usage

Adding Documents

1. Upload PDF, TXT, or other supported documents to your configured Google Drive folder
2. The workflow will automatically:
   - Download the file
   - Process and chunk the content
   - Generate embeddings
   - Store in Pinecone vector database

Using the Chat Interface

1. Find your chat webhook URL in the "When chat message received" node
2. Access the chat interface at: `https://your-n8n-instance.com/webhook/YOUR_WEBHOOK_ID/chat`
3. Ask questions about your documents

### Customization Ideas

- Add error handling nodes
- Implement notification on successful document processing
- Add support for multiple namespaces/categories
- Integrate with Slack/Discord for chat interface
- Add authentication to chat webhook
- Implement rate limiting