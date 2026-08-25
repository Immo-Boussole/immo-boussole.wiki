# 🏠 Guide: Deploying a Home Residential Proxy (Docker + Cloudflare Tunnel)

This guide explains how to deploy a secure residential proxy at home (on any local machine, home server, Raspberry Pi, Synology NAS, etc.) and expose it encrypted through a **Cloudflare Tunnel**, bypassing strict anti-bot detection (DataDome on LeBonCoin, etc.) commonly triggered in datacenter / cloud VPS environments.

---

## 💡 How it works

Websites like **LeBonCoin** aggressively block datacenter IP ranges. Routing scraper traffic through your home internet connection allows you to benefit from the natural high reputation of residential IP addresses.

Cloudflare blocks traditional HTTPS proxy requests (`CONNECT`) on standard web tunnels. To overcome this, we use **GOST (Go Simple Tunnel)** to wrap the proxy stream inside an authenticated, encrypted **WebSocket (WSS)** connection.

```mermaid
graph LR
    subgraph s1 ["Remote Server / VPS (Immo-Boussole)"]
        App["Browserless / Playwright"] -->|--proxy-server=http://gost-client:1080| GostClient["gost-client :1080"]
    end
    subgraph s2 ["Cloudflare"]
        GostClient -->|Encrypted WSS Tunnel :443| CF["Cloudflare Tunnel"]
    end
    subgraph s3 ["Home Network (Docker Host / NAS)"]
        CF -->|Local WebSocket| GostServer["gost-server :8080"]
        GostServer -->|Residential Scraping| LBC["LeBonCoin / Internet"]
    end
```

---

## 🚀 Step 1: Create a Free Cloudflare Tunnel

1. Open your [Cloudflare Zero Trust](https://one.dash.cloudflare.com/) dashboard.
2. Go to **Networks** > **Tunnels** > **Add a tunnel**.
3. Select **Cloudflared** and name your tunnel (e.g., `immo-boussole-proxy-tunnel`).
4. Copy your **Tunnel Token**.
5. Under **Public Hostnames**, add a route:
   * **Subdomain:** `proxy` (e.g., `proxy.your-domain.com`)
   * **Domain:** your Cloudflare-managed domain
   * **Type:** `HTTP`
   * **URL:** `gost-server:8080` *(or `immo-boussole-gost-server:8080` matching your container/service name in Docker Compose)*

---

## 🛡️ Step 2: Configure Cloudflare WAF Bypass Rule (Crucial)

By default, Cloudflare Security and **Bot Fight Mode** will challenge or block automated connections originating from cloud datacenters (like your VPS) or clients with generic User-Agents (such as `Go-http-client` used by GOST), resulting in `403 Forbidden` or `websocket: bad handshake`.

To whitelist your VPS:
1. Open the [Cloudflare Dashboard](https://dash.cloudflare.com/) and select your domain.
2. In the left navigation menu, go to **Security** > **WAF** > **Custom rules**.
3. Click **Create rule**.
4. Configure the rule:
   - **Rule name:** `Allow VPS Residential Proxy Access`
   - **If incoming requests match (Expression Editor):**
     ```text
     (http.host eq "proxy.your-domain.com" and ip.src eq 203.0.113.10)
     ```
     *(Replace `proxy.your-domain.com` with your proxy subdomain and `203.0.113.10` with your VPS public IP)*
   - **Choose action:** **Skip**
   - Under **WAF components to skip**, select:
     - ☑️ *All remaining custom rules*
     - ☑️ *WAF Managed Rules*
     - ☑️ *Bot Fight Mode / Super Bot Fight Mode*
     - ☑️ *Browser Integrity Check*
     - ☑️ *Rate limiting rules*
5. Click **Deploy**.

---

## 📦 Step 3: Deploy at Home (Single `docker-compose.yml`)

On your local machine or home server (Linux, Raspberry Pi, Synology NAS, mini-PC running Docker / Portainer / Dockhand), create a folder named `immo-boussole-proxy` containing this `docker-compose.yml`:

```yaml
version: "3.8"

services:

  # ── Gost Proxy Server (WebSocket Encapsulation + Auth) ──────────────────────
  gost-server:
    image: gogost/gost:latest
    container_name: immo-boussole-gost-server
    restart: always
    command: ["-L", "http+ws://${PROXY_USER}:${PROXY_PASSWORD}@:8080"]
    networks:
      - proxy-net

  # ── Cloudflared Tunnel (Secure ingress without open ports) ──────────────────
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

Create a `.env` file in the `immo-boussole-proxy` folder alongside `docker-compose.yml`:
```bash
# Cloudflare Tunnel Token from Step 1
TUNNEL_TOKEN=eyJhIjoi...your_cloudflare_token...

# Gost Proxy Credentials
PROXY_USER=your_proxy_user
PROXY_PASSWORD=your_secure_password
```

Start the project:
```bash
docker compose up -d
```

---

## ⚙️ Step 4: Immo-Boussole Configuration (Server / VPS)

### 1. Configure Tunnel URL on Server

In Immo-Boussole's `.env` file on your server (`/opt/immo-boussole/dev/.env` or `/opt/immo-boussole/prod/.env`):

```bash
# Residential proxy configuration
PROXY_USER=your_proxy_user
PROXY_PASSWORD=your_secure_password
PROXY_DOMAIN=proxy.your-domain.com

# Upstream GOST URL connecting over TLS port 443
GOST_UPSTREAM_URL="wss://${PROXY_USER}:${PROXY_PASSWORD}@${PROXY_DOMAIN}:443"
```

Restart your containers:
```bash
docker compose -f docker-compose.cloudflared.yml up -d
```

### 2. Configure Proxy Chain in the Immo-Boussole Web UI

1. Log in to Immo-Boussole as an admin.
2. Go to **Maintenance & System** > **Routing & Proxy Chains**.
3. Select **Default** (or a specific platform like **LeBonCoin**).
4. Set up the chain:
   * Step 1: `http://gost-client:1080` *(residential proxy via home)*
   * Step 2: `direct` *(server fallback)*
5. Click **Save proxy chains**.

---

## ❓ FAQ & Troubleshooting

### Q1: Why does Cloudflare return `502 Bad Gateway` with `lookup proxy-gost-server: no such host`?
**Cause:** In Cloudflare Zero Trust, the origin URL was set to the stack name (e.g. `http://proxy-gost-server:8080`), but Docker internal DNS only knows the service name (`gost-server`) or container name (`immo-boussole-gost-server`).  
**Fix:** In Cloudflare Zero Trust > Tunnels > Public Hostnames, set the URL to `http://gost-server:8080` (or `http://immo-boussole-gost-server:8080`).

### Q2: Why does GOST fail with `websocket: bad handshake` or HTTP `403 Forbidden`?
**Cause:** Cloudflare Bot Fight Mode or WAF rules intercept requests sent with `User-Agent: Go-http-client/1.1` from datacenter IPs.  
**Fix:** Create a WAF Custom Rule (*Security > WAF > Custom rules*) with action **Skip** for your proxy hostname and VPS IP (see Step 2).

### Q3: How do Browserless and Playwright utilize the proxy?
Browserless v1 connects via CDP and launches Chromium with the flag `--proxy-server=http://gost-client:1080`. All browser network activity is transparently tunneled through your home connection.

### Q4: What happens if the home internet connection goes down?
Immo-Boussole will encounter an error on Step 1 (`http://gost-client:1080`) and automatically fall back to Step 2 (`direct`).
