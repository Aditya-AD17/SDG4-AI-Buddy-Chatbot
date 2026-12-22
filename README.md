# AI Buddy — UN SDG 4 (Quality Education) Study Assistant

> **Live Demo:** [Chat with AI Buddy directly in your browser]([https://vdk-viber-runtime-prod.bot.botpress.host/edge/?botId=0b17ae6c-d248-4471-95e3-db731338a372](https://vdk-viber-runtime-prod.bot.botpress.host/edge/?botId=0b17ae6c-d248-4471-95e3-db731338a372))

**AI Buddy** is a conversational AI study assistant built on **Botpress** for the **Lenovo LEAP Gen AI Capstone Project**. Aligned with **UN Sustainable Development Goal 4 (Quality Education)**, it helps students revise core AI, Machine Learning, Deep Learning, and NLP concepts safely using grounded FAQs, structured JSON rules, and strict safety guardrails—all within Botpress Free-plan limits.

---

## Problem Statement
Many students and self-learners struggle with fragmented study material, lack of instant concept clarification, and unverified answers from general-purpose chatbots. This leads to confusion, weak exam preparation, and exposure to hallucinated facts.

## Objective & Solution
AI Buddy provides an always-available, lightweight conversational tutor that:
- Answers core **AI, ML, Deep Learning, NLP, and exam-prep** questions from curated, verified sources.
- Recommends free, open-access learning resources (NPTEL, GeeksforGeeks, Google ML Crash Course, Kaggle Learn).
- Refuses off-topic prompts, never grades assignments or invents facts, and directs mentorship/escalation queries to `mentor@edubuddy-demo.example`.

---

## Key Features
- **Grounded Knowledge Base:** Combines a 16-row indexed `faqs.csv` table and a structured `FAQ.json` rules/policy file to prevent hallucinations.
- **Safety Guardrails & Scope Control:** Blocks off-topic queries (e.g., live scores, weather), prevents sensitive data collection (passwords, OTPs, payment details), and handles errors politely.
- **Free-Plan Optimization:** Web search is disabled and responses are kept concise to stay efficiently within Botpress Free-tier limits (1 bot, 500 incoming messages/month, 1,000 table rows, 100 MB vector/file storage, and $5 monthly AI credit).
- **Web Deployment:** Accessible via both the hosted Botpress chat link and a full-page `index.html` wrapper compatible with **GitHub Pages**.

---

## Repository Structure
```text
├── index.html          # Full-page webchat embed wrapper (for GitHub Pages)
├── FAQ.json            # Agent metadata, safety rules, and 16 structured FAQs
├── faqs.csv            # 16-row tabular dataset imported into Botpress Tables
├── screenshots/        # Proof-of-work screenshots (Behaviour, Knowledge, Preview)
└── README.md           # Project documentation
