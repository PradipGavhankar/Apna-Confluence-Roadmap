# Apna Confluence Learning Roadmap

A practical, progressive course for learning to use, administer, govern, and integrate Atlassian Confluence. Lessons emphasize safe practice, maintainable knowledge spaces, accurate Cloud/Data Center distinctions, and hands-on work using fictional content.

## Who this is for

New Confluence users, documentation owners, team leads, aspiring Confluence administrators, and developers building approved integrations. No prior Atlassian administration experience is required.

## Prerequisites and safe setup

- A web browser and basic comfort with collaborative documents are enough for the beginner modules.
- A Confluence Cloud sandbox or non-production site is recommended for permission, automation, and API labs. A Data Center test instance is optional for the edition-specific comparisons.
- Use fictitious users and sample content. Never test access changes, migration, scripts, or automation on production content.
- API exercises are read-only by default. Keep credentials outside the repository and revoke practice credentials when done.
- Product plans, rollout state, and versions affect feature availability and interface labels. Check the linked official documentation for your own environment before acting.

## Study plan

Suggested pace: 16 modules over 8–12 weeks, around 4–6 hours per week. Complete the knowledge checks and lab in each module before moving on. Skip or revisit modules according to your role and experience.

| Order | Module | Focus |
|---|---|---|
| 00 | [Introduction](./00-Introduction/README.md) | Learning goals, product map, and safe practice |
| 01 | [Setup and Confluence Basics](./01-Setup-and-Confluence-Basics/README.md) | Interface, everyday use, and first pages |
| 02 | [Sites, Spaces, and Permissions](./02-Sites-Spaces-and-Permissions/README.md) | Space design, global access, and space roles |
| 03 | [Pages, Blogs, and Content Tree](./03-Pages-Blogs-and-Content-Tree/README.md) | Content types, hierarchy, history, and traversal |
| 04 | [Editing, Templates, and Page Design](./04-Editing-Templates-and-Page-Design/README.md) | Editor, templates, readable pages, and reuse |
| 05 | [Labels, Macros, and Content Organization](./05-Labels-Macros-and-Content-Organization/README.md) | Labels, macros, and structured content |
| 06 | [Search and Information Architecture](./06-Search-and-Information-Architecture/README.md) | Findability, navigation, and discovery strategy |
| 07 | [Collaboration, Comments, and Notifications](./07-Collaboration-Comments-and-Notifications/README.md) | Feedback, mentions, and collaboration habits |
| 08 | [Workflows, Approvals, and Automation](./08-Workflows-Approvals-and-Automation/README.md) | Review patterns and safe automation logic |
| 09 | [RBAC and Access Control](./09-RBAC-and-Access-Control/README.md) | Role concepts, effective access, and diagnosis lab |
| 10 | [Jira and Other Integrations](./10-Jira-and-Other-Integrations/README.md) | Jira-connected documentation and integration choices |
| 11 | [Administration, Governance, and Auditing](./11-Administration-Governance-and-Auditing/README.md) | Admin responsibilities, lifecycle, and controls |
| 12 | [REST API and Developer Concepts](./12-REST-API-and-Developer-Concepts/README.md) | Safe API reading, pagination, and processing logic |
| 13 | [Backup, Migration, and Troubleshooting](./13-Backup-Migration-and-Troubleshooting/README.md) | Inventory, migration planning, and validation |
| 14 | [Security and Production Playbook](./14-Security-and-Production-Playbook/README.md) | Security principles and production readiness |
| 15 | [Hands-on Projects](./15-Hands-on-Projects/README.md) | Six guided projects from personal KB to API inventory |
| 16 | [Interview Questions and Answers](./16-Interview-Questions-and-Answers/README.md) | Role-based questions, model answers, and scoring |
| — | [Glossary](./Glossary/README.md) | Shared terminology and product caveats |
| — | [Snaps](./Snaps/README.md) | Authorized screenshot and diagram capture checklist |
| — | [Templates](./Templates/README.md) | Reusable documentation patterns |

## Learning outcomes

By the end, you should be able to create findable knowledge spaces, explain how Confluence access is configured, make content reusable, choose safe workflow and integration patterns, perform a read-only API inventory, and plan governance or migration work with clear validation criteria.

## Platform and accuracy notes

- The course uses Confluence Cloud as its main hands-on context and identifies Data Center differences where relevant. It does not assume Cloud and Data Center share the same interface, permissions, APIs, plans, or feature availability.
- Cloud space roles are a role-based access model available in supported sites; availability and controls may depend on rollout and plan. Existing/global permissions and content restrictions still matter. Do not equate role-based access with an assumption that all access is determined by one role.
- Cloud content restrictions include parent/space access effects, and access can come through multiple sources. Use the official troubleshooting guidance and the permission-inspection feature only where available.
- Pseudocode in this course is generic operational reasoning, not a description of Atlassian's proprietary internals.
- Official sources are linked in the relevant modules. Recheck them against the product version and plan you use.

## Screenshots and diagrams

No product screenshots are included. Use [Snaps/capture-checklist.md](./Snaps/capture-checklist.md) to plan authorized captures and diagrams. Do not represent a mockup as the real interface or capture a live site without authorization.

### 📌 Author
**Pradip Gavhankar**
*DevOps | Cloud | DevSecOps | FinOps Learning Journey*

## Official references

- [Confluence Cloud documentation](https://support.atlassian.com/confluence-cloud/)
- [Confluence Data Center documentation](https://confluence.atlassian.com/doc/)
- [Confluence Cloud REST API v2](https://developer.atlassian.com/cloud/confluence/rest/v2/intro/)
- [Atlassian University](https://university.atlassian.com/)
