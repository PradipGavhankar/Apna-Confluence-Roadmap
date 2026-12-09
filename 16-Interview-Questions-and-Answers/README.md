# 16 — Interview Questions and Answers

These are original study questions, not claims about any employer's interview. Adapt answers to your own experience and identify whether each example came from Cloud or Data Center.

## Beginner and end-user

### 1. When would you use a Confluence page instead of a Jira issue?

**Strong answer:** I use a page for durable context such as a guide, decision, or runbook, and Jira for a tracked unit of work when the team manages work there. I link the two so documentation does not become a stale copy of issue status.

**Follow-up:** What if the page includes a checklist of tasks?

**Reasoning:** A small reading checklist can live in a page; accountable work with owners and workflow may belong in Jira, depending on team practice.

### 2. How do you make a page easier to maintain?

**Strong answer:** Start with the reader's task, use clear headings and descriptive links, appoint an owner, record a review trigger, and link to a canonical source rather than duplicating content.

**Follow-up:** How do you decide a page is stale?

**Reasoning:** Use the content's risk and change rate to define a review trigger; a date alone does not ensure review.

## Intermediate: permissions and troubleshooting

### 3. A user cannot view a page. How do you investigate?

**Strong answer:** Confirm site and identity, product access, exact content, space access, direct restrictions, parent restrictions, and group membership. I compare expected with observed access, use edition-specific inspection tools where available, and change only the confirmed cause. I retest with an authorized representative.

**Follow-up:** What if a direct view grant appears weaker than group access?

**Reasoning:** In Cloud, access can be additive, so inspect all sources rather than assuming a direct entry revokes another grant. Verify the target model.

### 4. What is RBAC in Confluence?

**Strong answer:** RBAC is a general model where users receive permissions through assigned roles. Confluence Cloud documents a space role model, subject to availability; global/product access and content-level restrictions still matter. Data Center uses its own global and space permission model. I would not claim every permission maps to one role.

**Follow-up:** How do you prevent a broad grant from undermining a restriction?

**Reasoning:** Review all membership/grant paths, intended audience, parent settings, and effective permission diagnostics; test both permitted and prohibited users.

## Advanced: architecture, governance, and integrations

### 5. How would you organize a growing engineering knowledge base?

**Strong answer:** Start from audiences and tasks, create a small number of purpose-driven spaces, keep page trees shallow, assign owners, use labels consistently, test findability, and link to Jira for work state. I would review duplicate or stale content and avoid building taxonomy without a retrieval use case.

**Follow-up:** How would you measure success?

**Reasoning:** Use representative findability tasks, owner coverage, review outcomes, and user feedback rather than page count alone.

### 6. How would you design a content review workflow?

**Strong answer:** Define lifecycle states, owner, reviewer, review triggers, decision recording, exceptions, and retirement path. If automation is available, I would scope and test a narrow reminder rule; the workflow still needs a manual fallback and a clear statement of what is not enforced.

**Follow-up:** How do you avoid automation loops?

**Reasoning:** Make triggers and conditions narrow, understand what actions emit events, test duplicate events, and provide monitoring and disable steps.

### 7. What would you check before adding a Jira integration?

**Strong answer:** The reader problem, source permissions in both products, supported macro/integration, content freshness, app owner, required scopes, plan/version, and a fallback for readers without Jira access. I would prefer a link if an embed adds no useful value.

**Follow-up:** Does Confluence access make Jira issues visible?

**Reasoning:** No; Jira's own authorization remains relevant.

## Administrator

### 8. How do space administration and site administration differ?

**Strong answer:** Space administration is scoped to a space's configuration and content access controls; site administration covers broader configuration and identity/product controls. Exact capabilities depend on Cloud plan or Data Center version, so I verify current documentation and delegate least privilege.

**Follow-up:** What if the only space admin leaves?

**Reasoning:** Follow the supported recovery/escalation process for the deployment; do not improvise with shared credentials.

### 9. What belongs in a governance standard?

