# CollegeFinder AI 🎓
### Where Your Scores Meet Your Vibe.

A modern college matching app that goes beyond rankings — matching students with schools based on personality, campus energy, social vibe, stress culture, and career access.

---

## 🚀 DEPLOYMENT GUIDE (Step-by-Step)

### Prerequisites
- A computer with internet access
- A GitHub account (free — sign up at github.com)
- A Vercel account (free — sign up at vercel.com using your GitHub)

---

### Step 1: Install Node.js (if you don't have it)

Go to https://nodejs.org and download the LTS version.
After installing, open Terminal (Mac) or Command Prompt (Windows) and type:
```
node --version
```
You should see a version number like v20.x.x

---

### Step 2: Set up the project locally

1. Download/unzip this project folder to your computer
2. Open Terminal and navigate to the folder:
```
cd path/to/collegefinder-ai
```
3. Install dependencies:
```
npm install
```
4. Test it locally:
```
npm run dev
```
5. Open http://localhost:5173 in your browser — you should see the app!

---

### Step 3: Push to GitHub

1. Go to github.com → click "+" → "New repository"
2. Name it `collegefinder-ai`, keep it Public, click "Create repository"
3. In your terminal, run these commands:
```
git init
git add .
git commit -m "Initial commit - CollegeFinder AI"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/collegefinder-ai.git
git push -u origin main
```
(Replace YOUR_USERNAME with your actual GitHub username)

---

### Step 4: Deploy on Vercel (FREE)

1. Go to https://vercel.com and sign in with GitHub
2. Click "Add New..." → "Project"
3. Find and select your `collegefinder-ai` repository
4. Vercel auto-detects it's a Vite project — just click "Deploy"
5. Wait 1-2 minutes... done! Your site is live at `collegefinder-ai.vercel.app`

---

### Step 5: Add your custom domain ($10-15/year)

1. Buy a domain at https://namecheap.com (e.g. collegefinderai.com)
2. In Vercel dashboard → your project → "Settings" → "Domains"
3. Type your domain name and click "Add"
4. Vercel shows you DNS records — add them in Namecheap's DNS settings
5. Wait 5-30 minutes for DNS to propagate
6. Your site is now live at your custom domain with free HTTPS!

---

### Step 6: Monetize

**Google AdSense (display ads)**
1. Add blog pages with college advice content (for SEO + AdSense approval)
2. Apply at https://adsense.google.com
3. Once approved, add their script to index.html

**Affiliate Links (higher revenue)**
- Princeton Review, Kaplan, CollegeVine test prep referral programs
- Add referral links in the "Next Steps" section of results

**Premium Tier (optional)**
- Free: 4 matches | Paid ($5): all 8 matches + comparison tool
- Use Stripe for payments

---

## 📱 PWA (Progressive Web App)

This project includes PWA support out of the box:
- `manifest.json` — app metadata for install prompts
- `sw.js` — service worker for offline caching
- App icons for home screen

Users on mobile can tap "Add to Home Screen" and it works like a native app!

---

## 🛠 Tech Stack

- **React 18** — UI framework
- **Vite** — build tool (fast!)
- **Pure CSS** — no external UI libraries needed
- **45+ college database** — built-in, no API calls
- **Local scoring engine** — instant results, works offline

---

## 📁 Project Structure

```
collegefinder-ai/
├── index.html          ← Entry point
├── package.json        ← Dependencies
├── vite.config.js      ← Build config
├── public/
│   ├── manifest.json   ← PWA manifest
│   ├── sw.js           ← Service worker
│   ├── favicon.svg     ← Browser tab icon
│   ├── icon-192.png    ← PWA icon (small)
│   └── icon-512.png    ← PWA icon (large)
└── src/
    ├── main.jsx        ← React entry
    └── App.jsx         ← The entire app
```

Built with ❤️ using Claude AI
