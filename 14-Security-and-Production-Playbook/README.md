# 14 — Security and Production Playbook

## Objectives

- Apply least privilege and data-minimization principles to Confluence.
- Protect credentials and sensitive content in pages, integrations, and exports.
- Prepare a controlled production change with verification and rollback.

## Prerequisites

Modules 02, 09, 11, and 12.

## Lessons

### 1. Content and identity security

Classify information according to organizational policy before placing it in Confluence. Review who can access a space, page restrictions, parent restrictions, group membership, anonymous/external access settings, product access, and app connections. Shared links and visibility features must be checked against the actual tenant's controls.

### 2. Credentials and integrations

Use the approved authentication method, minimum permissions/scopes, and secret storage. Never put tokens in page text, committed files, screenshots, command history, or request logs. Rotate/revoke credentials when exposure is suspected or a lab ends.

### 3. Production change checklist

1. State the problem, owner, scope, affected audience, and risk.
2. Verify the product edition/plan/version and official feature behavior.
3. Review current permissions and take an approved baseline.
4. Test the smallest change in a sandbox.
5. Peer-review high-impact changes and define an explicit rollback.
6. Make the change in an approved window.
7. Verify intended and unintended access with representative accounts.
8. Record the outcome and monitor for user impact.

This is a recommended operational practice, not a built-in Confluence control.

### 4. Security response

If a page or credential was exposed, follow the organization's incident process. Restrict or revoke access only with authorization, preserve required evidence, rotate affected credentials, and assess downstream copies/exports. Do not silently delete evidence or assume hiding a page removes downloaded copies.

## Lab: pre-production review

**Prerequisites:** A proposed fictional permission or integration change.

**Steps:** Fill the checklist above for a sample project space. Identify the least-privilege change, test accounts, expected access, negative access test, and rollback. Have a peer challenge the assumptions.

**Expected result:** A reviewed change record with explicit verification and backout steps.

**Cleanup:** No production change; archive or delete the sample change record as appropriate.

**Troubleshooting:** If a plan-specific security control is not visible, verify plan and administrator configuration with the site owner instead of assuming it is absent or enabled.

## Knowledge check

1. **Does a page restriction guarantee the page has no external copies?** No.
2. **What should happen to a practice API token after the lab?** Revoke it according to the provider's process.
3. **What is a useful negative test?** Verify a representative unauthorized identity cannot perform the sensitive action.

### 📌 Author
**Pradip Gavhankar**
*DevOps | Cloud | DevSecOps | FinOps Learning Journey*

## Further reading

- [Confluence Cloud documentation](https://support.atlassian.com/confluence-cloud/)
- [Atlassian Cloud administration](https://support.atlassian.com/user-management/)
- [Confluence Cloud REST API security overview](https://developer.atlassian.com/cloud/confluence/security-overview/)
