# IT Helpdesk in Slack

An online retailer with 120 employees has an IT team of 4, about 60 requests per week and no knowledge base.
A Slack bot answers with a guide, opens a Jira ticket when there is none, and turns solved tickets into new or updated guides after a person approves them.

Scope: Slack direct messages, Jira tickets, Confluence guides, data masking, deletion and error alerts. Not included: the phone hotline and the content of the company's real guides.

This is a course project for a fictional company, not a live system. Node names and sticky notes are in English, bot texts and prompts in German.

**Start here**

- 📄 [Project summary](SUMMARY.md): problem, solution, test results and business case
- 🖥️ [Presentation](https://markus-piljanovic.github.io/automation-portfolio/workflows/it-helpdesk/presentation/index.html): move with the mouse wheel or the arrow keys, also [in German](https://markus-piljanovic.github.io/automation-portfolio/workflows/it-helpdesk/presentation/index.de.html)
- ✅ [Test plan](https://markus-piljanovic.github.io/automation-portfolio/workflows/it-helpdesk/testing/test-plan.html): 42 of 42 cases passed
- 🎬 [Watch the video in German](https://github.com/user-attachments/assets/8bd51a19-f985-4fa6-b63b-60dcbbce0d22)

https://github.com/user-attachments/assets/8bd51a19-f985-4fa6-b63b-60dcbbce0d22

## The workflows

| Workflow | File | Job |
|---|---|---|
| Search knowledge | [`it-helpdesk-search-knowledge.json`](it-helpdesk-search-knowledge.json) | Masks a Slack message, classifies it, replies with a guide, a ticket or a question |
| Build knowledge | [`it-helpdesk-build-knowledge.json`](it-helpdesk-build-knowledge.json) | Sends the solution of a resolved ticket to the user, then drafts a new guide or adds the solution to an existing one, both for approval |
| Mask data | [`it-helpdesk-mask-data.json`](it-helpdesk-mask-data.json) | Sub-workflow that replaces personal data before an AI call |
| Delete data | [`it-helpdesk-delete-data.json`](it-helpdesk-delete-data.json) | Deletes ticket-to-user rows older than 90 days, every night |
| Error workflow | [`it-helpdesk-error-workflow.json`](it-helpdesk-error-workflow.json) | Mails IT when a workflow crashes |
| Slack ping | [`it-helpdesk-slack-ping.json`](it-helpdesk-slack-ping.json) | Checks Slack every 5 minutes and mails IT if it is down |

### Search knowledge

![Search knowledge](images/search-knowledge.png)

### Build knowledge

![Build knowledge](images/build-knowledge.png)

If a guide on the topic already exists, the workflow updates that page instead of creating a second one:

1. The AI picks the matching page from the Confluence list. Code accepts only an exact title from that list.
2. The AI sorts the new solution into the page.
3. Code checks that every old line is still there, in the same order, and that all new text comes from the draft. The AI may only add short subheadings.
4. If a check fails, the solution is appended as its own section, and Slack shows the reason.
5. IT approves or declines the change in Slack. If declined, the page stays unchanged.

<details>
<summary>Mask data, delete data, error workflow and Slack ping</summary>

![Mask data](images/mask-data.png)
![Delete data](images/delete-data.png)
![Error workflow](images/error-workflow.png)
![Slack ping](images/slack-ping.png)

</details>

## Decisions and trade-offs

| Problem | Decision | What I gave up |
|---|---|---|
| Messages contain personal data | A code step masks it before every AI call | Only names from the employee table are recognised |
| AI drafts can be wrong | A person approves every guide in Slack | A guide is not available until someone clicks |
| A guide link must point to a real page | The AI picks a title, and the link is looked up in Confluence | One more API call per request |
| Repeated topics would create duplicate guides | The solution goes into the existing page, and code checks the AI result | Pages with tables, images or macros only get an appended section |
| If Slack is down, the bot cannot warn anyone there | Outage alerts go out by mail | A second channel to set up |

## Cost and value

Measured: about $0.00035 per request (tokens × list price), roughly $1 a year at 60 requests per week. Updating a guide takes two more AI calls, together about $0.0004 per solved ticket. Licences and staff time are not in this figure. The [project summary](SUMMARY.md#business-case) has the business case with its assumptions.

## Testing

| Group | Cases | Purpose |
|---|---|---|
| Find knowledge | 5 | A question with a guide gets the link, not a ticket |
| Tickets | 4 | Missing guides create tickets, unclear requests get a question back |
| Out of scope | 3 | Topics outside IT are declined with a pointer |
| Feedback | 3 | Status changes in Jira reach the user |
| Knowledge loop | 10 | A ticket solution becomes a new guide or extends an existing one after approval |
| Protection | 11 | Manipulation has no effect, the AI sees no personal data |
| Errors and upkeep | 6 | Outages are reported, old data is deleted |

42 of 42 cases passed (as of 26 December 2026). One of the six new cases failed at first: the AI put an SAP solution on the Windows password page. It passed after a new prompt rule.

## Known limits

- The AI sometimes invents steps in a guide draft. The approval step is there to catch this.
- The AI decides whether a guide on the topic exists. It can pick the wrong page, the approval step is there to catch this.
- Two issues in one message are not separated.
- Masking works by patterns and the employee table. Unlisted names get through, and surnames that are also normal words are masked too.
- The Jira webhook has no login.
- The effect of the 90-day deletion can only be checked after 90 days.
- Before real use: legal basis, works council, data processing agreements and retention periods are open.

## Run it yourself

1. You need n8n (self-hosted), a Slack app, Jira and Confluence Cloud, an OpenAI key and an SMTP account.
2. Create three n8n data tables:
   - tickets: `ticket_key`, `slack_user`, `kanal`, `anfrage_ts`, `zeitstempel`, `status`
   - cost log: `zeitstempel`, `workflow`, `kategorie`, `ergebnis`, `modell`, `tokens_ein`, `tokens_aus`, `kosten_usd`, `kosten_quelle`, `status`
   - employees: `vorname`, `nachname`
3. Create a Confluence space with the key `ITWDB` and a few guide pages.
4. Import the JSON files, **Mask data** first. Replace the `YOUR_...` placeholders, `your-site.atlassian.net` and the `example.com` addresses, and connect your credentials.
5. In the workflow settings, select **Error workflow** as the error workflow.
6. Activate the workflows and send the bot a direct message. To build a guide, set the ticket to Done and add a comment containing `#lösung`.
