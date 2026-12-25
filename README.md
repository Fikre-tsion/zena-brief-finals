# Zena Brief (ዜና ብሪፍ) — DevFest Addis 2026 Finals Showcase

Interactive single-page opening showcase built for the **DevFest Addis 2026 Hackathon Finals** (Top 6 Finalist · Challenge 01: AI-Powered Telegram Mini Apps).

Instead of a static slide, this page walks judges through 6 curated production screenshots of **[@ZenaBriefBot](https://t.me/ZenaBriefBot/app)** with an interactive magnetic particle-dot canvas styled in Zena Brief's logo spectrum.

## Included Screens
1. **Welcome** — Keynote Addis skyline, gradient sparkle-Z identity, bilingual motto, and instant browser fallback.
2. **For You** — 13 public Ethiopian news & regulatory feeds (`NBE`, `ECMA`, `ESX`) merged into one bilingual briefing.
3. **Audio** — High-contrast Walking Mode player with English & natural Amharic neural TTS plus offline fallback.
4. **Ask AI** — Live banking brief backed by `zena-ir-v1.0` (`BM25F`, Ethiopic morphology, 33 EN↔AM concepts, PPMI, MMR) and Gemini.
5. **Guardrail** — Honest off-topic refusal executed locally (~3 ms) with zero wasted LLM tokens.
6. **Chapa v2** — Branded Chapa API v2 hosted checkout (`Test Mode`), anti-tamper pricing, and HMAC webhook verification.

## Controls
- `←` / `→` — Step between screens
- `Space` — Pause / resume auto-tour
- `F` — Toggle fullscreen
- Click anywhere — Particle shockwave pulse

## Links
- **Live Mini App:** https://t.me/ZenaBriefBot/app · https://zena-brief.vercel.app
- **Main App Repository:** https://github.com/Fikre-tsion/Zena-Brief
- **Team:** Qene Tech — Wondatir · Fikiretsion · Natnael · Tekleab

## Run Locally (100% Offline)
Open `index.html` directly in Chrome or Edge. All screenshots, brand assets, and the Telegram QR code are bundled in `assets/` (web fonts fall back cleanly to system fonts when offline).
