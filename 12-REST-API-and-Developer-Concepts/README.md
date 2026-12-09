# 12 — REST API and Developer Concepts

## Objectives

- Make a least-privilege, read-only API request using official documentation.
- Process cursor-paginated responses without skipping or duplicating pages.
- Handle credentials, errors, and rate limits safely.

## Prerequisites

Basic HTTP/JSON familiarity and Modules 09–10. An authorized sandbox account is needed for the live lab; otherwise use the pseudocode.

## Lessons

### 1. API editions and authentication

Confluence Cloud REST API v2 uses Cloud endpoints and cursor pagination. Direct REST API calls and apps have different authentication/authorization models; Cloud docs describe basic auth for direct API access and app authentication such as OAuth 2.0/JWT depending on app type. Use the supported approach for the integration, minimum required permissions/scopes, and current Atlassian guidance.

Data Center has version-specific REST API documentation, endpoints, authentication options, and capabilities. Do not copy Cloud URLs, API token instructions, or v2 pagination assumptions into a Data Center integration.

### 2. Read-only request pattern

Use a placeholder, never a real credential in a command or committed file:

```text
GET https://<your-site>.atlassian.net/wiki/api/v2/pages?limit=25
Authorization: <configured securely for your approved method>
Accept: application/json
```

The exact path, auth header, scope, response, and available fields must be checked in the API reference for the endpoint and account type. Use environment/secret storage outside the repository. Do not log authorization headers or full sensitive response bodies.

### 3. Cursor pagination algorithm

Cloud REST API v2 documents `limit`, `cursor`, and a next URL in the `Link` header and/or `_links.next`. Follow the returned next link as documented rather than inventing the cursor.

```text
next = initial_request
seen_next_urls = empty set
while next exists:
    if next in seen_next_urls:
        fail("pagination loop detected")
    add next to seen_next_urls
    response = request(next)
    if response.status is 429:
        wait according to documented retry guidance
        retry with a bounded policy
    else if response is not successful:
        fail with sanitized status and request context
    process only authorized results
    next = documented_next_link(response)
```

This generic client algorithm is illustrative, not Atlassian internals. Production clients also need timeout, cancellation, bounded retries, response validation, and deduplication appropriate to their use case.

### 4. Errors and rate limits

Handle authentication failures, forbidden responses, not found, validation errors, server failures, and `429 Too Many Requests` distinctly. Cloud app rate limiting may depend on app type and policy; the current developer docs specify applicable models and retry guidance. Avoid hard-coded quotas copied from an old article.

## Lab: read-only page inventory

**Prerequisites:** A sandbox, API permission, secure local credential storage, and a documented read endpoint.

**Steps:** Request a small page batch; validate the response shape; extract only ID, title, space, and URL fields permitted by your use case; follow pagination links; stop on error; compare the count with a small UI spot-check. Redact personal or restricted content.

**Expected result:** A local, non-committed inventory of authorized sample page metadata with a reproducible request description and no secrets in output.

**Cleanup:** Delete the local sample output and revoke the practice credential when finished.

**Troubleshooting:** For 401, verify the auth method and credential; for 403, verify user access/scopes; for 404, verify the site and endpoint; for 429, follow documented retry guidance. Never retry a failed write blindly.

## Knowledge check

1. **How does Cloud REST API v2 pagination work?** Cursor-based; inspect the documented next link and follow it.
2. **Should a `429` be retried immediately in an unbounded loop?** No. Use documented retry timing and a bounded policy.
3. **Is a Cloud REST example valid for Data Center?** Not without verifying the version-specific API and authentication.

### 📌 Author
**Pradip Gavhankar**
*DevOps | Cloud | DevSecOps | FinOps Learning Journey*

## Further reading

- [Confluence Cloud REST API v2 introduction](https://developer.atlassian.com/cloud/confluence/rest/v2/intro/)
- [Confluence Cloud REST API rate limiting](https://developer.atlassian.com/cloud/confluence/rate-limiting/)
- [Confluence Data Center REST API documentation](https://developer.atlassian.com/server/confluence/rest/)
