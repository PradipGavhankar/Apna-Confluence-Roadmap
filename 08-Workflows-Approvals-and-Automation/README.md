# 08 — Workflows, Approvals, and Automation

## Objectives

- Design a documentation review workflow with explicit ownership and outcomes.
- Reason about automation triggers, conditions, branches, and actions.
- Test automation safely and identify edition/plan dependencies.

## Prerequisites

Modules 04, 07, and 11. Use a sandbox for any automation configuration.

## Lessons

### 1. Documentation lifecycle

A practical review flow can be modeled as **Draft → Review requested → Approved for use → Review due → Updated or retired**. This is an operating pattern, not a built-in Confluence workflow guarantee. Record owner, reviewer, scope, decision, and due date in an agreed format.

### 2. Generic automation evaluation

```text
on event:
    if event is outside the intended space or content scope:
        stop
    load only fields required by the rule
    if required condition is false:
        stop
    for each explicitly selected branch target:
        re-check target and permissions
        perform the documented action once
    record outcome and notify the responsible owner
```

This is illustrative logic, not Atlassian's automation engine. Real rule capabilities, triggers, branching, execution limits, and audit details depend on product, plan, and current configuration.

### 3. Safe rule design

Make rules narrow, named, owned, observable, and reversible. Test expected, boundary, duplicate-event, missing-field, and permission-denied cases. Avoid loops where an action retriggers the same rule.

## Lab: review reminder design

**Prerequisites:** Sandbox and a plan/feature that permits the intended trigger; otherwise complete on paper.

**Steps:** Define a rule that identifies a clearly labeled sample page due for review and notifies its owner. Write trigger, scope, conditions, action, exclusions, test cases, owner, and disable procedure before configuration. Enable only in the sandbox if available.

**Expected result:** A rule specification with no broad unintended target and a recorded test outcome.

**Cleanup:** Disable/remove the test rule and sample content when finished.

**Troubleshooting:** If the trigger or action is unavailable, record the plan/version limitation and use a manual review checklist. Never claim that a template alone enforces approval.

## Knowledge check

1. **What prevents accidental broad automation?** Narrow scope, explicit conditions, test cases, and review.
2. **Is a content approval lifecycle automatically provided by every Confluence plan?** No.
3. **What should a retry-safe rule consider?** Duplicate events and whether its action is idempotent or guarded.

### 📌 Author
**Pradip Gavhankar**
*DevOps | Cloud | DevSecOps | FinOps Learning Journey*

## Further reading

- [Confluence Cloud automation](https://support.atlassian.com/confluence-cloud/docs/what-is-confluence-automation/)
- [Confluence Cloud documentation](https://support.atlassian.com/confluence-cloud/)
- [Confluence Data Center documentation](https://confluence.atlassian.com/doc/)
