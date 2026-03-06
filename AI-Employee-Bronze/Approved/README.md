# Approved

> Plans that have received human approval and are cleared for execution.

## Purpose

This folder contains plans that have passed human review in `/Pending_Approval` and are now **authorized for the AI Employee to execute**.

## How to Use

1. Human operator moves an approved plan here from `/Pending_Approval`
2. AI Employee picks up approved plans and begins execution
3. Progress updates are logged in `/Logs`
4. Once execution is complete, the file is moved to `/Done`

## Execution Rules

- Execute plans exactly as approved — no scope changes without re-approval
- Log every significant action taken during execution
- If blockers arise, pause and flag the issue in the plan file
- Completed work moves to `/Done` with a final status summary appended

---

*Only human-approved work reaches this stage.*
