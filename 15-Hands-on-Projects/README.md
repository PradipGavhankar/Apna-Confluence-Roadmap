# 15 — Hands-on Projects

Six guided projects build from personal documentation to safe administration and API work. Use fictitious data, a sandbox, and the edition/plan available to you. Every project includes prerequisites, steps, expected result, cleanup, and troubleshooting.

## Project 1 — Personal knowledge base

**Level:** Beginner
**Prerequisites:** A personal or sandbox space and permission to create pages.

**Steps**

1. Choose a fictional topic and define its intended reader.
2. Create a home page and three shallow sections: getting started, common tasks, reference.
3. Write one FAQ page with headings and descriptive links.
4. Add a short ownership and review note.
5. Ask a peer to find an answer without being told the page title.

**Expected result:** A compact knowledge base with a clear home page, useful page tree, and one observed findability improvement.

**Cleanup:** Keep as a clearly labeled sandbox artifact or remove only content you own.

**Troubleshooting:** If pages are hard to find, revisit titles and navigation before adding more hierarchy.

## Project 2 — Team space and reusable templates

**Level:** Beginner–intermediate
**Prerequisites:** Sandbox space; template creation capability or a copyable reference-page alternative.

**Steps**

1. Define a fictional team's purpose, audience, owner, and access groups.
2. Create a home page, onboarding section, runbooks, and decisions section.
3. Create or adapt the [meeting-notes template](../Templates/meeting-notes.md).
4. Create a decision record using the [decision-record template](../Templates/decision-record.md).
5. Test the page tree with a peer and refine unclear names.

**Expected result:** A coherent team space and two repeatable documentation patterns.

**Cleanup:** Delete test content only if permitted; retain nothing that uses real team information.

**Troubleshooting:** If templates are unavailable on the current edition, use a clearly labeled reference page and note the limitation.

## Project 3 — Permission-managed engineering or HR space

**Level:** Intermediate
**Prerequisites:** Non-production site, authorization to configure access, and fictitious groups/accounts. If not available, produce the access design only.

**Steps**

1. Choose engineering or HR and write a data classification boundary.
2. Define intended reader, contributor, and owner groups.
3. Create a public-to-the-team page and a restricted fictitious sample page.
4. Apply access using the product's actual model: Cloud space roles where enabled plus content restrictions as needed, or the appropriate Data Center permissions/restrictions.
5. Test expected access and negative access using representative identities.
6. Record all grant paths and explain why a direct weaker grant may not remove stronger access elsewhere.

**Expected result:** An access matrix that has both positive and negative test results and does not rely on a simplistic RBAC assumption.

**Cleanup:** Remove fictitious test identities/groups and restrictions created only for the lab; confirm no required content depends on them.

**Troubleshooting:** Check site/product access, space access, group membership, direct content settings, and parent restrictions. Use permission inspection where available; do not broaden access to mask a diagnostic gap.

## Project 4 — Jira-linked project documentation and decisions

**Level:** Intermediate
**Prerequisites:** Optional sandbox Jira project; otherwise use placeholder links in a paper exercise.

**Steps**

1. Create a project overview with goal, scope, owners, status source, and key links.
2. Add a decision record for one fictitious architecture choice.
3. Link a Jira project/issue or add a supported Jira view only if available.
4. Check what the page reader can access in Jira and provide a clear fallback.
5. Make sure copied status is not presented as live.

**Expected result:** Confluence explains context and decisions while Jira remains the source for tracked work.

**Cleanup:** Remove sample embeds/links and pages if not needed; do not delete shared Jira items.

**Troubleshooting:** Check the link, integration connection, macro support, and viewer's Jira authorization separately.

## Project 5 — Documentation review and governance workflow

**Level:** Intermediate–advanced
**Prerequisites:** A sample space and a peer reviewer. Automation feature is optional.

**Steps**

1. Define states: draft, review requested, approved for use, review due, updated/retired.
2. Assign an owner and review trigger for three fictitious pages.
3. Create a review checklist and define how comments become durable changes.
4. Optionally prototype a narrow review reminder in a sandbox if the current plan supports it.
5. Test expected, missing-owner, duplicate-trigger, and unauthorized-action cases.
6. Document how to disable the automation and how to continue manually if unavailable.

**Expected result:** A documented lifecycle workflow; if automated, a tested low-risk rule with owner and fallback.

**Cleanup:** Disable/remove test rules and sample pages when finished.

**Troubleshooting:** Do not imply a template is an approval control. If automation is unavailable, the manual checklist is the valid alternative.

## Project 6 — Read-only API content inventory

**Level:** Advanced
**Prerequisites:** Authorized sandbox, supported API authentication, read access, secure local credential storage.

**Steps**

1. Select the current Cloud REST API v2 endpoint or version-specific Data Center API.
2. Make a read-only request with a small limit and placeholder-safe configuration.
3. Validate status code and response fields; collect only allowed metadata.
4. Follow documented pagination links; detect repeated next links and handle errors/rate limits.
5. Compare a sample of the inventory with the UI.
6. Redact data, delete local output, and revoke the practice credential.

**Expected result:** A small validated inventory with no writes, committed secrets, or unnecessary content.

**Cleanup:** Remove local generated output; revoke credentials through the supported process.

**Troubleshooting:** Diagnose auth (401), permission/scope (403), endpoint/site (404), response parsing, and throttling separately. Never retry a write because this project is read-only.

## Capstone extension

Combine projects 2–6 into a launch proposal for a fictional team. Present the space design, access matrix, one documentation workflow, Jira touchpoint, migration/API considerations, security checklist, and test evidence. State which capabilities you could not verify because the necessary edition or sandbox was unavailable.

### 📌 Author
**Pradip Gavhankar**
*DevOps | Cloud | DevSecOps | FinOps Learning Journey*

## Further reading

- [Confluence Cloud documentation](https://support.atlassian.com/confluence-cloud/)
- [Confluence Cloud REST API v2](https://developer.atlassian.com/cloud/confluence/rest/v2/intro/)
