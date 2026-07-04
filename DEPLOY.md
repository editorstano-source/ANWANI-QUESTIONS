# 🚀 Deploy Anwani Yangu Publicly (5 minutes, 100% Free)

This guide will get your questionnaire live on a **public URL** that anyone can access — no login required. You'll also be able to see all responses.

We'll use **Vercel** (free hosting) + **Neon** (free PostgreSQL). Both are free forever for this level of usage. No credit card required.

---

## ✅ Step 1: Create a Free Database (Neon) — 2 minutes

1. Go to **https://neon.tech** and click **"Sign Up"** (use GitHub or Google — fastest)
2. Once logged in, click **"Create Project"**
   - Project name: `anwani-yangu`
   - Region: pick **Europe (Frankfurt)** or **US East** (closest to Kenya)
3. After creation, you'll see a **connection string** that looks like:
   ```
   postgresql://user:password@ep-xxx.neon.tech/neondb?sslmode=require
   ```
4. **COPY this string** — you'll paste it into Vercel in Step 3.

---

## ✅ Step 2: Push This Code to GitHub — 2 minutes

1. Go to **https://github.com/new**
2. Create a new repository called `anwani-yangu-questionnaire`
3. Make it **Public** (or Private — both work)
4. Click **Create repository**
5. In this Arena project, click the **"Export to GitHub"** button (top-right of the Arena UI) OR download the code as a ZIP and upload it.

> **Alternative if the Arena export doesn't work:** Download all files, then use GitHub's web uploader at the new repo page → "uploading an existing file".

---

## ✅ Step 3: Deploy to Vercel — 1 minute

1. Go to **https://vercel.com/signup** and sign in with the **same GitHub account** from Step 2
2. Click **"Add New… → Project"**
3. Find your `anwani-yangu-questionnaire` repo and click **"Import"**
4. In the setup screen, expand **"Environment Variables"** and add:
   - **Name:** `DATABASE_URL`
   - **Value:** paste the Neon connection string from Step 1
5. Click **"Deploy"**

Vercel will build the app (takes ~2 min). When done, you'll get a public URL like:
```
https://anwani-yangu-questionnaire.vercel.app
```

---

## ✅ Step 4: Set Up the Database Tables — 30 seconds

The database is empty. You need to create the `questionnaires` table.

**Easiest way** — using Neon's built-in SQL editor:

1. Go back to your Neon dashboard → your project → **"SQL Editor"**
2. Paste this SQL and click **Run**:

```sql
CREATE TABLE IF NOT EXISTS questionnaires (
  id SERIAL PRIMARY KEY,
  business_name TEXT NOT NULL,
  contact_name TEXT NOT NULL,
  email TEXT NOT NULL,
  phone TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW() NOT NULL,
  core_message TEXT NOT NULL,
  brand_tone TEXT NOT NULL,
  key_differentiator TEXT NOT NULL,
  campaign_goal TEXT NOT NULL,
  success_metric TEXT NOT NULL,
  primary_audience TEXT NOT NULL,
  audience_age TEXT NOT NULL,
  audience_location TEXT NOT NULL,
  audience_pain_points TEXT NOT NULL,
  audience_motivation TEXT NOT NULL,
  audience_language TEXT NOT NULL,
  content_type TEXT NOT NULL,
  video_style TEXT NOT NULL,
  content_frequency TEXT NOT NULL,
  primary_cta TEXT NOT NULL,
  content_pillars TEXT NOT NULL,
  storytelling_approach TEXT NOT NULL,
  emotional_trigger TEXT NOT NULL,
  attention_hook TEXT NOT NULL,
  trust_builder TEXT NOT NULL,
  urgency_factor TEXT NOT NULL,
  visual_psychology TEXT NOT NULL,
  sound_strategy TEXT NOT NULL,
  tiktok_priority INTEGER NOT NULL,
  instagram_priority INTEGER NOT NULL,
  facebook_priority INTEGER NOT NULL,
  platform_challenges TEXT NOT NULL,
  competitor_content TEXT NOT NULL,
  budget_range TEXT NOT NULL,
  timeline TEXT NOT NULL,
  generated_strategy JSONB
);
```

3. Refresh your Vercel URL — the app is now fully live! 🎉

---

## 🎯 What You Get

- **Public link to share:** `https://YOUR-URL.vercel.app/questionnaire`
- **Your admin dashboard:** `https://YOUR-URL.vercel.app/admin`
- Anyone in the world can fill out the questionnaire
- You can view all responses from your admin page
- Free forever (Vercel: 100 GB bandwidth/mo, Neon: 0.5 GB storage — plenty)

---

## 🔒 Protect Your Admin Page (Optional)

Right now `/admin` is publicly accessible. If you want to protect it, add a simple password:

1. In Vercel → Project → Settings → Environment Variables, add:
   - **Name:** `ADMIN_PASSWORD`
   - **Value:** any password you choose (e.g. `mombasa2026`)
2. Redeploy.

Then ask me to add password protection to `/admin` and I'll wire it up.

---

## 🆘 Troubleshooting

- **"Database error" on Vercel:** Double-check `DATABASE_URL` was pasted correctly and includes `?sslmode=require` at the end.
- **Build fails:** Check that all files were uploaded to GitHub. Make sure `package.json` is in the root.
- **Table doesn't exist:** You skipped Step 4. Run the SQL in Neon's editor.

---

## 📞 Need Help?

If you get stuck on any step, tell me exactly which step and what error you see. I'll walk you through it.
