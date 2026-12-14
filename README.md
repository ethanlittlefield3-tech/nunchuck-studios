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
  "mode": "party",
  "devices": { "pc": "yes", "controller": "yes", "phone": "soon" }
}
```

- `status` is `live`, `beta` or `dev` (shows as In development).
- `mode` is `online` (everyone on their own screen, from anywhere), `party` (same room, game on the TV, phones or laptops as controllers) or `mixed` (both).
- `devices` lists `pc`, `controller` and `phone`, each `yes` or `soon`. Leave one out to hide it.
- Add `"hidden": true` to take a game off the page without deleting it.

Each game has its own share link: the page address plus `#id`, for example `#scrapwar`.

The page is plain HTML with no build step. Open it through any local web server (`python3 -m http.server`) to try it.

## The Lab (games in development)

The **Lab** switch in the header opens Mission Control: a radar of every project, one panel per game in development, and a signal feed of recent changes. Share it with the page address plus `#lab`.

Add a project to `lab.json`:

```json
{
  "id": "mygame",
  "title": "MY GAME",
  "repo": "ethanlittlefield3-tech/mygame",
  "url": "https://ethanlittlefield3-tech.github.io/mygame/",
  "color": "#9BFF5A",
  "stage": "prototype",
  "status": "building",
  "next": ["What's coming next", "One line each"],
  "updates": []
}
```

- `stage` is `concept`, `prototype`, `beta` or `live`. The closer to launch, the closer to the radar's middle.
- `status` is `building`, `testing`, `almost` or `paused`.
- With a public `repo`, the feed reads its newest commits from GitHub on its own (kept for 5 minutes per visitor). `updates` is the fallback when GitHub can't be reached: `{ "t": "2026-12-14T01:00:00Z", "m": "What changed" }`.
- `url` adds a "Try the build" button. Leave it out for games nobody can play yet.
