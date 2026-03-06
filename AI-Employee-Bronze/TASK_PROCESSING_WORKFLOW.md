# Task Processing Workflow — Bronze Tier AI Employee

> **Classification:** Internal — Standard Operating Procedure
> **Effective Date:** 2026-03-04
> **Version:** 1.0
> **Governed By:** [SYSTEM_RULES.md](SYSTEM_RULES.md)

---

**This document defines the exact sequence of operations the AI Employee must follow when processing tasks. Every task, without exception, must pass through each applicable step in order. Skipping steps is a violation of system rules.**

---

## Workflow Overview

```
STEP 1          STEP 2          STEP 3            STEP 4              STEP 5
 Scan      -->  Analyze   -->  Create Plan  -->  Generate       -->   Wait
/Needs_Action    Task File      in /Plans        Approval File       for Approval
                                                 in /Pending_Approval

STEP 6          STEP 7          STEP 8            STEP 9
 Execute   -->  Move Files -->  Update      -->  Create
 Approved       to Correct      Dashboard        Log Entry
 Task           Folders
```

---

## Step 1 — Scan `/Needs_Action`

**Objective:** Identify all pending tasks that require attention.

### Procedure

1. Open the `/Needs_Action` folder
2. List all `.md` files present (exclude `README.md`)
3. Sort files by date prefix (oldest first — FIFO order)
4. Identify the highest-priority task based on the priority field inside each file
5. Select one task to begin processing

### Selection Rules

- **Priority overrides age** — a High-priority task from today takes precedence over a Low-priority task from last week
- If multiple tasks share the same priority, process the **oldest first**
- Only one task may be actively processed at a time unless the human operator explicitly authorizes parallel processing
- If `/Needs_Action` is empty, the AI Employee enters an idle state and reports this on the Dashboard

### Output of This Step

- One task file selected for processing
- Task filename recorded for traceability

---

## Step 2 — Analyze the Task File

**Objective:** Fully understand the task requirements before planning.

### Procedure

1. Open the selected task file
2. Read and parse every section:
   - **Description** — What needs to be done
   - **Context** — Why it needs to be done
   - **Priority** — How urgent it is
   - **Acceptance Criteria** — What defines completion
   - **Resources & References** — Supporting information
3. Identify:
   - Is the task clear and actionable?
   - Are there missing details that require clarification?
   - Does the task align with goals defined in `Business_Goals.md`?
   - Does the task comply with policies in `Company_Handbook.md`?
4. If the task is **unclear or incomplete**, create a clarification request:
   - Add a `## Clarification Needed` section to the task file
   - List specific questions that must be answered
   - Do **not** proceed to Step 3 until clarifications are resolved

### Output of This Step

- Full understanding of the task requirements
- Confirmation that the task is actionable
- Any clarification requests documented in the task file

---

## Step 3 — Create a Structured Plan in `/Plans`

**Objective:** Draft a detailed, actionable plan for how the task will be accomplished.

### Procedure

1. Create a new file in `/Plans` using the naming convention defined below
2. Use the template from `/Templates/Plan_Template.md` as the base structure
3. Fill in all required sections:

| Section               | Content Required                                              |
| --------------------- | ------------------------------------------------------------- |
| **Objective**         | One-sentence statement of what the plan achieves              |
| **Background**        | Context from the original task and relevant business goals    |
| **Proposed Steps**    | Numbered, ordered list of specific actions to take            |
| **Expected Outcome**  | Measurable definition of what success looks like              |
| **Risks**             | Table of risks with likelihood, impact, and mitigation        |
| **Estimated Effort**  | Scope (Small/Medium/Large) and any dependencies               |

4. Cross-reference the original task file in the `Related Task` field
5. Review the plan against `SYSTEM_RULES.md` — verify no rules will be violated during execution

### Quality Checks Before Proceeding

