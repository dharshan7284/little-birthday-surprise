# A Little Birthday Surprise

An interactive, mobile-friendly birthday website with an envelope, a four-balloon game, a birthday cake, a rose bouquet, a photo carousel and a personalized letter.

## Run locally
Serve the existing static files: `python -m http.server 8000 --directory dist`.

## Deploy on Render
Connect this repository to Render as a **Static Site**. Set Build Command to `test -f dist/index.html` and Publish Directory to `dist`. Alternatively create a Blueprint using the included `render.yaml`. There are no dependencies, secrets, databases, or server processes.

The editor stores names, messages and photos in browser-local storage; the card link includes only the selected name, sender and letter in its URL fragment, not photos. The optional microphone analyzes loudness on the device and stops automatically; tap-to-blow works without microphone permission. A Render static site is publicly accessible to anyone with the site URL; do not embed private photos or confidential messages in the deployed source.
