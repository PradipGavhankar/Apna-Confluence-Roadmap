# 11 — Administration, Governance, and Auditing

## Objectives

- Distinguish site administration from space administration.
- Establish lightweight but effective content and space governance.
- Define review and audit practices without assuming a control exists on every plan.

## Prerequisites

Modules 02, 04, and 09.

## Lessons

### 1. Administrative roles and boundaries

Site administrators manage site-wide configuration and user-related controls available to their edition. Space administrators manage their space settings within granted authority. Exact capabilities vary by Cloud plan and Data Center release. Use delegated administration where appropriate; keep emergency access documented and reviewed.

### 2. Governance operating model

For each space, define purpose, owner, audience, access model, request path, review date, retention/retirement decisions, and escalation contact. For key pages, identify content owner and review trigger. Governance should make safe behavior easy instead of requiring a separate approval for every harmless edit.

### 3. Audit and evidence

List the questions an audit must answer: who has access, who owns the space, which content is stale, what changes are logged, and how long evidence is retained. Verify which reports, audit events, and retention controls are included in the edition/plan. Do not claim that a recommendation is a built-in enforcement feature.

## Lab: space governance charter

**Prerequisites:** Fictitious department or project space.

**Steps:** Create a one-page charter stating purpose, owner and backup, audience, default access, space-request route, content-review schedule, exception path, and retirement criteria. Add an inventory table of representative pages with owner and review trigger.

**Expected result:** A charter that another space owner can use without interpreting hidden assumptions.

**Cleanup:** No product changes required beyond sandbox documentation.

**Troubleshooting:** If the proposed policy depends on a reporting/audit feature, verify availability and record a manual fallback.

## Knowledge check

1. **Is a space owner automatically a site administrator?** No; the roles have different scope.
2. **What should a content lifecycle policy define?** Ownership, review triggers, outcomes for stale content, and retirement/retention responsibilities.
3. **Can this course guarantee audit log availability/retention?** No; check the current plan and product documentation.

### 📌 Author
**Pradip Gavhankar**
*DevOps | Cloud | DevSecOps | FinOps Learning Journey*

## Further reading

- [Atlassian Cloud administration](https://support.atlassian.com/user-management/)
- [Confluence Cloud documentation](https://support.atlassian.com/confluence-cloud/)
- [Confluence Data Center documentation](https://confluence.atlassian.com/doc/)
