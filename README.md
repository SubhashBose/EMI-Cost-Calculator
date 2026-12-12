# EMI & True Cost Calculator

A single-page loan calculator. Enter the loan amount (or the total amount), tenure in months and annual interest rate to see:

- Monthly EMI, total interest and total amount
- Net payment including the processing fee with GST, and GST on interest (can be switched off)
- Real monthly outgo, effective annual rate and a month-by-month schedule

Everything runs in the browser from `index.html`. There is no build step and no data leaves the page. Open the file directly to use it offline.

## Publish on GitHub Pages

1. Create a new repository on GitHub and push these files to the `main` branch:

   ```bash
   git init
   git add .
   git commit -m "EMI calculator"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```

2. In the repository, open **Settings → Pages** and set **Source** to **GitHub Actions**.

3. The workflow in `.github/workflows/deploy-pages.yml` runs on every push to `main` (or manually from the **Actions** tab). When it finishes, the site is live at:

   `https://<your-username>.github.io/<repo-name>/`

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The calculator (HTML, CSS and JavaScript in one file) |
| `.nojekyll` | Tells GitHub Pages to serve files as-is |
| `.github/workflows/deploy-pages.yml` | Builds and deploys the site to GitHub Pages |
