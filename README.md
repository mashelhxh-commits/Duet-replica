# Duet Pages: steps 1 and 2
1. Create a new Supabase project. In SQL Editor, run `supabase/schema.sql`, then `supabase/step2.sql`.
2. Authentication > URL Configuration: set Site URL to `http://localhost:5173` (later, your live address). For Google, enable the Google provider with your OAuth client ID and secret.
3. Copy `.env.example` to `.env` and add the project URL and anon key.
4. `npm install`, then `npm run dev`.

On Android, use Termux: `pkg install nodejs-lts unzip`, unzip into your Termux home folder, then run step 4.
Installing as an app and offline loading need `npm run build` and HTTPS hosting.
