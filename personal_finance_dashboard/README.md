# Personal Finance Dashboard

A beginner-friendly personal finance tracker built with HTML, CSS and JavaScript.

## Features
- Add income and expense transactions
- View balance, total income and total expenses
- Filter transactions by month
- Visualize income vs expenses and expense categories
- Delete transactions
- Export transactions to CSV
- Save data in browser localStorage

## Run locally
1. Extract the ZIP file.
2. Open `index.html` in Chrome, Edge or Firefox.
3. Add a few transactions to test the dashboard.

An internet connection is needed to load Chart.js from its CDN for the charts. The rest of the app runs in the browser.

## Deploy free with Netlify Drop
1. Open https://app.netlify.com/drop
2. Sign in or create a free Netlify account if prompted.
3. Extract this ZIP file on your computer.
4. Drag the extracted project folder (the folder containing `index.html`) onto the Netlify Drop page.
5. Wait for deployment. Netlify will provide a public website URL.

## Deploy free with GitHub Pages
1. Create a new public GitHub repository, for example `personal-finance-dashboard`.
2. Upload `index.html` to the repository's root folder.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site. The URL will appear in the Pages section.

## Important data note
This is a front-end learning project. Transactions are stored only in the browser's localStorage on the device/browser where they were entered. They are not synced between devices and are not protected by a login or cloud database. Do not enter sensitive banking credentials or confidential financial information.

## Troubleshooting: Add button
If Chart.js cannot load (for example, with no internet or a blocked CDN), transactions can still be added and saved; the charts will simply be hidden. Reload the page after restoring internet to see the charts.
