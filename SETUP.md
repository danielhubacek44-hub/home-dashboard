# Home dashboard: getting it live on the iPad

The dashboard is one file, `index.html`. The preview on claude.ai shows the layout with a sample track and sample weather, because claude.ai pages are not allowed to talk to Spotify or a weather service. To get live music and weather, the file needs its own HTTPS address. GitHub Pages is free and takes about five minutes.

## 1. Give the page its own address (GitHub Pages)

1. On github.com, create a new **public** repository called `home-dashboard`.
2. Choose "uploading an existing file" and upload `index.html`. Commit.
3. Open the repository's Settings, then Pages. Under "Build and deployment" pick "Deploy from a branch", branch `main`, folder `/ (root)`, and Save.
4. After a minute your page is at `https://<your-github-username>.github.io/home-dashboard/`.

Weather goes live as soon as the page loads from there (Open-Meteo, no key needed). Tap the gear to search for your city.

## 2. Create the Spotify app

You need Spotify Premium: since February 2026 Spotify requires it for developer apps, and play, pause and skip need it anyway. A personal app works for up to five Spotify accounts.

1. Go to https://developer.spotify.com/dashboard, sign in and choose **Create app**.
2. Name and description: anything, such as "Home dashboard".
3. **Redirect URI**: the exact page address from step 1, with the trailing slash, for example `https://<your-github-username>.github.io/home-dashboard/`. The dashboard's Settings sheet shows the exact value with a Copy button.
4. Under "Which API/SDKs are you planning to use?", tick **Web API**. Agree to the terms and Save.
5. Open the app's Settings and copy the **Client ID**. You don't need the Client Secret.

## 3. Connect

1. Open the GitHub Pages address in Safari on the iPad.
2. Tap the gear, paste the Client ID and tap **Connect Spotify**. Approve on Spotify's page and you'll come back signed in.
3. Start music on any Spotify device (phone, speaker, computer). The dashboard shows it and controls it.

## 4. Make it a wall display

- In Safari, use Share, then **Add to Home Screen** for a full-screen icon. If sign-in doesn't stick when you open it from the icon, connect once from inside the Home Screen app, or just use it in Safari.
- Settings, Display & Brightness, Auto-Lock: **Never** while it's on its stand. The dashboard's "Keep screen on" switch also helps while the page is open.
- Optional: Guided Access (Settings, Accessibility) keeps it locked to the dashboard.

## Good to know

- Your Client ID and sign-in are kept only in that iPad's browser.
- The dashboard checks Spotify every 5 seconds and the weather every 15 minutes.
- If you see "No active device", start playing on any device first. Spotify can only control a device that is already awake.
