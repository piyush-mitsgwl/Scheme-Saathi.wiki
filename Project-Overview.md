# Project Overview

## 1. Introduction

**Scheme Saathi** is an Agentic Citizen Service Navigator designed to simplify access to government welfare schemes and public services.

Citizens often struggle to discover relevant government schemes, understand eligibility requirements, identify necessary documents, and navigate application procedures. Information is distributed across multiple government portals, documents, departments, and platforms, making the process confusing and time-consuming.

Scheme Saathi addresses this problem through an intelligent, multilingual platform that combines AI agents, Retrieval-Augmented Generation (RAG), and verified government information to guide citizens throughout their public-service journey.

The platform aims to make government services more accessible, understandable, and easier to navigate.

---

## 2. Problem Statement

Government welfare schemes and public services are often difficult for citizens to access because:

- **Fragmented Information:** Scheme details are distributed across multiple government websites, portals, PDFs, and departments.
- **Eligibility Confusion:** Citizens may struggle to determine which schemes they qualify for because of complex eligibility conditions.
- **Documentation Challenges:** Applicants may not know which documents are required or how to prepare them.
- **Procedural Complexity:** Application procedures, deadlines, and official processes can be difficult to understand.
- **Language Barriers:** Information may not be readily accessible in the citizen's preferred language.
- **Lack of Guidance:** Citizens often have to independently navigate multiple platforms without personalized assistance.
- **Limited Application Visibility:** Tracking application progress and understanding the next steps may be difficult.

These challenges can prevent eligible citizens from discovering and accessing benefits intended for them.

---

## 3. Proposed Solution

Scheme Saathi provides a unified, AI-powered platform that acts as an intelligent guide for government schemes and citizen services.

Instead of requiring users to manually search through multiple government portals, the platform allows them to describe their circumstances and requirements through a conversational interface.

The system uses specialized AI agents and a verified knowledge base to:

1. Understand the citizen's requirements and circumstances.
2. Discover relevant government schemes and services.
3. Evaluate eligibility against documented scheme conditions.
4. Explain scheme benefits, eligibility criteria, and application procedures.
5. Generate personalized document checklists.
6. Provide multilingual assistance and clarification.
7. Guide citizens toward official application channels.
8. Assist with application status information where authorized integrations are available.

The platform prioritizes reliable information, transparent explanations, and user control.

---

## 4. Project Objectives

The primary objectives of Scheme Saathi are:

- Simplify the discovery of government schemes and public services.
- Help citizens understand their eligibility for welfare schemes.
- Provide accurate and source-grounded information.
- Reduce confusion around documentation and application procedures.
- Support multilingual and conversational interactions.
- Automate information retrieval and citizen assistance through specialized AI agents.
- Improve accessibility to government services.
- Establish a modular and extensible architecture for integrating additional schemes, departments, and services.

---

## 5. Target Users

Scheme Saathi is designed for citizens who need assistance accessing government schemes and public services.

| User Group | Primary Requirements |
|---|---|
| Students | Scholarships, educational assistance, and student welfare schemes |
| Farmers | Agricultural subsidies, financial assistance, and farming-related schemes |
| Women | Women empowerment, financial assistance, and welfare schemes |
| Senior Citizens | Pension schemes, healthcare benefits, and social security |
| Unemployed Individuals | Employment assistance, skill development, and training schemes |
| Low-Income Families | Financial assistance, housing, food security, and welfare benefits |
| General Citizens | Government services, eligibility information, and application guidance |

---

## 6. Core Features

### 6.1 Intelligent Scheme Discovery

- Discover relevant government schemes based on citizen circumstances.
- Search across a structured knowledge base of government schemes.
- Recommend potentially relevant schemes.
- Present scheme information with supporting official sources.

### 6.2 Eligibility Assessment

- Collect relevant citizen information.
- Evaluate eligibility against documented scheme requirements.
- Identify satisfied and unsatisfied conditions.
- Highlight missing information requiring clarification.
- Explain the reasoning behind eligibility assessments.

### 6.3 Scheme Information Assistance

- Explain scheme objectives and benefits.
- Present eligibility criteria in understandable language.
- Explain application procedures.
- Provide relevant official links and references.
- Identify outdated, incomplete, or conflicting information.

### 6.4 Document Assistance

- Generate scheme-specific document checklists.
- Explain the purpose of required documents.
- Identify missing documents.
- Guide citizens through document preparation.

### 6.5 Multilingual Conversational Interface

- Allow citizens to interact through natural language.
- Support multilingual queries and responses.
- Simplify complex government terminology.
- Provide conversational clarification when information is incomplete.

### 6.6 Application Guidance

- Guide users through official application procedures.
- Direct citizens to authorized government application portals.
- Explain application requirements and next steps.
- Support application status assistance when suitable official integrations are available.

### 6.7 Personalized Citizen Assistance

