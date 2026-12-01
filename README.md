# Point your camera and learn what you see

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

Live app: https://0xM0hamed.github.io/camera-lens-app/

A single-file web app for quest #20023. Point your phone at something, capture it, and a Pollinations vision model describes it. Users connect their own Pollinations account, so requests are paid from their balance.

- Model: `openai/gpt-5-nano` (cheapest official model that accepts image input, $0.0375/M input tokens, $0.30/M output tokens)
- Sign-in: Pollinations Connect (PKCE), same flow as the Pollinations apps directory
- Files: `index.html` only, no build step

## Publish it (about 10 minutes)

1. Create a public GitHub repo, for example `camera-lens-app`.
2. Upload `index.html` to the repo root.
3. In the repo, go to Settings > Pages, set Source to "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
4. Wait about a minute. The live URL will be `https://<YOUR_USERNAME>.github.io/camera-lens-app/`.
5. Open the live URL on your phone and check that Connect and Capture work.
6. Submit it at https://github.com/pollinations/pollinations/issues/new?template=app-submission.yml
   - Quest field: `#20023`
   - App URL: your GitHub Pages URL
   - Repo URL: your public repo URL
   - Connect your GitHub account on https://enter.pollinations.ai/quests first (the form needs it).
7. Wait for a maintainer to approve. The quest reward ($2 per the quest card) can be claimed on the Quests page after approval.

## Things to check before you submit

- The Connect step was written from Pollinations' public connect flow and I could not run a full sign-in end to end from here. Test it once on the live URL.
- The app asks for a $1 budget and 7 days expiry. Change `budget` and `expiry` in `connect()` if you want different limits.
- Access is kept in `sessionStorage`, so users reconnect when they open a new session.
