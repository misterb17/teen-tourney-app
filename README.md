# VolleyFund — Fundraiser Volleyball Tournament Manager

A zero-build, single-page web application for managing an annual fundraiser volleyball tournament, collecting online team registrations and recurring subscription donations, recording live court scores from mobile devices, calculating point-differential standings, and generating elimination brackets.

## Included Files
- `index.html` — Complete self-contained application (HTML, Tailwind CSS, JavaScript, and Firebase Compat SDK integration).
- `README.md` — GitHub Pages and custom domain deployment guide.
- `.nojekyll` — Prevents GitHub Pages from ignoring files or applying Jekyll processing.

## Deploying to GitHub Pages
1. Create a new public repository on [GitHub](https://github.com) (e.g., `volleyball-tournament`).
2. Upload all files from this package (`index.html`, `README.md`, `.nojekyll`) to the root of the repository.
3. Open **Settings → Pages** in your repository.
4. Under **Build and deployment → Branch**, choose `main` and `/ (root)`, then click **Save**.
5. Your live website will be published at `https://<your-username>.github.io/<repository-name>/`.

## Connecting a Custom Domain
1. In your repository's **Settings → Pages → Custom domain**, enter your domain or subdomain (e.g., `tournament.yourdomain.com`).
2. Add a `CNAME` record in your domain registrar pointing `tournament` to `<your-username>.github.io` (or `A` records for an apex domain).
3. Enable **Enforce HTTPS** once DNS propagation completes.

## Enabling Multi-Phone Real-Time Sync (Firebase)
1. Create a free project at [Firebase Console](https://console.firebase.google.com).
2. Enable **Authentication → Email/Password** and **Firestore Database**.
3. Copy your Web App `firebaseConfig` object and either:
   - Paste it into the **Local Mode / Cloud Setup** button inside the running app, or
   - Replace `const DEFAULT_FIREBASE_CONFIG = null;` near the top of the `<script>` tag in `index.html` with your config object before committing to GitHub.

## Default Demo Credentials (Local Mode)
- **Super Admin:** `admin@volleyfund.org` / `admin123`
- **Court Operator:** `court1@volleyfund.org` / `court123`
