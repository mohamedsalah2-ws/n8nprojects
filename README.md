# 🚀 n8n Automation & AI Projects

A collection of AI-powered automation workflows and intelligent agents built using **n8n**. This repository showcases practical implementations of AI agents, multi-agent systems, conversational chatbots, RAG pipelines, sentiment analysis, social media automation, and messaging platform integrations.

## 📌 Projects Overview

### 🤖 1. AI Multi-Agent Systems
Intelligent multi-agent automation workflows integrated with messaging platforms.

- Messenger Multi-Agent – Text, Voice & Image.
- Telegram Multi-Agent – MCP, Text, Voice & Image.
- WhatsApp Multi-Agent – Text, Voice & Image.
- WhatsApp Agent Enhancement – Orchestrator agent with Email, Calendar, Web Search, and X draft sub-agents, restricted to an allowed sender.

### 🧠 2. RAG Chatbots
Retrieval-Augmented Generation (RAG) chatbot workflow implementations.

- RAG Chatbot V2
- RAG Chatbot V3
- RAG Chatbot V4
- RAG Chatbot V6

### 💬 3. AI Chatbots & GPT Workflows

- GPT Automation.
- GPT-5 BOwner workflows.
- Messenger Bot.
- WhatsApp AI Agent.
- WhatsApp + AI Agent.

### 📊 4. Sentiment Analysis

AI-powered sentiment analysis workflows:

- Sentiment Analysis.
- Sentiment Analysis V2.

### 📄 5. Reporting Automation

- Person Reporting workflow.

### 📣 6. Social Media Automation

- AI Social Media Auto Publisher – Generates a daily post, publishes it to Facebook, LinkedIn, X, and Instagram, then emails a report. The TikTok node is included but disabled.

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

**Built with ❤️ using n8n, AI, and automation technologies.**
