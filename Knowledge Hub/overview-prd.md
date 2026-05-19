# Digital ISS — Overview PRD

## Key links

| Resource | Link |
|----------|------|
| Figma | [DISS designs](https://www.figma.com/design/Rg1HfIWUCluqrQqyU2JkJ8/DISS?node-id=682-35973&p=f&t=DqYScrr6VCOwjfFA-0) |
| DISS Initiative | [ClickUp](https://app.clickup.com/t/86dz6qmaz) |
| Epic: Foundational Work | [ClickUp](https://app.clickup.com/t/86dy29t0g) |
| Epic: P2T & Allocate New Account Approval Flows | [ClickUp](https://app.clickup.com/t/86dy29x0k) |
| Epic: Edit Flows | [ClickUp](https://app.clickup.com/t/86dzvxz5q) |
| Epic: Investment Solutions Workflows | [ClickUp](https://app.clickup.com/t/86e1fbp5v) |

---

## Summary

Replace the manual, DocuSign-based Investment Strategy Statement (ISS) workflow with a digital solution on the Ethic platform. Advisors approve strategy guidelines on-platform; the ISS becomes the golden source of truth for portfolio management, engine checks, and strategy creation—reducing operational risk, manual effort, and client friction.

---

## What is the ISS?

An **Investment Strategy Statement (ISS)** is a document that codifies a client's or advisor's strategy guidelines and constraints, serving as the official documentation for Ethic in managing the portfolio.

| Attribute            | Detail                                                                                                                                      |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **Legal status**     | Not legally binding. Designed to prevent parameter disagreements and maintain clear records. The **sub-advisor agreement** is load-bearing. |
| **Content**          | Sustainability preferences, benchmark selection, tax management, and other strategy parameters.                                             |
| **System of record** | Fields codified in the ISS are also codified in **AIME at the STRATEGY level**.                                                             |
| **Creation**         | Generated and manually populated in **Salesforce** by the CS team after the client approves a strategy request (on or off-platform).        |
| **Approval**         | Emailed to the client and **Head of Portfolio Management (Jane)** for signature prior to trade execution.                                   |

---

## Current state & pain

ISS workflows introduce risk, human error, and a fragmented client and internal experience spanning multiple entry and end points.

The ISS and related workflows are **negatively impacting growth and efficiency**, introducing **operational risk**, and delivering a **sub-optimal client experience**.

### Growth

Some existing and prospective client firms have reported that the ISS workflow is a **major blocker to migrating accounts**. It adds paperwork many clients are unfamiliar with and creates bottlenecks at firms with only a handful of approved signatories.

### Efficiency

Manual work is a significant calorie burn across the organization, including:

- Drafting documents
- Storing and viewing documents
- Extracting data from documents
- Maintaining templates
- Status tracking

### Operational risk

- **Documents as source of truth** — Strategy and engine checks rely on data embedded in docs rather than a structured, authoritative system.
- **Off-platform client requests** — Breaks in internal and external user journeys, unclear approver/permissions structure, and no single source of truth.

---

## Problems to solve & desired outcomes

| Problem | Desired outcome |
|---------|-----------------|
| DocuSign-based ISS | **Replace** with a digital solution that advisors approve on the Ethic platform and that is stored as the **golden source of truth** on a new maintenance page |
| Off-platform portfolio requests | **Move** all portfolio requests and approvals **on-platform** |
| Fragmented journeys | **Create uniform** starting and ending journeys for all stakeholders |
| Approval & permissions | **Simplify** approval and permissioning |
| Scattered strategy data | **Client guidelines** as the golden source of truth for CS, PMs, clients, and systems (including AIME/engine checks) |
| Manual, error-prone ops | **Operational efficiency** — streamline workflows for CS, PMs, and clients |
| Risk from doc-based truth | **Reduce ops risk** by eliminating reliance on document data for strategy creation and validation |

---

## Scope note

This document is the **project overview**. Detailed requirements, user stories, API contracts, and endpoint specs live in sibling folders (e.g. Backend Endpoints).
