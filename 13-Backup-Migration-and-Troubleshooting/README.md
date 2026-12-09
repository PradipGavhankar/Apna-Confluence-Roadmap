# 13 — Backup, Migration, and Troubleshooting

## Objectives

- Plan a content migration with discovery, a pilot, validation, and rollback criteria.
- Distinguish a migration copy, export, backup, and recovery plan.
- Troubleshoot common content, access, integration, and API symptoms systematically.

## Prerequisites

Modules 02, 03, 09, 11, and 12. Complete exercises with fictional data only.

## Lessons

### 1. Discovery and inventory

Before moving content, inventory spaces, owners, users/groups, permissions, page trees, attachments, links, macros, apps, integrations, and data lifecycle. Identify unsupported formats and content that should be retired rather than migrated.

### 2. Migration plan and generic validation algorithm

```text
for each in-scope source space:
    record baseline counts and representative content samples
    map identities, groups, permissions, and integrations
    classify unsupported or ambiguous items
    migrate a pilot copy using the approved tool/process
    compare expected and actual pages, attachments, links, and access
    investigate every critical mismatch
    obtain owner sign-off before production cutover
    keep rollback criteria and source-retention plan available
```

This is a generic planning algorithm, not an Atlassian migration engine. Exact migration tools, supported paths, object handling, and rollback options depend on source/target versions and migration method.

### 3. Backup versus migration

A backup, export, migration staging copy, and disaster-recovery strategy serve different purposes. Verify what is included, how it is restored, and whether it is supported for the product edition/version. Do not promise that an export is a complete, tested restore point.

### 4. Troubleshooting method

Record the symptom, affected user, time, exact content, recent changes, expected result, actual result, and scope. Check permissions and hierarchy before changing access. For API failures, retain a sanitized status and request ID where available; never include secrets or sensitive page content in a ticket.

## Lab: fictional space migration plan

**Prerequisites:** The sample inventory in [Project 6](../15-Hands-on-Projects/README.md); no live migration is needed.

**Steps:** Define source/target editions, scope, owners, identities, access mapping, sample content types, excluded content, pilot success criteria, link/attachment checks, user acceptance, cutover communications, rollback trigger, and source retention.

**Expected result:** A migration runbook that explicitly distinguishes validated facts from assumptions.

**Cleanup:** No external system changes.

**Troubleshooting:** If a feature's migration behavior cannot be confirmed, list it as an open verification item and consult the official migration documentation for the exact path.

## Knowledge check

1. **Does a content count alone prove migration success?** No; verify content samples, links, attachments, permissions, and user tasks.
2. **Can one rollback plan be assumed for every migration method?** No; verify the approved tool and recovery path.
3. **What should a support ticket omit?** Credentials, unnecessary personal data, and restricted content.

### 📌 Author
**Pradip Gavhankar**
*DevOps | Cloud | DevSecOps | FinOps Learning Journey*

## Further reading

- [Atlassian migration overview](https://www.atlassian.com/migration)
- [Confluence Cloud documentation](https://support.atlassian.com/confluence-cloud/)
- [Confluence Data Center documentation](https://confluence.atlassian.com/doc/)