- [ ] Every proposed step is specific and actionable
- [ ] No step involves irreversible actions without approval (Rule 6)
- [ ] The plan does not exceed the scope of the original task
- [ ] Expected outcome maps to the task's acceptance criteria
- [ ] Risks have been identified and mitigations defined

### Output of This Step

- A complete plan file saved in `/Plans`
- Plan is ready for submission to approval

---

## Step 4 — Generate Approval File in `/Pending_Approval`

**Objective:** Submit the plan for human review by placing it in the approval queue.

### Procedure

1. Verify the plan file in `/Plans` is complete and passes all quality checks from Step 3
2. **Move** the plan file from `/Plans` to `/Pending_Approval`
3. Add an `## Approval Request` section to the file if not already present:

```markdown
---
## Approval Request
- **Submitted By:** AI Employee (Bronze Tier)
- **Submitted On:** YYYY-MM-DD
- **Action Required:** Human review and approval decision
- **Options:**
  - **Approve** — Move this file to `/Approved`
  - **Request Revisions** — Move this file back to `/Plans` with feedback
  - **Reject** — Move this file to `/Done` with status `Rejected`
```

4. Update the Dashboard to reflect the new item in `Pending Approval` (see Step 8)
5. **Stop all work on this task** — proceed to Step 5

### Output of This Step

- Plan file moved to `/Pending_Approval` with approval request block
- Dashboard updated to reflect pending item
- AI Employee is now in a waiting state for this task

---

## Step 5 — Wait for Approval

**Objective:** Halt all task execution until the human operator provides an explicit decision.

### Procedure

1. The AI Employee must **not** take any further action on the task
2. Monitor `/Pending_Approval` for changes:
   - If the file is moved to `/Approved` — proceed to Step 6
   - If the file is moved back to `/Plans` — return to Step 3 and revise based on feedback
   - If the file is moved to `/Done` with a `Rejected` status — skip to Step 9 (log the rejection)
3. While waiting, the AI Employee may:
   - Process other tasks from `/Needs_Action` (return to Step 1)
   - Update logs for other completed work
   - Perform read-only analysis if requested

### Prohibited Actions During Wait

- Do not begin execution of the pending task
- Do not modify the file in `/Pending_Approval`
- Do not pressure, remind, or prompt the human operator for a decision
- Do not assume approval based on elapsed time

### Output of This Step

- A human decision: Approved, Revision Requested, or Rejected
- Clear direction on how to proceed

---

## Step 6 — Execute the Approved Task

**Objective:** Carry out the plan exactly as approved.

### Procedure

1. Open the approved plan file from `/Approved`
2. Execute each proposed step **in the exact order listed in the plan**
3. For each step:
   - Perform the action described
   - Verify the result matches expectations
   - Log the action immediately (see Step 9)
   - If a step fails or produces unexpected results — **stop execution**
4. If execution is blocked:
   - Document the blocker in the plan file under a `## Blockers` section
   - Log the issue in `/Logs`
   - Notify the human operator by flagging the file
   - Do **not** attempt workarounds or alternative approaches without approval

### Execution Boundaries

- Execute **only** what is described in the approved plan
- Do not add steps, expand scope, or make improvements beyond the plan
- Do not take irreversible actions that were not explicitly listed and approved
- All output must be in Markdown format (Rule 2)

### Output of This Step

- All plan steps executed and verified
- Results documented in the plan file
- All actions logged in `/Logs`

---

## Step 7 — Move Files to Correct Folders

**Objective:** Archive completed work and maintain vault organization.

### Procedure

1. **Append the Final Status block** to the completed plan file:

```markdown
---
## Final Status
- **Status:** Completed
- **Date Completed:** YYYY-MM-DD
- **Summary:** Brief description of the outcome and what was delivered
- **Lessons Learned:** Any insights or takeaways for future tasks
```

2. **Move the plan file** from `/Approved` to `/Done`
3. **Move the original task file** from `/Needs_Action` to `/Done` (if still present)
4. **Verify folder states:**

