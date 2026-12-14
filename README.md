# AgentPro — Agent Management System

A responsive, frontend-only insurance agent management dashboard built with HTML5, CSS3 and vanilla JavaScript.

## Features
- Simulated administrator login
- Dashboard statistics and revenue chart
- Agent registration, listing, search, filters, profile view, edit and delete
- Commission calculation using premium × rate ÷ 100
- Commission payment tracking
- Performance tracking and leaderboard
- Training records
- Incentives and rewards
- CSV exports for agents, commissions and performance
- Print-friendly agency summary (choose Save as PDF in the browser print dialog)
- Responsive desktop, tablet and mobile layouts
- LocalStorage persistence; no backend or database required

## Run locally
1. Download and extract the ZIP.
2. Open the `agentpro-system` folder.
3. Double-click `index.html`, or use VS Code Live Server for a local development server.

## Demo login
- Email: `admin@agentpro.com`
- Password: `agentpro123`

This is a simulated frontend login for demonstration only. It is not secure authentication.

## Data
Sample agents and transactions are loaded on first launch. Changes are saved in the browser's LocalStorage. Use the same browser to retain your demo data.

## Deployment
### GitHub Pages
1. Create a public GitHub repository.
2. Upload `index.html`, `style.css`, `script.js`, and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/ (root)`, then save.

### Netlify / Vercel
Import the repository and deploy the project as a static site. No build command is required; the publish/root directory is the project folder.

## Technologies
- HTML5
- CSS3 (responsive media queries)
- JavaScript (ES6, arrays, objects, LocalStorage)
- Chart.js (dashboard revenue chart, loaded from CDN)

## Notes
- No real customer or insurance data should be entered; the project uses sample/demo data.
- Chart.js and Google Fonts require an internet connection. The rest of the application works locally.
- This project is an educational internship task, not a production insurance platform.
