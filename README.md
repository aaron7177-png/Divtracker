# DivTrack — Dividend Portfolio Tracker

A full-featured dividend tracker that replaces DivTracker's paid tier. 
Mobile-optimized for iPhone with PWA support (add to home screen).

## Features
- Overview with annual/monthly/daily income, yield, yield on cost
- Portfolio tab with sortable positions, gain/loss, full stats
- Dividend calendar (ex-dates + pay dates)
- Analytics: income chart, allocation pie, yield comparison
- Income goal tracker
- Auto-fill ticker data via AI (Claude API)
- Persistent storage (data saves between sessions)

---

## Deploy to Vercel (free, ~5 min)

### Option A — Vercel CLI (fastest)
```bash
npm install -g vercel
cd divtracker
npm install
vercel
```
Follow the prompts. Your app will be live at `https://divtracker-xxxx.vercel.app`.

### Option B — GitHub + Vercel UI
1. Push this folder to a GitHub repo
2. Go to https://vercel.com → New Project → Import your repo
3. Vercel auto-detects Vite. Hit Deploy.
4. Done — live URL in ~60 seconds.

---

## Add to iPhone Home Screen
1. Open your Vercel URL in **Safari**
2. Tap the **Share** button (box with arrow)
3. Scroll down → **"Add to Home Screen"**
4. Tap **Add** — it opens full-screen like a native app

---

## Local development
```bash
npm install
npm run dev
```
App runs at http://localhost:5173
