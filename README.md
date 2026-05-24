# $BALL Arena ⚽

> **Buy $BALL. Predict football. Win on-chain.**
> A decentralized prediction-market protocol on Solana, built for the global football fan.

[![Status](https://img.shields.io/badge/status-pre--launch-00ff85?style=flat-square)](#)
[![Network](https://img.shields.io/badge/network-Solana-9945FF?style=flat-square&logo=solana)](#)
[![Stage](https://img.shields.io/badge/stage-Phase%201%20·%20Landing-ffcc33?style=flat-square)](#roadmap)
[![Deployed on Railway](https://img.shields.io/badge/deployed%20on-Railway-0B0D0E?style=flat-square&logo=railway)](https://railway.app)
[![License](https://img.shields.io/badge/license-MIT-f4f1e6?style=flat-square)](LICENSE)

---

## 🎯 What this is

$BALL Arena is a Solana-native prediction market protocol focused on football — World Cup, club fixtures, player props, and special markets. Users hold and spend the **$BALL** SPL token to participate. Markets settle on-chain via Switchboard oracles. No house edge, no geo-blocks, no custody.

This repo contains the **frontend prototype**: marketing dashboard, bet-placement flow, and pitch deck. Smart contracts are scoped for Phase 2 (see [Roadmap](#roadmap)).

---

## 🗂 Repo structure

```
ball-arena/
├── index.html          # Main dashboard — landing route /
├── bet.html            # Clickable bet-placement flow — /bet
├── pitch.html          # 13-slide pitch deck — /pitch
├── package.json        # Node config (Railway auto-detects)
├── serve.json          # Static server config (clean URLs + headers)
├── robots.txt          # Crawl rules
├── sitemap.xml         # SEO sitemap
├── .gitignore
├── LICENSE
└── README.md           # ← you are here
```

All HTML is **vanilla — no build step, no framework**. The only dependency is [`serve`](https://www.npmjs.com/package/serve), a tiny static file server Railway runs to host the files.

---

## 🚀 Live routes

| URL | What it is | Audience |
|---|---|---|
| `/` | Full product dashboard mockup — live markets, portfolio, leaderboard, $BALL token panel | Visitors, demo viewers |
| `/bet` | Interactive 5-step bet-placement flow (browse → slip → wallet → confirm → portfolio) | Anyone evaluating UX |
| `/pitch` | 13-slide investor pitch deck with live product embedded on slides 5–6 | Investors, partners, devs |

---

## 🛠 Local preview

Two options:

**Option 1 — Run exactly like Railway will (recommended):**
```bash
npm install
npm start
# visit http://localhost:3000
```

This installs `serve` and runs the same command Railway runs in production. Clean URLs work (`/bet` resolves to `bet.html`).

**Option 2 — Python (quick, no install):**
```bash
python3 -m http.server 3000
# visit http://localhost:3000
```

> ⚠️ The pitch deck (`/pitch`) loads the dashboard and bet flow inside iframes. These require a local server (above) — opening files directly with `file://` blocks the iframes due to browser security.

---

## 🚂 Deploy to Railway

Railway is simple for static sites once you know the setup. This repo is already configured — Railway will auto-detect Node, install `serve`, and run the server.

### One-time setup

1. **Push this repo to GitHub.**
   ```bash
   git init
   git add .
   git commit -m "initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/ball-arena.git
   git push -u origin main
   ```

2. **Sign in to Railway** at [railway.app](https://railway.app) (sign in with GitHub).

3. **Create a new project:**
   - Click **New Project**
   - Choose **Deploy from GitHub repo**
   - Authorize Railway to access your repos (first time only)
   - Pick `ball-arena` from the list

4. **Wait ~60 seconds.** Railway auto-detects `package.json`, runs `npm install`, then `npm start`. Build logs stream live.

5. **Generate a public URL:**
   - Open the deployed service
   - Go to **Settings → Networking**
   - Click **Generate Domain**
   - You'll get a free URL like `ball-arena-production.up.railway.app`

### Add your custom domain

1. Buy a domain (Namecheap, Porkbun, Cloudflare — ~$10/yr for `.xyz`)
2. In Railway → Service → **Settings → Networking → Custom Domain**
3. Enter your domain (e.g. `ball-arena.xyz`)
4. Railway shows you a CNAME record. Copy it.
5. In your registrar's DNS panel, add the CNAME pointing to Railway's value
6. Wait 5–60 mins for DNS to propagate. SSL is auto-issued by Railway.

### Auto-deploy on push

Every `git push` to `main` triggers an automatic redeploy in ~60 seconds. No manual deploys ever again.

### Railway pricing note

Railway's **Trial plan gives $5 free credits**, plenty for a static site getting a few thousand visits/month. The **Hobby plan ($5/mo)** covers most pre-launch needs. Verify current pricing at [railway.app/pricing](https://railway.app/pricing) before launch.

---

## 🧰 How the static server works

We use [`serve`](https://www.npmjs.com/package/serve) — a tiny, battle-tested Node static file server (5M+ weekly downloads). The `serve.json` config does three things:

- **`cleanUrls: true`** — `/bet` resolves to `bet.html` automatically. No ugly `.html` in URLs.
- **Security headers** — `X-Content-Type-Options`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy`, and `Permissions-Policy` are set on every response.
- **HTML caching** — 5-minute cache on HTML files so updates propagate quickly without hammering the server.

The `start` script in `package.json` uses `${PORT:-3000}` so Railway can inject its own port via env var (production), and falls back to `3000` for local dev.

---

## 🗺 Roadmap

| Phase | When | What | Cost |
|---|---|---|---|
| **0. Foundation** | Week 0 | Legal entity, jurisdiction, domain | ~$500 |
| **1. Landing live** | Week 1 *(now)* | This frontend, waitlist, wallet capture | ~$50 |
| **2. Devnet MVP** | Weeks 2–8 | Anchor programs, wallet integration, full bet flow | ~$15K |
| **3. Security audit** | Weeks 8–14 | Mid-tier audit + bug fixes + bug bounty | ~$25K |
| **4. Oracle integration** | Weeks 10–14 | Switchboard sports feeds + admin fallback | ~$5K |
| **5. Mainnet launch** | Weeks 14–18 | Deploy + Raydium LP + marketing | ~$10K+ |

**Total path to mainnet:** ~18 weeks, ~$55K minimum, ~$90K comfortable.

---

## 🧱 Tech stack

**Current (frontend prototype):**
- Vanilla HTML / CSS / JavaScript — no framework, no build step
- Google Fonts: Archivo Black, Bebas Neue, Manrope, JetBrains Mono
- Hosted on Railway via `serve`

**Planned (Phase 2+):**
- **Smart contracts:** Rust + Anchor framework on Solana
- **Wallet integration:** `@solana/wallet-adapter-react` (Phantom, Solflare, Backpack)
- **Oracle:** Switchboard On-Demand for match results
- **Indexer / DB:** Helius webhooks → Supabase Postgres for leaderboard
- **Sports data:** API-Football for live odds and fixtures
- **RPC:** Helius (mainnet)
- **Backend (when needed):** Node + Express on Railway, same project

> 💡 Railway becomes especially valuable in Phase 2+ because once you add a backend (indexer, leaderboard API, oracle webhook handlers), it all lives in the same Railway project — no need to migrate hosts.

---

## 🤝 Contributing

Pre-launch, contributions are by invitation. If you'd like to contribute:

- **Solana / Anchor devs:** open an issue with `[dev]` prefix — we're hiring
- **Designers:** open an issue with `[design]` prefix and screenshot ideas
- **Bug reports on the prototype:** open an issue with reproduction steps

---

## 📬 Contact

- **Website:** [ball-arena.xyz](https://ball-arena.xyz) *(soon)*
- **Twitter / X:** [@ballarena](https://twitter.com/ballarena) *(soon)*
- **Email:** founders@ball-arena.xyz
- **Telegram:** *coming soon*

---

## ⚖️ Legal notice

$BALL Arena is a pre-launch software project. Nothing in this repository constitutes financial advice, an offer to sell securities, or a solicitation to participate in any market. The $BALL token, when launched, will be a utility token for accessing the protocol's prediction markets. Users are responsible for complying with the laws of their own jurisdiction regarding prediction markets and gambling.

This project is not affiliated with FIFA, UEFA, or any national football association.

---

## 📄 License

MIT — see [LICENSE](LICENSE). Use freely, fork freely. Attribution appreciated.

---

<sub>Built with ⚽ on Solana. Hosted on 🚂 Railway.</sub>
