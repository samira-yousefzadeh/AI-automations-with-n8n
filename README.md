# AI-automations-with-n8n

This repository is a collection of **AI-powered automations** built with [n8n](https://n8n.io) — an open-source workflow orchestration platform — combined with modern AI models and API integrations.

It includes real-world automations for:
- ✉️ **Email Summaries & Communication Tracking**
- 💬 **Conversational Chatbot Assistant**
- 📊 **Social Media Insights & Reporting**

Each automation demonstrates how to blend **automation + AI reasoning + human context** to improve workflows across communication, analytics, and content.

---

## 🧩 Included Automations

| Area | Workflow | Description | Tools |
|------|-----------|--------------|--------|
| **Communication** | `outlook_ai_summary_notion.json` | Summarizes Outlook emails using AI and logs insights in Notion | n8n, OpenAI, Notion |
| **Communication** | `send_email_draft.json` | Sends pre-approved Notion drafts through Outlook | n8n, Notion, Code, Outlook |
| **Chatbot** | `chatbot_workflow.json` | Conversational bot powered by GPT, can pull Notion/Outlook data | n8n, OpenAI, Gemini |
| **Analytics** | `social_media_report.json` | Generates automated weekly reports for Twitter/LinkedIn | n8n, OpenAI, Google Sheets, APIs |

---



### 1️⃣ Clone the repository
```bash
git clone https://github.com/<your-username>/ai-automation-suite.git
cd ai-automation-suite
