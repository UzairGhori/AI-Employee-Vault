# Approval Request: [Plan Name]

> **Approval ID:** A-XXXX
> **Submitted:** YYYY-MM-DD
> **Submitted By:** AI Employee (Bronze Tier)
> **Related Plan:** [Plan filename and ID]
> **Related Task:** [Task filename and ID]
> **Priority:** High / Medium / Low
> **Status:** Awaiting Review

---

## 1. Executive Summary

Provide a brief, clear summary (3–5 sentences) of what is being requested for approval. The operator should understand the full scope from this section alone.

## 2. What Is Being Approved

### 2.1 Scope of Work

Describe exactly what the AI Employee will do if this request is approved.

- **Action 1:** [Description]
- **Action 2:** [Description]
- **Action 3:** [Description]

### 2.2 Files Affected

| File / Folder              | Action              | Reversible       |
| -------------------------- | ------------------- | ---------------- |
| [File path or name]        | Create / Edit / Move / Delete | Yes / No |

### 2.3 Irreversible Actions

> **Attention:** The following actions cannot be undone once executed. Review carefully.

| Action                     | Impact                          | Safeguard in Place       |
| -------------------------- | ------------------------------- | ------------------------ |
| [Irreversible action]      | [What happens permanently]      | [Backup or precaution]   |

*If no irreversible actions exist, state: "None — all proposed actions are fully reversible."*

## 3. Justification

### 3.1 Why This Action Is Needed

Explain the business reason for this work. Reference the original task and business goal.

### 3.2 Business Goal Alignment

- **Goal:** [Goal from Business_Goals.md]
- **Contribution:** How this work advances the goal

### 3.3 Consequences of Inaction

What happens if this request is not approved or is delayed.

## 4. Risk Summary

| Risk                       | Severity         | Mitigation                        |
| -------------------------- | ---------------- | --------------------------------- |
| [Risk description]         | Low / Med / High | [How it will be managed]          |

- **Overall Risk Level:** Low / Medium / High
- **Recommendation:** Proceed / Proceed with caution / Requires discussion

## 5. Plan Reference

> The full plan is available for detailed review.

- **Plan File:** [Filename in /Pending_Approval]
- **Plan Version:** X.X
- **Total Steps:** X
- **Estimated Effort:** Small / Medium / Large

### Key Steps Requiring Awareness

| Step # | Action                     | Why It Matters                    |
| ------ | -------------------------- | --------------------------------- |
| X      | [Action name]              | [Why the operator should note this] |

## 6. Dependencies & Constraints

- **Blocked By:** [Any prerequisites that must be met first]
- **Blocks:** [Any downstream work waiting on this approval]
- **Time Constraint:** [Any deadlines affecting this request]
- **Policy Constraint:** [Any handbook rules that apply]

---

## 7. Operator Decision

> **Instructions:** Review the above request. Select one decision and complete the fields below.

### Decision: `[ APPROVED / REVISIONS NEEDED / REJECTED ]`

**Date of Decision:** YYYY-MM-DD
**Decided By:** [Operator name]

### If Approved

- Move this file and the related plan to `/Approved`
- The AI Employee will begin execution per the plan steps
- All actions will be logged in `/Logs`

### If Revisions Needed

**Feedback:**

> [Provide specific feedback on what needs to change]

- [ ] Scope needs adjustment
- [ ] Steps need clarification
- [ ] Risk mitigation is insufficient
- [ ] Approach should be reconsidered
- [ ] Other: [Specify]

**Instructions:** Move this file and the related plan back to `/Plans`. The AI Employee will revise and resubmit.

### If Rejected

**Reason for Rejection:**

> [Explain why the request is rejected]

- [ ] Not aligned with business goals
- [ ] Risk is too high
- [ ] Task is no longer needed
- [ ] Approach is fundamentally wrong
- [ ] Other: [Specify]

**Instructions:** Move this file and the related plan to `/Done` with status `Rejected`.

---

## 8. Approval Audit Trail

| Event                | Date       | Actor          | Notes                    |
| -------------------- | ---------- | -------------- | ------------------------ |
| Submitted            | YYYY-MM-DD | AI Employee    | Initial submission       |
| Decision             | YYYY-MM-DD | [Operator]     | [Decision made]          |

---

## Routing

```
Current Location:  /Pending_Approval
If Approved:       /Approved
If Revisions:      /Plans (with feedback)
If Rejected:       /Done (with rejection reason)
Naming Convention:  YYYY-MM-DD_Approval-Task-Name.md
```

---

*This template is governed by [SYSTEM_RULES.md](../SYSTEM_RULES.md) — Rule 5 (Approval Gateway) and Rule 6 (Irreversible Action Prohibition).*
