Welcome to the global-compliance-architecture wiki!
# Global Compliance Navigator

> **From Regulatory Awareness to Architecture Action**

**SAP LeanIX Custom Report Contest 2026**

Global Compliance Navigator is an Enterprise Architecture solution that connects **jurisdiction, regulatory scope, compliance readiness, portfolio risk, and governance signals** into one executive architecture experience.

The report transforms compliance from a fragmented, static assessment into a continuous architecture operating cycle:

**DISCOVER → DETERMINE → ASSESS → CONTROL → EVIDENCE → IMPROVE**

---

## Table of Contents

1. [Executive Overview](#executive-overview)
2. [The Enterprise Architecture Problem](#the-enterprise-architecture-problem)
3. [Design Intent](#design-intent)
4. [Solution Overview](#solution-overview)
5. [Global Compliance Flywheel](#global-compliance-flywheel)
6. [Global Jurisdiction & Regulatory Lens](#global-jurisdiction--regulatory-lens)
7. [Portfolio Risk Model](#portfolio-risk-model)
8. [Application Compliance Exposure](#application-compliance-exposure)
9. [Explainable Risk Calculation](#explainable-risk-calculation)
10. [Data Quality & Missing Data](#data-quality--missing-data)
11. [LeanIX Metamodel & Data Architecture](#leanix-metamodel--data-architecture)
12. [Country and Jurisdiction Architecture](#country-and-jurisdiction-architecture)
13. [Pre-MVP: Compliance Security Risk Heatmap](#pre-mvp-compliance-security-risk-heatmap)
14. [MVP Evolution](#mvp-evolution)
15. [Technical Architecture](#technical-architecture)
16. [Implementation Principles](#implementation-principles)
17. [Validation & Deployment](#validation--deployment)
18. [User Experience](#user-experience)
19. [Use Cases](#use-cases)
20. [Target Users](#target-users)
21. [Value Beyond Standard Reports](#value-beyond-standard-reports)
22. [Contest Evaluation Mapping](#contest-evaluation-mapping)
23. [AI-Assisted Development](#ai-assisted-development)
24. [Regulatory Reference Points](#regulatory-reference-points)
25. [Limitations & Governance](#limitations--governance)
26. [Future Roadmap](#future-roadmap)
27. [Three-Minute Demo Flow](#three-minute-demo-flow)
28. [Conclusion](#conclusion)

---

# Executive Overview

## What is Global Compliance Navigator?

Global Compliance Navigator is a SAP LeanIX Custom Report designed to help Enterprise Architecture and governance teams answer three fundamental questions:

### 1. WHERE are we exposed?

Identify the jurisdiction and regulatory context relevant to the portfolio.

### 2. WHY does the exposure matter?

Connect regulatory context with application portfolio risk, business criticality, technical suitability, obsolescence, SixR signals, AI risk, and SSO posture.

### 3. WHAT should we do next?

Use the connected architecture view to identify areas requiring assessment, control, evidence, ownership, or remediation.

---

## Core Concept

Traditional compliance reporting often treats compliance as a point-in-time assessment.

Global Compliance Navigator treats compliance as an **operating cycle**.

```text
JURISDICTION
     ↓
REGULATION
     ↓
APPLICABILITY
     ↓
CONTROL
     ↓
RISK
     ↓
EVIDENCE
     ↓
REMEDIATION
     ↓
IMPROVEMENT
     ↺

# Solution Overview

Global Compliance Navigator brings regulatory context and Enterprise Architecture intelligence together into one connected decision-support experience.

The solution is designed around a simple architecture chain:

**Jurisdiction → Regulatory Scope → Applicability → Application Portfolio → Risk → Governance → Action**

Instead of viewing compliance as an isolated reporting domain, the report connects compliance signals with the architecture landscape.

---

## The Solution at a Glance

```text
                    GLOBAL COMPLIANCE NAVIGATOR

                         ┌─────────────────┐
                         │   JURISDICTION  │
                         └────────┬────────┘
                                  │
                                  ▼
                         ┌─────────────────┐
                         │   REGULATORY    │
                         │      SCOPE      │
                         └────────┬────────┘
                                  │
                                  ▼
                         ┌─────────────────┐
                         │  APPLICABILITY  │
                         └────────┬────────┘
                                  │
                                  ▼
                         ┌─────────────────┐
                         │   APPLICATION   │
                         │    PORTFOLIO    │
                         └────────┬────────┘
                                  │
                                  ▼
                         ┌─────────────────┐
                         │  PORTFOLIO RISK │
                         └────────┬────────┘
                                  │
                                  ▼
                         ┌─────────────────┐
                         │   GOVERNANCE    │
                         │    & ACTION     │
                         └─────────────────┘