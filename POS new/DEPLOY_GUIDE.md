# Deployment Guide — GitHub Pages + MongoDB Atlas (Online + Offline)

This application is an **Offline-First Progressive Web App (PWA)**:
- **Offline:** Works 100% locally in the browser using **Dexie.js (IndexedDB)** even with zero internet.
- **Online:** Syncs with **MongoDB Atlas** through the included lightweight **Node.js Sync API** in `server/`.

> **IMPORTANT SECURITY STEP FIRST**
> Never put your MongoDB username, password, or `mongodb+srv://` link inside GitHub files or frontend JavaScript.
> Because your previous database password was shared in chat, **change/rotate the password in MongoDB Atlas first** (`Database Access → Edit User → Edit Password`), then use the **new** password only inside Render's secret Environment Variables.

---

## Step 1: Configure MongoDB Atlas Network Access
1. Log in to [MongoDB Atlas](https://cloud.mongodb.com/).
2. Go to **Database Access** → rotate the password for `sceqcdocuments_db_user` (save the new password safely).
3. Go to **Network Access** → **Add IP Address** → select **Allow Access from Anywhere (`0.0.0.0/0`)** → Confirm. *(Required so cloud hosts like Render can connect.)*
4. Copy your updated connection string (append `?retryWrites=true&w=majority` if missing).

---

## Step 2: Publish the Frontend on GitHub Pages
1. Create a new repository on [GitHub.com](https://github.com) (e.g., `southern-coast-packing-pos`).
2. Upload/push the project files (**`.gitignore`** automatically protects `.env`, `node_modules/`, and `pre/`).
3. In your GitHub repo, open **Settings → Pages**.
4. Under **Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: **`main`** / folder: **`/ (root)`** → **Save**.
5. After ~1 minute, your live PWA URL will be:
   `https://<your-github-username>.github.io/<repo-name>/`
   *(You can open this on Android Chrome or iPhone Safari and tap **Add to Home Screen**!)*

---

## Step 3: Deploy the Sync API (`server/`) on Render (Free Tier)
1. Go to [Render.com](https://render.com) and sign in with GitHub.
2. Click **New + → Web Service** and select your GitHub repository.
3. Configure:
   - **Root Directory:** `server`
   - **Runtime:** `Node`
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Instance Type:** `Free`
4. Add **Environment Variables** (these stay secret — never committed to GitHub!):
   - `MONGODB_URI` = `mongodb+srv://sceqcdocuments_db_user:<NEW_PASSWORD>@cluster0.t1o3shi.mongodb.net/?retryWrites=true&w=majority`
   - `DB_NAME` = `SouthernCoastPackingDB`
   - `SYNC_API_KEY` = *(make up a strong secret key, e.g., `SCE-2026-x9K4pL7mQ2rT`)*
   - `CORS_ORIGIN` = `https://<your-github-username>.github.io`
5. Click **Create Web Service**. When deployed, copy your API URL, e.g.:
   `https://southern-coast-packing-sync-api.onrender.com`

---

## Step 4: Connect Your App to MongoDB Atlas
1. Open your GitHub Pages app URL and sign in as **Admin** (`admin` / `admin123` on first run — remember to change the password!).
2. Go to **Settings → Online Cloud Sync (MongoDB Atlas)**.
3. Enter:
   - **Sync API URL:** your Render URL (e.g., `https://southern-coast-packing-sync-api.onrender.com`)
   - **Sync API Key:** the exact `SYNC_API_KEY` you set on Render.
4. Click **Save & Test Connection**.
5. On your **first device** (that already has data), click **Push Local → Cloud** once.
6. On any **other device** (Android / iPhone / another PC), enter the same URL & API Key in Settings and click **Pull Cloud → Local**.
7. Leave **Auto-Sync** enabled:
   - Offline edits save immediately to the device and show **`Pending Sync`**.
   - As soon as internet returns, edits automatically push to MongoDB Atlas and show **`Cloud Synced`**.
   - Clicking the top-right status badge triggers an instant manual sync.
