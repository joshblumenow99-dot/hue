# Hue — Roadmap

## v0.1 (this commit)
- 5 difficulty modes (Beginner → Extreme)
- XP & level system
- 8 achievements
- Color-blind mode
- Streaks per mode, distribution histogram
- Spoiler-safe share grid
- localStorage persistence
- Daily auto-rollover at local midnight

## v0.2 — web polish
- [ ] Custom domain (hue.app or similar — verify trademark first)
- [ ] Cloudflare Pages or Vercel deploy
- [ ] Open Graph image for link unfurls
- [ ] Favicon set
- [ ] Privacy policy page

## v0.3 — iOS via Capacitor
- [ ] `npm i @capacitor/cli @capacitor/ios @capacitor/haptics @capacitor/share`
- [ ] `npx cap add ios`
- [ ] Native haptics on color tap, submit, win
- [ ] App icon (1024×1024 + iOS sizes)
- [ ] Launch screen
- [ ] Apple Developer account, code signing
- [ ] App Store submission with 4+ rating
- [ ] Lead App Store description with "daily puzzle, fresh hue every midnight"
  not with "Mastermind" or "Wordle" comparisons

## v0.4 — backend (Supabase)
- [ ] Supabase project, three tables: `profiles`, `solves`, `stats`
- [ ] Sign in with Apple (required by App Store if any third-party auth offered)
- [ ] Anonymous accounts for friction-free first-time play
- [ ] In-app account deletion (App Store requirement)
- [ ] Cross-device sync of stats and streaks

## v0.5 — leaderboard
- [ ] Daily, weekly, all-time leaderboards
- [ ] Friend lists (invite via shareable link)
- [ ] Mode-specific leaderboards

## v1.0 — push notifications & retention
- [ ] Daily streak reminder push (opt-in)
- [ ] Streak-saver: don't drop streak on a single missed day if level ≥ 5
- [ ] Weekly recap email/push

## Beyond
- Themes (sakura, dusk, monochrome) — paid IAP
- Practice mode with unlimited replays
- Classic mode (true Mastermind: count-only feedback) as paid hard-mode unlock