**Strong answer:** Purpose, owner and backup, audience, request path, access model, content lifecycle, review triggers, exception handling, and retirement/retention responsibility. I would map each audit need to a verified product feature or a documented manual control.

**Follow-up:** How do you balance openness and sensitive content?

**Reasoning:** Keep broad knowledge accessible by default where policy allows, isolate sensitive content appropriately, and review all grant paths and sharing settings.

## Developer and migration

### 10. How do you safely enumerate pages with the Cloud REST API?

**Strong answer:** Use the current v2 docs and least-privilege auth, request a modest page size, validate the response, follow the documented cursor/next link, detect loops, handle errors and `429` according to current policy, and collect only necessary metadata. I test against a sandbox and keep secrets outside source control.

**Follow-up:** Can the same pagination code be used for Data Center?

**Reasoning:** Not without checking that version's API contract.

### 11. How would you plan a migration?

**Strong answer:** Inventory content, identities/groups, permissions, links, attachments, macros, apps, and ownership; classify exclusions; map source to target; pilot representative spaces; validate content, links, access, and user tasks; agree cutover and rollback criteria; then obtain owner sign-off.

**Follow-up:** Why isn't a page count enough?

**Reasoning:** Counts do not prove content fidelity, link integrity, access correctness, or usability.

### 12. How would you handle an API `429`?

**Strong answer:** Stop sending at the current rate, inspect the documented retry signal and current rate-limit model, apply a bounded delay/retry strategy, reduce unnecessary calls, and log sanitized diagnostics. I would not assume one quota applies to every app/authentication type.

**Follow-up:** What should not appear in logs?

**Reasoning:** Credentials, authorization headers, and unnecessary sensitive page data.

## Practical interview exercise

**Prompt:** A 300-person engineering group has five overlapping spaces, inconsistent page access, duplicated runbooks, and Jira project links. Propose a 30-day improvement.

**Candidate should cover:** Discovery and owners; audience and space boundaries; Cloud/Data Center distinction; least-privilege access tests; canonical runbook plan; Jira permission boundary; limited pilot; governance and review; success measures; rollback and communication.

## Scoring rubric (0–4 each)

| Dimension | 0 | 2 | 4 |
|---|---|---|---|
| Product accuracy | Confuses concepts | Mostly correct with gaps | Edition/version caveats are explicit |
| Access reasoning | Broad grant as a guess | Checks some layers | Traces grant paths and verifies outcomes |
| Practical design | Tool-first | Addresses basic need | Clear owner, audience, lifecycle, and fallback |
| Safety | Exposes data or credentials | Mentions caution | Least privilege, sandbox, negative tests, rollback |
| Communication | Unstructured | Understandable | Concise, evidence-based, explains trade-offs |

**Interpretation:** 0–7: revisit fundamentals; 8–13: developing; 14–17: interview-ready with targeted practice; 18–20: strong, subject to role-specific experience. A score is a study aid, not a hiring prediction.

## Common misconceptions to correct

- “Confluence RBAC is one universal role table.” Cloud space roles exist, but other access layers remain; Data Center differs.
- “A page's direct permission always overrides groups.” Grant paths and product rules must be inspected; Cloud access can be additive.
- “A child page's edit restriction always inherits from its parent.” Cloud docs distinguish view inheritance from edit behavior; verify exact current rules.
- “A template enforces approval.” A template structures content; workflow/approval capability is separate.
- “An embedded Jira issue is visible to every Confluence reader.” Jira authorization still applies.
- “A successful migration is just matching page counts.” Content, links, attachments, access, and usability need validation.
- “REST API v2 examples work for Data Center.” The target version's API contract is authoritative.
- “If automation exists, it is included in every plan.” Verify availability and limits.

### 📌 Author
**Pradip Gavhankar**
*DevOps | Cloud | DevSecOps | FinOps Learning Journey*

## Further reading

- [Confluence Cloud documentation](https://support.atlassian.com/confluence-cloud/)
- [Confluence Data Center documentation](https://confluence.atlassian.com/doc/)
- [Confluence Cloud REST API v2](https://developer.atlassian.com/cloud/confluence/rest/v2/intro/)
