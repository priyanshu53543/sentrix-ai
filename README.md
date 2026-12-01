# SENTRIX AI
### Agentic AI Security Operations Platform

**Intelligence That Defends.**

SENTRIX AI is an AI-powered Security Operations Center (SOC) platform designed to help security analysts monitor alerts, investigate potential threats, manage incidents, and coordinate security workflows.

It combines specialist AI agents, configurable workflows, security integrations, and human-supervised response processes in one interface.

> SENTRIX AI is a customized and rebranded fork of the open-source [Vigil SOC](https://github.com/Vigil-SOC/vigil) project. It builds upon the original project's architecture and capabilities while introducing a distinct identity and user-facing experience.

---

## Overview

Security teams often face large volumes of alerts, fragmented security tools, and time-consuming investigation processes.

SENTRIX AI aims to make security operations more accessible and efficient by providing an intelligent platform where analysts can:

- Review and prioritize security alerts.
- Investigate suspicious activity with AI assistance.
- Organize incidents into cases.
- Use specialist agents for different security tasks.
- Coordinate repeatable investigation workflows.
- Connect external security tools through integrations.
- Review and approve proposed response actions.

The platform is designed around human-supervised security operations rather than unrestricted autonomous response.

## Key Features

### 1. AI Security Assistant — Ask SENTRIX
An AI-powered conversational interface for interacting with the security operations platform.

### 2. Specialist AI Agents
The underlying platform provides specialist agents for tasks such as:

- Alert triage
- Security investigations
- Threat hunting
- Incident response
- Threat intelligence
- MITRE ATT&CK mapping
- Forensics and reporting

### 3. Security Alert Management
A centralized interface for reviewing findings, understanding their severity, and managing investigation status.

### 4. Case Management
Organize related findings and investigation activity into security cases.

### 5. Workflow Automation
Define repeatable security workflows using Markdown-based workflow definitions.

### 6. Security Integrations
Connect external security platforms through the Model Context Protocol (MCP), subject to the availability and configuration of individual integrations.

### 7. Human Approval
Proposed response actions can be routed through approval requests so analysts retain control over important security decisions.

---

## Architecture

SENTRIX AI inherits the underlying Vigil architecture.

The major components include:

| Component | Technology |
|---|---|
| Frontend | React, TypeScript, Vite |
| Backend | Python |
| Agent layer | Node.js |
| Database | PostgreSQL |
| Caching | Redis |
| LLM Gateway | Bifrost |
| AI models | Configurable LLM providers |
| Integrations | Model Context Protocol (MCP) |
| Deployment | Docker and local processes |

### Architecture Flow

```text
        Security Data Sources
                 |
                 v
        Security Integrations
               (MCP)
                 |
                 v
          SENTRIX Platform
                 |
       +---------+---------+
       |         |         |
       v         v         v
    Findings   Cases    Workflows
       |         |         |
       +---------+---------+
                 |
                 v
          AI Agent Layer
                 |
                 v
          Ask SENTRIX
                 |
                 v
        Analyst Recommendations
                 |
                 v
         Human Approval
                 |
                 v
       Approved Response Actions
```

---

## Installation

### Prerequisites

- Ubuntu or a supported Linux environment
- Docker
- Node.js 20+
- Git
- An LLM provider for AI functionality

Windows users can run the project through Ubuntu on WSL2 with Docker Desktop integration.

### Quick Start

Clone the SENTRIX repository:

```bash
git clone https://github.com/priyanshu53543/sentrix-ai.git
cd sentrix-ai
```

Start the application:

```bash
./start.sh
```

Open the application:

| Service | Address |
|---|---|
| SENTRIX Frontend | http://localhost:6988 |
| Backend API | http://localhost:6987 |
| API Documentation | http://localhost:6987/docs |

Create your administrator account through the initial setup screen.

**Important:** The first-run setup process generates the required credentials and configuration. Keep your local `.env` file private.

---

## AI Configuration

SENTRIX uses the underlying platform's configurable LLM provider system.

To configure a provider:

1. Open SENTRIX AI.
2. Navigate to Settings.
3. Open AI Models.
4. Configure an available provider.
5. Add the appropriate API credentials.
6. Select an available model and assign it to the relevant agent.

Supported provider options depend on the underlying platform and provider configuration.

Never commit API keys, database passwords, authentication tokens, or other secrets to GitHub.

---

## Project Status

SENTRIX AI is under active development.

The current customized version includes:

- SENTRIX AI branding and interface updates.
- Custom logo and favicon.
- Updated assistant identity: Ask SENTRIX.
- Updated application titles and user-facing labels.
- The underlying Vigil SOC application architecture.

AI provider connectivity, individual integrations, live security data ingestion, and automated response capabilities must be configured and tested separately.

Demo data should not be interpreted as live security telemetry.

---

## Roadmap

Planned areas of development include:

- Further SENTRIX-specific UI improvements.
- Improved AI-assisted security investigations.
- More comprehensive investigation summaries.
- Additional security integrations.
- Better incident visualization.
- Improved reporting and analyst experience.
- Testing and validation of AI-assisted workflows.

---

## Screenshots

Screenshots and demonstration videos will be added as the project develops.

---

## Original Project and Attribution

SENTRIX AI is derived from **[Vigil SOC](https://github.com/Vigil-SOC/vigil)**.

We acknowledge the original Vigil developers and contributors for their open-source work.

- Original project: https://github.com/Vigil-SOC/vigil
- Original documentation: https://vigilsoc.org
- Original license: Apache License 2.0

This repository retains the original project's license and applicable attribution notices. SENTRIX-specific modifications are maintained in this repository.

## License

This project is distributed under the Apache License 2.0, subject to the terms of the original project and its retained license notices.

See [LICENSE](LICENSE) for details.

---

**SENTRIX AI — Intelligence That Defends.**
