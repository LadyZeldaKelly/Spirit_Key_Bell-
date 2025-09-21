# Spirit Bell • EVP Starter (Netlify-ready)

This is a tiny React + TypeScript + Vite app that rings a bell randomly when a "session" is active.
Use this as a clean base to deploy on Netlify without build errors.

## Files that matter
- `index.html` → Includes `<script type="module" src="/src/main.tsx"></script>`
- `src/main.tsx` → React entry
- `src/App.tsx` → Session controls + SpiritBell
- `src/components/SpiritBell.tsx` → Random auto-ring logic
- `src/hooks/useAudioEngine.ts` → Audio playback + fallback beep
- `public/audio/bell.wav` → Default bell sample
- `netlify.toml` → Node 20, build command, publish directory, SPA redirect

## Deploy to Netlify (GitHub route)
1. Create a GitHub repo (public) called `spirit-bell-starter` (or any name).
2. Upload the **contents** of this folder to the **root** of the repo (do not nest a folder inside a folder).
3. On Netlify: Add new site → Import from Git → choose your repo.
   - Build command: `npm run build`
   - Publish directory: `dist`
   - Base directory: *(leave blank)*
   - Environment: add `NODE_VERSION = 20`
4. Deploy. Open your site URL.

## Use
- Open your site → click **Start Session** → bell rings randomly every so often.
- Click **Trigger Bell Now** to play immediately.
- Adjust randomness by editing probabilities in `SpiritBell.tsx` if desired.
