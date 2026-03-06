# AI Employee Vault — Bronze Tier

> A local, offline task management system where an AI Employee handles planning and execution under human supervision.

---

## What Is This?

The **AI Employee Vault** is a markdown-based workflow system that enables an AI assistant to function as a structured employee. It follows a clear pipeline: tasks come in, plans are drafted, humans approve, and work gets done — all tracked through organized folders and logs.

**Bronze Tier** is the foundational level. It enforces **human-in-the-loop approval** for every action, uses only local files (no cloud or external integrations), and maintains full transparency through logging.

## How It Works

The system follows a **5-stage pipeline**:

```
Needs_Action  -->  Plans  -->  Pending_Approval  -->  Approved  -->  Done
                                                          |
                                                        Logs
```

### Stage-by-Stage Breakdown

| # | Stage              | What Happens                                                  |
|---|--------------------|---------------------------------------------------------------|
| 1 | **Needs Action**   | New tasks are created here. Each task is a markdown file.     |
| 2 | **Plans**          | AI Employee drafts a plan for how to accomplish the task.     |
| 3 | **Pending Approval** | Completed plans are submitted here for human review.        |
| 4 | **Approved**       | Human-approved plans are moved here for execution.            |
| 5 | **Done**           | Completed or rejected work is archived here with final status.|

### Supporting Folders

| Folder        | Purpose                                                        |
|---------------|----------------------------------------------------------------|
| **Logs**      | Chronological record of all AI Employee actions and decisions. |
| **Templates** | Reusable markdown templates for tasks, plans, logs, and reports.|

## Folder Structure

```
AI-Employee-Bronze/
|
|-- Needs_Action/          # Tasks requiring attention
|-- Plans/                 # Drafted plans (work in progress)
|-- Pending_Approval/      # Plans awaiting human review
|-- Approved/              # Human-approved plans ready for execution
|-- Done/                  # Archived completed/rejected work
|-- Logs/                  # Activity logs and audit trail
|-- Templates/             # Reusable document templates
|
|-- Dashboard.md           # Real-time overview of vault status
|-- Business_Goals.md      # Goals that guide AI Employee priorities
|-- Company_Handbook.md    # Policies, standards, and context
|-- README.md              # This file
```

## Getting Started

### 1. Define Your Goals

Open `Business_Goals.md` and fill in your company mission, primary goals, and quarterly objectives. The AI Employee references this file to prioritize work.

### 2. Set Up Your Handbook

Open `Company_Handbook.md` and add your company details, communication standards, and any policies the AI Employee should follow.

### 3. Create Your First Task

1. Copy `Templates/Task_Template.md` into the `Needs_Action/` folder
2. Rename it using the convention: `YYYY-MM-DD_Task-Name.md`
3. Fill in the task description, priority, and acceptance criteria

### 4. Let the AI Employee Plan

The AI Employee reads tasks from `Needs_Action/`, drafts a plan in `Plans/`, and moves it to `Pending_Approval/` when ready.

### 5. Review and Approve

Review the plan in `Pending_Approval/`. If it looks good, move it to `Approved/`. If it needs changes, move it back to `Plans/` with feedback.

### 6. Execute and Archive

The AI Employee executes approved plans, logs all actions in `Logs/`, and moves completed work to `Done/`.

## Core Principles

- **Human-in-the-loop:** Nothing executes without human approval
- **Full transparency:** Every action is logged and traceable
- **Local only:** No cloud services, APIs, or external integrations
- **Markdown only:** All files are plain text markdown for portability
- **Structured workflow:** Every task follows the same pipeline

## Bronze Tier Limitations

The Bronze Tier is intentionally constrained for safety and simplicity:

- No automated execution — human approval required at every step
- No external integrations — everything stays local
- No scheduled or background tasks — all work is manually triggered
- Single-operator model — designed for one human + one AI Employee

## Templates Included

| Template                   | Purpose                                     |
| -------------------------- | ------------------------------------------- |
| `Task_Template.md`         | Create new tasks in `Needs_Action/`         |
| `Plan_Template.md`         | Draft plans in `Plans/`                     |
| `Log_Entry_Template.md`    | Record daily activity in `Logs/`            |
| `Weekly_Report_Template.md`| Summarize weekly progress in `Logs/`        |

## Dashboard

Open `Dashboard.md` for a real-time overview of:

- Items in each workflow stage
- Active tasks and their status
- Recent activity feed
- System health check

---

*Built for the GIAIC Hackathon — Quarter 4, 2026.*
