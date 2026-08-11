# Stakeholder Analysis

## 1. Stakeholders

| Stakeholder | Role |
|---|---|
| **Customer (Applicant)** | End user who initiates the application and submits documents |
| **Credit Department** | Reviews applications and makes the final approval/rejection decision |
| **Risk Management** | Performs credit scoring and risk assessment |
| **Compliance / Legal** | Ensures adherence to regulatory requirements (KYC, data residency) |
| **IT / Development Team** | Builds and maintains the application system and integrations |
| **Customer Support** | Handles customer inquiries and status requests |

## 2. RACI Matrix

**R** = Responsible, **A** = Accountable, **C** = Consulted, **I** = Informed

| Activity | Customer | Credit Dept | Risk Mgmt | Compliance | IT | Support |
|---|---|---|---|---|---|---|
| Submit application | R | I | – | – | – | – |
| Verify identity (KYC) | I | C | – | A/R | – | – |
| Credit history check | I | C | R | – | – | – |
| Risk scoring | I | I | A/R | – | – | – |
| Final approval decision | I | A/R | C | C | – | – |
| System maintenance | – | I | – | – | A/R | – |
| Handle status inquiries | R | I | – | – | – | A/R |

## 3. System Integration Points

Not every stakeholder interaction happens through direct human involvement — 
several steps are handled by automated backend-to-system calls. The table 
below distinguishes between automated integrations and manual (human-in-
the-loop) steps.

| Verification Step | Backend Calls | Related Department | Automation Level |
|---|---|---|---|
| Identity verification (KYC) | Government Registry API / internal KYC system | Compliance | Automated |
| Credit history check | Credit Bureau API | Risk Management | Automated |
| Risk scoring | Internal Risk Scoring Engine (or 3rd-party service) | Risk Management | Automated |
| Income verification | Social Protection Fund API (if integrated) or manual review | Credit Department | Partially automated |
| Document OCR | Internal / 3rd-party OCR service | IT | Automated |
| Final decision | Core Banking System (updates application status) | Credit Department | Manual review + system update |

**Key insight:** Automating identity, credit history, and risk scoring checks 
significantly reduces processing time compared to the current manual 
process. Income verification and final decision-making still require some 
level of human oversight, which should be reflected in the To-Be process 
flow as a "human checkpoint" step rather than a fully automated one.
