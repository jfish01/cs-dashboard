# CS Dashboard: an AI-powered command hub for Customer Success

An AI-powered Customer Success dashboard I designed and built from scratch with Claude. It's the command hub for a quota-carrying CSM's book of business: it turns signals from across the CS stack into one ranked daily plan, tracks every task to done, runs targeted adoption programs, and builds the customer-facing work (QBR decks, renewal packages, recovery plans) in a click.

It's modeled on the system I ran for an $8M book of business, and it's built as a template I can tailor to a new team's products, goals and tools.

> This repository is a **showcase**. Screenshots use **sample data**. The working dashboard is not published here; a live walkthrough is available on request.

![Tabs at a glance](screenshots/tabs.png)

## Highlights
- **One triage queue across every source.** Urgent items from email, Teams, Intercom, PagerDuty, NetSuite, Sales Navigator, DocuSign, news, Jira and Gong in one ranked list. Signals about the same account and topic are deduplicated into one item, so an export bug that shows up in an email, a Teams message and an Intercom ticket is one row with three sources.
- **Friday manager report, ready for approval.** Every Friday morning the agent builds a renewal forecast, risk list and expansion list for my manager and puts it at the top of the Focus tab. I edit and approve it; nothing is sent on its own.
- **Monday news scan.** Every Monday the agent reads Google Alerts and news feeds for all accounts, flags risk and opportunity stories (funding, layoffs, acquisitions, new leaders) and writes a brief with what to do about each.
- **Multi-threading score and Sales Navigator alerts.** Contacts engaged in the last 90 days for every account (a score of 1 means single-threaded), plus job changes and new executives from LinkedIn Sales Navigator, each with a play and a draft.
- **Revenue hygiene.** Billing issues from NetSuite (failed payments, past due, disputes, overages), order forms stuck in DocuSign, auto-renew notice dates, and stale or slipping Salesforce opportunities, each with a drafted follow-up.
- **Support and incidents.** Intercom conversations past their reply target and PagerDuty incidents that touched my accounts, with a proactive note drafted for each affected customer.
- **Goals that feed the QBR.** A goal tracker for every success plan (baseline, current, target) that flows straight into the generated QBR deck, plus Skilljar training data next to product usage.
- **PTO handoff pack, data freshness and agent accuracy.** One printable page per account for whoever covers me, the last sync time of every source so I know when data is stale, and a record of how often I approve, edit or reject the agent's drafts so I can tune its skills.
- **AI Impact, measured.** A tab that shows what the AI does and what it's worth: hours saved per month, AI actions, drafts used as-is, risk alert precision, early-warning lead time and time per account before vs. after AI. Every workflow lists its skill, autonomy, minutes saved per run and acceptance rate, with an improvement log so changes are documented and reusable.
- **Recovery plans for at-risk accounts.** A mutual action plan agreed with the customer: our actions and theirs with owners and dates, exit criteria measured from where the account started, weekly updates, escalation and a suggested next step for every plan. The dashboard also suggests which accounts need a plan.
- **Predictive churn model and defensible risk calls.** A churn probability for every account from 11 weighted signals, shown next to the rule-based risk so hidden risk stands out, with the top reasons and a backtest. One click writes a risk memo for leadership: the call, the evidence with sources, what would change my mind, the plan and the asks.
- **Full-cycle launches.** One owner from contract to adoption: a lifecycle view from scoping through UAT, go-live and hypercare, Gross Time to Launch (contract signed to go-live) against target, a UAT tracker with pass rates, defects and sign-off, and hypercare exit criteria before an account moves to the adoption motion.
- **Add-on launches and CSQLs.** Expansion I surface goes to Sales as a CSQL with the evidence; the dashboard tracks acceptance, pipeline sourced and wins. When an add-on closes, it gets its own short launch plan so new products get adopted, not just sold.
- **An AI agent that works the book.** One click runs a sweep across every source. Plain code finds what changed (new customer emails, usage drops, risk changes, upcoming meetings and renewals), then a Claude agent runs the matching automations: 30 rules such as churn signal, competitor mention, urgent Teams message, billing issue, champion change, deal hygiene and renewal windows. Each rule has its own autonomy level (Auto, Draft or Alert). The agent logs every action with a reason, writes a daily digest, and never sends anything to a customer without my approval.
- **Multi-location accounts, down to the user.** A global Account and Location filter scopes every tab to one site or a group of sites. Usage breaks down by account, location, department and named user, so I can see which branch is slipping and which power user went quiet.
- **Renewal readiness.** Eight things every renewal needs, each with a "done by" point counting down from 120 days, plus forecast calls with reasons, price uplift tracking and a churn and downsell log.
- **Notepad and Initiatives.** A notepad on the Focus tab turns quick notes into suggested tasks, risks and expansion signals at end of day. An Initiatives tab tracks internal projects with milestones, linked tasks and sponsor updates.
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
| **Focus** | What do I do today? Manager report for approval, meetings and inbox, ranked queue, the cross-source triage list, this week's actions, recovery plans, risk and coverage gaps (with the PTO handoff pack), growth |
| **Tasks** | What's due, what's late, and is my day realistic? Top 3, 2-week plan, priority matrix |
| **Initiatives** | Which internal projects am I driving, and are they on track? Milestones, linked tasks, sponsor updates |
| **My KPIs** | Am I on track this quarter? Scorecard, quota and pipeline, commission, activity |
| **Book Overview** | How healthy is my book? ARR by tier, health mix, health vs. renewal timing, and account news and alerts |
| **Renewals** | What's renewing, when, and how risky is it? Readiness, forecast calls, contracts and signatures, notice dates and billing |
| **Implementations** | Which launches are on track? Lifecycle and Gross Time to Launch, UAT, hypercare, add-on launches, risks and integrations |
| **Health & Usage** | Who's adopting, who's slipping, and which features are underused? By account, location, department and user, plus predicted churn risk |
| **Forecast & Pipeline** | GRR/NRR forecast, whitespace by product, every expansion opportunity, deal hygiene and the CSQLs I've handed to Sales |
| **Adoption vs Plan** | Is usage meeting the targets customers agreed to in their success plan? Training and certification from Skilljar |
| **Adoption Programs** | Which programs are running, where each account stands, who to enroll next, and what's working |
| **Success Plans** | Plan status, milestones, measured goals and the next step for every account |
| **NPS** | Sentiment trends, detractors to follow up, promoters to ask for references |
| **Support & Jira** | Open engineering tickets, ticket spikes and trends, Intercom conversations and PagerDuty incidents by account |
| **Automations** | CTAs, email and in-app nudges, coverage by account and the agent's automations |
| **EBR / QBR** | Which business reviews to schedule, prioritized by churn risk |
| **Stakeholders** | Executive, manager and end-user coverage, the multi-threading score and Sales Navigator changes for each account |
| **AI Impact** | What is the AI doing for my book? Hours saved, workflow quality, impact by account, agent accuracy and the improvement log |
| **Data Sources** | Where every number comes from, and when each source last synced |
| **Settings** | How the engine and the agent behave: actions, agent automations and skills, plays, rules, schedule, goals, tone and sources |

