# 📓 IntelliKeep Clipboard, Notes Backend & FCM Alert Gateway

The central administrative dashboard and observation gateway for the **IntelliKeep Smart Tag system**. Authenticates hardware transmissions, publishes warning alarms via Firebase FCM, and logs tag states (beacon RSSI, battery levels, tamper triggers).

---

## 🔬 Core Features & Architecture
### 🔑 Security & Alert Architectures
* **Firebase FCM Gateway**: Direct integration with Firebase Admin Cloud Messaging to push instant alerts when tags trigger tamper sensors or drift out of range.
* **Intelligent Jitter Debouncer**: Prevents transient RF drops from triggering alarms by using customizable temporal guards.
* **Unified Calendar Sync**: Coordinates via Google Calendar to trace tag activity history and list developer tasks automatically.
* **TOTP Guard System**: Protects administrative endpoints with time-based OTP authorizations.

---

## 🛠️ Technology Stack & Environment
* **Core Technologies**: Flask (Python), SQLAlchemy (SQLite), Firebase Admin SDK (FCM), Google Calendar API, Speakeasy TOTP
* **Deployment Workspace**: NelsonServer private self-hosted infrastructure.

---

## 📦 Setup & Local Installation
1. Configure requirements in a virtual environment: `pip install -r requirements.txt`
2. Set up firebase administrative keys (`firebase-admin-key.json`) and Google account parameters (`google-admin.json`).
3. Configure settings in `.env` (`OUT_OF_RANGE_DEBOUNCE_SECONDS`, `MISSING_DEBOUNCE_SECONDS`)
4. Start the application backend: `python3 wsgi.py` (runs on default port `5000` or via `intellikeep.db`)

---

## 📡 NelsonServer Dual-Push Configuration

This repository is permanently configured with a dual-remote pipeline:
* **Local Bare Server Repository**: `/srv/git/intellikeep.git`
* **GitHub Repository**: `git@github.com:TannerNelson16/intellikeep.git`

### Unified Push
Whenever you make commits, a single:
```bash
git push origin main
```
instantly synchronizes your codebase with **both** your local private server and your GitHub account at the same time!

*All private configuration credentials (`.env`), databases, and large media files are completely isolated locally via `.gitignore` shields, ensuring only pristine source code reaches GitHub.*
