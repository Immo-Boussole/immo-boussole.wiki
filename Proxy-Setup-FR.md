# 🏠 Guide : Déploiement d'un Proxy Résidentiel à Domicile (Docker + Cloudflare Tunnel)

Ce guide explique comment déployer un proxy résidentiel sécurisé à domicile (sur n'importe quelle machine locale, serveur personnel, Raspberry Pi, NAS Synology, etc.) et l'exposer de manière chiffrée via un **Tunnel Cloudflare**, contournant ainsi les protections anti-robots strictes (DataDome sur LeBonCoin, etc.) couramment déclenchées sur les serveurs VPS en datacenter.

---

## 💡 Fonctionnement

Des plateformes comme **LeBonCoin** bloquent agressivement les plages d'adresses IP des datacenters. Router le trafic de scraping à travers votre connexion Internet personnelle vous permet de bénéficier de la réputation élevée des adresses IP résidentielles.

Cloudflare bloque les requêtes de proxy HTTPS classiques (`CONNECT`) sur les tunnels web standards. Pour contourner cette limite, nous utilisons **GOST (Go Simple Tunnel)** qui encapsule le flux proxy au sein d'une connexion **WebSocket (WSS)** authentifiée et chiffrée.

```mermaid
graph LR
    subgraph s1 ["Serveur distant / VPS (Immo-Boussole)"]
        App["Browserless / Playwright"] -->|--proxy-server=http://gost-client:1080| GostClient["gost-client :1080"]
    end
    subgraph s2 ["Cloudflare"]
        GostClient -->|Tunnel WSS chiffré :443| CF["Cloudflare Tunnel"]
    end
    subgraph s3 ["Réseau local (Hôte Docker / NAS)"]
        CF -->|WebSocket local| GostServer["gost-server :8080"]
        GostServer -->|Scraping résidentiel| LBC["LeBonCoin / Internet"]
    end
```

---

## 🚀 Étape 1 : Créer un Tunnel Cloudflare gratuit

1. Ouvrez votre tableau de bord [Cloudflare Zero Trust](https://one.dash.cloudflare.com/).
2. Allez dans **Networks** > **Tunnels** > **Add a tunnel**.
3. Sélectionnez **Cloudflared** et nommez votre tunnel (ex : `immo-boussole-proxy-tunnel`).
4. Copiez votre **Tunnel Token**.
5. Dans la section **Public Hostnames**, ajoutez une route :
   * **Sous-domaine :** `proxy` (ex : `proxy.votre-domaine.fr`)
   * **Domaine :** votre domaine géré sur Cloudflare
   * **Type :** `HTTP`
   * **URL :** `gost-server:8080` *(ou `immo-boussole-gost-server:8080` selon le nom de conteneur/service défini dans votre Docker Compose)*

---

## 🛡️ Étape 2 : Configurer la règle de contournement WAF Cloudflare (Crucial)

Par défaut, la sécurité Cloudflare et le mode **Bot Fight Mode** bloquent ou mettent au défi les requêtes automatisées provenant des datacenters (comme votre VPS) ou utilisant des User-Agents génériques (comme `Go-http-client` utilisé par GOST), ce qui entraîne une erreur `403 Forbidden` ou `websocket: bad handshake`.

Pour autoriser votre VPS :
1. Rendez-vous sur le [Tableau de bord Cloudflare](https://dash.cloudflare.com/) et sélectionnez votre domaine.
2. Dans le menu de navigation à gauche, allez dans **Security** > **WAF** > **Custom rules**.
3. Cliquez sur **Create rule**.
4. Configurez la règle comme suit :
   - **Rule name :** `Allow VPS Residential Proxy Access`
   - **If incoming requests match (Expression Editor) :**
     ```text
     (http.host eq "proxy.votre-domaine.fr" and ip.src eq 203.0.113.10)
     ```
     *(Remplacez `proxy.votre-domaine.fr` par votre sous-domaine proxy et `203.0.113.10` par l'IP publique de votre VPS)*
   - **Choose action :** **Skip**
   - Sous **WAF components to skip**, cochez :
     - ☑️ *All remaining custom rules*
     - ☑️ *WAF Managed Rules*
     - ☑️ *Bot Fight Mode / Super Bot Fight Mode*
     - ☑️ *Browser Integrity Check*
     - ☑️ *Rate limiting rules*
5. Cliquez sur **Deploy**.

---

## 📦 Étape 3 : Déploiement à domicile (`docker-compose.yml`)

Sur votre machine locale ou serveur personnel (Linux, Raspberry Pi, NAS Synology, mini-PC sous Docker / Portainer / Dockhand), créez un dossier nommé `immo-boussole-proxy` contenant ce fichier `docker-compose.yml` :

```yaml
version: "3.8"

services:

  # ── Serveur Proxy Gost (Encapsulation WebSocket + Auth) ─────────────────────
  gost-server:
    image: gogost/gost:latest
    container_name: immo-boussole-gost-server
    restart: always
    command: ["-L", "http+ws://${PROXY_USER}:${PROXY_PASSWORD}@:8080"]
    networks:
      - proxy-net

  # ── Tunnel Cloudflared (Exposition sécurisée sans ouverture de ports) ───────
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

Créez un fichier `.env` dans le dossier `immo-boussole-proxy` aux côtés de `docker-compose.yml` :
```bash
# Token du tunnel Cloudflare obtenu à l'étape 1
TUNNEL_TOKEN=eyJhIjoi...votre_token_cloudflare...

# Identifiants du proxy Gost
PROXY_USER=votre_utilisateur_proxy
PROXY_PASSWORD=votre_mot_de_passe_securise
```

Démarrez le projet :
```bash
docker compose up -d
```

---

## ⚙️ Étape 4 : Configuration sur Immo-Boussole (Serveur / VPS)

### 1. Configurer les variables d'environnement sur le serveur

Dans le fichier `.env` d'Immo-Boussole sur votre serveur (`/opt/immo-boussole/dev/.env` ou `/opt/immo-boussole/prod/.env`) :

```bash
# Configuration du proxy résidentiel
PROXY_USER=votre_utilisateur_proxy
PROXY_PASSWORD=votre_mot_de_passe_securise
PROXY_DOMAIN=proxy.votre-domaine.fr

# URL amont GOST se connectant sur le port TLS 443
GOST_UPSTREAM_URL="wss://${PROXY_USER}:${PROXY_PASSWORD}@${PROXY_DOMAIN}:443"
```

Redémarrez vos conteneurs :
```bash
docker compose -f docker-compose.cloudflared.yml up -d
```

### 2. Configurer la chaîne de proxy dans l'interface Web

1. Connectez-vous à Immo-Boussole en tant qu'administrateur.
2. Rendez-vous dans **Maintenance & Système** > **Routage & Chaînes de Proxys**.
3. Sélectionnez **Default** (ou une plateforme spécifique comme **LeBonCoin**).
4. Configurez la chaîne :
   * Étape 1 : `http://gost-client:1080` *(proxy résidentiel à domicile)*
   * Étape 2 : `direct` *(secours direct VPS)*
5. Cliquez sur **Enregistrer les chaînes de proxy**.

---

## ❓ FAQ & Dépannage

### Q1 : Pourquoi Cloudflare retourne une erreur `502 Bad Gateway` avec `lookup proxy-gost-server: no such host` ?
**Cause :** Dans Cloudflare Zero Trust, l'URL d'origine a été renseignée avec le nom de la stack (ex : `http://proxy-gost-server:8080`), mais le DNS interne Docker ne connaît que le nom du service (`gost-server`) ou du conteneur (`immo-boussole-gost-server`).  
**Solution :** Dans Cloudflare Zero Trust > Tunnels > Public Hostnames, configurez l'URL d'origine sur `http://gost-server:8080` (ou `http://immo-boussole-gost-server:8080`).

### Q2 : Pourquoi GOST échoue avec l'erreur `websocket: bad handshake` ou HTTP `403 Forbidden` ?
**Cause :** Le *Bot Fight Mode* ou les règles WAF Cloudflare bloquent les requêtes avec le User-Agent `Go-http-client/1.1` provenant d'adresses IP de datacenters.  
**Solution :** Créez une règle personnalisée WAF (*Security > WAF > Custom rules*) avec l'action **Skip** pour votre sous-domaine proxy et l'IP du VPS (voir Étape 2).

### Q3 : Comment Browserless et Playwright utilisent-ils le proxy ?
Browserless v1 se connecte via CDP et lance Chromium avec l'argument `--proxy-server=http://gost-client:1080`. Tout le trafic web du navigateur est ainsi relayé de manière transparente via votre connexion à domicile.

### Q4 : Que se passe-t-il si la connexion Internet à domicile est coupée ?
Immo-Boussole détecte l'échec sur l'Étape 1 (`http://gost-client:1080`) et bascule immédiatement sur l'Étape 2 (`direct`) en secours.
