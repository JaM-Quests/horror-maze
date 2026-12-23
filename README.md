# Лабиринт: Оно уже рядом

**Source repository:** https://github.com/JaM-Quests/horror-maze

A Russian-language, first-person survival horror maze with an original fictional creature (Object 07). No exit, no combat, no gore. Random maze generation, pursuit AI, sprint stamina, procedural visuals and synthesized sound. No external dependencies or network calls.

## Run
Open `dist/index.html` in a browser or run `python3 -m http.server 8000 --directory dist` and visit `http://localhost:8000`.

- Mobile: left joystick, swipe the view to turn, hold БЕЖАТЬ to sprint.
- Desktop: WASD, left/right arrows or mouse drag, Shift to sprint, Escape to pause.
- Version 1.1: one wooden shelter in every walkable cell. Walk into a shelter or tap near it to hide instantly; use the shelter button or E to exit. The monster cannot catch you inside and the survival timer pauses until you leave.
- Sound can be disabled. The game pauses when the page is hidden.
- The local survival record is stored in browser localStorage when available.

## Deploy
Connect the GitHub repository to Netlify, production branch `main`. No build command; publish directory `dist` (configured in `netlify.toml`).
