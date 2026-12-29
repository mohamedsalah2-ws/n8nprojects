# 🚀 n8n Automation & AI Projects

A collection of AI-powered automation workflows and intelligent agents built using **n8n**. This repository showcases practical implementations of AI agents, multi-agent systems, conversational chatbots, RAG pipelines, sentiment analysis, social media automation, parallel processing, and messaging platform integrations.

## ✨ Highlights

- 🤖 **Multi-agent assistants** on WhatsApp, Telegram, and Messenger that handle text, voice, and images.
- 🧩 **Agentic design patterns** you can import and study: Evaluator–Optimizer, Orchestrator–Workers, Routing, Prompt Chaining, and Parallelization.
- 🧠 **RAG chatbots** across several workflow versions.
- 📣 **One daily post, four platforms:** Facebook, LinkedIn, X, and Instagram, plus an email report.

## 📌 Projects Overview

### 🤖 1. AI Multi-Agent Systems
Intelligent multi-agent automation workflows integrated with messaging platforms.

- Messenger Multi-Agent – Text, Voice & Image.
- Telegram Multi-Agent – MCP, Text, Voice & Image.
- WhatsApp Multi-Agent – Text, Voice & Image.
- WhatsApp Agent Enhancement – Orchestrator agent with Email, Calendar, Web Search, and X draft sub-agents, restricted to an allowed sender.

### 🧩 2. Agentic Design Patterns

- Parallelization Demo – Splits tasks, sends them in batches of 3 to a webhook worker, and aggregates the results. The worker simulates a 3-second task.
- Routing: Cost-Aware LLM Selection – A router model classifies each chat message as simple, moderate, or complex, then a Switch sends it to the matching model. Unexpected labels fall back to the complex model.
- Prompt Chaining: Customer Complaint – Three LLM calls in sequence (analyze → plan → write), with a single-prompt branch for comparison.
- Evaluator–Optimizer: LinkedIn Content Quality Loop – Generates a LinkedIn draft, reviews it against set criteria, and revises it with the feedback. Stops at approval or after 3 reviews, and marks unapproved drafts clearly.
- Orchestrator–Workers: Dynamic Task Decomposition – An orchestrator LLM breaks a chat request into 2–5 independent subtasks, a worker handles each one, and a synthesizer combines the results. Worker calls are not guaranteed to run simultaneously.

### 🧠 3. RAG Chatbots
Retrieval-Augmented Generation (RAG) chatbot workflow implementations.

- RAG Chatbot V2
- RAG Chatbot V3
- RAG Chatbot V4
- RAG Chatbot V6

### 📣 4. Social Media Automation

- AI Social Media Auto Publisher – Generates a daily post, publishes it to Facebook, LinkedIn, X, and Instagram, then emails a report. The TikTok node is included but disabled.

### 💬 5. AI Chatbots & GPT Workflows

- GPT Automation.
- GPT-5 BOwner workflows.
- Messenger Bot.
- WhatsApp AI Agent.
- WhatsApp + AI Agent.

### 📊 6. Sentiment Analysis

AI-powered sentiment analysis workflows:

- Sentiment Analysis.
- Sentiment Analysis V2.

### 📄 7. Reporting Automation

- Person Reporting workflow.

---

## 🛠️ Technologies & Concepts

The repository explores the following technologies and concepts:

- **n8n:** Workflow automation and orchestration.
- **AI Agents:** Autonomous AI-powered task execution.
- **Multi-Agent Systems:** Collaboration between specialized AI agents.
- **RAG:** Retrieval-Augmented Generation.
- **MCP:** Model Context Protocol.
- **LLMs:** Large Language Models.
- **APIs & Webhooks:** Application integrations and event-driven automation.
- **Prompt Chaining:** Passing each LLM step's output to the next.
- **Orchestrator–Workers:** Dynamic task decomposition and result synthesis.
- **Evaluator–Optimizer:** Iterative review and revision with a fixed limit.
- **Routing:** Selecting a model based on task complexity.
- **Parallelization:** Concurrent task execution using HTTP request batching.
- **JSON:** Workflow export and configuration.
- **Messaging Integrations:** WhatsApp, Telegram, and Facebook Messenger.
- **Social Media Integrations:** Facebook, Instagram, LinkedIn, X, and TikTok.
- **Multimodal AI:** Text, voice, and image processing.

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/mohamedsalah2-ws/n8nprojects.git
```

### 2. Open n8n

Run your n8n instance or access your n8n cloud account.

### 3. Import a Workflow

1. Open your n8n dashboard.
2. Select **Import from File**.
3. Choose the desired `.json` workflow.
4. Review the workflow nodes and connections.

### 4. Configure Credentials

Set up the required API credentials, integrations, and environment variables.

Depending on the workflow, you may need:
- AI provider API keys.
- Messaging platform credentials.
- Social media, Google, and SMTP credentials.
- Webhook URLs.
- Database or vector storage credentials.
- MCP configuration.

Replace any value starting with `YOUR_` with your own. Write `YOUR_ALLOWED_NUMBER` with the country code and without `+`.

For the Parallelization Demo, set the URL in **Call Workers** to your webhook Production URL and publish the workflow before running it. The webhook has no authentication, so add Header Auth before exposing it publicly.

For the Routing, Prompt Chaining, Orchestrator–Workers, and Evaluator–Optimizer workflows, select your OpenAI credential in every model node and make sure your account can access the selected models.

### 5. Test & Activate

Execute the workflow, verify its behavior, and activate it when everything is configured correctly.

## 📂 Repository Structure

```text
n8nprojects/
│
└── n8n projects/
    ├── MessengerMultiAgent_Text_Voice_Image.json
    ├── TelegramMultiAgent_MCP_Text_Voice_Image.json
    ├── WhatsApp Multi-Agent_Voice_Text_Image.json
    ├── 48_WAgentEnhancement.json
    ├── social_media_automation.json
    ├── n8n-parallel-workflow.json
    ├── Routing_Design_Pattern_Cost_Aware_LLM_n8n.json
    ├── Prompt_Chaining_Customer_Complaint_n8n.json
    ├── Orchestrator_Workers_Design_Pattern_n8n.json
    ├── Evaluator_Optimizer_Design_Pattern_n8n.json
    ├── RAG chatbot v2.json
    ├── RAG chatbot v3.json
    ├── RAG chatbot v4.json
    ├── RAG chatbot v6.json
    ├── GPT.json
    ├── GPT_5 BOwner.json
    ├── MessengerBot.json
    ├── Sentiment analysis.json
    ├── Sentiment analysis V2.json
    ├── report of person.json
    └── ...
```

## 🔐 Important Notes

- Configure your own API credentials before running workflows.
- Some workflows may require external services or subscriptions.
- Review imported workflows before activating them.
- Never share API keys, access tokens, or sensitive credentials.
- Workflow requirements may differ depending on the project.

## 👨‍💻 Author

**Mohamed Salah**

GitHub: [@mohamedsalah2-ws](https://github.com/mohamedsalah2-ws)

Repository: [n8nprojects](https://github.com/mohamedsalah2-ws/n8nprojects)

## ⭐ Support

If you find these automation projects useful, consider giving this repository a ⭐ on GitHub.

---

**Built using n8n, AI, and automation technologies.**
