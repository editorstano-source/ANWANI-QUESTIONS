# 📍 Anwani Yangu — Content Strategy Questionnaire

A full-stack web app that captures a campaign's core message, target audience, video psychology, and content goals — then generates **platform-specific social media strategies** for TikTok, Instagram, and Facebook.

Built for the **Anwani Yangu** campaign by Biashara Nation, KNCCI, and Mombasa County Government.

---

## 🚀 Deploy Publicly (Free)

**👉 Read [DEPLOY.md](./DEPLOY.md) for step-by-step deployment instructions.**

Quick summary:
1. Create a free Postgres DB on [Neon](https://neon.tech)
2. Push this repo to GitHub
3. Deploy to [Vercel](https://vercel.com) with one click
4. Add `DATABASE_URL` env var
5. Run the SQL in `DEPLOY.md` step 4 to create the table

You'll get a public URL like `https://your-project.vercel.app` that anyone can access.

---

## 🎯 Features

- **5-section questionnaire** — core message, audience, content goals, video psychology, platform strategy
- **Auto-generated strategies** for TikTok, Instagram, Facebook
- **Video psychology guide** — emotional arcs, color psychology, sound strategy, pacing
- **7-day content calendar** with platform-specific recommendations
- **Admin dashboard** — view all responses, search, export CSV, print
- **Fully responsive** — works on phone, tablet, desktop

---

## 🗺️ App Routes

| Route | Purpose |
|-------|---------|
| `/` | Landing page |
| `/questionnaire` | Public questionnaire (share this link!) |
| `/strategy/[id]` | Auto-generated strategy for a submission |
| `/admin` | Admin dashboard — view all responses |
| `/admin/[id]` | Detailed view of a single response |

---

## 🛠️ Tech Stack

- **Next.js 16** (App Router)
- **React 19**
- **Tailwind CSS 4**
- **PostgreSQL** via **Drizzle ORM**
- **Framer Motion** for animations
- **Lucide React** for icons

---

## 🧪 Local Development

```bash
npm install
# Create .env with: DATABASE_URL=postgresql://...
npx drizzle-kit push  # Create tables
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

---

## 📁 Project Structure

```
src/
├── app/
│   ├── page.tsx                  # Landing page
│   ├── questionnaire/page.tsx    # 5-step questionnaire
│   ├── strategy/[id]/page.tsx    # Generated strategy view
│   ├── admin/
│   │   ├── page.tsx              # Admin dashboard
│   │   └── [id]/page.tsx         # Response detail view
│   └── api/
│       ├── health/               # Healthcheck
│       ├── questionnaire/        # POST + GET /:id
│       └── questionnaires/       # GET all
├── db/
│   ├── index.ts                  # Drizzle client
│   └── schema.ts                 # Table definitions
└── lib/
    ├── strategy-generator.ts     # Strategy engine
    └── utils.ts                  # Utility helpers
```

---

## 🎨 Brand Colors

- **Dark Green** `#1B4D3E` — trust, growth, institutional
- **Orange** `#E85D04` — urgency, action, energy
- **Cream** `#FDF8F3` — warmth, background
- **Charcoal** `#1A1A2E` — text

Aligned with the Anwani Yangu campaign visual identity.

---

## 📜 License

Built for the Anwani Yangu campaign — Biashara Nation · KNCCI · Mombasa County Government · Finsprint.
