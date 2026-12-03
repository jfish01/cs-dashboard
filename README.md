# CS Dashboard: an AI-powered command hub for Customer Success

An AI-powered Customer Success dashboard I designed and built from scratch with Claude. It's the command hub for a quota-carrying CSM's book of business: it turns signals from across the CS stack into one ranked daily plan, tracks every task to done, runs targeted adoption programs, and builds the customer-facing work (QBR decks, renewal packages, recovery plans) in a click.

It's modeled on the system I ran for an $8M book of business, and it's built as a template I can tailor to a new team's products, goals and tools.

> This repository is a **showcase**. Screenshots use **sample data**. The working dashboard is not published here; a live walkthrough is available on request.

![Tabs at a glance](screenshots/tabs.png)

## Highlights
- **Today's Queue, ranked.** Every item that needs me today (tasks, meetings to prep, emails waiting on a reply, overdue CTAs, tickets past SLA, renewals, implementation blockers, growth plays) in one list, scored by urgency, ARR at stake, renewal risk and days overdue. Each row shows the impact, who to contact and when they were last touched, what's due and how long it takes.
- **Calendar and inbox.** Today's customer meetings with an auto-built brief for each, and the customer emails waiting on my reply with a drafted response.
- **Time management built in.** A Tasks tab with a daily Top 3, a capacity bar against my working hours, a 2-week drag-and-drop plan and a priority matrix. A morning "Plan my day" step and an end-of-day review roll unfinished work forward and flag what keeps slipping.
- **Adoption Programs.** A playbook library of 7 targeted programs (feature adoption, seat activation, workflow standardization, champions, win-back), each with entry criteria, a success metric, a day-by-day cadence by channel and graduation criteria. Track every enrollment by stage and progress to target, enroll from a ranked queue, and measure lift and business impact.
- **Pendo as a data source.** Product Engagement Score, in-app guides, polls and user segments on every account, with Take actions to launch a guide, pull a segment or send a poll, plus Pendo onboarding for implementations.
- **Multi-step actions.** "Start EBR/QBR" builds an 8-slide PowerPoint and a PDF one-pager from the account's data and lays out a dated prep checklist. Also: Renewal package, Demo / POC launch, 30/60/90 Risk recovery plan, and Business case + exec brief.
- **Settings controls the engine.** Take action rules and checklists, plays by scenario, automations (on/off and autonomy), risk rules and health weights, schedule and guardrails, goals and comp plan, tone, and what the agent may read and write in each source. Every change updates the dashboard live and is logged.
- **Commission tracker.** Earned to date, projected payout from weighted pipeline, accelerators and the retention bonus, next to quota.
- **Fast to navigate.** Sub tabs break up the busiest pages, the tab bar stays pinned as you scroll, Ctrl+K jumps to any account, task or action, and every KPI drills down to the accounts behind it. Each account has a unified timeline of calls, emails, meetings, tickets, CTAs, tasks and EBRs.

## What it does

| View | What it answers |
|---|---|
| **Focus** | What do I do today? Meetings and inbox, ranked queue, this week's actions, risk and coverage gaps, growth |
| **Tasks** | What's due, what's late, and is my day realistic? Top 3, 2-week plan, priority matrix |
| **My KPIs** | Am I on track this quarter? Scorecard, quota and pipeline, commission, activity |
| **Book Overview** | How healthy is my book? ARR by tier, health mix, health vs. renewal timing |
| **Renewals** | What's renewing, when, and how risky is it? |
| **Implementations** | Which onboardings are on track? Phases, milestones, integrations, risks, Pendo onboarding |
| **Health & Usage** | Who's adopting, who's slipping, and which features are underused? |
| **Forecast & Pipeline** | GRR/NRR forecast, whitespace by product and every expansion opportunity |
| **Adoption vs Plan** | Is usage meeting the targets customers agreed to in their success plan? |
| **Adoption Programs** | Which programs are running, where each account stands, who to enroll next, and what's working |
| **Success Plans** | Plan status, milestones and the next step for every account |
| **NPS** | Sentiment trends, detractors to follow up, promoters to ask for references |
| **JIRA Tickets** | Open engineering tickets, ticket spikes and trends by account |
| **Automations** | CTAs, email and in-app nudges, coverage by account and the agent's automations |
| **EBR / QBR** | Which business reviews to schedule, prioritized by churn risk |
| **Stakeholders** | Executive, manager and end-user coverage for each account |
| **Settings** | How the engine behaves: actions, plays, automations, rules, schedule, goals, tone and sources |

## Screenshots

| Focus: meetings, inbox and Today's Queue | Today's Queue, ranked |
|---|---|
| ![Focus](screenshots/focus-today.png) | ![Today's Queue](screenshots/todays-queue.png) |

| Meeting brief | Plan my day |
|---|---|
| ![Meeting brief](screenshots/meeting-brief.png) | ![Plan my day](screenshots/plan-my-day.png) |

| Tasks | 2-week plan |
|---|---|
| ![Tasks](screenshots/tasks.png) | ![2-week plan](screenshots/tasks-2-week-plan.png) |

| Adoption Programs | Program playbook |
|---|---|
| ![Adoption Programs](screenshots/adoption-programs.png) | ![Program playbook](screenshots/program-playbook.png) |

| Pendo on the account panel | Quick finder (Ctrl+K) |
|---|---|
| ![Pendo](screenshots/pendo-account.png) | ![Quick finder](screenshots/quick-finder.png) |

| Start EBR/QBR | Generated QBR deck |
|---|---|
| ![Start EBR/QBR](screenshots/start-qbr.png) | ![QBR deck](screenshots/qbr-deck.png) |

| My KPIs | Commission tracker |
|---|---|
| ![My KPIs](screenshots/my-kpis.png) | ![Commission](screenshots/commission.png) |

| Settings | Drill-down: high-risk accounts |
|---|---|
| ![Settings](screenshots/settings.png) | ![Drill-down](screenshots/drill-down.png) |

## How it's built
- One self-contained web page (vanilla JavaScript and SVG charts, no frameworks), published as a Claude artifact.
- Designed by me: health model, risk rules, plays, KPIs, task system, adoption programs, success-plan logic and action playbooks. Code built with [Claude](https://claude.ai).
- Data sources modeled: Salesforce, Gainsight, NetSuite, Pendo, Jira, Gong, Smartsheet, Gmail and Google Calendar.
- Runs alongside a CS Agent Playbook that defines the agent's hourly sweep, rules, guardrails and automations.

## About
Built by **James Fisher**: Customer Success, retention, adoption and account growth.

Want to see it live? Reach out on [LinkedIn](https://www.linkedin.com/in/james-m-fisher) for a walkthrough.

© 2026 James Fisher. All rights reserved. See [LICENSE](LICENSE).
