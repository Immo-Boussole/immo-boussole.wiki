# 🧭 Vue d'Ensemble de l'Architecture & Écosystème Immo-Boussole

Ce guide présente l'architecture globale de l'écosystème **Immo-Boussole** et la façon dont ses trois composants principaux — **Application Web Principale**, **Extension Web (WebExtension)** et **Orchestrateur** — s'articulent pour former une plateforme complète de centralisation et de suivi immobilier.

---

## 🌐 Vue d'Ensemble de l'Écosystème

```mermaid
flowchart TB
    subgraph Browser["Navigateurs Clients"]
        Ext["🧩 Extension Web Immo-Boussole<br/>(Firefox, Chrome, Edge)"]
        UserUI["🖥️ Navigateur Utilisateur<br/>(PC / Mobile)"]
    end

    subgraph RealEstate["Portails Immobiliers"]
        LBC["LeBonCoin"]
        FIG["Figaro Immobilier"]
        SEL["SeLoger / BienIci / Autres"]
    end

    subgraph CoreApp["🧭 Instance Principale Immo-Boussole"]
        API["API REST & Ingestion FastAPI"]
        Scrapers["Moteur de Scraping & Planificateur<br/>(Playwright / Browserless)"]
        DB[(Base SQLite)]
        Media[(Photos & Médias Locaux)]
        LLM["Assistant IA & Analyses Ollama"]
        MCP["Serveur Model Context Protocol (MCP)"]
    end

    subgraph OrchestratorHost["🎛️ Orchestrateur Immo-Boussole"]
        OrchCLI["CLI Typer"]
        OrchUI["Tableau de Bord Web"]
        DockerMgr["Moteur Docker SDK (python-on-whales)"]
        OrchMCP["Serveur MCP Orchestrateur"]
    end

    subgraph ExternalServices["Services & Intégrations Externes"]
        GCal["Google Calendar (Visites)"]
        GCont["Google Contacts (Agences)"]
        Claude["Claude Desktop / LLM Externes"]
        Proxy["Pool de Proxies Résidentiels"]
    end

    Ext -->|Extraction 1-Clic| API
    Ext -->|Pré-extraction DOM| LBC
    Ext -->|Pré-extraction DOM| FIG
    UserUI -->|Interactions / Avis| API
    Scrapers -->|Scraping Automatisé| RealEstate
    Scrapers -->|Contournement Anti-Bot| Proxy
    API --> DB
    API --> Media
    API --> LLM
    API --> GCal
    API --> GCont
    MCP --> Claude

    OrchCLI --> DockerMgr
    OrchUI --> DockerMgr
    DockerMgr -->|Socket Local / SSH Distant / TCP| CoreApp
    OrchMCP --> Claude
```

---

## 📦 Détail des Composants

### 1. Application Web Principale (`immo-boussole`)
- **Dépôt GitHub** : [https://github.com/Immo-Boussole/immo-boussole](https://github.com/Immo-Boussole/immo-boussole)
- **Rôle** : Cœur applicatif, centralisation des données et interface principale de recherche et suivi.
- **Fonctionnalités clés** :
  - Scrapers multi-portails (plus de 10 plateformes immobilières).
  - Planificateur d'arrière-plan automatisé (de 6h00 à 22h30).
  - Notes collaboratives multi-utilisateurs, critères d'évaluation, avantages et inconvénients.
  - Vue cartographique interactive et synthèse IA du « Bien Idéal ».
  - Serveur Model Context Protocol (MCP) pour Claude Desktop.
  - Module de sauvegarde et restauration en un clic (archive ZIP).

### 2. Extension Navigateur (`immo-boussole-extension`)
- **Dépôt GitHub** : [https://github.com/Immo-Boussole/immo-boussole-extension](https://github.com/Immo-Boussole/immo-boussole-extension)
- **Rôle** : Ingestion instantanée des annonces directement lors de la navigation sur les portails.
- **Fonctionnalités clés** :
  - Compatible Manifest V3 sur Firefox, Chrome et Edge.
  - Boutons d'action intégrés (*« 🧭 Ajouter à Immo-Boussole »*) sur les cartes de recherche et pages de détail.
  - Pré-extraction DOM intelligente (titre, prix, surface, pièces, photos haute résolution).
  - Stockage isolé et sécurisé des jetons d'accès API.

### 3. Orchestrateur de Flotte (`immo-boussole-orchestrator`)
- **Dépôt GitHub** : [https://github.com/Immo-Boussole/immo-boussole-orchestrator](https://github.com/Immo-Boussole/immo-boussole-orchestrator)
- **Rôle** : Plan de contrôle pour déployer, administrer et mettre à jour plusieurs instances Immo-Boussole sur des hôtes Docker locaux et distants.
- **Fonctionnalités clés** :
  - Interface CLI unifiée (`orchestrator`) et interface web moderne.
  - Prise en charge des sockets Docker locaux et des serveurs distants via SSH / TCP TLS.
  - Surveillance de l'état en direct, streaming de logs et clonage d'instances.
  - Déclenchement de sauvegardes et processus de mise à jour simplifiés.
  - Serveur MCP dédié à l'orchestration et alertes Webhook/SMTP.

---

## 🔗 Guides Wiki Associés

- [Installation Docker & Cloudflare (Application Principale)](Installation-Docker-FR)
- [Guide de l'Extension Web](WebExtension-Setup-FR)
- [Guide de l'Orchestrateur](Orchestrator-Setup-FR)
- [Intégration Serveur MCP](MCP-Setup-FR)
- [Configuration Proxies](Proxy-Setup-FR)
- [Standards de Documentation](Documentation-Standards-FR)
