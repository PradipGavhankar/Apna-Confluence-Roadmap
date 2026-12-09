# 09 — RBAC and Access Control

## Objectives

- Explain generic role-based access control (RBAC) accurately.
- Map role concepts to Confluence's edition-specific access layers.
- Diagnose unexpected access without assuming a simplistic allow/deny formula.

## Prerequisites

Modules 02 and 03. Use fictional identities and a non-production site for the lab.

## Lessons

### 1. Generic RBAC versus Confluence

In generic RBAC, an administrator assigns users to roles, and roles are associated with permissions. It is a useful design pattern, not a guarantee that a product has one universal role system.

- **Cloud:** Atlassian documents a role-based space-access model. Role management can depend on site enablement/rollout. Global/product access and content-level restrictions still need to be considered.
- **Data Center:** Space permissions commonly grant capabilities to users/groups, alongside global permissions and page restrictions. Do not describe this as identical to Cloud space roles.
- **In both:** Group membership and other access paths can contribute to the user's effective capabilities. Verify the actual product model before assigning a role or changing a permission.

### 2. Access diagnostic algorithm

This is a safe investigation order, not a formal product permission evaluator:

```text
diagnose(user, content):
    confirm correct site, identity, and active product access
    confirm exact content and current location
    inspect site/global prerequisites relevant to the attempted action
    inspect the containing space access and role/permission configuration
    inspect the content's direct access settings
    walk parent content and inspect inherited view restrictions where applicable
    inspect all group memberships and other grants; do not assume one grant cancels another
    use the product's permission-inspection tools if available
    test the specific action with an authorized representative account
    change only the narrowest confirmed cause, then retest
```

In Cloud, Atlassian documents additive access: if a person has access through multiple sources, a weaker direct entry does not necessarily remove stronger access from a group. Cloud view restrictions on a parent can affect descendants; editing restrictions do not necessarily inherit the same way. Verify current behavior and exceptions in official documentation. Never use a simple Boolean formula as a substitute for the product's permission diagnostics.

### 3. Least privilege

Model intended groups such as `kb-readers`, `kb-editors`, and `space-owners` only where they fit the site's actual controls. Define who approves membership, how access is removed, and how periodic reviews are evidenced. Avoid making a user a site administrator merely to solve a local page issue.

## Lab: access matrix and diagnosis

**Prerequisites:** Sandbox, three fictitious groups, and test identities (or a paper simulation).

**Steps:**

1. Define three tasks: view a public runbook, edit a team guide, and view a restricted HR sample.
2. Record expected readers, contributors, owners, and prohibited access for each.
3. Configure the smallest safe sample in the sandbox, if authorized.
4. Test with separate representative accounts; inspect group membership and page/parent settings when results differ.
5. Record the observed cause, change, and retest.

**Expected result:** An access matrix distinguishes expected from observed behavior and identifies the exact scope of any mismatch.

**Cleanup:** Remove fictitious users/groups and restrictions created only for the lab, subject to your site's sandbox policy.

**Troubleshooting:** Check the correct identity/site first; then trace product access, space access/role, content restrictions, parent restrictions, and other group grants. If the tenant provides a permission-inspection tool, use it. Do not add a broad group as a quick fix.

## Knowledge check

1. **If a person is explicitly granted view, does that necessarily cancel edit inherited through a group?** No. Cloud access is additive; verify all grant paths.
2. **Does "RBAC" mean every Confluence permission maps to one role?** No.
3. **What is the safe fix for a child page hidden by a parent restriction?** Confirm the intended audience and adjust the narrowest authorized parent/content setting, or reconsider the hierarchy.
4. **What should be tested after a change?** The exact task with the intended user/group context, including that unrelated access remains unchanged.

### 📌 Author
**Pradip Gavhankar**
*DevOps | Cloud | DevSecOps | FinOps Learning Journey*

## Further reading

- [Cloud space roles and access](https://support.atlassian.com/confluence-cloud/docs/add-change-or-remove-peoples-access-from-your-space/)
- [Cloud page restrictions](https://support.atlassian.com/confluence-cloud/docs/add-or-remove-page-restrictions/)
- [Cloud content access troubleshooting](https://support.atlassian.com/confluence-cloud/docs/troubleshoot-access-problems-to-content/)
- [Data Center space permissions](https://confluence.atlassian.com/doc/space-permissions-overview-139460.html)
