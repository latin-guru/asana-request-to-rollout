# Phoenix Airlines: From Request to Rollout

An Asana case study that follows one idea from the front door to the whole company: a request form with branching logic, approvals and automations, an approved project with dependencies, a pilot and training plan, and workspace governance underneath, all tied together in one portfolio with goals.

## 60-second summary

- **What it is:** one connected Asana workspace design for a fictional company, **Phoenix Airlines**: four linked projects, one portfolio, and five goals.
- **Who it's for:** operations, PMO and Asana admin teams who want a repeatable path from "someone has an idea" to "the whole company is using the new way of working."
- **What it shows:** workflow automation, intake and approvals, forms with branching logic, task dependencies (including across projects), templates, a rollout and training plan, workspace governance, and portfolio and goal tracking.
- **Where it stands (please read this part):**
  - This is a certification capstone that I expanded on my own, by combining my Asana Workflow Specialist capstone projects with my Asana Admin capstone into one story.
  - Phoenix Airlines is fictional. **No pilot has run** and nobody has been trained.
  - The automations have fired only on a few **[Sample]** requests that I created to show each path. Nothing real has gone through them.
  - Goals sit at **0%**. The "40% faster intake" figure is a **target**, not a result.
  - Budgets and effort hours are sample or planning figures, not measured numbers.
  - I used Asana's AI for rules and AI Studio, plus general AI assistants for descriptions and summaries, to work more efficiently (see "Working with AI").

## Credentials behind this work

All three are from Asana Academy:

