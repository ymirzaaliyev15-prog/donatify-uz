# 🎯 Donatify UZ — Donation Platform for Streamers & Bloggers

> A secure, real-time donation platform for content creators in Uzbekistan.  
> Supports Click UZ, Payme, and card payments. Built with Next.js, Supabase, and WebSocket alerts for OBS.

[![Next.js](https://img.shields.io/badge/Next.js-14-black?logo=next.js)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?logo=typescript)](https://typescriptlang.org)
[![Supabase](https://img.shields.io/badge/Supabase-database-green?logo=supabase)](https://supabase.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

---

## ✨ Features

- 💸 **Donation pages** — Every streamer gets a public page at `/donate/username`
- ⚡ **Real-time OBS alerts** — Donation popups appear on stream instantly via WebSocket
- 🏦 **Local payments** — Click UZ, Payme, and Uzum Pay fully integrated
- 🔐 **Secure by default** — Rate limiting, CAPTCHA, HMAC webhook verification, fraud detection
- 📊 **Streamer dashboard** — Earnings stats, donation history, payout requests
- 🎨 **Custom alert widgets** — Streamers personalize their alert sounds and animations
- 🌐 **Uzbek & Russian language** — Full localization for the local market

---

## 🖥️ Screenshots

> *(Add screenshots here after your first build — drag and drop images into this file on GitHub)*

| Donate Page | Streamer Dashboard | OBS Widget |
|---|---|---|
| `screenshot1.png` | `screenshot2.png` | `screenshot3.png` |

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- PostgreSQL (or a free [Supabase](https://supabase.com) project)
- Click UZ merchant account
- Payme merchant account

### 1. Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/donatify-uz.git
cd donatify-uz
```

### 2. Install dependencies

```bash
npm install
```

### 3. Set up environment variables

```bash
cp .env.example .env.local
```

Fill in your `.env.local`:

```env
# Database
DATABASE_URL=postgresql://...

# Supabase (for real-time alerts)
NEXT_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

# Auth
NEXTAUTH_SECRET=your_random_secret_here
NEXTAUTH_URL=http://localhost:3000
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

# Click UZ
CLICK_SERVICE_ID=your_service_id
CLICK_MERCHANT_ID=your_merchant_id
CLICK_SECRET_KEY=your_secret_key

# Payme
PAYME_MERCHANT_ID=your_merchant_id
PAYME_SECRET_KEY=your_secret_key

# Cloudflare Turnstile (CAPTCHA)
NEXT_PUBLIC_TURNSTILE_SITE_KEY=your_site_key
TURNSTILE_SECRET_KEY=your_secret_key

# Upstash Redis (rate limiting)
UPSTASH_REDIS_REST_URL=your_url
UPSTASH_REDIS_REST_TOKEN=your_token

# Platform fee (as decimal, e.g. 0.06 = 6%)
PLATFORM_FEE=0.06
```

### 4. Set up the database

```bash
npx prisma migrate dev --name init
npx prisma generate
```

### 5. Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to see the app.

---

## 🏗️ Project Structure

```
donatify-uz/
├── app/
│   ├── (auth)/
│   │   ├── login/          # Login page
│   │   └── register/       # Register page
│   ├── dashboard/          # Streamer dashboard (protected)
│   │   ├── page.tsx        # Overview & stats
│   │   ├── donations/      # Donation history
│   │   ├── widget/         # OBS widget setup
│   │   ├── payouts/        # Payout requests
│   │   └── settings/       # Profile settings
│   ├── donate/
│   │   └── [username]/     # Public donation page
│   ├── widget/
│   │   └── [token]/        # OBS browser source (transparent)
│   └── api/
│       ├── auth/           # NextAuth routes
│       ├── donations/      # Create donation, get list
│       ├── webhooks/
│       │   ├── click/      # Click UZ webhook handler
│       │   └── payme/      # Payme webhook handler
│       ├── alerts/         # Test alert trigger
│       ├── dashboard/      # Stats & chart data
│       └── payouts/        # Payout request
├── components/
│   ├── ui/                 # shadcn/ui base components
│   ├── donate-form/        # Donation amount selector + form
│   ├── alert-widget/       # OBS popup component
│   └── dashboard/          # Dashboard UI components
├── lib/
│   ├── prisma.ts           # Prisma client singleton
│   ├── supabase.ts         # Supabase client
│   ├── payments/
│   │   ├── click.ts        # Click UZ integration
│   │   └── payme.ts        # Payme integration
│   ├── ratelimit.ts        # Upstash rate limiter
│   └── fraud.ts            # Fraud detection rules
├── prisma/
│   └── schema.prisma       # Database schema
└── middleware.ts            # Auth + security headers
```

---

## 💳 Payment Integrations

### Click UZ
- Merchant registration: [my.click.uz](https://my.click.uz)
- API docs: [docs.click.uz](https://docs.click.uz)
- Webhook: `POST /api/webhooks/click` (HMAC-SHA1 verified)

### Payme
- Merchant registration: [merchant.payme.uz](https://merchant.payme.uz)
- API docs: [developer.help.payme.uz](https://developer.help.payme.uz)
- Webhook: `POST /api/webhooks/payme` (Basic Auth verified)

---

## 🔒 Security Features

| Feature | Implementation |
|---|---|
| Rate limiting | Upstash Redis — 5 donations/min per IP |
| CAPTCHA | Cloudflare Turnstile on donate form |
| Webhook verification | HMAC-SHA1 (Click), Basic Auth (Payme) |
| Fraud detection | IP-based rules, amount thresholds |
| Auth | NextAuth.js with JWT sessions |
| Security headers | CSP, X-Frame-Options, HSTS |
| Input sanitization | Zod validation + DOMPurify |
| SQL injection | Prisma ORM (parameterized queries) |

---

## 📡 OBS Widget Setup

1. Log in to your dashboard → go to **Widget Setup**
2. Copy your unique widget URL
3. In OBS: Add Source → **Browser Source**
4. Paste the URL, set width to `800` and height to `200`
5. Check "Shutdown source when not visible"
6. Click **Test Alert** in your dashboard to verify it works

---

## 🚢 Deployment

### Deploy to Vercel (recommended)

```bash
npm install -g vercel
vercel
```

Set all environment variables in your [Vercel dashboard](https://vercel.com).

### Deploy with Docker

```bash
docker build -t donatify-uz .
docker run -p 3000:3000 --env-file .env.local donatify-uz
```

---

## 📈 Roadmap

- [x] Phase 1 — Auth & streamer profiles
- [x] Phase 2 — Click UZ & Payme payments
- [x] Phase 3 — Real-time OBS alerts
- [x] Phase 4 — Streamer dashboard
- [x] Phase 5 — Security hardening
- [ ] Phase 6 — Goal bars (fundraising progress widget)
- [ ] Phase 7 — Top donors leaderboard widget
- [ ] Phase 8 — Telegram bot notifications
- [ ] Phase 9 — Multi-currency (USD, RUB)
- [ ] Phase 10 — Mobile app (React Native)

---

## 🤝 Contributing

Contributions are welcome! Please open an issue first to discuss what you'd like to change.

1. Fork the repo
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m 'add: your feature'`
4. Push: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 📬 Contact

Built by **[Your Name]** — feel free to reach out on Telegram: [@yourusername](https://t.me/yourusername)

> *If this project helps you, consider giving it a ⭐ on GitHub!*
