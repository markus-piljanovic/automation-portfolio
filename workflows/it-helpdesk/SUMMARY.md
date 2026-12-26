# IT Helpdesk in Slack: Project Summary

A Slack bot answers IT requests with a guide, opens a Jira ticket when there is none, and turns solved tickets into new or updated guides after a person approves them.

Built as the final project of an AI automation course. The company **Zolanda GmbH** and all data are fictional.

## The problem

Zolanda is an online retailer with 120 employees, 4 of them in IT.

- About 60 requests per week reach IT by phone or Slack (assumption)
- At 15 minutes each, that is about 15 hours per week (assumption)
- Jira is in use, but tickets are not created from requests
- There is no knowledge base, so the same questions come back

## The solution

| Workflow | What it does |
|---|---|
| Search knowledge | Takes a direct message in Slack, masks personal data, lets the AI classify it and replies |
| Build knowledge | When IT resolves a ticket: sends the solution to the user, then drafts a new guide or adds it to an existing one |
| Delete data | Runs every night and deletes ticket-to-user rows older than 90 days |
| Error workflow | Mails IT when a workflow crashes |

Two helper workflows complete the setup: **Mask data** (called before every AI call) and **Slack ping** (checks every 5 minutes that Slack is reachable).

Every request takes one of four routes:

| Case | Result |
|---|---|
| A guide exists | The user gets the link |
| No guide | A Jira ticket is created, the user gets the ticket number |
| The request is unclear | The bot asks back |
| Not an IT topic | The user is referred to HR or facilities |

**Stack:** n8n (self-hosted), Slack, Jira, Confluence, OpenAI GPT-4o mini.

## Guardrails

- **Data minimisation:** email addresses, phone numbers, passwords and listed employee names are masked before the AI sees the text
- **Human approval:** no guide is published without a click
- **AI disclosure:** every bot reply says that an AI is writing
- **Security:** prompt injection is declined, security concerns are reported to IT
- **Failures:** if the AI is down, a ticket is created and IT is notified
- **Cost log:** tokens and cost of every AI call, without personal data

![All guardrails at a glance](images/guardrails.png)

## Test results

[42 of 42 test cases passed](https://markus-piljanovic.github.io/automation-portfolio/workflows/it-helpdesk/testing/test-plan.html) (as of 26 December 2026). The bot and the test messages are German; the test plan shows them translated.

| Measure | Result |
|---|---|
| Response time | 22 of 24 runs took 5 seconds or less (range 2.7 to 7.8 s). Runs started by hand in n8n, without the way through Slack |
| AI cost | About $0.00035 per request (tokens × list price), roughly $1 a year at 60 requests per week |

## Business case

All values are assumptions for the fictional company, not measured results.

| | Conservative | Moderate | Optimistic |
|---|---|---|---|
| Requests the bot solves alone | 50% | 60% | 70% |
| Net savings per month | $523 | $935 | $1,348 |
| One-off investment | $4,155 | $3,605 | $3,055 |
| Break-even | 15.3 months | 8.8 months | 6.3 months |
| First-year ROI | −41% | 84% | 253% |

- **Included:** IT time at $55 per hour, build time at $70 per hour, writing the guides, Confluence at $12,500 per year, maintenance, AI
- **Not included:** legal advice, cost of errors, works council, handover and documentation
- Server, n8n, Slack and Jira are counted as already in place

## Known limits

- The AI sometimes invents steps in a guide draft. The approval step is there to catch this
- Two issues in one message are not separated
- Names are masked only if they are in the employee table
- Surnames that are also normal words are masked too

## Before a pilot

- Define the legal basis with the data protection officer
- Involve the works council
- Sign data processing agreements and check transfers to third countries
- Set retention periods for Jira tickets and server backups
- Inform all employees and define the pilot group

This is not legal advice.
