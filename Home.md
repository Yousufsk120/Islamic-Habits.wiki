

Welcome to the official Islamic-Habits Wiki!

Below are the essential sections to help both developers and contributors navigate, build, and maintain this project.

- Home  
- Getting Started  
- Architecture  
- Internationalization & RTL  
- SEO & Launch  
- Content & Faith Guide  
- Monetization  
- Privacy & Data  
- Roadmap  
- FAQ  
- Troubleshooting  

-------------------------------------------------------

Home

Islamic-Habits is a free, privacy-first habit tracker for Muslims worldwide.  
Track Salah, Qur’an, Dhikr, and Sadaqah with streaks, badges, and a gentle game loop.

Live site: https://islamic-habits.com  
Tech stack: Next.js 14 (App Router, TypeScript), TailwindCSS, Framer Motion, Lucide-React  
Goals: Global access, ethical monetization, strong SEO, multi-language (EN/AR/UR/BN)

Vision: Build good habits, inspired by faith.  
Principles: Privacy-first, free, respectful, accessible, community-driven.

-------------------------------------------------------

Getting Started

Prerequisites:
- Node.js 18+ and npm
- Git & GitHub
- (Optional) Vercel account for deployment

Setup Locally:
npm install  
npm run dev  
Visit http://localhost:3000

Implements route-based i18n: default / redirects to /en

Deploy via Vercel:
1. Push code to GitHub
2. Import into Vercel → Select Next.js
3. Set up domain: islamic-habits.com → manage DNS

DNS (Cloudflare Registrar):
A @ → 76.76.21.21  
CNAME www → cname.vercel-dns.com

-------------------------------------------------------

Architecture

Client stack: Next.js 14 App Router, TailwindCSS, Framer Motion, Lucide-React  
State storage: Local localStorage — no user login required  
I18n: Route-based ([locale]/...), SSR lang/dir support  
SEO essentials: sitemap, robots.txt, OG/Twitter cards

File structure:
app/
  [locale]/
    layout.tsx
    page.tsx
    blog/
    about/
    privacy/
    terms/
    contact/
components/
  Tracker.tsx
  i18n.ts
  GlobalLangSwitcher.tsx
public/
  og-cover.svg
  favicon.svg
  ads.txt
middleware.ts
next.config.js
tsconfig.json

-------------------------------------------------------

Internationalization & RTL

Supports English, Arabic, Urdu, Bengali  
Uses [locale]/layout.tsx to set lang and dir on the server  
Automatically redirects / to /en  
Language switcher adjusts current locale while preserving path  
Sitemap carries proper hreflang entries

-------------------------------------------------------

SEO & Launch

Per-page meta (title, description, canonical, OG)  
robots.txt, sitemap.xml generated  
Content plan:
- 5–10 blog articles on Muslim productivity
- Internal linking
- Shared during Ramadan, Ummah groups

Core Web Vitals: preload images, avoid CLS, use display="swap" for fonts  
AdSense integration after content population

-------------------------------------------------------

Content & Faith Guide

Tone: uplifting, simple, respectful  
Core Dhikr: SubhanAllah, Alhamdulillah, Allahu Akbar, La hawla…  
Cite Qur’an verses/hadith with reliable sources  
No medical or misleading claims  
Kid-friendly UX: streaks, rewards, not pressure

-------------------------------------------------------

Monetization

Phase 1: Google AdSense (blog pages only)  
Phase 2: Freemium features (themes, sync)  
Future: Digital products, donation link

-------------------------------------------------------

Privacy & Data

Default: data stays in your browser (localStorage)  
No accounts or tracking without consent  
For cloud sync (future): add clear export/delete options  
Include privacy and terms pages from day one

-------------------------------------------------------

Roadmap

MVP:
- Habit tracker (Salah, Qur’an, Dhikr, Sadaqah)
- Dhikr gamification (XP, streaks, badges)
- i18n support and localized homepage
- Blog + static pages + contact form

Next:
- Leaderboard (anonymous opt-in)
- Offline / PWA
- More languages (ID, TR, FR)

Later:
- Ramadan mode, family mode, full WCAG accessibility

-------------------------------------------------------

FAQ

Is my data safe?  
Yes — everything stays in your browser.

Can I use offline?  
Yes, mostly. PWA coming soon.

How do I earn points?  
Points from prayers, readings, dhikr, charity.

Any mobile app?  
Use Add to Home Screen today; proper PWA app later.

-------------------------------------------------------

Troubleshooting

Redirect loops: Check middleware skips _next, api, static files  
Import errors: Ensure path aliases in tsconfig.json or use relative paths  
Hydration warnings: Wrap tracker in "use client" and avoid mixing client/server components  
SEO files missing: Verify sitemap and robots published, redeploy if needed  
DNS issues: Allow up to 24h for propagation, or test with npx vercel alias inspect

-------------------------------------------------------

