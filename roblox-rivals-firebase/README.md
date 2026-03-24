# 🎮 Roblox Rivals – Private Server Join System (No Local Server Needed!)

This version uses **Firebase Realtime Database** (free) instead of a local server.
Just open the HTML files directly — no Node.js, no terminal, nothing to install.

---

## 📁 Files

```
roblox-rivals-firebase/
├── index.html     ← Share this with players (the invite/landing page)
├── join.html      ← Players enter their username here
├── host.html      ← YOUR control panel (open this yourself)
└── declined.html  ← Shown to declined players automatically
```

---

## 🔥 ONE-TIME FIREBASE SETUP (takes ~3 minutes, it's free)

### Step 1 — Create a Firebase project
1. Go to https://console.firebase.google.com
2. Click **"Add project"** → give it any name → click through the steps
3. On the project dashboard, click the **"</>"** (Web) icon to add a web app
4. Give it a nickname (anything), click **Register app**
5. You'll see a `firebaseConfig` object — **copy it**, you'll need it shortly

### Step 2 — Enable Realtime Database
1. In the left sidebar, click **Build → Realtime Database**
2. Click **Create Database**
3. Choose any location, click **Next**
4. Select **"Start in test mode"** → click **Enable**

### Step 3 — Paste your config into the HTML files
Open **each** of the 3 files below and find this block near the bottom:

```js
const firebaseConfig = {
  apiKey:            "PASTE_HERE",
  authDomain:        "PASTE_HERE",
  databaseURL:       "PASTE_HERE",
  ...
};
```

Replace every `"PASTE_HERE"` with your actual values from Step 1.
You need to do this in:
- ✅ `join.html`
- ✅ `host.html`

(index.html and declined.html don't use Firebase directly)

---

## ▶️ How to Use

1. Open **`host.html`** in your browser — this is your control panel
2. Share **`index.html`** with your friends (send them the file, or host it on GitHub Pages)
3. Players open it → click Join → enter their Roblox username → see "Waiting…"
4. Their request appears on **your host panel** with a beep notification
5. Click **Accept** → paste your Roblox private server link → they get redirected instantly ✅
6. Click **Decline** → they see the declined page ❌

---

## 🌐 Want players to access it from anywhere?

Host the files for free on **GitHub Pages**:
1. Create a free GitHub account → new repository
2. Upload all 4 HTML files
3. Go to Settings → Pages → Deploy from main branch
4. Share the GitHub Pages URL with your friends!

---

## ⚠️ Notes

- Firebase test mode expires after 30 days — go back to Realtime Database rules and set:
  ```json
  { "rules": { ".read": true, ".write": true } }
  ```
  to keep it working (fine for personal use).
- The host panel will show all pending requests in real time, even across devices.