## Screenshots

| Triage: one list from every source, deduplicated | Weekly manager report for approval |
|---|---|
| ![Triage](screenshots/triage.png) | ![Manager report](screenshots/manager-report.png) |

| Monday news brief | Multi-threading score |
|---|---|
| ![News and alerts](screenshots/news-alerts.png) | ![Multi-threading](screenshots/multithread.png) |

| Sales Navigator alerts | Deal hygiene |
|---|---|
| ![Sales Navigator](screenshots/salesnav.png) | ![Deal hygiene](screenshots/deal-hygiene.png) |

| Contracts and signatures | Billing |
|---|---|
| ![DocuSign](screenshots/docusign.png) | ![Billing](screenshots/billing.png) |

| Intercom conversations | Incidents |
|---|---|
| ![Intercom](screenshots/intercom.png) | ![Incidents](screenshots/incidents.png) |

| Success plan goals | Skilljar training |
|---|---|
| ![Goal tracker](screenshots/goal-tracker.png) | ![Skilljar](screenshots/skilljar.png) |

| PTO handoff pack | One page per account |
|---|---|
| ![PTO handoff](screenshots/pto-handoff.png) | ![PTO page](screenshots/pto-page.png) |

| Agent accuracy | Data freshness |
|---|---|
| ![Agent accuracy](screenshots/agent-accuracy.png) | ![Data freshness](screenshots/data-freshness.png) |

| AI Impact: hours saved and time per account | AI workflows and quality |
|---|---|
| ![AI Impact](screenshots/ai-impact.png) | ![AI workflows](screenshots/ai-workflows.png) |

| Recovery plans | A recovery plan on the account |
|---|---|
| ![Recovery plans](screenshots/recovery-plans.png) | ![Recovery plan](screenshots/recovery-drawer.png) |

| Predictive churn model | Risk memo |
|---|---|
| ![Predicted risk](screenshots/predicted-risk.png) | ![Risk memo](screenshots/risk-memo.png) |

| Launch lifecycle and Gross Time to Launch | Hypercare |
|---|---|
| ![Launch lifecycle](screenshots/launch-lifecycle.png) | ![Hypercare](screenshots/hypercare.png) |

| CSQLs handed to Sales | Add-on launches |
|---|---|
| ![CSQLs](screenshots/csqls.png) | ![Add-on launches](screenshots/addon-launches.png) |

| The agent: automations and autonomy | Renewal readiness |
|---|---|
| ![Agent](screenshots/agent-settings.png) | ![Renewal readiness](screenshots/renewals-readiness.png) |

| Usage by location | Usage by named user |
|---|---|
| ![Usage by location](screenshots/usage-by-location.png) | ![Usage by user](screenshots/usage-by-user.png) |

| Initiatives |  |
|---|---|
| ![Initiatives](screenshots/initiatives.png) |  |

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
- Data sources modeled: Salesforce, Gainsight, NetSuite, Pendo, Jira, Gong, Smartsheet, Gmail, Google Calendar, Microsoft Teams, Intercom, PagerDuty, LinkedIn Sales Navigator, DocuSign, Google Alerts and Skilljar.
- An agent layer built on Claude Code: a code-first sweep finds changes, and Claude is called only for judgment through a library of 21 skills (email and message triage, meeting briefs, renewal prep, billing follow-up, incident comms, champion change, deal hygiene, daily digest, Monday news scan, Friday manager report, PTO handoff). Settings is the agent's rulebook.

## About
Built by **James Fisher**: Customer Success, retention, adoption and account growth.

Want to see it live? Reach out on [LinkedIn](https://www.linkedin.com/in/james-m-fisher) for a walkthrough.

© 2026 James Fisher. All rights reserved. See [LICENSE](LICENSE).