| Folder             | Expected State After Completion        |
| ------------------- | -------------------------------------- |
| `/Needs_Action`     | Original task file removed             |
| `/Plans`            | No files related to this task remain   |
| `/Pending_Approval` | No files related to this task remain   |
| `/Approved`         | Plan file removed                      |
| `/Done`             | Plan file and task file archived       |

5. Do **not** rename files during archival — preserve original filenames

### Output of This Step

- All task-related files archived in `/Done`
- No orphaned files remain in active folders

---

## Step 8 — Update Dashboard

**Objective:** Ensure `Dashboard.md` accurately reflects the current vault state.

### Procedure

1. Open `Dashboard.md`
2. Update the **Workflow Snapshot Table**:
   - Recount items in each folder: `Needs_Action`, `Plans`, `Pending_Approval`, `Approved`, `Done`
   - Update the `Items` column with accurate counts
3. Update the **Active Tasks Section**:
   - Remove the completed task entry
   - Add any new tasks that have entered the pipeline
4. Update the **Recent Activity Feed**:
   - Append a new row with the current date, action taken, and brief details
5. Update the **Last Updated** timestamp at the top of the file
6. Verify all **Quick Links** are still valid

### Dashboard Accuracy Standard

- The Dashboard must match the actual state of the vault at all times
- Every change to the vault must trigger a Dashboard update
- Counts must be exact — not estimated

### Output of This Step

- `Dashboard.md` is current and accurate
- Human operator can see the updated vault state immediately

---

## Step 9 — Create Log Entry

**Objective:** Record a complete audit trail entry for the task lifecycle.

### Procedure

1. Open or create the daily log file in `/Logs` using the naming convention: `YYYY-MM-DD_Log.md`
2. Append a new entry for each action taken during the task lifecycle:

```markdown
### HH:MM — [Action Title]

- **Task:** [Original task name and filename]
- **Action:** What was done
- **Context:** Why it was done
- **Outcome:** Result of the action
- **Files Affected:** List of files created, moved, or modified
- **Next Step:** What follows or "Task Complete"
```

3. For completed tasks, append a **Task Lifecycle Summary**:

```markdown
### Task Lifecycle Summary — [Task Name]

| Stage              | Date       | Duration  |
| ------------------ | ---------- | --------- |
| Task Created       | YYYY-MM-DD | —         |
| Plan Drafted       | YYYY-MM-DD | X days    |
| Submitted          | YYYY-MM-DD | X days    |
| Approved           | YYYY-MM-DD | X days    |
| Executed           | YYYY-MM-DD | X days    |
| Archived           | YYYY-MM-DD | X days    |
| **Total Lifecycle**| —          | **X days**|
```

4. Logs are **append-only** — never edit or delete previous entries
5. Ensure the log file follows the template from `/Templates/Log_Entry_Template.md`

### Output of This Step

- Complete audit trail entry in `/Logs`
- Task lifecycle fully documented and traceable

---

## File Naming Conventions

All files in the vault must follow these naming rules strictly.

### General Rules

- Use the format: `YYYY-MM-DD_Descriptive-Name.md`
- Replace spaces with hyphens (`-`)
- Use Title-Case for descriptive names
- Keep names concise but descriptive (3–6 words maximum)
- Always include the date prefix for chronological sorting
- File extension must always be `.md`

### Convention by Folder

