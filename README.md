# Numerifi

A static, no-build website for Numerifi — AI-Powered Investing for Students.

## Files

- `index.html` — Home
- `courses.html` — Courses (course + assessment cards)
- `course-module-1.html` to `course-module-6.html` — the six course modules
- `workshops.html` — Workshops (flagship section, booking link)
- `forum.html` — Discussion Forum (announcements + FAQ)
- `careers.html` — Career Paths
- `support.html` — Support Numerifi
- `about.html` — About
- `styles.css` — shared stylesheet
- `script.js` — shared nav/dropdown/FAQ/course behavior

No build tools, no dependencies — just plain HTML/CSS/JS. You can open `index.html` directly in a browser to preview it locally.

## Push to GitHub

```bash
cd numerifi-site
git init
git add .
git commit -m "Initial Numerifi site"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

## Deploy — pick one

**Vercel**
1. Go to vercel.com → New Project → import your GitHub repo.
2. Framework preset: "Other" (no build command needed).
3. Deploy. Done — you'll get a `*.vercel.app` URL, with a custom domain option later.

**Netlify**
1. Go to app.netlify.com → Add new site → Import an existing project → connect GitHub repo.
2. Leave the build command blank, set publish directory to `/` (repo root).
3. Deploy. You'll get a `*.netlify.app` URL.

**Cloudflare Pages**
1. Go to the Cloudflare dashboard → Workers & Pages → Create → Pages → Connect to Git.
2. Select the repo. Build command: none. Build output directory: `/`.
3. Deploy. You'll get a `*.pages.dev` URL.

All three are free for a static site like this, and all three support connecting a custom domain later (e.g. numerifi.com) under their project settings.

## Where student data goes

The site has no backend. Three Google Forms collect everything:

- **Workshop bookings**: linked from `workshops.html`
- **Forum questions**: linked from `forum.html`
- **Course assessment** (25 questions, counts as course completion): linked from `courses.html` and the end of `course-module-6.html`

Course progress (which modules are done, quiz scores) is saved only in the student's own browser.
