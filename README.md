# Ripple Compliance Dashboard (GitHub Pages)

Standalone version of the dashboard built into the *Ripple Dashboard* userscript (v1.9.1).
The page holds **no data**. Data reaches it only in your own browser, through the userscript.

## Deploy
1. Create a GitHub repo named **ripple-dashboard** (the name must contain `ripple` so the userscript's
   `@match https://*.github.io/*ripple*` rule fires).
2. Upload `index.html` and `.nojekyll` to the repo root.
3. Settings > Pages > Source: Deploy from a branch > `main` / `(root)` > Save.
4. Open `https://<your-username>.github.io/ripple-dashboard/`.

## Use
- Tampermonkey with the Ripple Dashboard userscript must be enabled in the same browser.
- The header pill shows "Collector: connected" once the script is detected.
- "Ripple se Refresh" opens Ripple in a background tab, pulls CPT > Fluid > DEA and sends them here.
  The script also auto-refreshes every 30 min while this page is open.
- FCLM inbound volume (for DPMO) is fetched when you pick a CPT node.
- DEA RCA: run it on Ripple, then load the RCA file with Upload (RCA data is stored on the Ripple site and cannot be sent here).
- Midway login for Ripple / FCLM is needed in the same browser.

Do not commit raw Ripple / FCLM files to this repo.
