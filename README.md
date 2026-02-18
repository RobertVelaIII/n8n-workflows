# n8n Sample Workflows

A curated collection of **n8n** workflow templates for automation, AI agents, RAG, email, databases, and more. Each workflow is a ready-to-import JSON file you can use in [n8n](https://n8n.io).

## What is n8n?

[n8n](https://n8n.io) is a workflow automation tool that lets you connect apps and services with a visual editor. These templates are pre-built workflows you can import and customize.

## How to Use

1. **Install n8n** (self-hosted or [n8n cloud](https://n8n.io/pricing/)).
2. **Import a workflow:**
   - In n8n: **Workflows** → **Import from File** (or drag & drop).
   - Select the `.json` file from this repo.
3. **Configure credentials** for the nodes (OpenAI, Google, SerpAPI, databases, etc.) as prompted.
4. **Activate** the workflow and run it.

> **Note:** Workflow JSON files may contain references to credentials by ID. After import, re-link each node to your own credentials in n8n.

---

## Repository Structure

Workflows are grouped by category:

| Category                              | Description                                                                            |
| ------------------------------------- | -------------------------------------------------------------------------------------- |
| **OpenAI_and_LLMs**                   | AI agents, chat, web search, voice, calendar, HR, scraping, and LLM-powered automation |
| **Google_Drive_and_Google_Sheets**    | Google Drive, Sheets, RAG, blog publishing, and document chatbots                      |
| **Gmail_and_Email_Automation**        | Gmail, Outlook, AI email summarization, categorization, and reply automation           |
| **Database_and_Storage**              | PostgreSQL, Supabase, MongoDB, SQLite — chat and query with databases                  |
| **AI_Research_RAG_and_Data_Analysis** | RAG, deep research, scrapers, vector DBs, analytics, and data analysis                 |
| **Airtable**                          | Airtable + AI agents, Hubspot assistant, and Obsidian integration                      |

---

## Workflows by Category

### OpenAI and LLMs

- AI agent chat
- AI Agent with Ollama for current weather and wiki
- AI Agent To Chat With Files In Supabase Storage
- AI Agent to chat with Supabase_PostgreSQL DB
- AI agent that can scrape webpages
- AI chat with any data source (using the n8n workflow tool)
- Actioning Your Meeting Next Steps using Transcripts and AI
- AI Agent for realtime insights on meetings
- AI Crew to Automate Fundamental Stock Analysis - Q&A Workflow
- AI Agent to chat with you Search Console Data, using OpenAI and Postgres
- AI Automated HR Workflow for CV Analysis and Candidate Evaluation
- AI chatbot that can search the web
- AI Agent – Google calendar assistant using OpenAI
- AI Data Extraction with Dynamic Prompts and Airtable
- AI Customer feedback sentiment analysis
- AI Fitness Coach Strava Data Analysis and Personalized Training Insights
- AI Powered Web Scraping with Jina, Google Sheets and OpenAI – the EASY way
- AI Data Extraction with Dynamic Prompts and Baserow
- AI Social Media Caption Creator creates social media post captions in Airtable
- AI Voice Chat using Webhook, Memory Manager, OpenAI, Google Gemini & ElevenLabs
- AI Voice Chatbot with ElevenLabs & OpenAI for Customer Service and Restaurants
- AI web researcher for sales
- 📚 Auto-generate documentation for n8n workflows with GPT and Docsify

### Google Drive and Google Sheets

- Author and Publish Blog Posts From Google Sheets
- RAG Chatbot for Company Documents using Google Drive and Gemini
- Chat with a Google Sheet using AI
- Extract Information from a Logo Sheet using forms, AI, Google Sheet and Airtable
- Build an OpenAI Assistant with Google Drive Integration

### Gmail and Email Automation

- 📈 Receive Daily Market News from FT.com to your Microsoft outlook inbox
- Send specific PDF attachments from Gmail to Google Drive using OpenAI
- Send a ChatGPT email reply and save responses to Google Sheets
- Microsoft Outlook AI Email Assistant with contact support from Monday and Airtable
- Email Summary Agent
- Effortless Email Management with AI-Powered Summarization & Review
- Basic Automatic Gmail Email Labelling with OpenAI and Gmail API
- Auto Categorise Outlook Emails with AI
- Analyze & Sort Suspicious Email Contents with ChatGPT
- A Very Simple "Human in the Loop" Email Response System Using AI and IMAP

### Database and Storage

- Talk to your SQLite database with a LangChain AI Agent
- Supabase Insertion & Upsertion & Retrieval
- MongoDB AI Agent - Intelligent Movie Recommendations
- Generate SQL queries from schema only - AI-powered
- Chat with Postgresql Database

### AI Research, RAG and Data Analysis

- Automated Hugging Face Paper Summary Fetching & Categorization Workflow
- Build a Tax Code Assistant with Qdrant, Mistral.ai and OpenAI
- Autonomous AI crawler
- Create a Google Analytics Data Report with AI and sent it to E-Mail and Telegram
- Build Your Own Image Search Using AI Object Detection, CDN and ElasticSearch
- Building RAG Chatbot for Movie Recommendations with Qdrant and Open AI
- Summarize SERPBear data with AI (via Openrouter) and save it to Baserow
- Send Google analytics data to A.I. to analyze then save results in Baserow
- Vector Database as a Big Data Analysis Tool for AI Agents [1/3 anomaly][1/2 KNN]
- Ultimate Scraper Workflow for n8n
- Open Deep Research - AI-Powered Autonomous Research Workflow
- Host Your Own AI Deep Research Agent with n8n, Apify and OpenAI o3
- Scrape and summarize webpages with AI

### Airtable

- AI Agent to chat with Airtable and analyze data
- vAssistant for Hubspot Chat using OpenAi and Airtable
- Get Airtable data via AI and Obsidian Notes

---

## Prerequisites & Credentials

Many workflows depend on external services. You will typically need to set up one or more of:

- **OpenAI** – API key for GPT models
- **Google** – OAuth or service account for Gmail, Drive, Sheets, Calendar
- **SerpAPI** – for web search in AI agents
- **ElevenLabs** – for voice/speech (where used)
- **Databases** – PostgreSQL, Supabase, MongoDB, SQLite connection details
- **Airtable** – API token
- **Qdrant / vector DBs** – for RAG workflows
- **Other** – Baserow, Monday, Hubspot, etc., as indicated in each workflow

Create the required credentials in n8n (**Settings** → **Credentials**) and assign them to the workflow nodes after import.

---

## File Naming

- Each workflow is a single `.json` file.
- File names match the workflow purpose (e.g. `AI agent chat.json`, `Chat with Postgresql Database.json`).
- To find a workflow by topic, use the category folders and the lists above.

---

## License

Check the repository for any license file. Use and modify these templates according to that license and the terms of the services they integrate with (OpenAI, Google, etc.).

---
