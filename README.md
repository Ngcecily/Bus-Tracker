# Bus 855 & 163 Tracker — PWA

Live arrival times for Bus 855 and 163 at Stop 56209 (Bef Thomson Hills Dr, Yio Chu Kang Rd).

## Files

```
bus-tracker-pwa/
├── index.html       ← Main app
├── manifest.json    ← PWA config
├── sw.js            ← Service worker (offline support)
├── icons/
│   ├── icon-192.png
│   └── icon-512.png
└── README.md
```

## 🚀 Deploy to GitHub Pages (free, takes ~5 min)

1. Go to https://github.com and sign in (or create a free account)
2. Click **+** → **New repository**
3. Name it `bus-tracker` (or anything you like), set to **Public**, click **Create**
4. Upload all the files in this folder (drag & drop them all)
5. Go to **Settings** → **Pages** → Source: **Deploy from a branch** → Branch: `main` → `/ (root)` → **Save**
6. Your app will be live at: `https://YOUR-USERNAME.github.io/bus-tracker`

## 📱 Install on iPhone

1. Open the GitHub Pages URL in **Safari** (must be Safari, not Chrome)
2. Tap the **Share** button (box with arrow)
3. Scroll down → tap **Add to Home Screen**
4. Tap **Add** → the app icon appears on your home screen

## 📱 Install on Android

1. Open the URL in **Chrome**
2. Tap the **⋮ menu** → **Add to Home screen**  
   (Or Chrome may show an automatic install banner)
3. Tap **Install**

## 🔑 Get your LTA API Key

1. Visit: https://datamall.lta.gov.sg/content/datamall/en/request-for-api.html
2. Fill in the request form (approval usually within 1 business day)
3. You'll receive an `AccountKey` by email
4. Paste it into the app — it's saved locally on your device

## Features

- ✅ Live bus arrivals from LTA DataMall API
- ✅ Auto-refresh (30s, 60s, 2min)
- ✅ API key saved to device (no re-entry needed)
- ✅ Offline-capable (app shell cached)
- ✅ Installable on iOS and Android
- ✅ Bus type shown (Single/Double deck/Bendy)
- ✅ Colour-coded urgency (arriving / coming soon / normal)
