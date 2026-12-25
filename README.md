# Yoto family hub

A single-page web app for your Yoto account:

- **Pixel art**: put a 16×16 icon on a whole card, one chapter, or a single track. Make it from your own photo, pick from Yoto's library of pixel icons, or search emoji (Twemoji), generate pixel art from a word (Pollinations AI), or search free images (Wikimedia Commons) and pixelate one.
- **Podcast card**: search for a show (or a topic, across all shows), pick about 10 episodes, and make a streaming playlist. Put it on a blank card, or replace a card's contents. Shows you save can be refreshed with their newest episodes in one tap.
- **Lesson builder**: pick a topic and age, get short kids’ episodes, record “listen for” and “let’s talk” prompts around each one, build the card, and print a grayscale companion sheet. Lessons can be saved and reopened.
- **Story drop**: add voice memos or audio files to the end of a card as new chapters.
- **Remote**: play/pause, chapter skip, stop, volume, sleep timer, night light color, and start any card on each player. Includes a full-screen “Now playing” view for a spare tablet.
- **Labels**: print grayscale stickers for your cards (card-size, half-size or round), with optional track-list back labels. Print or save as PDF.
- **Listening log**: live view of each player, plus a dashboard of what gets played and when. Export to CSV.

## Setup (about 10 minutes)

1. **Create the repo.** On GitHub, make a new repository named `yoto-hub`. It can be public or private, but GitHub Pages on a private repo needs a paid plan.
2. **Upload `index.html`.** Use Add file → Upload files, then commit.
3. **Turn on Pages.** Go to Settings → Pages. Under "Build and deployment", choose **Deploy from a branch**, then branch `main` and folder `/ (root)`, and save. After a minute your site is live at
   `https://<your-github-username>.github.io/yoto-hub/`
4. **Register a Yoto app.** At https://dashboard.yoto.dev/, create an app (a public / single-page app). Add your Pages address as an allowed **callback URL**, exactly as written above, including the trailing `/`. If the dashboard asks for allowed origins or logout URLs, add `https://<your-github-username>.github.io` and the same address.
5. **Sign in.** Open the site, paste the app's **client ID**, and tap **Sign in with Yoto**. You type your password on Yoto's own page, never into this app.

The page also shows the exact callback address on the setup screen, so you can copy it from there.

## Good to know

- Your sign-in is kept in that browser's local storage. Use **Sign out** on shared devices.
- Yoto's API keeps no play history. The listening log records plays only **while the page is open**. Leave it open on a spare tablet or phone that's plugged in, with "Keep screen on" turned on. The log is saved in that browser only, so use **Export CSV** to keep a copy.
- Only one copy of the page should run the listening log at a time. Two open tabs will knock each other off the live connection.
- Story drop *adds* chapters to the end. It never replaces what's already on the card.
- Podcast cards *stream* each episode from the podcast's own server, so the player needs Wi-Fi to play them. Search uses Apple Podcasts' public directory.
- New podcast playlists show up in your Yoto library. Link one to a blank card from the Yoto app. Choosing "Replace everything on…" loads it straight onto an existing card.
- Pixel portraits replace the icon on every chapter of the card you pick.
