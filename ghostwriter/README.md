# AI LinkedIn Content Generator

![architecture](architecture.jpg)

Turn random topics into executive-level LinkedIn posts with the power of AI research and ghostwriting. This workflow reads content ideas from a Google Sheet, researches them using Tavily's search API, and transforms the findings into polished, engagement-ready LinkedIn posts.

## How it works

The workflow starts with a manual trigger, giving you control over when to generate content. It queries your Google Sheet for topics marked "to do", then uses Tavily's search API to find three recent articles on that topic. These articles get passed to an AI agent powered by Google Gemini, which has been prompted to act as an expert social media strategist. The agent creates a post designed to position you as an industry thought leader, complete with a punchy hook, valuable insights, and an engaging question to spark conversation. Finally, the workflow updates your sheet with the generated content and marks it as "Created".

## What you need

- n8n (self-hosted or cloud)
- Google Sheets account with OAuth2 credentials
- Tavily API key (for web search)
- Google Gemini API credentials

## Setup

1. Create a Google Sheet with three columns: topic, status, content
2. Fill in some topics and set their status to "to do"
3. Import this workflow into your n8n instance
4. Replace the placeholder credentials:
   - YOUR_GOOGLE_SHEETS_ID (appears twice - in both Google Sheets nodes)
   - YOUR_GOOGLE_SHEETS_CREDENTIAL_ID
   - YOUR_TAVILY_API_KEY
   - YOUR_GOOGLE_GEMINI_CREDENTIAL_ID
5. Test it by clicking the manual trigger

## Customization tips

The AI ghostwriter is highly opinionated and comes with detailed instructions about tone, structure, and formatting. You can modify the system message in the AI Agent node to match your personal brand voice or adjust the post structure. You might want to change the search dates in the HTTP Request node to focus on more recent articles, or adjust the number of articles fetched for richer content.

The workflow currently looks for rows with status "to do" and updates them to "Created". You could extend this by adding a scheduling trigger to automatically generate posts daily, or add a LinkedIn posting node to publish directly instead of just drafting.

## Tech stack

- Tavily API for intelligent web search
- Google Gemini for AI content generation
- Google Sheets for content management
- n8n for workflow orchestration

## Sheet structure

Your Google Sheet should have these columns:

- topic: The subject you want to write about
- status: "to do" for pending topics, "Created" after generation
- content: Where the AI-generated post gets saved