# 10 — Jira and Other Integrations

## Objectives

- Choose a useful boundary between Confluence documentation and Jira work.
- Link project context to authorized Jira work without duplicating live status.
- Assess integration permissions, feature availability, and fallback behavior.

## Prerequisites

Modules 03–05 and 09. A Jira project is optional; use fictitious examples if unavailable.

## Lessons

### 1. Connect context to execution

Use Confluence for project overview, architecture notes, decisions, onboarding, and operational procedures. Use Jira for work items, workflow status, and assignment when the team uses Jira for those purposes. Link or embed only the necessary Jira content.

### 2. Permission and product boundaries

An embedded issue, filter, or project view does not grant the reader permission to the underlying Jira data. Check both products' access and the integration configuration. Cloud and Data Center deployments, app connections, macros, and authentication differ; confirm the target edition.

### 3. Integration selection

Prefer a simple link when a live embed is unnecessary. Use a built-in macro if its capabilities and access behavior meet the need. Use an approved app or API only when ownership, security, and support are clear.

## Lab: project overview

**Prerequisites:** Sandbox pages and, optionally, access to a non-production Jira project.

**Steps:** Create a project overview containing purpose, scope, owners, decision log link, risks, and a Jira link or supported issue view. Ask a reader without Jira access (or simulate that case) what is visible and whether the page still makes sense.

**Expected result:** A useful overview with no copied live issue status and a fallback path if the reader cannot see Jira content.

**Cleanup:** Remove test issue links/macros and the sample page if not needed.

**Troubleshooting:** If an embed is blank, check the source link, integration connection, macro configuration, and reader's Jira access. Do not broaden project access merely to make a demonstration work.

## Knowledge check

1. **Why link instead of copying issue status into prose?** The copied status can become stale.
2. **Does a Confluence page permission override Jira permissions on an embedded issue?** No; each product's authorization applies.
3. **What should an integration have before production use?** A named owner, approved scope, tested access model, support plan, and fallback.

### 📌 Author
**Pradip Gavhankar**
*DevOps | Cloud | DevSecOps | FinOps Learning Journey*

## Further reading

- [Confluence Cloud documentation](https://support.atlassian.com/confluence-cloud/)
- [Jira Cloud documentation](https://support.atlassian.com/jira-cloud-administration/)
- [Confluence Data Center documentation](https://confluence.atlassian.com/doc/)
