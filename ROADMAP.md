# Rotted — Product Roadmap

This document tracks what's been built and what's coming next.

---

## ✅ v1.0 — HTML Prototype (Current)

The entire app as a single HTML file with localStorage persistence.

- [x] Login / signup screen with auto-login session
- [x] Home screen — gauge, apple, screen time, recovery cards
- [x] 11-stage SVG apple decay system
- [x] AI proof photo verification (Claude API)
- [x] Stats screen — weekly submissions, daily notes, freshness timeline, insights
- [x] Friends screen — leaderboard, challenges, add friends
- [x] Profile screen — fruit collection, settings, screen time connect UI
- [x] localStorage persistence (screen time, notes, streak, submissions)
- [x] Auto day reset at midnight
- [x] Privacy policy (App Store ready)
- [x] App icon + splash screen
- [x] GitHub Pages deployment

---

## 🔧 v1.1 — Backend Layer

Replacing the localStorage prototype with real Firebase infrastructure.

- [ ] **Firebase project setup**
  - Firebase Auth (email/password + Sign in with Apple)
  - Firestore database schema design
  - Firebase Storage for proof photos (30-day TTL)
- [ ] **Vercel API proxy**
  - Serverless function to proxy Anthropic API calls
  - API key stored as Vercel environment variable, never exposed
- [ ] **Firestore data model**
  ```
  users/{uid}
    name, handle, email, streakDays, currentFruit
  users/{uid}/days/{date}
    screenTimeMinutes, freshnessHistory[], submissions[], note
  users/{uid}/friends/{friendUid}
    addedAt, visible
  ```
- [ ] Cloud Function: daily midnight streak + reset job
- [ ] Account deletion flow (required for App Store)

---

## 📱 v2.0 — React Native (Expo)

Converting the HTML prototype to a real native app.

- [ ] **Expo project init**
  - `npx create-expo-app rotted --template blank-typescript`
  - File structure: `/screens`, `/components`, `/hooks`, `/utils`
- [ ] **Screen conversions** (HTML → TSX)
  - `AuthScreen.tsx`
  - `HomeScreen.tsx`
  - `StatsScreen.tsx`
  - `FriendsScreen.tsx`
  - `ProfileScreen.tsx`
- [ ] **Apple component** (`AppleDecay.tsx`)
  - Port SVG stages to react-native-svg
- [ ] **Screen Time integration**
  - iOS: `expo-screen-time` + DeviceActivity framework (requires Swift module)
  - Android: `UsageStatsManager` via Expo Modules API
- [ ] **Push notifications** (`expo-notifications`)
  - "Your apple is at 38% — go do something!" 
  - Daily morning freshness report
  - Friend activity ("jaylen's apple hit 0%! 💀")
- [ ] **Navigation** (`expo-router`)
  - Tab navigation (Today / Stats / Friends / Profile)
  - Modal for proof submission

---

## 🏆 v2.1 — Social Layer

Real-time social features powered by Firestore listeners.

- [ ] Live leaderboard (Firestore `onSnapshot`)
- [ ] Friend invite links (dynamic links)
- [ ] Weekly challenges (auto-created by Cloud Function every Monday)
- [ ] Group streaks (2+ friends maintaining streaks together)
- [ ] Activity feed ("sofia submitted a gym photo +15%")
- [ ] Reactions to friends' submissions

---

## 🌍 v3.0 — Scale

- [ ] App Store submission (iOS)
- [ ] Google Play submission (Android)
- [ ] Widget (iOS 16 Live Activity / Android widget)
  - Shows current freshness % on home screen
- [ ] Apple Watch complication
- [ ] Streaks marketplace (buy extra recovery slots, new fruits)
- [ ] Corporate/school version (team dashboards)

---

## 💡 Feature Ideas (Backlog)

- Pomodoro timer integration (25 min focus = +5% freshness)
- Location-based recovery (auto-detect gym check-in via GPS)
- Spotify integration (detect music practice sessions)
- GitHub integration (detect coding commits = auto-verify)
- Custom fruits (upload your own emoji)
- Seasonal fruits (pumpkin 🎃 in October, etc.)
- Decay sound effects 🔊
- Haptic feedback on decay milestones
