# ServeEase — Frontend Task Submission

**Project:** ServeEase – Local Service Booking Platform  
**Reference website:** https://serveease.vercel.app/

This is a newly prepared frontend implementation based on the ServeEase project brief. It is not the recovered original source code of the existing Vercel deployment.

## Features
- Responsive landing page and mobile navigation
- Service categories and keyword search
- Service cards with provider names, ratings and prices
- Booking form with date, time, address and notes
- Booking confirmation and dashboard
- Customer, Service Provider and Admin dashboard previews
- Provider accept/reject/complete booking status actions
- Browser localStorage for demo persistence
- No paid services or backend required for the frontend demo

## Technologies
HTML5, CSS3, JavaScript (ES6), browser localStorage.

## Run
Open `index.html` in a browser. For local development, use VS Code Live Server or run a local static server.

## Free hosting — GitHub Pages
1. Create a public repository named `ServeEase` at https://github.com/new.
2. Upload `index.html`, `style.css`, `app.js` and `README.md` to the repository root.
3. Open repository Settings → Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Your site URL will look like `https://YOUR-USERNAME.github.io/ServeEase/`.

## Alternative free hosting — Vercel
1. Push the repository to GitHub.
2. Sign in at https://vercel.com and import the repository.
3. Framework preset: Other. Build command: leave blank. Output directory: `.`.
4. Deploy. Vercel will provide a public URL.

## Demo limitations
This is a frontend-only educational demo. Demo profile and booking data are stored in the current browser using localStorage. It does not provide secure authentication, a shared database, real-time multi-user booking, payment processing or provider verification. Add a backend and database before using it for real customers. Do not enter real personal information.
