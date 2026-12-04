
# TestPilot AI 2.0

### Autonomous Software Testing & AI-Powered QA Platform

TestPilot AI is a full-stack software testing platform that
combines autonomous browser automation, intelligent test
execution, evidence-based defect verification, and AI-assisted
quality assurance.

![Status](https://img.shields.io/badge/Status-Completed-success)
![Tests](https://img.shields.io/badge/Tests-154%20Passed-success)
![Version](https://img.shields.io/badge/Version-2.0-blue)
![Docker](https://img.shields.io/badge/Docker-Verified-blue)

## Problem Statement

Traditional software testing requires significant manual effort
to explore websites, execute test cases, identify defects,
verify results, and generate reports.

TestPilot AI aims to reduce repetitive testing activities
while distinguishing verified defects from unsupported
observations.

## Key Features

- Autonomous website exploration
- Intelligent test planning and execution
- Functional and technical defect detection
- Evidence-based defect verification
- Defect reproducibility analysis
- Defect deduplication
- Test coverage analysis
- Multimodal AI Copilot
- Retrieval-Augmented Generation (RAG)
- PDF document and screenshot analysis
- Automated PDF report generation
- Persistent testing history
- Docker containerization

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, FastAPI |
| Browser Automation | Playwright |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Database Migration | Alembic |
| AI Integration | Groq API |
| Knowledge Retrieval | RAG |
| Document Processing | PyMuPDF |
| Image Processing | Pillow |
| Automated Testing | Pytest |
| Containerization | Docker |
| Version Control | Git, GitHub |

## System Architecture

```mermaid
flowchart TD
    A[Web Dashboard] --> B[FastAPI Backend]
    B --> C[Autonomous Testing Engine]
    B --> D[AI Copilot]
    C --> E[Browser Automation]
    E --> F[Evidence Verification]
    F --> G[Defect Analysis]
    G --> H[(PostgreSQL)]
    G --> I[PDF Reporting]
    H --> D
    D --> J[Knowledge Retrieval]
    J --> K[LLM Integration]
    K --> A
    I --> A
```

## Project Evaluation

The platform was evaluated using an intentionally buggy
software testing demonstration website.

| Evaluation Metric | Result |
|---|---:|
| Pages Explored | 15 |
| URLs Discovered | 17 |
| Website Testing Scenarios | 92 |
| Confirmed Functional Defects | 1 |
| Unique Technical Findings | 1 |
| Duplicate Technical Findings Removed | 14 |
| Automated Regression Tests | 154 |
| Regression Tests Passed | 154 |
| Regression Tests Failed | 0 |

The regression test pass rate was 100% for the recorded
test suite. This does not represent overall defect
detection accuracy.

## Key Engineering Highlights

- Full-stack application development
- REST API architecture
- Autonomous browser interactions
- Evidence-based software testing
- AI-assisted quality assurance
- Relational database integration
- Automated regression testing
- Containerized application execution

## Project Screenshots

Application screenshots and demonstration materials
will be added to this section.

## Current Status

- Application development completed
- Autonomous testing implemented
- AI Copilot integrated
- PostgreSQL persistence implemented
- PDF reporting implemented
- Docker execution verified
- 154 automated regression tests passed locally

## Limitations

- Automated testing does not guarantee complete website coverage.
- AI-generated recommendations require independent verification.
- Some testing outcomes require manual review.
- Currently designed for local execution and authorized testing.
- Not yet deployed as a public production service.

## Source Code Availability

This repository serves as the public project showcase.

The complete source code and internal implementation are
maintained in a private repository to protect intellectual
property.

Source code access may be provided upon request for
recruitment and technical evaluation purposes.

## Author

**Priyadharshini S**

B.Tech – Information Technology

Sri Ramakrishna Institute of Technology

Interests: Software Development, QA Automation,
Backend Engineering and AI-Integrated Applications.

## Copyright

Copyright © 2026 Priyadharshini S.

All rights reserved.