- Asana Foundations Skill Badge, completed November 18, 2026 ([credential](https://certifications.asana.com/6e6daa71-1caf-45f8-a996-fd5b24508d6a#acc.7GZziTdv))
- Asana Administrator Certificate, completed December 4, 2026 ([credential](https://certifications.asana.com/50cf6cb2-c5f7-4757-95ef-6d5bec16cde0))
- Asana Workflow Specialist Certificate, completed December 4, 2026 ([credential](https://certifications.asana.com/e611be2f-33c9-46ef-9515-78fde1d4744c))


## The story in one picture

```
Request form  ->  Approvals and rules  ->  Approved project  ->  Pilot and training  ->  Company-wide launch
 (Intake)            (Intake)               (Biometric)            (Rollout)               (Rollout)
                                 \_______________  Workspace Governance  _______________/
```

The **Phoenix Airlines Operations** portfolio holds all four projects, and a parent goal with four subgoals connects the work to what the company wants to achieve.

![Phoenix Airlines Operations portfolio with the four linked projects](docs/screenshots/workflow-01-portfolio.png)

![Parent goal with four subgoals, all at 0%](docs/screenshots/workflow-02-goals.png)

| Project | Job it does |
| --- | --- |
| **Phoenix Airlines: Project Intake & Approval** | One front door for project requests: form, routing, approvals, and clear paths for yes and no |
| **Phoenix Airlines: Biometric Boarding Initiative** | The example project that an approved request becomes, with a critical path and cross-project links |
| **Phoenix Airlines: Workflow Rollout & Socialization** | The plan for getting teams to use the new workflow: pilot, five touchpoints, two weeks of training, a feedback form |
| **Phoenix Airlines: Workspace Governance** | The admin plan underneath it all: structure, security, onboarding, recurring audits |

## Chapter 1: Intake and approvals

### The problem

When requests arrive by email and chat, nobody can tell what was asked, whether it fits company goals, whether anyone has the capacity to lead it, or why it was turned down.

### How it's designed

Requests come in through the **Phoenix Airlines Project Request Form**, which is available only inside the organization. Each submission becomes a task in the first section, **New Request**, and moves through five stages: New Request, Assigned, In Review, Resource/Approval, Completed.

The form uses **branching logic** so requesters only see questions that apply:

- **Goal Alignment** asks which strategic goal the request supports and what PM capacity is needed (Yes), or why an exception should be considered (No).
- **Request Type = New Technology** asks whether it will handle passenger data and which systems or vendors are involved.
- **Request Type = Compliance & Security** asks which regulation or policy applies.
- **Department = Other** asks which department.
- Every request also answers "What problem does this solve?", gives a department, a request type, a rough budget estimate and a target launch date.

![The request form editor, showing branching questions](docs/screenshots/workflow-04-intake-form-branching.png)

Custom fields keep the board filterable: Goal Alignment, PM Available, Request Status, Department, Request Type and Est. Budget.

![Intake board with the five stages and four sample requests](docs/screenshots/workflow-03-intake-board.png)

### The rules

Five rules are active:

1. **Route new form requests** to the owner, move them to Assigned, set Request Status to Pending Review, and set the due date to three days out.
2. **Reject request when Goal Alignment is set to No.** Sets Request Status to Rejected, comments "Request rejected: does not meet strategic goal alignment," and moves the task to Completed.
3. **Reject request when no PM is available.** Same pattern, with the comment "Request rejected: no PM currently available for resourcing."
4. **Mark approved requests complete and notify the team.** When the approval status is Approved, it sets Request Status to Approved, moves the task to Completed, and comments.
5. **Hand off approved request to the Biometric project.** When Request Status becomes Approved, the task is added to the Biometric Boarding Initiative project.

![The five rules in Intake](docs/screenshots/workflow-05-intake-rules.png)

![Rule: reject when Goal Alignment is No](docs/screenshots/workflow-06-rule-goal-no.png)

One design note I want to be clear about: **both "no" paths reject the request. Neither one waits.** A request that fails the goal check, or has no project manager available, is closed with a clear comment so the requester knows where they stand and can resubmit.

Two **approval** tasks handle the yes path: *Approve Project Request* and *Approve PM Resourcing*. A task template for the first one keeps the decision step consistent.

![Approval task template](docs/screenshots/workflow-08-approval-template.png)

### The sample requests

To show each path, I created four tasks that start with **[Sample]**. Each one says "SAMPLE DATA" in its description, and the budget figures on them are made up.

| Sample request | Path it shows |
| --- | --- |
| Biometric boarding and security initiative | Approved, then handed to the Biometric project |
| Lobby digital signage refresh | Goal Alignment = No, rejected by the rule |
| Gate agent shift-swap tool | Goal Alignment = Yes, PM Available = No, rejected by the rule |
| Baggage status notification update | Just submitted, Pending Review |

The two rejection rules did fire on the signage and shift-swap samples (the rules list shows "last run"), and you can see the rule's comment on the task. The approval rule, the hand-off rule and the routing rule have not run; the approved sample was set up directly to show the end state.

![A declined sample request with the rule's comment](docs/screenshots/workflow-07-sample-declined.png)

## Chapter 2: From approved request to project plan (Biometric Boarding Initiative)

In the story, an approved request becomes **Phoenix Airlines: Biometric Boarding Initiative**, a phased plan for facial recognition and fingerprint check-in and boarding: kickoff, preparation (vendor selection, regulatory compliance, infrastructure assessment), and implementation (hardware, software integration, testing).

- **Dependencies** model the real order of work. Research waits on kickoff, vendor selection on research, and procurement waits on three things at once: the vendor selected, regulatory compliance confirmed, and infrastructure readiness assessed.
- **Milestones** mark each gate, such as vendor selected, regulatory compliance confirmed and successful completion of testing.
- **Fields** make the plan readable: Priority, Status, Risk Level, Effort (hours) and Owner Role. Priority has a written rule: High means the task blocks the critical path, Medium supports the plan or marks a gate.
- **Three rules** add comments when a critical-path task completes, when a milestone is reached, and when a task is due in two days.
- A **Vendor evaluation** task template gives vendor research a consistent checklist: security and privacy, accuracy and accessibility, integration fit, cost estimate, reference check.
- **Timeline** and **List** views show the same plan two ways.

Effort hours are planning estimates, not tracked time.

![Biometric timeline with dependencies](docs/screenshots/workflow-09-biometric-timeline.png)

![Biometric list with Priority, Risk Level, Effort and Owner Role](docs/screenshots/workflow-10-biometric-fields.png)

![Procurement task waiting on three prerequisites](docs/screenshots/workflow-11-biometric-dependencies.png)

### Linked across projects

The projects talk to each other. The Biometric **kickoff meeting waits on the approved sample request** in Intake, so the plan cannot start before the decision is made.

![Kickoff task blocked by the approved request in the Intake project](docs/screenshots/workflow-12-cross-project-link.png)

## Chapter 3: Rollout and socialization

**Phoenix Airlines: Workflow Rollout & Socialization** is the plan for getting teams to actually use the new workflow. It is planned for **December 7 to 18, 2026**, and it has not run.

- **Pilot:** a small cross-functional group tries the Intake workflow first.
- **Five touchpoints:** (1) Pre-Pilot Alignment with Leadership and Pilot Champions, (2) Pilot Kickoff and Live Walkthrough, (3) Mid-Pilot Check-In and Feedback Pulse, (4) Pre-Rollout Readiness and Conventions Announcement, (5) Org-Wide Launch and Ongoing Support Channels.
- **Training:** a two-week, role-based plan. Week 1 is a getting-started video series and a team member learning path. Week 2 is a team leader path, an admin path, and a live practice lab.
- **Fields:** Rollout Week, Audience and Channel make every touchpoint and training item filterable.
- **Dependencies:** touchpoints run in order, the **Pilot launched** milestone waits on the kickoff touchpoint, the scope and the pilot responsibilities, and **Pilot complete** waits on the pilot run and the practice lab.
- **Conventions** (when to create what, assigning tasks, naming, due dates) live in the project brief.
- **A task template** called *Learning path assignment* keeps the training assignments consistent.

![Rollout list with Rollout Week, Audience and Channel](docs/screenshots/workflow-13-rollout-fields.png)

### Launch waits on governance

The **Org-wide launch** milestone depends on Touchpoint 5 and on two milestones from the Governance project: *Security baseline complete* and *Onboarding flow live*. The company-wide launch can't be marked ready until the workspace foundations are.

![Org-wide launch milestone and its dependencies](docs/screenshots/workflow-14-rollout-launch-dependencies.png)

### Collecting feedback

A **Pilot Feedback Form** is set up for the touchpoints. It asks which touchpoint the response is about and how it went (1 to 5). A low score (1, 2 or 3) opens a required follow-up, "What should change first?", so the team gets something concrete to act on. No feedback has been collected, because no pilot has run.

![Pilot Feedback Form with branching on the rating](docs/screenshots/workflow-15-rollout-feedback-form.png)

The pilot's success criteria in the project are written as **targets**, not results, and so is the 40% intake goal in Chapter 5.

## Chapter 4: Workspace Governance

Underneath the workflow is **Phoenix Airlines: Workspace Governance**. It is my Asana Admin capstone, **Ongoing Admin Best Practices Checklist**, brought into the same portfolio. It keeps the workspace organized and secure with scheduled, prioritized, evidence-backed admin work.

> The screenshots in this chapter come from the original Admin capstone project, which Workspace Governance is a copy of. They are shown as captured.

**What it contains**

- Four work areas: Org Size & Structure, Data Sensitivity & Security, User Onboarding & Training, Proactive Audits & Governance.
- Milestones for each area, plus an **Admin Request Intake** section where requests land, with a clearly labeled sample item.
- Subtasks and dependencies that capture real order: for example, the onboarding flow is tested before it is enabled, and the security baseline milestone stays blocked until the first three security checks are done.
- Seven custom fields: Priority, Status, Admin Area, Cadence, Risk Level, Effort (hours), Evidence Link.
- **Three rules.** *Due-today escalation* (Asana has no true "overdue" trigger, so the rule fires when a check is due today and sets Status to At risk), *Completion evidence reminder* (asks for the Evidence Link when a task is completed), and *Intake routing* (sets priority, assignee, status and a due date for new admin requests).
- An **Admin Request Form**, available inside the workspace only, that submits to Admin Request Intake.
- Three task templates: Quarterly security review, License audit, Onboarding template review.

None of the checks has been run and these rules have not fired.

| List view (fields) | Milestones and intake | Overview |
| --- | --- | --- |
| ![The checklist in List view, with seven custom fields](docs/screenshots/list-view-fields.png) | ![Milestones and the Admin Request Intake section](docs/screenshots/list-view-milestones-intake.png) | ![Project description and On track status update](docs/screenshots/overview.png) |
| **Timeline** | **Task detail** | **Escalation rule** |
| ![Timeline of the December setup work, with dependency lines](docs/screenshots/timeline.png) | ![A security check with fields, subtasks, and a blocking milestone](docs/screenshots/task-detail-verify-sso.png) | ![Rule that sets Status to At risk when a check is due today](docs/screenshots/rule-due-today-escalation.png) |
| **Evidence reminder** | **Task template** | **Q1 2027 goal** |
| ![Rule that asks for an Evidence Link when a task is marked complete](docs/screenshots/rule-completion-evidence.png) | ![Quarterly security review task template](docs/screenshots/task-template-quarterly-security-review.png) | ![Goal at 0% completion for Q1 2027](docs/screenshots/goal.png) |

The original **Workspace Administration** portfolio, with the checklist project:

![Workspace Administration portfolio with the checklist project](docs/screenshots/portfolio.png)

## Chapter 5: Portfolio and goals

The **Phoenix Airlines Operations** portfolio holds the four projects in story order so status, progress and dates are visible in one place. A parent goal, **Phoenix Airlines Operations: one governed workflow from request to rollout**, has four subgoals, each connected to its project:

| Subgoal | Connected project |
| --- | --- |
| Cut project intake turnaround by 40% | Project Intake & Approval |
| Launch biometric boarding by May 2027 | Biometric Boarding Initiative |
| Roll out Asana workflows to Phoenix Airlines teams by December 18, 2026 | Workflow Rollout & Socialization |
| Keep the Phoenix Airlines workspace secure and well-governed | Workspace Governance |

All goals are at **0%** with no status, which matches a plan that has been set up and not yet carried out. The 40% figure and the dates are targets set for this scenario. Asana's goal periods only come in fiscal halves and quarters, so the periods are approximations of the planned dates.

## How it would run

1. A teammate submits the request form. Branching questions collect what the PM needs.
2. The routing rule assigns it, sets Pending Review and a due date.
3. If it misses a goal or has no PM, the matching rule rejects it with a comment. Otherwise it moves through the two approvals.
4. Approved requests are handed to a project, like Biometric Boarding Initiative, whose kickoff is unblocked by the approval.
5. The rollout plan takes the workflow through a pilot, five touchpoints and two weeks of training, collecting feedback through the form.
6. The company-wide launch waits for the governance milestones, then goal progress and the portfolio update as tasks are completed.

## Skills shown

- Workflow automation: rules for routing, rejection, approval, hand-off, escalation and completion follow-through
- Intake design: forms with branching logic mapped to custom fields and sections
- Approvals: approval tasks and approval templates
- Dependencies and critical-path planning, including dependencies across projects
- Templates for repeatable work
- Rollout planning: pilot design, communication cadence, role-based training, feedback collection
- Governance: structure, security, onboarding and recurring audits for an Asana workspace
- Portfolio and goal tracking: a portfolio, a parent goal and four subgoals
- Using AI (Asana AI, AI Studio and general AI assistants) to work more efficiently
- Honest planning: sample data labeled as sample, targets labeled as targets

## Working with AI

The Workflow Specialist certificate covers planning and process mapping, building and automating in Asana, AI optimization (using AI features to streamline and improve workflows), tracking and reporting, and change management and rollout. This build puts each of those into practice, and the AI piece in particular. I used AI throughout the build, both Asana's own AI and general AI assistants, and it made me more efficient. I also completed Asana's *Asana for Agentic Work Management* course in November 2026.

Where AI came in:

- **Automations and rules:** I used Asana's AI to help shape the rules that route, approve, reject and hand off requests, then checked each rule's trigger, conditions and actions myself.
- **AI Studio:** I used Asana AI Studio while building the workflows to explore how AI steps can take routine work off people's plates.
- **Descriptions and summaries:** I used general AI assistants (large language models such as Gemini and Grok) to draft task descriptions and summaries, then edited them so they matched the build.

What that means in plain terms:

- AI helped with the drafting and refining. The design decisions, the rules, the dependencies and the review were mine.

## What this is, and what it isn't

- It is a designed, working Asana setup that I built and expanded from my certification capstones.
- It is not a live airline process. Phoenix Airlines is fictional.
- It has no real users, no pilot results and no measured outcomes. The only automation activity came from [Sample] tasks created to demonstrate the paths.

## License

Showcase license, view only: see [`LICENSE`](LICENSE). You may read this case study to evaluate the work.

Built by Kevin Gaviria. [Connect on LinkedIn](https://www.linkedin.com/in/kevin-gaviria)
