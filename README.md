# Laxmi Apartment Ledger

Society maintenance and expense tracker for Laxmi Apartment (8 flats).
Single-page web app: plain HTML, CSS and JavaScript, with Supabase for login, database and bill storage.

## Files
- `index.html`: the app (served by GitHub Pages)
- `manifest.json`: home screen install settings
- `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`, `apple-touch-icon.png`: app icons
- `building.jpg`: building photo shown at the top

## Setup
1. Create a Supabase project and run `supabase_setup.sql` in the SQL Editor (not included in this repo; keep it private).
2. Put the Project URL and anon key at the top of `index.html` (`SUPABASE_URL`, `SUPABASE_KEY`).
3. Never put the service_role key in this repository.

## Deploy
GitHub Pages: Settings → Pages → Deploy from a branch → `main` / root.
