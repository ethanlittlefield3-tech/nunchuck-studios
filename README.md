# Nunchuck Studios · Games

Every playable Nunchuck Studios game on one page: a spinning globe of game cards you can drag, swipe, scroll or steer with a controller.

Live at https://ethanlittlefield3-tech.github.io/nunchuck-studios/

## Add a game

1. Put a cover picture in `assets/` (16:10, about 960 × 600, JPG).
2. Add an entry to `games.json`, newest first:

```json
{
  "id": "mygame",
  "title": "MY GAME",
  "tagline": "One short line that sells it.",
  "about": "Two or three sentences for the game's own page.",
  "url": "https://ethanlittlefield3-tech.github.io/mygame/",
  "cover": "assets/mygame.jpg",
  "status": "live",
  "players": "1-4",
  "devices": { "pc": "yes", "controller": "yes", "phone": "soon" }
}
```

- `status` is `live`, `beta` or `dev` (shows as In development).
- `devices` lists `pc`, `controller` and `phone`, each `yes` or `soon`. Leave one out to hide it.
- Add `"hidden": true` to take a game off the page without deleting it.

Each game has its own share link: the page address plus `#id`, for example `#scrapwar`.

The page is plain HTML with no build step. Open it through any local web server (`python3 -m http.server`) to try it.
