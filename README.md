# CvSU Folio

A student portfolio maker for OJT and internship applications. Built with plain HTML, CSS and JavaScript (no frameworks, no build step).

## Files
- `index.html` – structure (Home, Build, Portfolio tabs + login/register dialog)
- `styles.css` – responsive styles, 4 portfolio themes, print styles
- `app.js` – tabs, accounts, guest mode, form validation, autosave, portfolio rendering

## Run on localhost
Keep all files in one folder, open a terminal there, and run ONE of:

    python -m http.server 8000      # then open http://localhost:8000
    npx serve .                     # alternative if you have Node

(You can also double-click `index.html`, but password hashing works best on `localhost` or `https`.)

## Put it online for everyone (free, static hosting)
- **GitHub Pages:** push the folder to a repo, then Settings > Pages > deploy from `main` branch.
- **Netlify Drop:** drag the folder onto https://app.netlify.com/drop.
- **Cloudflare Pages / Vercel:** connect the repo, no build command, output directory `/`.

## How it works
- **Guest mode (default):** no account needed; data is saved in this browser.
- **Register / Login:** accounts and portfolios are stored in the browser's `localStorage`. Registering keeps any guest work.
- **Backup:** "Download backup" / "Load backup" moves a portfolio to another device.
- **PDF:** Portfolio tab > Print / Save as PDF.

## Important limitation
There is no server. Accounts live only in the browser they were created in, so an account made on one device will not exist on another, and this is not real security (anyone with access to the browser can read its storage). Passwords are salted and hashed, but a real shared login system needs a backend (for example Firebase, Supabase, or Node + a database). That is the natural next step, along with moving to React.

## Later: React
`app.js` is organized into data model, auth, form, and render sections, so each can become a React component (`AuthDialog`, `BuildForm`, `PortfolioView`) when you're ready.
