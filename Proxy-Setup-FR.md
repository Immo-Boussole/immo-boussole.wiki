# 🏠 Guide : Déploiement d'un Proxy Résidentiel à Domicile (Docker + Cloudflare Tunnel)

Ce guide détaille comment créer un proxy résidentiel sécurisé chez vous (sur une machine locale, un serveur domestique, un Raspberry Pi, un NAS, etc.) et l'exposer de manière chiffrée via un **Cloudflare Tunnel**, afin de contourner les blocages anti-bots stricts (DataDome sur LeBonCoin, etc.) subis par les serveurs distants ou VPS (datacenter, cloud...).

---

## 💡 Principe de fonctionnement

Les sites comme **LeBonCoin** bloquent systématiquement les adresses IP de datacenters. En faisant transiter les requêtes de scraping par votre connexion internet personnelle, vous bénéficiez de la réputation naturelle de votre adresse IP résidentielle.

Cloudflare bloque les requêtes proxy HTTPS classiques (`CONNECT`) sur les tunnels web standards. Pour contourner cela, nous utilisons **GOST (Go Simple Tunnel)** qui encapsule le flux proxy dans une connexion **WebSocket chiffrée (WSS)** avec authentification.

```mermaid
graph LR
    subgraph s1 ["Serveur distant (Immo-Boussole)"]
        App["Browserless / Playwright"] -->|Proxy HTTP local| GostClient["gost-client :1080"]
    end
    subgraph s2 ["Cloudflare"]
        GostClient -->|Tunnel WSS chiffré| CF["Cloudflare Tunnel"]
    end
    subgraph s3 ["Domicile (Hôte Docker)"]
        CF -->|WebSocket local| GostServer["gost-server :8080"]
        GostServer -->|Scraping résidentiel| LBC["LeBonCoin / Internet"]
    end
```

---

## 🚀 Étape 1 : Créer le Tunnel Cloudflare (Gratuit)

1. Rendez-vous sur votre tableau de bord [Cloudflare Zero Trust](https://one.dash.cloudflare.com/).
2. Allez dans **Networks** > **Tunnels** > **Add a tunnel**.
3. Choisissez **Cloudflared** et donnez un nom à votre tunnel (ex: `immo-boussole-proxy-tunnel`).
4. Récupérez le **Token du Tunnel** (la longue chaîne de caractères fournie lors de l'étape de configuration).
5. Dans l'onglet **Public Hostnames**, ajoutez une route :
   * **Subdomain :** `proxy` (ou le sous-domaine de votre choix, ex: `proxy.mon-domaine.fr`)
   * **Domain :** votre domaine Cloudflare
   * **Type :** `HTTP`
   * **URL :** `gost-server:8080` (nom du service docker ci-dessous)

---

## 📦 Étape 2 : Déployer le Proxy à Domicile (Un seul `docker-compose.yml`)

Sur votre machine locale ou serveur à domicile (Linux, Raspberry Pi, NAS, mini-PC, etc. supportant Docker), créez un dossier `immo-boussole-proxy` avec ce fichier `docker-compose.yml` :

```yaml
version: "3.8"

services:

  # ── Serveur Proxy Gost (Encapsulation WebSocket avec Auth) ──────────────────
  gost-server:
    image: gogost/gost:latest
    container_name: immo-boussole-gost-server
    restart: always
    command: ["-L", "http+ws://${PROXY_USER}:${PROXY_PASSWORD}@:8080"]
    networks:
      - proxy-net

  # ── Tunnel Cloudflared (Exposition sécurisée sans ouvrir de ports) ──────────
  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: immo-boussole-proxy-tunnel
    restart: always
    command: ["tunnel", "--no-autoupdate", "run", "--token", "${TUNNEL_TOKEN}"]
    networks:
      - proxy-net
    depends_on:
      - gost-server

networks:
  proxy-net:
    name: immo-boussole-proxy-net
```

Créez le fichier `.env` dans le dossier `immo-boussole-proxy` à côté du `docker-compose.yml` :
```bash
# Token Cloudflare Tunnel récupéré à l'étape 1
TUNNEL_TOKEN=eyJhIjoi...votre_token_cloudflare...

# Identifiants de connexion au proxy Gost
PROXY_USER=admin
PROXY_PASSWORD=mon_mot_de_passe_secret
```

Lancez le projet :
```bash
docker compose up -d
```

---

## ⚙️ Étape 3 : Configuration côté Immo-Boussole (Serveur / VPS)

### 1. Renseigner l'URL du tunnel sur le serveur

Dans le fichier `.env` d'Immo-Boussole sur votre serveur (`/opt/immo-boussole/dev/.env` ou `/opt/immo-boussole/prod/.env`) :

```bash
# Configuration du proxy résidentiel
PROXY_USER=admin
PROXY_PASSWORD=mon_mot_de_passe_secret
PROXY_DOMAIN=proxy.mon-domaine.fr

# Connexion WebSocket vers votre sous-domaine Cloudflare
GOST_UPSTREAM_URL="wss://${PROXY_USER}:${PROXY_PASSWORD}@${PROXY_DOMAIN}"
```

Redémarrez les conteneurs :
```bash
docker compose up -d
```

### 2. Configurer la chaîne dans l'interface Immo-Boussole

1. Ouvrez Immo-Boussole et connectez-vous en tant qu'administrateur.
2. Allez dans **Maintenance & Système** > section **Routage & Chaînes de Proxys**.
3. Sélectionnez **LeBonCoin** (ou **Par défaut**).
4. Définissez la chaîne :
   * Étape 1 : `direct` *(essaie toujours le serveur en premier)*
   * Étape 2 : `http://gost-client:1080` *(relais vers votre proxy à domicile)*
5. Cliquez sur **Enregistrer les chaînes de proxy**.

---

## 🛡️ Fonctionnement du Routage Dynamique

* **Étape 1 (Direct)** : Immo-Boussole tente d'abord de scraper directement depuis le serveur.
* **Étape 2 (Bascule automatique)** : Si un blocage DataDome (statut 403 / captcha) est détecté, Immo-Boussole bascule immédiatement sur votre proxy à domicile sans interrompre la tâche.
* **Étape 3 (Bascule persistante)** : Si la route directe échoue 3 fois de suite, le proxy à domicile est promu comme route par défaut pour les lancements suivants afin de préserver les performances.
