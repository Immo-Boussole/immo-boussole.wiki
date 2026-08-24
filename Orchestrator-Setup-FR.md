# 🎛️ Déploiement & Utilisation de l'Orchestrateur Immo-Boussole

L'**Orchestrateur Immo-Boussole** est un plan de contrôle centralisé et un outil en ligne de commande conçu pour déployer, administrer, surveiller et mettre à jour plusieurs instances [Immo-Boussole](https://github.com/Immo-Boussole/immo-boussole) réparties sur des hôtes Docker locaux et distants.

---

## 🚀 Capacités Clés

- **Cycle de Vie Multi-Instances** : Création, démarrage, arrêt, redémarrage, mise à jour et suppression d'instances depuis un point unique.
- **Connectivité Multi-Hôtes** : Connexion aux démons Docker locaux (`unix:///var/run/docker.sock` ou `npipe:////./pipe/docker_engine`) et aux serveurs distants via SSH (`ssh://user@host`) ou TCP/TLS.
- **Surveillance & Logs en Temps Réel** : Suivi de l'état de santé et streaming des journaux d'exécution de chaque conteneur.
- **Clonage d'Instance** : Duplication intégrale d'une instance (configuration et volumes de données persistants) en une commande.
- **Alertes Automatisées** : Envoi de notifications en cas de changement d'état via Webhook générique (POST JSON) et e-mail (SMTP).
- **Serveur MCP Dédié** : Pilotage des instances par un assistant IA via Claude Desktop ou tout client Model Context Protocol.
- **Interface Web & CLI** : Choix entre un tableau de bord web moderne (port 9000) et une CLI complète (`orchestrator`).

---

## ⚡ Méthodes de Déploiement

### 1. Avec Docker Compose (Recommandé)

Pour exécuter l'orchestrateur dans un conteneur :

```bash
# Cloner le dépôt
git clone https://github.com/Immo-Boussole/immo-boussole-orchestrator.git
cd immo-boussole-orchestrator

# Configurer l'environnement
cp .env.example .env
# Éditer .env pour définir ADMIN_PASSWORD et SECRET_KEY

# Démarrer via Docker Compose
docker compose -f docker-compose.hub.yml up -d
```

Accédez à l'interface web sur **[http://localhost:9000](http://localhost:9000)**.

### 2. Installation Locale en Python

```bash
# Cloner et accéder au répertoire
git clone https://github.com/Immo-Boussole/immo-boussole-orchestrator.git
cd immo-boussole-orchestrator

# Créer et activer l'environnement virtuel
python -m venv venv
.\venv\Scripts\activate    # Windows
# source venv/bin/activate # Linux/macOS

# Installer les dépendances
pip install -r requirements.txt

# Démarrer le serveur Web
python -m uvicorn app.main:app --reload --port 9000
```

---

## 🖥️ Référence des Commandes CLI

La CLI est accessible via la commande `orchestrator` (ou `python -m orchestrator`) :

```bash
# Lister toutes les instances enregistrées et leur état en direct
orchestrator list

# Enregistrer et démarrer une nouvelle instance
orchestrator add --name prod --host ssh://deploy@prod.example.com --port 8000 --image wikijm/immo-boussole:latest

# Démarrer, arrêter ou redémarrer une instance
orchestrator start prod
orchestrator stop prod
orchestrator restart prod

# Mettre à jour une instance vers un nouveau tag d'image
orchestrator update prod --tag 1.2.3

# Suivre les journaux (logs) en temps réel
orchestrator logs prod --follow

# Cloner une instance existante (configuration + données)
orchestrator clone prod staging

# Supprimer une instance tout en préservant ses données persistantes
orchestrator remove prod --keep-volumes

# Déclencher une sauvegarde immédiate de la base de données
orchestrator backup prod

# Ouvrir le tableau de bord web dans votre navigateur
orchestrator ui
```

---

## ⚙️ Configuration

### Registre `instances.yaml`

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

### Types de Connexion aux Hôtes Docker

| Type de Cible | Chaîne de Connexion | Remarques |
|---|---|---|
| Local (Linux / macOS) | `local` ou `unix:///var/run/docker.sock` | Socket local par défaut |
| Local (Windows) | `npipe:////./pipe/docker_engine` | Docker Desktop pour Windows |
| SSH Distant | `ssh://user@hostname` | Authentification par clé SSH recommandée |
| TCP / TLS Distant | `tcp://hostname:2376` | Nécessite les chemins des certificats TLS |

---

## 🔌 Intégration Model Context Protocol (MCP)

L'orchestrateur embarque un serveur MCP (écoute sur le port `9001`) permettant aux assistants IA (comme Claude Desktop) d'administrer votre parc d'instances :

```json
{
  "mcpServers": {
    "immo-boussole-orchestrator": {
      "url": "http://localhost:9001/sse"
    }
  }
}
```

**Outils MCP Disponibles** : `list_instances`, `start_instance`, `stop_instance`, `restart_instance`, `get_instance_status`, `get_instance_logs`, `update_instance`, `create_instance`, `delete_instance`, `backup_instance`.

---

## 🔗 Guides Wiki Associés

- [Vue d'Ensemble de l'Architecture](Architecture-Overview-FR)
- [Installation Docker & Cloudflare (Application Principale)](Installation-Docker-FR)
- [Guide de l'Extension Web](WebExtension-Setup-FR)
- [Standards de Documentation](Documentation-Standards-FR)
