# 03 — Pages, Blogs, and the Content Tree

## Objectives

- Choose between pages, dated updates, and links to work items.
- Design a shallow hierarchy with useful parent/child relationships.
- Use a generic tree traversal to plan audits without claiming to reproduce Confluence internals.

## Prerequisites

Modules 00–02.

## Lessons

### 1. Choose the content type

Use a page for durable reference or structured documentation, a blog post for a dated announcement/update, and a Jira issue for a tracked unit of work. Link related items instead of duplicating fast-changing data.

### 2. Model the page tree

Give each parent a clear organizing purpose. Keep common tasks close to the home page, use descriptive titles, and avoid using hierarchy as a substitute for access design. In Cloud, parent view restrictions can affect child visibility; editing restrictions do not necessarily inherit the same way. Verify the behavior for the edition and content type.

### 3. Generic tree traversal

The following is illustrative pseudocode for walking a known tree representation, not an Atlassian API or internal search algorithm:

```text
visit(root):
    stack = [root]
    seen = empty set
    while stack is not empty:
        node = stack.pop()
        if node.id in seen:
            continue
        add node.id to seen
        process(node)
        for child in node.children:
            stack.push(child)
```

`seen` protects against repeated references in a malformed/exported representation. For an API inventory, use documented pagination and access rules rather than assuming a single response contains every descendant.

## Lab: content tree blueprint

**Prerequisites:** A fictitious team scenario.

**Steps:** Sketch a tree with a home page and sections for onboarding, runbooks, decisions, and reference. For each page write its audience, owner, update trigger, and expected parent. Find one page that should be a Jira link rather than duplicated text.

**Expected result:** A shallow tree whose labels and titles explain where knowledge belongs.

**Cleanup:** No site change required unless implementing in a sandbox.

**Troubleshooting:** If two pages compete as the canonical source, select an owner and merge/link them; don't create another layer to hide the duplication.

## Knowledge check

1. **Should a confidential child be placed under a broadly visible parent without considering inherited restrictions?** No; review the actual access model and hierarchy first.
2. **Why use a `seen` set in generic traversal?** To avoid repeated processing if input contains duplicate references or cycles.
3. **Does that pseudocode define Confluence's own tree implementation?** No.

### 📌 Author
**Pradip Gavhankar**
*DevOps | Cloud | DevSecOps | FinOps Learning Journey*

## Further reading

- [Confluence Cloud documentation](https://support.atlassian.com/confluence-cloud/)
- [Confluence Data Center documentation](https://confluence.atlassian.com/doc/)
- [Cloud content access troubleshooting](https://support.atlassian.com/confluence-cloud/docs/troubleshoot-access-problems-to-content/)
