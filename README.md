<div align="center">

# 🍎 Rotted

**Your phone usage rots your fruit. Stay productive. Keep it fresh.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-rotted.app-a3e635?style=for-the-badge&logo=github)](https://YOUR_USERNAME.github.io/rotted)
[![License](https://img.shields.io/badge/License-MIT-a3e635?style=for-the-badge)](LICENSE)
[![Version](https://img.shields.io/badge/Version-1.0.0-a3e635?style=for-the-badge)](CHANGELOG.md)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-a3e635?style=for-the-badge)](CONTRIBUTING.md)

<br/>

> A screen time app that actually hits different. Every hour on your phone decays your fruit. Submit proof of productivity — gym, studying, coding, creative work — to recover freshness. Build streaks. Unlock new fruits. Compete with friends.

<br/>

![Rotted App Preview](assets/preview-banner.png)

</div>

---

## 🌱 What Is Rotted?

Most screen time apps just show you a number and hope you feel bad. **Rotted makes it visual, social, and addictive** — in the good way.

Your apple starts at **100% freshness** every morning. Every hour you spend on your phone knocks it down by 12.5%. Leave it at zero and it collapses into a rotting, fly-covered, worm-infested mess. Submit proof that you did something real with your day — a gym photo, a study session, a coding project — and recover freshness.

**11 decay stages. AI-verified proof photos. Friends leaderboard. Streak system. Fruit unlocks.**

---

## ✨ Features

| Feature | Description |
|---|---|
| 🍎 **Live Apple Decay** | 11-stage SVG apple that visually rots in real time as screen time increases |
| 📸 **AI Proof Verification** | Submit photos of productive activity — Claude AI verifies them instantly |
| 📊 **Stats & Submissions** | Weekly submission history, daily notes, freshness timeline |
| 🏆 **Friends Leaderboard** | See how your freshness stacks up against friends |
| 🔥 **Streak System** | Build daily streaks to unlock exotic fruits (Banana → Strawberry → Dragonfruit → Golden) |
| 💾 **Persistent Storage** | localStorage saves your data between sessions — no account required to start |
| 🔐 **Auth System** | Sign up / log in with email — ready to connect to Firebase |
| 📱 **Mobile-First Design** | Built as a pixel-perfect 390px mobile UI |
| 🌙 **Dark Mode** | Dark-only, because that's just correct |

---

## 🚀 Quick Start

### Option 1 — Open directly in browser
```bash
git clone https://github.com/YOUR_USERNAME/rotted.git
cd rotted
open src/index.html   # Mac
# or just double-click index.html
```

### Option 2 — Live Server (recommended for dev)
```bash
# Install VS Code Live Server extension, then:
# Right-click src/index.html → "Open with Live Server"
```

### Option 3 — View live demo
👉 **[rotted.app demo →](https://YOUR_USERNAME.github.io/rotted)**

---

## 🗂 Project Structure

```
rotted/
├── src/
│   ├── index.html          # Main app — all 4 screens + auth
│   └── splash.html         # Animated splash screen
├── assets/
│   ├── icon.svg            # App icon (1024×1024)
│   └── preview-banner.png  # README preview image
├── docs/
│   └── privacy.html        # Privacy policy (App Store ready)
├── .github/
│   └── workflows/
│       └── deploy.yml      # Auto-deploy to GitHub Pages
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── .gitignore
└── LICENSE
```

---

## 🍎 The Apple Decay System

The core visual is a fully custom SVG apple with **11 distinct decay stages**, each hand-crafted:

| Freshness | Stage | Visual |
|---|---|---|
| 100–91% | Perfect | Bright red, floating, shiny |
| 90–81% | Very Fresh | Barely a mark on it |
| 80–71% | Slight Bruise | One small brown spot |
| 70–61% | Light Decay | Two bruises, leaf drooping |
| 60–51% | Noticeable Decay | Patches, uneven skin |
| 50–41% | Half-Rotten | Dark spots, wrinkling, sagging |
| 40–31% | Rotting | Large black areas, first crack |
| 30–21% | Heavy Rot | Collapsing, mold, 🪰 fly appears |
| 20–11% | Near Rotten | Sunken shape, mold clusters |
| 10–1% | Almost Gone | Mostly black, 🪱 worm appears |
| 0% | Fully Rotted | Collapsed, fungus, worm + fly |

Every visual element — bruises, mold fuzz, cracks, worm, fly, leaf droop, body gradient, CSS filter, animation — is controlled programmatically by freshness %.

---

## 🤖 AI Proof Verification

When you submit a productivity photo, it's sent to **Claude (claude-sonnet-4-20250514)** via the Anthropic Messages API with a category-specific prompt:

```js
// Example: gym verification prompt
"Does this photo clearly show gym equipment, weightlifting, 
 or athletic activity? Reply ONLY with JSON:
 { verified: true/false, message: '...', confidence: 0-100 }"
```

The app parses the JSON response and either:
- ✅ **Verified** → adds freshness % and saves submission to history
- ❌ **Rejected** → shows the AI's reason, no freshness change

> ⚠️ **Note:** In production, API calls must go through a backend server to protect your API key. See [roadmap](#-roadmap) for the Vercel function plan.

---

## 📱 Screen Tour

### 🏠 Today (Home)
- Live freshness gauge + animated apple
- Screen time card with hourly decay grid
- Submit proof button
- Recovery cards (Gym +10%, Study +15%, Coding +15%, Hobby +10%)
- Next fruit unlock progress

### 📊 Stats
- Weekly freshness bar chart (your scores, not just screen time)
- Weekly submission feed — every day shows what you submitted, what was verified, and your note
- Daily note (saved to localStorage)
- AI-generated insights about your week

### 🏆 Friends
- Live leaderboard ranked by avg freshness
- Weekly challenge
- Add/invite friends
- See each friend's apple emoji + current freshness

### 👤 Profile
- Fruit collection (8 fruits unlocked by streak milestones)
- Full settings (notifications, friend visibility, wind-down mode, daily goal)
- Screen Time connect prompt (iOS Screen Time API in production)
- Account management + logout

---

## 🗺 Roadmap

### v1.0 — Current (HTML prototype)
- [x] All 4 screens fully designed
- [x] 11-stage apple decay system
- [x] AI photo verification
- [x] localStorage persistence
- [x] Login / signup flow
- [x] Privacy policy

### v1.1 — Backend (coming next)
- [ ] Firebase Auth (replace localStorage auth)
- [ ] Firestore (cloud sync for streak, submissions, notes)
- [ ] Firebase Storage (store proof photos)
- [ ] Vercel serverless function (proxy Anthropic API calls securely)

### v2.0 — Native App
- [ ] Convert to React Native + Expo
- [ ] Apple Screen Time API integration (real data, no manual input)
- [ ] Android Digital Wellbeing API
- [ ] Push notifications (decay alerts, friend activity)
- [ ] App Store + Google Play submission

### v2.1 — Social
- [ ] Real friend system with invite links
- [ ] Live leaderboard via Firestore listeners
- [ ] Weekly challenges with prizes
- [ ] Group streaks

---

## 🛠 Tech Stack

| Layer | Tech |
|---|---|
| **Frontend** | Vanilla HTML/CSS/JS (mobile-first) |
| **AI Verification** | Anthropic Claude API (claude-sonnet-4) |
| **Storage** | localStorage (current) → Firebase Firestore (planned) |
| **Auth** | Custom email/password (current) → Firebase Auth (planned) |
| **Fonts** | Syne + Space Mono (Google Fonts) |
| **Deployment** | GitHub Pages |
| **Future** | React Native + Expo, Firebase, Vercel |

---

## 🔑 Environment Setup

To run AI verification locally, you need an Anthropic API key.

> ⚠️ **Never commit your API key to GitHub.** The current HTML prototype makes direct API calls (fine for local dev). For deployment, use a backend proxy.

```bash
# For local testing only — open browser console and set:
# (In production this will be handled server-side)
```

When the Vercel function is ready, create a `.env` file:
```env
ANTHROPIC_API_KEY=sk-ant-...
```

---

## 🤝 Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

```bash
# Fork the repo, then:
git checkout -b feature/your-feature-name
git commit -m "feat: your feature"
git push origin feature/your-feature-name
# Open a pull request
```

---

## 📄 License

MIT © 2026 Rotted. See [LICENSE](LICENSE).

---

## 👤 Built By

**Rachit** — MIS student @ SJSU, Bay Area  
Building: 811 streetwear · Rotted app · vibe coding projects  

[![GitHub](https://img.shields.io/badge/GitHub-YOUR__USERNAME-a3e635?style=flat&logo=github)](https://github.com/YOUR_USERNAME)

---

<div align="center">
  <sub>Keep your apple fresh. 🍎</sub>
</div>
