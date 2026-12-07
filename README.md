# Procurement Anomaly AI

An AI-powered procurement spend anomaly detector built on **SAP AI Core** (RPT-1.6 and TabPFN 3.5).

Classifies every purchase order as **Normal**, **Suspicious**, or **Anomalous** — catching maverick spend, price spikes, and high-risk vendor activity before they become a problem.

> **Disclaimer:** This is a prototype / proof-of-concept for demonstration and reference purposes only. It is not an official SAP product, nor is it endorsed, supported, or warranted by SAP SE or any of its affiliates. SAP, its employees, partners, and the author accept no responsibility or liability for any decisions, losses, or damages arising from the use of this application. All results should be independently verified before use in any business or procurement decision. Use at your own risk.

---

## Prerequisites

Only one thing needed before running:

- **Node.js LTS** — download and install from [nodejs.org](https://nodejs.org)

---

## Run Locally (Localhost)

### Mac / Linux

1. Save the project folder on your Desktop
2. Double-click **`start.sh`**
   - If it doesn't open, right-click → **Open With → Terminal**
3. The script installs everything, builds the app, and opens **http://localhost:3010** automatically
4. Go to **Settings** in the app and enter your SAP AI Core credentials

### Windows

1. Save the project folder on your Desktop
2. Double-click **`start.bat`**
3. The script installs everything, builds the app, and opens **http://localhost:3010** automatically
4. Go to **Settings** in the app and enter your SAP AI Core credentials

> The first run takes ~1 minute to install dependencies. Every run after that starts in seconds.

---

## Deploy to SAP BTP Cloud Foundry

### Mac / Linux

1. Install the [CF CLI](https://docs.cloudfoundry.org/cf-cli/install-go-cli.html)
2. Log in to your BTP CF org in a terminal:
   ```
   cf login -a https://api.cf.<your-region>.hana.ondemand.com
   ```
3. Double-click **`deploy-cf.sh`** (or run it in Terminal)
4. Enter your CF region when prompted (e.g. `eu10-004`)
5. The script builds the frontend and runs `cf push`
6. Open the deployed URL, go to **Settings**, enter your SAP AI Core credentials

### Windows

1. Install the [CF CLI](https://docs.cloudfoundry.org/cf-cli/install-go-cli.html)
2. Log in to your BTP CF org in Command Prompt:
   ```
   cf login -a https://api.cf.<your-region>.hana.ondemand.com
   ```
3. Double-click **`deploy-cf.bat`**
4. Enter your CF region when prompted (e.g. `eu10-004`)
5. The script builds the frontend and runs `cf push`
6. Open the deployed URL, go to **Settings**, enter your SAP AI Core credentials

---

## SAP AI Core Credentials (Settings page)

| Field | Where to find it |
|---|---|
| OAuth URL | SAP AI Core service key → `uaa.url` |
| Client ID | SAP AI Core service key → `uaa.clientid` |
| Client Secret | SAP AI Core service key → `uaa.clientsecret` |
| AI API URL | SAP AI Core service key → `serviceurls.AI_API_URL` |
| RPT-1.6 Deployment ID | SAP AI Launchpad → ML Operations → Deployments |
| TabPFN 3.5 Deployment ID | SAP AI Launchpad → ML Operations → Deployments |

---

## Project Structure

```
ProcurementAnomalyAI/
├── start.sh           ← One-click launcher (Mac/Linux)
├── start.bat          ← One-click launcher (Windows)
├── deploy-cf.sh       ← BTP CF deploy (Mac/Linux)
├── deploy-cf.bat      ← BTP CF deploy (Windows)
├── server/
│   └── index.js       ← Express API (OAuth, RPT-1.6, TabPFN, simulation)
├── app/
│   └── src/App.jsx    ← React frontend (Dashboard, Add POs, Settings)
├── data/              ← Credentials stored here at runtime (git-ignored)
├── manifest.yml       ← BTP CF config
└── README.md
```

---

## License

MIT — free to use, modify, and distribute with attribution.
