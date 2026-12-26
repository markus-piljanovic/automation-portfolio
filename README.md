# n8n & AI Automation

n8n and AI automation workflows for lead operations, intelligent document processing (IDP), compliance and IT support.

![n8n](https://img.shields.io/badge/-n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white) ![Airtable](https://img.shields.io/badge/-Airtable-18BFFF?style=for-the-badge&logo=airtable&logoColor=white) ![Supabase](https://img.shields.io/badge/-Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white) ![Slack](https://img.shields.io/badge/-Slack-4A154B?style=for-the-badge&logo=slack&logoColor=white) ![Telegram](https://img.shields.io/badge/-Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white) ![Jira](https://img.shields.io/badge/-Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white) ![Confluence](https://img.shields.io/badge/-Confluence-172B4D?style=for-the-badge&logo=confluence&logoColor=white) ![OpenAI](https://img.shields.io/badge/-OpenAI-412991?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0yMi4yODE5IDkuODIxMWE1Ljk4NDcgNS45ODQ3IDAgMCAwLS41MTU3LTQuOTEwOCA2LjA0NjIgNi4wNDYyIDAgMCAwLTYuNTA5OC0yLjlBNi4wNjUxIDYuMDY1MSAwIDAgMCA0Ljk4MDcgNC4xODE4YTUuOTg0NyA1Ljk4NDcgMCAwIDAtMy45OTc3IDIuOSA2LjA0NjIgNi4wNDYyIDAgMCAwIC43NDI3IDcuMDk2NiA1Ljk4IDUuOTggMCAwIDAgLjUxMSA0LjkxMDcgNi4wNTEgNi4wNTEgMCAwIDAgNi41MTQ2IDIuOTAwMUE1Ljk4NDcgNS45ODQ3IDAgMCAwIDEzLjI1OTkgMjRhNi4wNTU3IDYuMDU1NyAwIDAgMCA1Ljc3MTgtNC4yMDU4IDUuOTg5NCA1Ljk4OTQgMCAwIDAgMy45OTc3LTIuOTAwMSA2LjA1NTcgNi4wNTU3IDAgMCAwLS43NDc1LTcuMDcyOXptLTkuMDIyIDEyLjYwODFhNC40NzU1IDQuNDc1NSAwIDAgMS0yLjg3NjQtMS4wNDA4bC4xNDE5LS4wODA0IDQuNzc4My0yLjc1ODJhLjc5NDguNzk0OCAwIDAgMCAuMzkyNy0uNjgxM3YtNi43MzY5bDIuMDIgMS4xNjg2YS4wNzEuMDcxIDAgMCAxIC4wMzguMDUydjUuNTgyNmE0LjUwNCA0LjUwNCAwIDAgMS00LjQ5NDUgNC40OTQ0em0tOS42NjA3LTQuMTI1NGE0LjQ3MDggNC40NzA4IDAgMCAxLS41MzQ2LTMuMDEzN2wuMTQyLjA4NTIgNC43ODMgMi43NTgyYS43NzEyLjc3MTIgMCAwIDAgLjc4MDYgMGw1Ljg0MjgtMy4zNjg1djIuMzMyNGEuMDgwNC4wODA0IDAgMCAxLS4wMzMyLjA2MTVMOS43NCAxOS45NTAyYTQuNDk5MiA0LjQ5OTIgMCAwIDEtNi4xNDA4LTEuNjQ2NHpNMi4zNDA4IDcuODk1NmE0LjQ4NSA0LjQ4NSAwIDAgMSAyLjM2NTUtMS45NzI4VjExLjZhLjc2NjQuNzY2NCAwIDAgMCAuMzg3OS42NzY1bDUuODE0NCAzLjM1NDMtMi4wMjAxIDEuMTY4NWEuMDc1Ny4wNzU3IDAgMCAxLS4wNzEgMGwtNC44MzAzLTIuNzg2NUE0LjUwNCA0LjUwNCAwIDAgMSAyLjM0MDggNy44NzJ6bTE2LjU5NjMgMy44NTU4TDEzLjEwMzggOC4zNjQgMTUuMTE5MiA3LjJhLjA3NTcuMDc1NyAwIDAgMSAuMDcxIDBsNC44MzAzIDIuNzkxM2E0LjQ5NDQgNC40OTQ0IDAgMCAxLS42NzY1IDguMTA0MnYtNS42NzcyYS43OS43OSAwIDAgMC0uNDA3LS42Njd6bTIuMDEwNy0zLjAyMzFsLS4xNDItLjA4NTItNC43NzM1LTIuNzgxOGEuNzc1OS43NzU5IDAgMCAwLS43ODU0IDBMOS40MDkgOS4yMjk3VjYuODk3NGEuMDY2Mi4wNjYyIDAgMCAxIC4wMjg0LS4wNjE1bDQuODMwMy0yLjc4NjZhNC40OTkyIDQuNDk5MiAwIDAgMSA2LjY4MDIgNC42NnpNOC4zMDY1IDEyLjg2M2wtMi4wMi0xLjE2MzhhLjA4MDQuMDgwNCAwIDAgMS0uMDM4LS4wNTY3VjYuMDc0MmE0LjQ5OTIgNC40OTkyIDAgMCAxIDcuMzc1Ny0zLjQ1MzdsLS4xNDIuMDgwNUw4LjcwNCA1LjQ1OWEuNzk0OC43OTQ4IDAgMCAwLS4zOTI3LjY4MTN6bTEuMDk3Ni0yLjM2NTRsMi42MDItMS40OTk4IDIuNjA2OSAxLjQ5OTh2Mi45OTk0bC0yLjU5NzQgMS40OTk3LTIuNjA2Ny0xLjQ5OTdaIi8%2BPC9zdmc%2B) ![Claude](https://img.shields.io/badge/-Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white) ![Gemma 4 (local)](https://img.shields.io/badge/-Gemma%204%20(local)-4285F4?style=for-the-badge&logo=google&logoColor=white)

🧰 **Also used:** Gmail (label as mail trigger), Ollama (runs the local model), Tesseract.js (OCR), Healthchecks.io (monitoring) and Tavily (company search).

## 👤 About me

Over the years I have worked in consulting and banking, in these roles:

- Project and process manager and PMO, in two separate projects at Accenture
- Product manager for B2C mortgages
- Technical delivery of those products, where I came to know the full software development lifecycle from the inside

That is where I learned what drives a business and where its processes hurt, and it shapes how I design workflows.\
Technology has fascinated me since childhood, and AI let me combine that lifelong interest with my business experience.

I am currently training as a digitalization manager and run my own self-hosted n8n server.

💬 Contact: [LinkedIn](https://www.linkedin.com/in/markus-piljanovic-42141310b/)

## ⚙️ Workflows

| Workflow | Problem | Result | Explore |
|---|---|---|---|
| **[IT Helpdesk](workflows/it-helpdesk/)** | A small IT team gets the same questions again and again, and solutions are not documented. | A Slack bot answers with a guide or opens a Jira ticket.<br>Solved tickets become new or updated guides after a human approves them.<br>Personal data is masked before the AI sees it. | ▶️ [Presentation](https://markus-piljanovic.github.io/automation-portfolio/workflows/it-helpdesk/presentation/index.html) |
| **[Compliance Guide](workflows/automation-compliance-guide/)** | Consultants must identify which GDPR and EU AI Act articles apply to a planned automation project. | About 20 clicks yield a checklist backed by sources.<br>Fixed rules select the topics, and the AI only phrases three sentences from the matching law cards.<br>Orientation, not legal advice. | ▶️ [Live demo](https://markus-piljanovic.github.io/automation-portfolio/workflows/automation-compliance-guide/page/compliance-guide-demo.html) |
| **[Lead Qualification](workflows/lead-qualification/)** | Sales inquiries arrive by mail.<br>Spam burns AI runs, and no reply should reach a prospect unreviewed. | Rules stop spam before any model runs.<br>An AI agent scores each lead from 0 to 100.<br>A reply to a hot lead leaves only after a human click. | ▶️ [Live demo](https://markus-piljanovic.github.io/automation-portfolio/workflows/lead-qualification/demo/index.html) |
| **[Mini-IDP](workflows/mini-idp-schmidt/)** | A logistics company keys in roughly 180 delivery notes a day by hand. | Free OCR reads first, and AI steps in only for unclear notes.<br>Fixed rules decide, and a person in Slack resolves every doubt. | ▶️ [Walk-through](https://markus-piljanovic.github.io/automation-portfolio/workflows/mini-idp-schmidt/page/01-intake.html) |

## 🔍 Where to look

| If you want to see | What you will find | Where |
|---|---|---|
| Architecture of an AI workflow | Fixed rules decide, and the AI only phrases three sentences | [Compliance Guide](workflows/automation-compliance-guide/README.md), section "The idea" |
| A human in the loop | A reply or a guide goes out only after a click, and Slack resolves every doubt | [IT Helpdesk](workflows/it-helpdesk/README.md), [Lead Qualification](workflows/lead-qualification/README.md), [Mini-IDP](workflows/mini-idp-schmidt/README.md) |
| Error handling and monitoring | Error workflow with an alert in Telegram, Slack or by mail, and a custom Healthchecks node | [IT Helpdesk](workflows/it-helpdesk/README.md), [Compliance Guide](workflows/automation-compliance-guide/README.md), [Lead Qualification](workflows/lead-qualification/README.md), [Mini-IDP](workflows/mini-idp-schmidt/README.md) |
| Testing | 42 of 42, 27 of 27, 22 of 23 and 16 of 18 cases, with expectations written in advance | Test plan in each README |
| Cost per run | Measured, the Compliance Guide adds a daily cap | [IT Helpdesk](workflows/it-helpdesk/README.md), [Compliance Guide](workflows/automation-compliance-guide/README.md), [Mini-IDP](workflows/mini-idp-schmidt/README.md), section "Cost and value" |
| Known limits | A "Known limits" list in every README | all four |

## 🗂️ How this repository is organised

Three levels, each one going deeper than the last:

1. 🧭 **This page** gives the problem, the result and a demo link.
2. 🏗️ **The workflow README** covers architecture, design decisions, tests and known limits.
3. 📁 **The files** hold the workflow JSON, test cases and test data.

## 🛡️ Safeguards

✅ *Built* means the safeguard is part of the workflow and has been tested.\
🔧 *Extension* means it is not built.\
All four pieces are course and portfolio projects, not live systems.

| Topic | IT Helpdesk | Compliance Guide | Lead Qualification | Mini-IDP |
|---|---|---|---|---|
| Error workflow | ✅ Built (mail alert) | ✅ Built (Telegram alert and ping) | ✅ Built (Telegram alert and ping) | ✅ Built (Slack alert) |
| Human approval | ✅ Built (Slack) | ➖ Not needed (nothing is sent) | ✅ Built (click to send) | ✅ Built (Slack) |
| Duplicate handling | ⚠️ Partly (repeated messages are dropped, no own test case) | ➖ Not needed | ✅ Built (known senders) | ✅ Built (supplier and note number) |
| Retries, timeouts, limits | ✅ Built (retries and timeouts, no cost cap) | ✅ Built (daily cap of 0.20 €) | ✅ Built | ⚠️ Partly (two nodes retry) |
| Privacy | ✅ Built (masked before the AI) | ✅ Built (click answers only) | ✅ Built (no personal data in Telegram) | 🔧 Extension |
| Retention and deletion | ⚠️ Partly (ticket-to-user rows after 90 days) | 🔧 Extension | 🔧 Extension | 🔧 Extension |
| Webhook login | 🔧 Extension (Jira webhook has no login) | ➖ Not applicable (the browser form cannot hold a key; guarded by a value allow-list and the daily cap) | ➖ Not applicable (mail trigger) | 🔧 Extension |

## 📊 Measured numbers

Figures from actual test runs.

| Workflow | Tests passed | Cost per run |
|---|---|---|
| IT Helpdesk | 42 of 42 | about 0.00035 $ per request (tokens × list price) |
| Compliance Guide | 27 of 27 (all 41 articles retrieved at least once) | about 0.0023 $ |
| Lead Qualification | 22 of 23 | n/a |
| Mini-IDP | 16 of 18 | 0.003 to 0.005 $ per AI-read note, 0 $ for OCR |

## 📝 Notes

- Credentials, IDs, table and folder references are replaced by placeholders (`YOUR_..._ID`).
- The workflows need your own connections after import.
- The sticky notes in each workflow describe the steps.
- Workflows and sticky notes are in English.\
  IT Helpdesk test plan in English, presentation in English and German (its bot texts and prompts are German). Demo and test plan: Compliance Guide and Lead Qualification in English and German, Mini-IDP in English.
- The descriptions offer orientation and are not legal advice.
