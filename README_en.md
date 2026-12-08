<p align="right">
  <a href="README.md"><img src="https://img.shields.io/badge/한국어-6E7781?style=for-the-badge" alt="한국어"></a>
  <a href="README_en.md"><img src="https://img.shields.io/badge/English-0A66C2?style=for-the-badge" alt="English"></a>
</p>

# Jihun Lee

**Data & Backend Developer** · Python · SQL · FastAPI · Azure

I build services that actually work, connecting everything from data flow to APIs, databases, and runtime environments.

I studied data engineering and cloud-based service development at Microsoft Data School. In my projects, I worked with data processing in Python and SQL, FastAPI and PostgreSQL backends, RAG applications, and Docker- and Kubernetes-based runtime environments.

I have worked in e-commerce for over nine years, including more than six years in merchandising and sales. I pick up unfamiliar domains such as semiconductor fabs through field visits and research, then apply them in projects. I make a point of understanding the problem to be solved and the operational flow before the technology itself, and of documenting the implementation process and verification results. I use AI coding assistants and verify the results with review and testing.

## Portfolio & Resume (PDF)

| Document | English | 한국어 |
| --- | --- | --- |
| Portfolio | [Download](https://github.com/jihun-james-lee/jihun-james-lee/raw/main/portfolio/Portfolio_Jihun_Lee_Master_EN.pdf) | [다운로드](https://github.com/jihun-james-lee/jihun-james-lee/raw/main/portfolio/Portfolio_Jihun_Lee_Master_KR.pdf) |
| Resume | [Download](https://github.com/jihun-james-lee/jihun-james-lee/raw/main/portfolio/Resume_Jihun_Lee_Master_EN.pdf) | [다운로드](https://github.com/jihun-james-lee/jihun-james-lee/raw/main/portfolio/Resume_Jihun_Lee_Master_KR.pdf) |

## What I Work With

| Area | Technologies & Experience |
| --- | --- |
| Backend | Python, FastAPI, REST API, SQLAlchemy, Alembic, Pydantic, Auth0 (JWT) |
| Data | PostgreSQL, Azure SQL, SQL, data collection, transformation, and analysis |
| Cloud & Runtime | Docker, Kubernetes, AKS, Azure App Service, Azure Functions |
| AI Integration | RAG, Azure AI Foundry, Azure OpenAI, Azure AI Search, pgvector |
| Frontend & App | Next.js, React, TypeScript, SwiftUI |
| Collaboration | Git, feature-branch integration, merge conflict resolution, technical documentation |

## Selected Projects

### FAB Smart Factory Monitoring Platform

**Microsoft Data School final team project (Best Award, team) · Private team repository**

A platform that links FAB operational events with process and quality prediction results, so that when an incident occurs, the person in charge can review related information and response evidence and then record the action taken. I learned the semiconductor domain in about a month through a fab tour at the Korea Advanced Nano Fab Center (KANC), papers, and patents, to understand what field workers actually need.

**Team-wide system**

- Manufacturing event processing with Kafka and Flink, and storage in PostgreSQL
- Query APIs built with FastAPI, integrated with web and mobile applications
- Docker-based local runtime environment and Kubernetes/AKS deployment environment
- Integration of manufacturing data, ML inference results, and RAG-based response information

**My contributions**

- Co-designed the system architecture, defining service components and data flow
- Built the SwiftUI-based iOS app and the FastAPI / SQLAlchemy / PostgreSQL API: viewing incidents, checking RAG-based response information, and recording the actions taken by the person in charge
- Enforced field rules on the server: Auth0 JWT (RS256) with role permissions, arrival verification against scanned equipment and location, row locks for concurrent accept/submit, and a state-transition history log
- Integrated the real-time incident feed (read-only source DB connection, duplicate event IDs rejected with 409) and imported SOP and fault data
- Containerized the services, pushed images to ACR, and set up the initial AKS deployment (finalized by the team lead)
- During integration, checked service status and logs to diagnose the causes of errors, and documented the execution procedures

### [MOOV — Integrated Mobility Service Prototype](https://github.com/jihun-james-lee/moov-local)

A team project that integrates maps, authentication, recommendations, and a RAG-based AI chat assistant into a single mobile-centric service.

- Built the RAG pipeline on Azure AI Foundry and Azure AI Search, a RAG mini demo, and the conversation history, TTS, and crisis detection flows
- Improved per-user data separation and the way authentication information and sessions are stored
- Built outing course recommendation logic reflecting region, time, and preference conditions, with database integration
- Found through QA that only 149 of ~1,049 course records were live, and repaired 121 image mappings with SQL, keeping a rollback backup table
- Integrated each teammate's feature branch, checked and resolved merge conflicts (with AI-assisted coding), fixed a container start-up timeout, and deployed the integrated build to Azure App Service
- **Next.js · FastAPI · PostgreSQL · Azure AI Search · Azure App Service**

### [ZERO — Inventory, Demand Forecast & AI Report Dashboard](https://github.com/jihun-james-lee/5dt-team2-Next.js-project-2nd)

A team project that shows inventory risk by product and HUB, sales status, and demand forecast results, and provides AI reports backed by supporting data. The forecast view displays precomputed results (predicted vs. actual weekly quantity).

- Re-collected Naver DataLab data from monthly to daily with Azure Functions into Azure SQL, and designed the feature tables and schema (6 tables)
- Generated seasonality-based synthetic data, because real sales data is confidential and was not obtainable within the project period
- Integrated inventory and sales APIs with the database, and fixed a slow inventory API by replacing ~1,500 per-SKU queries with 4 bulk queries plus an index (289 SKUs in ~2 s)
- Improved the accuracy of risk status and target achievement rate calculations based on safety stock and WOS
- Implemented role-based access control and connected frontend filters to backend APIs
- Integrated each teammate's feature branch, resolved merge conflicts, and deployed the integrated build
- **Next.js · FastAPI · Azure SQL · Azure OpenAI · Azure AI Search**

## Background

- Microsoft Data School — data engineering, cloud, and AI projects; final project Best Award (team)
- Korea National Open University, B.S. Statistics & Data Science (graduated Aug 2026)
- E-commerce for over nine years — more than six years in merchandising and sales, plus finance and corporate strategy
- Microsoft Certified: Azure Data Fundamentals (DP-900), SQLD
- TOEIC 970

## Contact

- Email: halley99@naver.com
- LinkedIn: [linkedin.com/in/jihunjameslee](https://www.linkedin.com/in/jihunjameslee)
