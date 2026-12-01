# QuoteMap

Construction materials and equipment marketplace concept: pin a site on a map of the Philippines, see nearby suppliers, and run a Premium auto-canvass for price quotes. Liquid glass UI.

All suppliers, prices and distances are generated placeholders. Static site (`index.html`), no build step, no API key.

Map: OpenStreetMap tiles via Leaflet (loaded from cdnjs). If Leaflet or the tiles can't load, the page falls back to a built-in simplified map. The OSM public tile server is for light use; for real traffic switch the tile URL in `index.html` to a provider you have an account with. Attribution to OpenStreetMap contributors must stay visible.

## Push to GitHub
```bash
git init -b main
git add .
git commit -m "QuoteMap: liquid glass + OpenStreetMap"
git remote add origin https://github.com/<your-username>/quotemap.git
git push -u origin main
```

## Deploy
**Netlify:** Add new site, Import an existing project, pick the repo. Build command empty, publish directory `.` (set in `netlify.toml`). Or `npx netlify-cli deploy --prod --dir=. --site 1b011aa4-624f-408e-95ca-0575f06d0cb1`.

**Vercel:** Add New, Project, import the repo. Framework preset Other, no build command, output directory `.`. Or `npx vercel --prod` from this folder.
