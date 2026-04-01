# Deploying to Vercel

This is a static site — no build step needed. Vercel will serve `index.html` directly.

---

## First deploy

### 1. Push to GitHub

```bash
cd vergence-events
git init
git add .
git commit -m "Initial commit — Vergence Events 2026"
git branch -M main
git remote add origin https://github.com/YOUR_ORG/vergence-events.git
git push -u origin main
```

### 2. Connect to Vercel

1. Go to [vercel.com](https://vercel.com) and log in
2. Click **Add New → Project**
3. Import your GitHub repository
4. Leave all settings as default — Vercel detects it as a static site automatically
5. Click **Deploy**

Your dashboard will be live at `https://vergence-events.vercel.app` (or a custom domain).

---

## Subsequent deploys

Every push to `main` automatically triggers a new deploy on Vercel.

```bash
git add .
git commit -m "Add new events for Q3"
git push
```

---

## Custom domain (optional)

1. In Vercel, go to your project → **Settings → Domains**
2. Add your domain (e.g. `events.vergence.com`)
3. Add the DNS records Vercel gives you to your domain provider

---

## Password protection (optional)

If you want to restrict access:

1. In Vercel → **Settings → Deployment Protection**
2. Enable **Password Protection**
3. Set a password — anyone visiting the URL will need to enter it

This is the simplest way to keep the dashboard internal without building auth.

---

## Environment

No environment variables needed — everything is self-contained in `index.html`.
