# 🏠 Déploiement d'Immo-Tion & Exposition avec Cloudflared

Ce guide détaille comment déployer **Immo-Tion** (le compagnon de gestion du cycle de vie du logement pour Immo-Boussole) via **Docker Compose** ou **Portainer**, et comment l'exposer en toute sécurité sur Internet grâce à un **Cloudflare Tunnel (`cloudflared`)** avec protection d'origine et contrôle d'accès Zero Trust.

---

## 📋 Prérequis

1. Un serveur Linux, VPS ou NAS (Synology, TrueNAS, Unraid) disposant de **Docker** et **Docker Compose** (ou **Portainer CE**).
2. Un nom de domaine dont la zone DNS est gérée par **Cloudflare** (le forfait gratuit Cloudflare Free Tier est amplement suffisant).
3. Un compte Cloudflare Zero Trust gratuit.

---

## 🔒 Étape 1 : Créer le Tunnel Cloudflare

L'utilisation d'un tunnel Cloudflare permet d'exposer Immo-Tion sans ouvrir le moindre port entrant sur votre box Internet ou routeur, contournant entièrement les contraintes NAT/PAT.

1. Connectez-vous sur votre [Tableau de bord Cloudflare Zero Trust](https://one.dash.cloudflare.com/).
2. Accédez à **Networks** > **Tunnels** et cliquez sur **Create a tunnel**.
3. Sélectionnez **Cloudflared** comme connecteur et donnez un nom à votre tunnel (ex: `immo-tion-tunnel`).
4. À l'étape du choix de l'environnement, sélectionnez **Docker** et copiez le jeton du tunnel (la chaîne alphanumérique située après `--token`). Cela correspond à votre variable `TUNNEL_TOKEN`.
5. Cliquez sur **Next**.
6. Dans l'onglet **Public Hostname**, configurez le routage d'accès :
   - **Subdomain** : `tion` (ou le préfixe de votre choix)
   - **Domain** : `votre-domaine.com` (sélectionnez votre domaine dans la liste)
   - **Service** :
     - **Type** : `HTTP`
     - **URL** : `immo-tion:8085` (le nom de service Docker et son port d'écoute interne)
7. Cliquez sur **Save hostname**.

---

## 🛡️ Étape 2 : Configurer la Protection d'Origine (En-Tête Anti-Contournement)

Afin d'empêcher quiconque de contourner le pare-feu WAF ou les règles Zero Trust de Cloudflare pour tenter d'accéder directement au conteneur :

1. Dans Cloudflare Zero Trust, éditez le Public Hostname de votre tunnel.
2. Allez dans **Additional application settings** > **HTTP Headers**.
3. Ajoutez un en-tête personnalisé :
   - **Header Name** : `X-Origin-Verify`
   - **Header Value** : `votre_cle_secrete_privee` (générez une chaîne secrète aléatoire)
4. Enregistrez les modifications.

Lorsque `REQUIRED_HEADERS` est configuré sur Immo-Tion, toute requête HTTP entrante ne présentant pas cet en-tête exact sera immédiatement rejetée avec une erreur HTTP `403 Forbidden`.

---

## 🐳 Étape 3 : Déploiement via Docker Compose ou Portainer

### Méthode A : Stack Portainer (Recommandée)

1. Connectez-vous sur votre interface **Portainer**.
2. Sélectionnez votre environnement Docker (`local`) et cliquez sur **Stacks** > **Add stack**.
3. Choisissez la méthode de déploiement **Repository** :
   - **Repository URL** : `https://github.com/Immo-Boussole/immo-tion.git`
   - **Repository Reference** : `refs/heads/master`
   - **Compose path** : `docker-compose.hub.cloudflared.yml`
4. Dans la section **Environment variables** en bas de page, définissez :
   - `TUNNEL_TOKEN` : Votre jeton Cloudflare Zero Trust.
   - `REQUIRED_HEADERS` : `X-Origin-Verify:votre_cle_secrete_privee,CF-Ray`
   - `REQUIRED_HEADERS_EXEMPT_LOCALHOST` : `true`
5. Cliquez sur **Deploy the stack**.

### Méthode B : Ligne de Commande Docker Compose

Enregistrez le fichier suivant sous le nom `docker-compose.hub.cloudflared.yml` sur votre serveur :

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
      - REQUIRED_HEADERS=X-Origin-Verify:votre_cle_secrete_privee,CF-Ray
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

Démarrez la stack :
```bash
TUNNEL_TOKEN="votre_jeton_tunnel_ici" docker compose -f docker-compose.hub.cloudflared.yml up -d
```

> [!NOTE]
> Ni le conteneur applicatif ni le connecteur cloudflared n'exposent de port hôte (bloc `ports:` omis). Tout le trafic transite exclusivement par le tunnel chiffré sortant.

---

## 🦸‍♂️ Étape 4 : Contrôle d'Accès Cloudflare Zero Trust

Pour une sécurité maximale, placez Immo-Tion derrière un portail Cloudflare Access afin d'exiger une vérification par code PIN (OTP) envoyé par e-mail avant tout accès :

1. Dans Cloudflare Zero Trust, naviguez vers **Access** > **Applications** et cliquez sur **Add an application**.
2. Choisissez **Self-hosted**.
3. Renseignez les informations de l'application :
   - **Application Name** : `Portail Immo-Tion`
   - **Session Duration** : `24 hours` (ou selon vos préférences)
   - **Application domain** : `tion.votre-domaine.com`
4. Cliquez sur **Next**.
5. Créez une politique d'accès :
   - **Policy Name** : `Utilisateurs Autorisés`
   - **Action** : `Allow`
   - **Configuration de la règle** : Dans le bloc **Include**, choisissez `Emails` et saisissez les adresses e-mail autorisées.
6. Cliquez sur **Save** puis **Add Application**.

---

## 🔄 Étape 5 : Assistant Post-Installation

Une fois déployé, rendez-vous sur `https://tion.votre-domaine.com`. 

Au premier démarrage, vous êtes automatiquement redirigé vers l'assistant `/setup` :
1. **Étape 1/2** : Créez votre compte administrateur principal et sélectionnez la langue souhaitée (**Français** ou **English**).
2. **Étape 2/2** : Enregistrez votre premier bien immobilier et configurez optionnellement votre jeton API Bridge pour la liaison avec Immo-Boussole.
