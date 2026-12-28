# 《不再一样》第1单元 · 个人学习进度表（Teams 跨设备同步版）

Hosted on **GitHub Pages** and synced cross-device with **Supabase Auth + Postgres (RLS)** using each member's Microsoft Teams email.

## What's Inside
- `index.html` — Full study checklist, inline Chinese Union Version (和合本) scripture drawers, devotional notes, interactive grapevine memory diagram, multi-translation verse checker (`约15:5`), `.txt` export + Teams-safe clipboard copy, print/PDF, and cloud sync panel.
- `.github/workflows/pages.yml` — Automatic GitHub Pages deployment on push to `main`.
- `.nojekyll` — Disables Jekyll processing so static assets serve directly.

## 1. Push to GitHub & Enable Pages
1. Create a new GitHub repository (e.g., `experiencing-god-unit1`).
   - Note: Free GitHub Pages requires a **public** repository (or GitHub Pro for private Pages). No private user data is stored in this repo — all study progress lives in Supabase protected by RLS.
2. Push this folder's contents to `main`:
   ```bash
   cd github-pages
   git init -b main
   git add .
   git commit -m "Deploy Experiencing God Unit 1 tracker"
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
3. In GitHub: **Settings → Pages → Build and deployment → Source → GitHub Actions**.
4. Wait ~1 minute for the **Deploy to GitHub Pages** action to finish. Your HTTPS URL will be:
   `https://<your-username>.github.io/<your-repo>/`

## 2. Configure Supabase Auth URLs (One-Time)
Project: `gaokao-2026-english` (`ocuxnmdtrxlrtcmbicpd`), table: `public.experiencing_god_progress`.

1. Go to **Supabase Dashboard → Authentication → URL Configuration → Redirect URLs**.
2. Add your GitHub Pages URL:
   `https://<your-username>.github.io/<your-repo>/`
   *(Keep your existing Site URL untouched so `gaokao-2026-english` keeps working.)*
3. **Important note about Email OTP vs Magic Link:**
   - Because this Supabase project was created after June 3, 2026, on the **Free plan** Supabase's built-in email sender sends a **Magic Link** (`{{ .ConfirmationURL }}`) and locks template edits.
   - To send a **6-digit OTP code** (`{{ .Token }}`) inside email so users never leave the Teams tab: configure **Custom SMTP** in **Authentication → Email** and update both the **Magic link or OTP** and **Confirm sign up** templates to include `{{ .Token }}`.
   - Even **without** Custom SMTP, the page includes an **邮箱密码（Teams 内推荐）** tab so members can register/sign in with their Teams email directly inside the Teams Desktop/Mobile iframe.

## 3. Add to Microsoft Teams
1. Open the target Microsoft Teams channel.
2. Click **`+`** (Add a tab) → **Website**.
3. Name it `不再一样 · 学习进度表`, paste `https://<your-username>.github.io/<your-repo>/`, and click **Save**.

## 4. Security & Privacy Notes
- `public.experiencing_god_progress` has Row-Level Security (RLS) enabled: each authenticated user can only read/write their own row (`auth.uid() = user_id`). `anon` and `PUBLIC` have zero access.
- User-pasted copyrighted Bible versions (CNV / NASB) stay strictly in local browser storage and are never uploaded to Supabase.
- Only the Supabase **publishable key** (`sb_publishable_...`) is included in `index.html`; never put a `service_role` or secret key in frontend code.
