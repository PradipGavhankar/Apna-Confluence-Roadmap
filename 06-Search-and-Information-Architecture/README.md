# 06 — Search and Information Architecture

## Objectives

- Improve the chance that the intended audience can discover a page.
- Design navigation and metadata around real user questions.
- Use a generic search-planning method without claiming knowledge of Atlassian's proprietary ranking internals.

## Prerequisites

Modules 02–05.

## Lessons

### 1. Start from user tasks

Collect the phrases users use, common decisions, and the next step they need. Choose page titles that match those terms. Maintain one canonical source and link to it from relevant indexes.

### 2. Generic discovery strategy

This is a planning checklist, not a description of Confluence search internals:

```text
discover(question, audience):
    identify audience and task
    propose terms, synonyms, and likely page title
    search using current product UI and scope
    inspect candidate pages for relevance, currency, and access
    if no trustworthy result:
        consult the space index or owner
        record the missing content or metadata
    return the verified source or a documented gap
```

Do not assume ranking, indexing delays, or query operators behave identically across editions and versions. Test the actual product and consult its current help.

### 3. Information architecture review

Measure findability using realistic tasks rather than page count. Review duplicate content, orphaned pages, outdated links, overly deep trees, labels with no use, and unclear ownership.

## Lab: findability test

**Prerequisites:** At least five sample pages or a paper tree.

**Steps:** Ask a peer to find three items without telling them exact titles. Observe their search terms and navigation. Record time-to-find, dead ends, duplicate results, and access blockers. Update titles/index links or propose a content owner action.

**Expected result:** Three documented tasks, observed friction, and prioritized improvements.

**Cleanup:** No product changes required beyond approved edits to the sandbox.

**Troubleshooting:** If a search result is missing, verify page access and location before assuming an indexing defect.

## Knowledge check

1. **Can this course explain Confluence's internal ranking algorithm?** No; search internals are proprietary and may change.
2. **What should be checked when a user says a result is missing?** Their search scope, access, exact content location, title/terms, and product-specific search guidance.

### 📌 Author
**Pradip Gavhankar**
*DevOps | Cloud | DevSecOps | FinOps Learning Journey*

## Further reading

- [Confluence Cloud documentation](https://support.atlassian.com/confluence-cloud/)
- [Confluence Data Center documentation](https://confluence.atlassian.com/doc/)
