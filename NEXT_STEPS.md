# WAIL Laptop Portfolio — status

## How to add a project (same workflow as the old portfolio)
1. Upload the video to YouTube.
2. Add a row to the Google Sheet (same sheet as before). Columns (header names, any order):
   id, title, category, orientation (vertical/horizontal or v/h), youtubeUrl, description, client, role, software
   - Only `title` and a valid `youtubeUrl` are required; the rest is optional.
   - The ticket shows: client (or role) / category / first software. The blurb shows the description.
3. Reload the site. The new row is a new case (sheet order = case order).

The laptop screen plays a muted looping YouTube preview; "watch full video" opens the player with sound.

## Files
assets/plate.webp, cut.webp, casePlate.webp, trans.mp4 = Wail's own hero + dive. Lanyard PNG = blank template badge.

## Run locally
Use a static server (python -m http.server), NOT a double-click: YouTube embeds and the transition clip need http(s).
