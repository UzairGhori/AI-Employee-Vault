# Templates

> Standardized, reusable markdown templates for all vault documents.

## Purpose

This folder contains the **official templates** that ensure consistency, completeness, and traceability across all vault documents. The AI Employee and human operator must use these templates when creating new files in the vault.

## Available Templates

| #  | Template                     | Use Case                                      | Used In               |
| -- | ---------------------------- | --------------------------------------------- | ---------------------- |
| 1  | `Task_Template.md`           | Create new tasks with full context and scope   | `/Needs_Action`        |
| 2  | `Plan_Template.md`           | Draft structured execution plans               | `/Plans`               |
| 3  | `Approval_Template.md`       | Submit plans for human review and decision      | `/Pending_Approval`    |
| 4  | `Log_Template.md`            | Record daily activity, decisions, and errors    | `/Logs`                |
| 5  | `Weekly_Report_Template.md`  | Summarize weekly performance and metrics        | `/Logs`                |

## Usage Rules

- Every new file created in the vault **must** be based on the appropriate template
- Do not modify templates directly — copy them to the target folder and fill in the fields
- Templates are versioned — check the version field before use
- If a template does not exist for a new document type, request one before creating ad-hoc files

---

*Governed by [SYSTEM_RULES.md](../SYSTEM_RULES.md) and [TASK_PROCESSING_WORKFLOW.md](../TASK_PROCESSING_WORKFLOW.md).*
