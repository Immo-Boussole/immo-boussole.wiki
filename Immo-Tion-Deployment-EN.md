# 🏠 Immo-Tion Deployment & Exposure with Cloudflared

This guide details how to deploy **Immo-Tion** (the home lifecycle management companion for Immo-Boussole) using **Docker Compose** or **Portainer**, and how to securely expose it over the public Internet using **Cloudflare Tunnel (`cloudflared`)** with Zero Trust access controls and origin protection.

---

## 📋 Prerequisites

1. A Linux server, VPS, or NAS (Synology, TrueNAS, Unraid) with **Docker** and **Docker Compose** (or **Portainer CE**).
2. A domain name whose DNS is delegated to **Cloudflare** (Cloudflare Free Tier is sufficient).
3. A free Cloudflare Zero Trust account.

---

## 🔒 Step 1: Create the Cloudflare Tunnel

Using a Cloudflare Tunnel enables you to expose Immo-Tion without opening any inbound ports on your home or office router, bypassing NAT/PAT completely.

1. Log in to your [Cloudflare Zero Trust Dashboard](https://one.dash.cloudflare.com/).
2. Navigate to **Networks** > **Tunnels** and click **Create a tunnel**.
3. Select **Cloudflared** as the connector type and name your tunnel (e.g. `immo-tion-tunnel`).
4. On the environment selection step, select **Docker** and copy the tunnel token (the long alphanumeric string after `--token`). This will be your `TUNNEL_TOKEN`.
5. Click **Next**.
6. In the **Public Hostname** tab, configure the routing:
   - **Subdomain**: `tion` (or your preferred subdomain)
   - **Domain**: `your-domain.com` (select from the dropdown)
   - **Service**:
     - **Type**: `HTTP`
     - **URL**: `immo-tion:8085` (the internal Docker container name and port)
7. Click **Save hostname**.

---

## 🛡️ Step 2: Configure Origin Protection (Anti-Bypass Header)

To prevent unauthorized parties from bypassing Cloudflare WAF or Zero Trust policies and accessing the application directly:

1. In Cloudflare Zero Trust, edit your tunnel's Public Hostname.
2. Go to **Additional application settings** > **HTTP Headers**.
3. Add a custom request header:
   - **Header Name**: `X-Origin-Verify`
   - **Header Value**: `your_custom_secret_key` (generate a random secret string)
4. Save the configuration.

When `REQUIRED_HEADERS` is configured on Immo-Tion, any incoming HTTP request lacking this exact header and value will receive an immediate `403 Forbidden` response.

---

## 🐳 Step 3: Deployment via Docker Compose or Portainer

### Method A: Portainer Stack (Recommended)

1. Log in to your **Portainer** web interface.
2. Select your Docker environment (`local`) and click **Stacks** > **Add stack**.
3. Select the **Repository** build method:
   - **Repository URL**: `https://github.com/Immo-Boussole/immo-tion.git`
   - **Repository Reference**: `refs/heads/master`
   - **Compose path**: `docker-compose.hub.cloudflared.yml`
4. In the **Environment variables** section at the bottom, define:
   - `TUNNEL_TOKEN`: Your Cloudflare Zero Trust tunnel token.
   - `REQUIRED_HEADERS`: `X-Origin-Verify:your_custom_secret_key,CF-Ray`
   - `REQUIRED_HEADERS_EXEMPT_LOCALHOST`: `true`
5. Click **Deploy the stack**.

### Method B: Command-Line Docker Compose

Save the following content as `docker-compose.hub.cloudflared.yml` on your server:

```yaml
version: "3.8"

services:
  immo-tion:
    image: wikijm/immo-tion:latest
    container_name: immo-tion-app
    restart: always
    networks:
      - immo-tion-net
    environment:
      - APP_PORT=8085
      - DATA_DIR=/data
      - APP_ENV=production
      - REQUIRED_HEADERS=X-Origin-Verify:your_custom_secret_key,CF-Ray
      - REQUIRED_HEADERS_EXEMPT_LOCALHOST=true
    volumes:
      - tion-data:/data
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8085/health"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cloudflared
    restart: always
    command: tunnel run
    networks:
      - immo-tion-net
    environment:
      - TUNNEL_TOKEN=${TUNNEL_TOKEN}

networks:
  immo-tion-net:
    name: immo-tion-net
    driver: bridge

volumes:
  tion-data:
    name: immo-tion-data
```

Launch the stack:
```bash
TUNNEL_TOKEN="your_tunnel_token_here" docker compose -f docker-compose.hub.cloudflared.yml up -d
```

> [!NOTE]
> Neither the application container nor the cloudflared connector exposes host ports (`ports:` block omitted). All traffic transits exclusively through the encrypted outbound tunnel.

---

## 🦸‍♂️ Step 4: Cloudflare Zero Trust Access Control

For maximum security, place Immo-Tion behind Cloudflare Access to require one-time PIN (OTP) email verification before accessing the application:

1. In Cloudflare Zero Trust, navigate to **Access** > **Applications** and click **Add an application**.
2. Select **Self-hosted**.
3. Set the application details:
   - **Application Name**: `Immo-Tion Portal`
   - **Session Duration**: `24 hours` (or your preference)
   - **Application domain**: `tion.your-domain.com`
4. Click **Next**.
5. Add an Access Policy:
   - **Policy Name**: `Authorized Users`
   - **Action**: `Allow`
   - **Rule configuration**: In the **Include** block, select `Emails` and list the authorized email addresses.
6. Click **Save** and **Add Application**.

---

## 🔄 Step 5: Post-Installation Wizard

Once deployed, visit `https://tion.your-domain.com`. 

On first launch, you will automatically be directed to `/setup`:
1. **Step 1/2**: Create your primary administrator account and choose your preferred language (**Français** or **English**).
2. **Step 2/2**: Register your primary property and optionally configure your Immo-Boussole Bridge API token.
