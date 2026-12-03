# CS Dashboard: an AI-powered command hub for Customer Success

An AI-powered Customer Success dashboard I designed and built from scratch with Claude. It's the command hub for a quota-carrying CSM's book of business. It turns signals from across the CS stack into one ranked daily plan, tracks every task to done, and builds the customer-facing work (QBR decks, renewal packages, recovery plans) in a click.

It's modeled on the system I ran for an $8M book of business, and it's built as a template I can tailor to a new team's products, goals and tools.

> This repository is a **showcase**. Screenshots use **sample data**. The working dashboard is not published here; a live walkthrough is available on request.

![Tabs at a glance](screenshots/tabs.png)

## What's new
- **Today's Queue, ranked.** Every item that needs me today (tasks, overdue CTAs, tickets past SLA, renewals, EBR prep, implementation blockers, growth plays) in one list, scored by urgency, ARR at stake, renewal risk and days overdue. Each row shows the impact, who to contact and when they were last touched, what's due and how long it will take.
- **Tasks tab.** Customer and internal tasks with a daily Top 3, a capacity bar against my working hours, a 2-week drag-and-drop plan, a priority matrix, and one-click Google Calendar time blocks.
- **Multi-step actions.** "Start EBR/QBR" builds an 8-slide PowerPoint and a PDF one-pager from the account's data, and lays out a dated prep checklist. Also: Renewal package, Demo / POC launch, 30/60/90 Risk recovery plan, and Business case + exec brief.
- **Settings tab.** Controls the whole engine: Take action rules and checklists, plays by scenario, automations (on/off and autonomy), risk rules and health weights, schedule and guardrails, goals, tone and data sources. Every change updates the dashboard live and is logged.

## What it does

| View | What it answers |
|---|---|
| **Focus** | What do I do today? Ranked queue, Monday brief, top actions, churn risk, expansion signals |
| **Tasks** | What's due, what's late, and is my day realistic? Top 3, 2-week plan, priority matrix |
| **My KPIs** | Am I on track this quarter? Quota with pace, path to quota, retention, adoption and activity goals |
| **Book Overview** | How healthy is my book? ARR by tier, health mix, health vs. renewal timing |
| **Renewals** | What's renewing, when, and how risky is it? |
| **Implementations** | Which onboardings are on track? Phases, milestones, integrations, risks and a timeline |
| **Health & Usage** | Who's adopting, who's slipping, and which features are underused? |
| **Forecast & Pipeline** | GRR/NRR forecast, expansion pipeline and whitespace by product |
| **Adoption vs Plan** | Is usage meeting the targets customers agreed to in their success plan? |
| **Success Plans** | Plan status, milestones and the next step for every account |
| **NPS** | Sentiment trends, detractors to follow up, promoters to ask for references |
| **JIRA Tickets** | Open engineering tickets, SLA breaches and ticket spikes by account |
| **Automations** | CTAs, email nudges, in-app messages and the agent's automations |
| **EBR / QBR** | Which business reviews to schedule, prioritized by churn risk |
| **Stakeholders** | Executive, manager and end-user coverage for each account |
| **Settings** | How the engine behaves: actions, plays, rules, automations, goals and guardrails |

### Highlights
- **A suggested next step on every account.** Take action menus mark the best actions with ★, driven by plays I can edit in Settings.
- **Does the work, not just the reporting.** Drafts emails, renewal quotes, Jira escalations and business cases, and builds QBR decks and PDFs.
- **Tight time management.** Every action can become a dated task with a time estimate, so nothing sprawls.
- **Drill-down everywhere.** Click any KPI, chart bar or scorecard to see the accounts, opportunities or tickets behind it.
- **Built to run with an agent.** An hourly sweep refreshes data, rescores accounts and prepares the work, within guardrails set in Settings.

## Screenshots

| Today's Queue | Tasks |
|---|---|
| ![Today's Queue](screenshots/todays-queue.png) | ![Tasks](screenshots/tasks.png) |

| Start EBR/QBR | Generated QBR deck |
|---|---|
| ![Start EBR/QBR](screenshots/start-qbr.png) | ![QBR deck](screenshots/qbr-deck.png) |

| Settings | 2-week plan |
|---|---|
| ![Settings](screenshots/settings.png) | ![2-week plan](screenshots/tasks-2-week-plan.png) |

| Quarterly KPIs | Drill-down: high-risk accounts |
|---|---|
| ![My KPIs](screenshots/my-kpis.png) | ![Drill-down](screenshots/drill-down.png) |

## How it's built
- One self-contained web page (vanilla JavaScript and SVG charts, no frameworks), published as a Claude artifact.
- Designed by me: health model, risk rules, plays, KPIs, task system, success-plan logic and action playbooks. Code built with [Claude](https://claude.ai).
- Data sources modeled: Salesforce, Gainsight, NetSuite, Jira, Gong, Smartsheet and product usage.
- Runs alongside a CS Agent Playbook that defines the agent's schedule, rules, guardrails and automations.

## About
Built by **James Fisher**: Customer Success, retention, adoption and account growth.

Want to see it live? Reach out on [LinkedIn](https://www.linkedin.com/in/james-m-fisher) for a walkthrough.

© 2026 James Fisher. All rights reserved. See [LICENSE](LICENSE).