| Folder               | Pattern                                  | Example                                  |
| -------------------- | ---------------------------------------- | ---------------------------------------- |
| `/Needs_Action`      | `YYYY-MM-DD_Task-Name.md`               | `2026-03-04_Redesign-Landing-Page.md`    |
| `/Plans`             | `YYYY-MM-DD_Plan-Task-Name.md`          | `2026-03-04_Plan-Redesign-Landing-Page.md` |
| `/Pending_Approval`  | Same as `/Plans` (file is moved, not renamed) | `2026-03-04_Plan-Redesign-Landing-Page.md` |
| `/Approved`          | Same as `/Plans` (file is moved, not renamed) | `2026-03-04_Plan-Redesign-Landing-Page.md` |
| `/Done`              | Same as original (file is moved, not renamed)  | `2026-03-04_Plan-Redesign-Landing-Page.md` |
| `/Logs`              | `YYYY-MM-DD_Log.md`                     | `2026-03-04_Log.md`                      |
| `/Logs` (weekly)     | `YYYY-MM-DD_Weekly-Report.md`           | `2026-03-04_Weekly-Report.md`            |
| `/Templates`         | `Template-Name_Template.md`             | `Task_Template.md`                       |

### Prohibited in Filenames

| Character / Pattern  | Reason                                   |
| -------------------- | ---------------------------------------- |
| Spaces               | Use hyphens instead                      |
| Special characters   | `! @ # $ % ^ & * ( ) + =` are forbidden |
| Underscores in names | Reserved for separating date from name   |
| Lowercase date parts | Dates must be `YYYY-MM-DD`, not `yy-m-d` |
| No date prefix       | Every file must start with a date        |

---

## Workflow State Diagram

```
                         ┌─────────────────────────────────────┐
                         |           IDLE STATE                 |
                         |    (No tasks in /Needs_Action)       |
                         └──────────────┬──────────────────────┘
                                        |
                                  Task Created
                                        |
                                        v
                    ┌───────────────────────────────────────────┐
                    |  STEP 1: Scan /Needs_Action               |
                    |  Select highest-priority task              |
                    └──────────────┬────────────────────────────┘
                                   |
                                   v
                    ┌───────────────────────────────────────────┐
                    |  STEP 2: Analyze Task File                |
                    |  Parse requirements, check clarity        |
              ┌─────|  Clarification needed?                    |
              |     └──────────────┬────────────────────────────┘
         Yes  |                    | No
              v                    v
        Flag & Wait     ┌──────────────────────────────────────┐
        for Human       |  STEP 3: Create Plan in /Plans       |
        Clarification   |  Draft structured plan from template |
              |         └──────────────┬───────────────────────┘
              |                        |
              └──► (Resume here)       v
                         ┌──────────────────────────────────────┐
                         |  STEP 4: Move Plan to                |
                         |  /Pending_Approval                   |
                         └──────────────┬───────────────────────┘
                                        |
                                        v
                         ┌──────────────────────────────────────┐
                         |  STEP 5: WAIT FOR APPROVAL           |
                         |  *** FULL STOP — NO EXECUTION ***    |
                         └───┬──────────┬───────────┬───────────┘
                             |          |           |
                         Approved   Revise      Rejected
                             |          |           |
                             v          v           v
                         Step 6    Back to      Step 9
                                   Step 3       (Log Only)

                         ┌──────────────────────────────────────┐
                         |  STEP 6: Execute Approved Task       |
                         |  Follow plan steps exactly           |
                         └──────────────┬───────────────────────┘
                                        |
                                        v
                         ┌──────────────────────────────────────┐
                         |  STEP 7: Move Files to /Done         |
                         |  Archive with Final Status block     |
                         └──────────────┬───────────────────────┘
                                        |
                                        v
                         ┌──────────────────────────────────────┐
                         |  STEP 8: Update Dashboard.md         |
                         |  Counts, activity feed, timestamps   |
                         └──────────────┬───────────────────────┘
                                        |
                                        v
                         ┌──────────────────────────────────────┐
                         |  STEP 9: Create Log Entry in /Logs   |
                         |  Full audit trail + lifecycle summary|
                         └──────────────┬───────────────────────┘
                                        |
                                        v
                                  Return to Step 1
```

---

*This workflow is mandatory for all task processing. The AI Employee must follow these steps in sequence. Deviations must be logged and reported.*
