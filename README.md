# Asana Workspace Administration

A living governance checklist for running an Asana workspace well: structure, security, onboarding, and recurring audits, with fields, automations, a request form, and a Q1 goal so the work stays scheduled and easy to follow.

## 60-second summary

- **What it is:** an Asana project, **Ongoing Admin Best Practices Checklist**, that turns admin responsibilities into scheduled, prioritized, evidence-backed work.
- **Who it's for:** workspace admins and operations teams who want a clear, repeatable way to keep a workspace organized and secure.
- **What it shows:** four work areas, seven custom fields, subtasks, dependencies, milestones, a written project brief, three rules, an internal request form, three task templates, a Q1 2027 goal, and a portfolio.
- **Where it stands:** this is a plan I designed and set up in my own Asana workspace as the capstone for my Asana Admin certification. The checks are scheduled on the calendar. They have not been run yet, and the rules have not fired yet.

## Screenshots

| List view (fields) | Milestones and intake | Overview |
| --- | --- | --- |
| ![The checklist in List view, with seven custom fields](docs/screenshots/list-view-fields.png) | ![Milestones and the Admin Request Intake section](docs/screenshots/list-view-milestones-intake.png) | ![Project description and On track status update](docs/screenshots/overview.png) |
| **Timeline** | **Task detail** | **Escalation rule** |
| ![Timeline of the December setup work, with dependency lines](docs/screenshots/timeline.png) | ![A security check with fields, subtasks, and a blocking milestone](docs/screenshots/task-detail-verify-sso.png) | ![Rule that sets Status to At risk when a check is due today](docs/screenshots/rule-due-today-escalation.png) |
| **Evidence reminder** | **Task template** | **Q1 2027 goal** |
| ![Rule that asks for an Evidence Link when a task is marked complete](docs/screenshots/rule-completion-evidence.png) | ![Quarterly security review task template](docs/screenshots/task-template-quarterly-security-review.png) | ![Goal at 0% completion for Q1 2027](docs/screenshots/goal.png) |

The **Workspace Administration** portfolio holds this project, currently on track with 0% of tasks complete:

![Workspace Administration portfolio with the checklist project](docs/screenshots/portfolio.png)

## The problem

Admin work is easy to postpone when it lives in a document or in someone's memory. Team names drift, guest access piles up, onboarding details go stale, and quarterly reviews slip because nobody can see what is due, what depends on what, or whether a check was actually finished.

I wanted a single place in Asana where those responsibilities are visible, dated, and ready to run — and where a finished check leaves a trail of evidence.

## How it's designed

The project is organized into four sections that match the work an admin owns:

- **Org Size & Structure** — team naming, official teams, and license alignment
- **Data Sensitivity & Security** — SSO and 2FA, guest access and offboarding, approved apps and tokens, and a quarterly security checkup
- **User Onboarding & Training** — a custom welcome screen and default team, a tested onboarding flow, and a scheduled review
- **Proactive Audits & Governance** — recurring license and structure audits, quarterly security and governance reviews, and template feedback

Two more sections keep the plan easy to scan:

- **Milestones** mark when a whole area is in place: org structure standards set (December 15, 2026), security baseline complete (December 18), onboarding flow live (December 18), and the Q1 2027 governance review complete (March 15, 2027).
- **Admin Request Intake** is where new requests land, with a clearly labeled sample item so the path is obvious.

Every original check has a few subtasks, so the work is concrete enough for someone else to pick up. Dependencies capture the real order: for example, official teams are endorsed after naming standards are set, the onboarding flow is tested before it is enabled, and the security baseline milestone stays blocked until the first three security checks are done.

Seven custom fields keep the list filterable and honest:

| Field | What it is for |
| --- | --- |
| Priority | What should be handled first (Low, Medium, High) |
| Status | Whether the work is On track, At risk, or Off track |
| Admin Area | Structure, Security, Onboarding, or Governance |
| Cadence | Once, Monthly, Quarterly, or Annual |
| Risk Level | What it costs to skip the check (Low, Medium, High, Critical) |
| Effort (hours) | A planning estimate, not a measured result |
| Evidence Link | A place to attach the report, screenshot, or doc when the check is done |

The project description spells out the purpose, scope, cadence, and how to use each field. A project Page holds a six-point brief of the same program. The current status update is **On track**, titled "Admin governance plan: baseline set up."

## Automation, the request form, and templates

Three rules are active. They are set up and ready; they have not run yet, because the events they wait for have not happened.

1. **Due-today escalation.** Asana does not offer a true "overdue" trigger, so this rule fires when a check's due date is today. It sets Status to At risk and adds a comment asking for a new date. The rule is named Overdue escalation, and the comment uses that same language, but the trigger itself is "due today."
2. **Completion evidence reminder.** When a task is marked complete, the rule comments: "Please add the Evidence Link (report, screenshot or doc) for this check."
3. **Intake routing.** When a task is moved into Admin Request Intake, the rule sets Priority to Medium, assigns the work, sets Status to On track, and sets the due date to five days after the rule runs.

The **Admin Request Form** is published inside the workspace, so teammates can submit a request without a public link. Submissions go to Admin Request Intake. The form asks what they need (the task name), their email address, which area it belongs to, how urgent it is, which team or project is involved, the details, and when it is needed.

Three task templates keep recurring work consistent:

- **Quarterly security review** — Security, Quarterly, High, 4 hours, with subtasks for authentication, configuration drift, guest and app policies, Asana AI settings, breach-response readiness, and logging the result
- **License audit** — Structure, Quarterly, Medium, 4 hours
- **Onboarding template review** — Onboarding, Quarterly, Low, 2 hours

## Goal and portfolio

A Q1 2027 goal, **Maintain a secure, well-governed Asana workspace**, is connected to this project. Progress is the percent of connected project tasks that are complete. It is at 0% today, which matches a plan that has been set up and not yet executed.

The **Workspace Administration** portfolio holds this project only, so the status, task progress, and dates are easy to see in one place.

## How a cycle would run

1. Complete the December baseline checks in order, following the dependencies, and attach evidence as each one finishes.
2. When a milestone's blocking work is done, mark the milestone complete.
3. Use the task templates to start each recurring monthly or quarterly review.
4. New requests arrive through the form, land in Admin Request Intake, and are routed automatically.
5. If a check is due today and still open, the escalation rule flags it. If a check is closed without an evidence link, the reminder rule asks for one.
6. Goal progress and the portfolio update as tasks are completed, through the end of Q1 2027.

## Skills shown

- Asana administration: project structure, custom fields, dependencies, milestones, and a clear written brief
- Automation: rules for due-date escalation, completion follow-through, and intake routing
- Intake design: a workspace-published form mapped to fields and a dedicated section
- Reusable process: task templates for recurring reviews
- Goal and portfolio tracking
- Security and governance awareness: SSO and 2FA, guests and offboarding, apps and tokens, AI settings, and license hygiene
- Honest planning: scheduled work and evidence placeholders, without claiming results from audits that have not been run

## License

Showcase license, view only: see [`LICENSE`](LICENSE). You may read this case study to evaluate the work.

Built by Kevin Gaviria. [Connect on LinkedIn](https://www.linkedin.com/in/kevin-gaviria)
