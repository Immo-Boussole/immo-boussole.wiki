# 🧭 Immo-Boussole Architecture & Ecosystem Overview

This guide details the global architecture of the **Immo-Boussole** ecosystem and how its three main components—**Core Web Application**, **WebExtension**, and **Orchestrator**—integrate to provide a complete real estate cataloging and tracking platform.

---

## 🌐 Ecosystem Overview

```mermaid
flowchart TB
    subgraph Browser["Client Browsers"]
        Ext["🧩 Immo-Boussole WebExtension<br/>(Firefox, Chrome, Edge)"]
        UserUI["🖥️ User Web Browser<br/>(Desktop / Mobile)"]
    end

    subgraph RealEstate["Real Estate Portals"]
        LBC["LeBonCoin"]
        FIG["Figaro Immobilier"]
        SEL["SeLoger / BienIci / Others"]
    end

    subgraph CoreApp["🧭 Immo-Boussole Core Instance"]
        API["FastAPI REST & Ingestion API"]
        Scrapers["Scraping Engine & Scheduler<br/>(Playwright / Browserless)"]
        DB[(SQLite Database)]
        Media[(Local Photos / Media)]
        LLM["Ollama AI Assistant & Analysis"]
        MCP["Model Context Protocol (MCP) Server"]
    end

    subgraph OrchestratorHost["🎛️ Immo-Boussole Orchestrator"]
        OrchCLI["Typer CLI"]
        OrchUI["Web Control Dashboard"]
        DockerMgr["Docker SDK Engine (python-on-whales)"]
        OrchMCP["Orchestrator MCP Server"]
    end

    subgraph ExternalServices["External Services & Integrations"]
        GCal["Google Calendar (Visits)"]
        GCont["Google Contacts (Agencies)"]
        Claude["Claude Desktop / External LLMs"]
        Proxy["Residential Proxy Pool"]
    end

    Ext -->|1-Click Extraction| API
    Ext -->|DOM Pre-extraction| LBC
    Ext -->|DOM Pre-extraction| FIG
    UserUI -->|Interact / Reviews| API
    Scrapers -->|Automated Scraping| RealEstate
    Scrapers -->|Bypass Anti-Bot| Proxy
    API --> DB
    API --> Media
    API --> LLM
    API --> GCal
    API --> GCont
    MCP --> Claude

    OrchCLI --> DockerMgr
    OrchUI --> DockerMgr
    DockerMgr -->|Local Socket / Remote SSH / TCP| CoreApp
    OrchMCP --> Claude
```

---

## 📦 Component Breakdown

### 1. Core Web Application (`immo-boussole`)
- **Repository**: [https://github.com/Immo-Boussole/immo-boussole](https://github.com/Immo-Boussole/immo-boussole)
- **Role**: Central data hub and main web interface for property tracking.
- **Key Capabilities**:
  - Multi-platform scrapers (10+ real estate portals).
  - Background scheduler (hourly automated updates from 6:00 to 22:30).
  - Multi-user collaborative notes, criteria ratings, and pros/cons.
  - Interactive map view and AI-powered "Ideal Property" synthesis.
  - Model Context Protocol (MCP) server for Claude Desktop.
  - Backup & restore module (one-click ZIP export/import).

### 2. Browser WebExtension (`immo-boussole-extension`)
- **Repository**: [https://github.com/Immo-Boussole/immo-boussole-extension](https://github.com/Immo-Boussole/immo-boussole-extension)
- **Role**: Instant property ingestion directly while browsing portal search feeds and detail pages.
- **Key Capabilities**:
  - Manifest V3 compliant across Firefox, Chrome, and Edge.
  - Injects *"🧭 Add to Immo-Boussole"* action buttons on search cards and detail views.
  - Smart DOM pre-extraction (title, price, area, rooms, high-res photos).
  - Isolated secure storage for API key and instance URL.

### 3. Fleet Orchestrator (`immo-boussole-orchestrator`)
- **Repository**: [https://github.com/Immo-Boussole/immo-boussole-orchestrator](https://github.com/Immo-Boussole/immo-boussole-orchestrator)
- **Role**: Control plane for managing multiple Immo-Boussole instances across local and remote Docker hosts.
- **Key Capabilities**:
  - Unified CLI (`orchestrator`) and web dashboard.
  - Support for local Docker sockets and remote hosts over SSH / TCP TLS.
  - Health checks, real-time log streaming, and instance cloning.
  - Automated backups and update workflows.
  - Dedicated Orchestrator MCP server and Webhook/SMTP alerting.

---

## 🔗 Related Wiki Guides

- [Docker & Cloudflare Deployment (Core App)](Installation-Docker-EN)
- [WebExtension Setup & Usage](WebExtension-Setup-EN)
- [Orchestrator Setup & Operations](Orchestrator-Setup-EN)
- [MCP Server Setup](MCP-Setup-EN)
- [Proxy Configuration](Proxy-Setup-EN)
- [Documentation Standards](Documentation-Standards-EN)
