# 🧩 Immo-Boussole WebExtension Setup & Usage

The **Immo-Boussole WebExtension** is a browser extension compatible with **Mozilla Firefox**, **Google Chrome**, and **Microsoft Edge**. It allows you to instantly catalog real estate listings from major portals with a single click while browsing.

---

## 🌟 Key Features

- **Seamless Portal Integration**: Injects *"🧭 Add to Immo-Boussole"* buttons directly into listing search cards and property detail pages on supported platforms (**LeBonCoin**, **Figaro Immobilier**).
- **Client-Side Smart Extraction**: Instantly captures title, price, area, room count, description, photos, and canonical URL directly from the active DOM without relying exclusively on backend scrapers.
- **Dedicated Popup Controller**:
  - Displays connection health status with your Immo-Boussole instance.
  - One-click button to ingest the currently active tab URL.
  - Instance URL and Bearer API Token configuration.
- **Secure Isolated Storage**: Credentials and target server endpoints are stored securely inside `browser.storage.local` with zero external tracking.
- **Bilingual UI**: Automatically adapts to French or English browser locales.

---

## 🚀 Installation

### 1. Pre-built Packages / Browser Stores

Install the extension directly from official browser stores or from GitHub releases:
- **Mozilla Firefox Add-ons (AMO)**
- **Google Chrome Web Store**
- **Microsoft Edge Add-ons**
- **GitHub Release ZIPs**: Download `dist-firefox.zip` or `dist-chrome.zip` from [Releases](https://github.com/Immo-Boussole/immo-boussole-extension/releases).

### 2. Manual Developer Installation (from Source)

```bash
# Clone the repository
git clone https://github.com/Immo-Boussole/immo-boussole-extension.git
cd immo-boussole-extension

# Install dependencies
npm install

# Build for Firefox
npm run build:firefox  # Outputs to dist-firefox/

# Build for Chrome / Edge
npm run build:chrome   # Outputs to dist-chrome/
```

#### In Mozilla Firefox:
1. Navigate to `about:debugging#/runtime/this-firefox`.
2. Click **"Load Temporary Add-on..."**.
3. Select `dist-firefox/manifest.json`.

#### In Google Chrome / Microsoft Edge:
1. Navigate to `chrome://extensions` or `edge://extensions`.
2. Enable **Developer Mode** (toggle in upper right).
3. Click **"Load unpacked"** and select the `dist-chrome/` folder.

---

## ⚙️ Configuration & Connection

1. Click the **🧭 Immo-Boussole** extension icon in your browser toolbar to open the popup.
2. In the **Server URL** field, enter your Immo-Boussole instance URL (e.g. `http://localhost:8000` or `https://immo.mydomain.com`).
3. In the **API Token** field, enter your authentication Bearer token.
4. Click **Save & Test Connection**. The status indicator will turn green (`Connected`) upon successful verification.

---

## 📖 Usage on Real Estate Portals

1. Navigate to any supported real estate portal (e.g., [LeBonCoin](https://www.leboncoin.fr) or [Figaro Immobilier](https://immobilier.lefigaro.fr)).
2. Browse search results or open any property listing.
3. Click the injected **"🧭 Add to Immo-Boussole"** button on any listing card or detail banner.
4. The extension will pre-extract property metadata, send it to your server instance, and display a confirmation banner.

---

## 🔗 Related Wiki Guides

- [Architecture & Ecosystem Overview](Architecture-Overview-EN)
- [Docker & Cloudflare Deployment (Core App)](Installation-Docker-EN)
- [Orchestrator Setup & Operations](Orchestrator-Setup-EN)
- [Documentation Standards](Documentation-Standards-EN)
