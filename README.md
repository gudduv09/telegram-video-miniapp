# VideoHub Telegram Mini App

## 1. Test locally
Serve this folder with any static HTTP server.

## 2. Telegram setup
Create a bot with @BotFather, create a Mini App/Web App button, and point it to your HTTPS-hosted `index.html`.

## 3. Add your videos
Edit `VIDEOS` in `app.js`. For each item set:
- title
- category
- description
- thumbnail
- authorized TeraBox URL
- authorized DiskWala URL

## 4. Production
Use HTTPS hosting. For a real admin panel/database, connect Firebase/Supabase or your own backend and replace the demo `VIDEOS` array with an API.

Only publish/link content you are authorized to distribute.
