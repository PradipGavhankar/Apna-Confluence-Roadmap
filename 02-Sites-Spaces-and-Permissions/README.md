# 02 — Sites, Spaces, and Permissions

## Objectives

- Distinguish site-wide administration from space ownership.
- Design a space around a clear audience and purpose.
- Understand current Cloud space roles and Data Center space permissions without conflating them.

## Prerequisites

Modules 00–01. Administrative labs require a non-production site and explicit authorization.

## Lessons

### 1. Site and space boundaries

A Cloud site or Data Center deployment contains spaces. A space can separate a team, project, product, or knowledge domain. Avoid making a new space for every small topic: first establish purpose, ownership, audience, and lifecycle.

### 2. Global access and product access

Site-level user management and Confluence app access determine whether an identity can use the product at all. Global permissions provide site-wide capabilities. Space access is then managed within the applicable product model. Verify the exact layers and UI in the target release.

### 3. Space access in Cloud and Data Center

- **Confluence Cloud:** Atlassian documents a role-based space-access model (space roles) and notes that role management may not be enabled on every instance. Check whether it is available in your tenant and inspect the permissions assigned to each role. Roles are a product feature, not proof that every permission in Confluence is represented by one universal role.
- **Confluence Data Center:** Space permissions are configured per space for users/groups, with separate global permission concepts. Do not copy Cloud role procedures or labels into Data Center instructions.
- **Both:** Apply least privilege, assign access to well-managed groups where appropriate, and verify effective access in the actual context.

### 4. Space design lab

**Prerequisites:** A sandbox and permission to create a space, or a paper exercise.

**Steps:** Define a fictional “Platform Enablement” space. Write its purpose, audience, owner, top-level sections, intended reader/contributor/admin groups, and review date. In the sandbox, create the space only if authorized; configure access at the appropriate scope and test with representative accounts.

**Expected result:** A concise space charter and a small access matrix that distinguishes intended access from verified access.

**Cleanup:** Remove the sample space only if you created it, own it, and have confirmed it contains no needed content; otherwise keep it clearly marked as a sandbox artifact.

**Troubleshooting:** If an expected user cannot enter the space, check site/product access, group membership, and space access. Record which level denies access rather than broadening permissions indiscriminately.

## Knowledge check

1. **Does a space role mean an individual page can never have additional restrictions?** No. Content-level restrictions and inherited access must also be considered.
2. **Are Cloud space roles and Data Center space permissions the same implementation?** No. Consult the edition-specific documentation.
3. **What is the first question before creating a space?** What distinct audience, ownership, access boundary, and lifecycle justify it?

### 📌 Author
**Pradip Gavhankar**
*DevOps | Cloud | DevSecOps | FinOps Learning Journey*

## Further reading

- [Cloud: add, change, or remove people's access from a space](https://support.atlassian.com/confluence-cloud/docs/add-change-or-remove-peoples-access-from-your-space/)
- [Cloud: assign space permissions](https://support.atlassian.com/confluence-cloud/docs/assign-space-permissions/)
- [Cloud: page restrictions](https://support.atlassian.com/confluence-cloud/docs/add-or-remove-page-restrictions/)
- [Data Center: assign space permissions](https://confluence.atlassian.com/doc/space-permissions-overview-139460.html)
