# 🧩 Installation & Utilisation de l'Extension Web Immo-Boussole

L'**Extension Web Immo-Boussole** (WebExtension) est compatible avec les navigateurs **Mozilla Firefox**, **Google Chrome** et **Microsoft Edge**. Elle vous permet d'ajouter instantanément des annonces immobilières à votre instance Immo-Boussole en un clic lors de votre navigation.

---

## 🌟 Fonctionnalités Clés

- **Intégration Directe aux Portails** : Injection de boutons d'action intégrés (*« 🧭 Ajouter à Immo-Boussole »*) directement sur les vignettes de recherche et sur les pages d'annonces des plateformes supportées (**LeBonCoin**, **Figaro Immobilier**).
- **Pré-extraction DOM Intelligente** : Récupération instantanée côté navigateur du titre, prix, surface, nombre de pièces, description, photos haute résolution et URL canonique sans dépendre uniquement des scrapers réseau d'arrière-plan.
- **Popup de Contrôle Dédié** :
  - Indicateur visuel d'état de connexion en temps réel avec votre serveur.
  - Bouton d'ingestion en 1 clic de l'onglet actif.
  - Configuration sécurisée de l'URL du serveur et du jeton API Bearer.
- **Stockage Local Isolé** : Paramètres sauvegardés exclusivement dans `browser.storage.local` sans aucun traçage externe ni télémétrie.
- **Interface Bilingue** : Détection automatique de la langue du navigateur (Français / Anglais).

---

## 🚀 Installation

### 1. Téléchargement depuis les Stores / Releases

Installez l'extension directement depuis les catalogues officiels ou depuis les versions GitHub :
- **Modules pour Mozilla Firefox (AMO)**
- **Chrome Web Store**
- **Microsoft Edge Add-ons**
- **Archives GitHub Releases** : Téléchargez `dist-firefox.zip` ou `dist-chrome.zip` depuis [Releases](https://github.com/Immo-Boussole/immo-boussole-extension/releases).

### 2. Installation Manuelle pour Développeurs (depuis les Sources)

```bash
# Cloner le dépôt
git clone https://github.com/Immo-Boussole/immo-boussole-extension.git
cd immo-boussole-extension

# Installer les dépendances
npm install

# Compiler pour Firefox
npm run build:firefox  # Génère dans dist-firefox/

# Compiler pour Chrome / Edge
npm run build:chrome   # Génère dans dist-chrome/
```

#### Dans Mozilla Firefox :
1. Rendez-vous sur `about:debugging#/runtime/this-firefox`.
2. Cliquez sur **« Charger un module temporaire... »**.
3. Sélectionnez le fichier `dist-firefox/manifest.json`.

#### Dans Google Chrome / Microsoft Edge :
1. Rendez-vous sur `chrome://extensions` ou `edge://extensions`.
2. Activez le **Mode développeur** (en haut à droite).
3. Cliquez sur **« Charger le dossier décompressé »** et sélectionnez le dossier `dist-chrome/`.

---

## ⚙️ Configuration & Connexion

1. Cliquez sur l'icône **🧭 Immo-Boussole** dans la barre d'outils de votre navigateur pour ouvrir le popup.
2. Dans le champ **URL du Serveur**, saisissez l'adresse de votre instance (ex. `http://localhost:8000` ou `https://immo.mondomaine.fr`).
3. Dans le champ **Jeton API (Token)**, collez votre jeton d'authentification.
4. Cliquez sur **Enregistrer & Tester**. L'indicateur passera au vert (`Connecté`) dès validation de la connexion.

---

## 📖 Utilisation sur les Portails Immobiliers

1. Rendez-vous sur un portail immobilier supporté (ex. [LeBonCoin](https://www.leboncoin.fr) ou [Figaro Immobilier](https://immobilier.lefigaro.fr)).
2. Effectuez une recherche ou ouvrez la fiche détaillée d'un bien.
3. Cliquez sur le bouton injecté **« 🧭 Ajouter à Immo-Boussole »** présent sur l'annonce.
4. L'extension pré-extrait les informations, les transmet à votre serveur et confirme l'enregistrement par une notification visuelle.

---

## 🔗 Guides Wiki Associés

- [Vue d'Ensemble de l'Architecture](Architecture-Overview-FR)
- [Installation Docker & Cloudflare (Application Principale)](Installation-Docker-FR)
- [Guide de l'Orchestrateur](Orchestrator-Setup-FR)
- [Standards de Documentation](Documentation-Standards-FR)
