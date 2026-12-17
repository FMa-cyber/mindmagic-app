# MindMagic starter app

A responsive, installable-web-app starter for a magical self-improvement companion.

## Included in this first version
- Daily affirmations
- Daily quests and XP / level progression
- One-minute guided breathing exercise
- Creativity prompts and a local idea journal
- Spellbook achievements and reflection
- Profile personalization
- A local-only Wizard Council demo feed
- Browser-local progress saving, JSON export, and reset
- Basic offline caching through a service worker

## Run locally
Open `index.html` in a modern browser. For service-worker/PWA testing, serve the folder over localhost (for example, `python -m http.server 8000`) and open `http://localhost:8000`.

## Deploy to Cloudflare Pages
1. Create a GitHub repository and upload the contents of this folder.
2. In Cloudflare, open Workers & Pages → Create → Pages → Connect to Git.
3. Select the repository. Framework preset: None. Build command: leave blank. Build output directory: `/`.
4. Deploy. Cloudflare will provide the public URL.

## Important next step
This starter saves data in the current browser only. Supabase authentication and cloud database sync are not connected yet. The Wizard Council is also a local demo, not a shared community. Before public launch, add authentication, database policies, moderation/reporting, privacy terms, accessibility testing, and proper app icons. The sound toggle currently creates a simple soft tone; it does not stream music.
