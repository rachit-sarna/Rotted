# Changelog

All notable changes to Rotted are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [1.0.0] — 2026-03-10

### 🎉 Initial Release

#### Added
- 4-screen mobile app: Today, Stats, Friends, Profile
- 11-stage apple decay system with fully custom SVG rendering
  - Progressive bruises, rot patches, mold fuzz, cracks, worm, fly
  - Float → sag → stop animations based on freshness
  - Leaf droop, body gradient, shine all controlled by freshness %
- Live freshness gauge (semicircle, color-coded green → yellow → red)
- Screen time card with hourly decay grid (0h–7h)
- AI-powered proof photo verification via Claude API
  - Categories: Gym (+10%), Study (+15%), Coding (+15%), Hobby (+10%)
  - Base64 image upload, JSON response parsing
  - Confidence score display
- Stats screen
  - Weekly submission feed with verified/missed days
  - Daily note with localStorage persistence
  - Freshness timeline bar chart (not screen time — your actual scores)
  - AI-generated weekly insights
- Friends screen
  - Leaderboard ranked by avg freshness
  - Weekly challenge card
  - Add friends / invite link
  - Suggested friends
- Profile screen
  - Fruit collection (8 fruits, streak-gated unlocks)
  - Settings with live toggles (notifications, friend visibility, wind-down)
  - Screen Time connect UI
- Login / Signup screen
  - Email + password auth (localStorage-backed, Firebase-ready)
  - Guest mode
  - Auto-login on return visit
- localStorage persistence
  - Screen time saves every minute and on recovery
  - Daily note saves on button press
  - Streak persists between sessions
  - Auto day-reset at midnight with freshness history archiving
- Privacy policy (App Store & Google Play compliant)
- App icon (SVG, 1024×1024)
- Animated splash screen

---

## [Unreleased] — Upcoming

### Planned for v1.1
- Firebase Auth (replace localStorage auth)
- Firestore cloud sync (streak, submissions, notes)
- Firebase Storage (persist proof photos)
- Vercel API proxy (secure Anthropic key handling)
- Real friend system (Firestore-backed)

### Planned for v2.0
- React Native + Expo conversion
- Apple Screen Time API (iOS 16+ DeviceActivity)
- Android Digital Wellbeing API
- Push notifications
- App Store + Google Play submission

### Planned for v2.1
- Live leaderboard (Firestore real-time listeners)
- Weekly group challenges
- Group streak mode
- Notification when a friend's apple is dying 💀
