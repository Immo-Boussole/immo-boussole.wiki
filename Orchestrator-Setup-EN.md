# 🎛️ Immo-Boussole Orchestrator Setup & Operations

The **Immo-Boussole Orchestrator** is a centralized control plane and command-line utility designed to deploy, operate, monitor, and update multiple [Immo-Boussole](https://github.com/Immo-Boussole/immo-boussole) instances across local and remote Docker hosts.

---

## 🚀 Key Capabilities

- **Multi-Instance Lifecycle**: Create, start, stop, restart, update, and remove instances from a single tool.
- **Multi-Host Connectivity**: Connect to local Docker daemons (`unix:///var/run/docker.sock` or `npipe:////./pipe/docker_engine`) and remote servers via SSH (`ssh://user@host`) or TCP/TLS.
- **Live Monitoring & Logs**: Real-time status checks and live log streaming per instance.
- **Instance Cloning**: Duplicate full instances (configuration and persistent volumes) in one operation.
- **Automated Alerts**: Send notifications on instance state changes via generic Webhooks (POST JSON) and Email (SMTP).
- **Dedicated MCP Server**: Manage instances programmatically via Claude Desktop or any Model Context Protocol client.
- **Web UI & CLI**: Choose between an interactive web dashboard (port 9000) and a comprehensive command-line tool.

---

## ⚡ Deployment Methods

### 1. Docker Compose (Recommended)

To run the orchestrator in Docker:

```bash
# Clone the repository
git clone https://github.com/Immo-Boussole/immo-boussole-orchestrator.git
cd immo-boussole-orchestrator

# Configure environment
cp .env.example .env
# Edit .env with your ADMIN_PASSWORD and SECRET_KEY

# Start via Docker Compose
docker compose -f docker-compose.hub.yml up -d
```

Access the Web UI at **[http://localhost:9000](http://localhost:9000)**.

### 2. Local Python Setup

```bash
# Clone and enter directory
git clone https://github.com/Immo-Boussole/immo-boussole-orchestrator.git
cd immo-boussole-orchestrator

# Setup virtual environment
python -m venv venv
.\venv\Scripts\activate    # Windows
# source venv/bin/activate # Linux/macOS

# Install dependencies
pip install -r requirements.txt

# Start Web UI
python -m uvicorn app.main:app --reload --port 9000
```

---

## 🖥️ CLI Usage Reference

The CLI can be run using the `orchestrator` command (or `python -m orchestrator`):

```bash
# List all registered instances and their live status
orchestrator list

# Register and start a new instance
orchestrator add --name prod --host ssh://deploy@prod.example.com --port 8000 --image wikijm/immo-boussole:latest

# Start, stop, or restart an instance
orchestrator start prod
orchestrator stop prod
orchestrator restart prod

# Update an instance to a new image tag
orchestrator update prod --tag 1.2.3

# Stream real-time container logs
orchestrator logs prod --follow

# Clone an existing instance (config + data)
orchestrator clone prod staging

# Remove an instance while preserving persistent data volumes
orchestrator remove prod --keep-volumes

# Trigger an immediate database backup
orchestrator backup prod

# Launch web dashboard in default browser
orchestrator ui
```

---

## ⚙️ Configuration

### `instances.yaml` Registry

```yaml
instances:
  - name: local-dev
    host: local
    port: 8000
    image: wikijm/immo-boussole:latest
    env_file: ./envs/dev.env

  - name: production-vps
    host: ssh://deploy@vps.myserver.com
    port: 8100
    image: wikijm/immo-boussole:1.2.3
    env_file: ./envs/prod.env
```

### Docker Host Connection Types

| Target Type | Connection String | Notes |
|---|---|---|
| Local (Linux / macOS) | `local` or `unix:///var/run/docker.sock` | Standard local socket |
| Local (Windows) | `npipe:////./pipe/docker_engine` | Docker Desktop for Windows |
| Remote SSH | `ssh://user@hostname` | SSH key authentication recommended |
| Remote TCP / TLS | `tcp://hostname:2376` | Requires TLS certificate paths |

---

## 🔌 Model Context Protocol (MCP) Integration

The orchestrator includes an MCP server (listening on port `9001`) enabling AI assistants (such as Claude Desktop) to manage your instances:

```json
{
  "mcpServers": {
    "immo-boussole-orchestrator": {
      "url": "http://localhost:9001/sse"
    }
  }
}
```

**Available MCP Tools**: `list_instances`, `start_instance`, `stop_instance`, `restart_instance`, `get_instance_status`, `get_instance_logs`, `update_instance`, `create_instance`, `delete_instance`, `backup_instance`.

---

## 🔗 Related Wiki Guides

- [Architecture & Ecosystem Overview](Architecture-Overview-EN)
- [Docker & Cloudflare Deployment (Core App)](Installation-Docker-EN)
- [WebExtension Setup & Usage](WebExtension-Setup-EN)
- [Documentation Standards](Documentation-Standards-EN)
