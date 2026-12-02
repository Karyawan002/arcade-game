# Screenshots — Karyawan Star Catcher

Status: 0 / 4 taken. No fake screenshots were made.

Headless Chrome in this VM fails to start (same blocker as the racing game:
"Hatch WebGL domain policy is required for browser startup"), and Playwright
is not installed. Take the screenshots in a real desktop Chrome by opening
`game/index.html`, playing, and screenshotting the canvas.

Required — 3 or 4 real renders of the game's own code, under `screenshots/`
in the submitted commit. Every shot must show the in-canvas HUD: WAVE
top-left, SCORE top-centre, LIVES top-right.

1. `01-start.png` — start screen: title KARYAWAN STAR CATCHER, instructions, HUD (WAVE 1, SCORE 0, LIVES ♥♥♥)
2. `02-mid-game.png` — mid-game, Wave 1–2: ship catching a gold star, at least one meteor visible, score > 0
3. `03-late-wave.png` — later wave (Wave 2+): faster fall, higher score, lives still visible
4. `04-game-over.png` — Game Over overlay: GAME OVER, FINAL SCORE, wave reached, stars caught, best score

Naming: use exactly these filenames. Do not stage screenshots of any other
game, mockup, or edited image.