- Maintain relevant conversational context.
- Avoid repeatedly asking for information already provided when appropriate.
- Tailor scheme discovery and explanations to the citizen's circumstances.
- Request clarification before making uncertain assessments.

---

## 7. Technology and Engineering Approach

Scheme Saathi follows a modular, agentic architecture combining several technologies.

| Component | Purpose |
|---|---|
| Multi-Agent System | Divides citizen assistance into specialized responsibilities |
| Agent Orchestrator | Coordinates agents and manages the execution flow |
| Retrieval-Augmented Generation (RAG) | Retrieves relevant government information to ground AI responses |
| Vector Database | Stores and retrieves semantic representations of scheme documents |
| Embedding Models | Convert text into vector representations for semantic search |
| Backend APIs | Connect the frontend, agents, databases, and external services |
| Frontend Application | Provides the citizen-facing interface |
| Authentication & Security | Protects user accounts, information, and application access |
| Government Data Sources | Supply official scheme information and public-service resources |

Specific frameworks, models, and infrastructure components will be documented in the relevant technical pages and updated as implementation decisions are finalized.

---

## 8. Project Scope

### In Scope

- Central Government scheme discovery.
- Madhya Pradesh State Government scheme discovery.
- Government information collection and verification.
- Structured scheme knowledge-base development.
- RAG-based information retrieval.
- Multi-agent citizen assistance.
- Eligibility assessment and explanations.
- Document checklist generation.
- Multilingual conversational assistance.
- Citizen-facing web application.
- Backend APIs and database integration.
- Authentication and security.
- Testing, deployment, and technical documentation.

### Out of Scope

The following capabilities are not assumed to be available without authorized integrations:

- Direct submission of government applications.
- Guaranteed approval of scheme applications.
- Direct modification of government records.
- Access to private government databases.
- Unrestricted retrieval of confidential citizen information.
- Guaranteed real-time application status tracking.

Where direct integrations are unavailable, Scheme Saathi will guide citizens to the relevant official government channels.

---

## 9. Project Development Structure

The development process is organized into eight milestones.

| Milestone | Name | Focus |
|---|---|---|
| M1 | Government Data & Research | Identify, collect, and verify official government information |
| M2 | Agent Database & RAG Infrastructure | Build the knowledge base and retrieval pipeline |
| M3 | Multi-Agent System | Develop specialized agents and orchestration |
| M4 | User Interface & Application | Build the citizen-facing application |
| M5 | Backend & API Architecture | Implement backend services and integrations |
| M6 | Authentication & Security | Implement identity, access control, and security mechanisms |
| M7 | Testing & Deployment | Verify system quality and deploy the application |
| M8 | Documentation | Maintain technical and project documentation |

---

## 10. Expected Impact

Scheme Saathi aims to create meaningful improvements in how citizens discover and understand government services.

| Area | Expected Benefit |
|---|---|
| Accessibility | Make scheme information easier to discover |
| Awareness | Help citizens identify potentially relevant schemes |
| Transparency | Explain eligibility requirements and information sources |
| Efficiency | Reduce manual searching across multiple portals |
| Documentation | Simplify understanding of document requirements |
| Inclusivity | Improve access through multilingual assistance |
| Reliability | Encourage source-grounded and verifiable information |

The platform is intended to reduce information barriers between citizens and government welfare services.

---

## 11. Key Design Principles

### Accuracy and Reliability

Government-related responses should be grounded in verified and traceable information.

### Transparency

The system should explain eligibility assessments, supporting conditions, and information limitations.

### Privacy and Security

Personal information must be handled securely and collected only when necessary.

### Human Control

Citizens must remain in control of consequential actions. Applications must not be submitted without explicit consent and authorized access.

### Modularity

Each system component should have a clearly defined responsibility and interface.

### Extensibility

The architecture should support the addition of new schemes, government departments, languages, and services.

### Maintainability

Technical documentation, source metadata, and implementation details should remain consistent with the evolving system.

---

## 12. Project Repository

**Repository:** [Scheme Saathi - GitHub](https://github.com/piyush-mitsgwl/Scheme-Saathi)

The repository contains the source code, development issues, milestones, project management resources, and technical implementation.

The GitHub Wiki serves as the central reference for the project's architecture, engineering decisions, development procedures, and documentation.

---

## 13. Future Scope

Potential future enhancements include:

- Expansion to additional state government schemes.
- Integration with more official government APIs and services.
- Voice-based citizen interaction.
- Improved regional language support.
- Personalized notifications and deadline reminders.
- Authorized application status integrations.
- Advanced document understanding and verification assistance.
- Analytics for identifying common citizen information needs.
- Integration with additional public-service platforms.

These enhancements will be considered based on feasibility, availability of authorized data sources, and project priorities.

---

**Document Status:** Living Document  
**Project:** Scheme Saathi  
**Repository:** https://github.com/piyush-mitsgwl/Scheme-Saathi