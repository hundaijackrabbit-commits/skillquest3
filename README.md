# SkillQuest Modernize - GitHub/Vercel Ready

This package is prepared for deployment on GitHub + Vercel as a frontend-only Vite app.

## What was cleaned up
- Removed Replit-specific and server-only project files
- Added `vercel.json` for SPA routing on Vercel
- Simplified build to a standard Vite frontend build
- Output directory is now `dist`

## GitHub upload
Upload the contents of this folder to a new GitHub repository.

## Vercel settings
If Vercel does not auto-detect the settings, use:
- Framework Preset: Vite
- Root Directory: `./`
- Build Command: `npm run build`
- Output Directory: `dist`

## Notes
- This app currently uses mock/local auth logic from the prototype, not real Supabase auth.
- If you want real authentication, that needs a separate integration pass.


## Vercel note
Use the included `vercel.json`. If Vercel asks for settings manually, use:
- Framework Preset: Vite
- Root Directory: `./`
- Build Command: `npm run build`
- Output Directory: `dist`
