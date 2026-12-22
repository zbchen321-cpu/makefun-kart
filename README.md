# Ember Coast GP

![Competition](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)
![Rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/zbchen321-cpu/makefun-kart/rank.svg)
![Reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/zbchen321-cpu/makefun-kart/reward.svg)

A sunset-coast kart racer built for the make.fun
[best kart racer game competition](https://make.fun/bounty/best-kart-racer-game-20261222-1600).

Race 3 laps of the Ember Coast circuit against 5 AI rivals. Drift through
corners to charge a boost, grab item boxes for ember boosts, oil slicks,
shell shields and comet stars, and cross the finish line first.

## How to play

Open `game/index.html` in a desktop browser (or run `node serve.ts` and visit
http://localhost:8080). It plays fully offline — no network requests.

- **WASD / arrow keys** — drive
- **Shift / Space** (while steering) — drift; release to fire the drift boost
- **E / mouse click** — use item
- **P** — pause · **R** — restart · **M** — mute · **Enter** — start

## Features

- 6 racers on track at once, live standings, minimap, lap/best-lap timing
- Drift boost with smoke, sparks, skid marks and speed lines
- Item boxes, oil slicks that spin rivals out, shields and comet stars
- AI rivals with racing lines, cornering, item use and mild rubber-banding
- Synthesized WebAudio engine, drift, boost and jingle sounds (mutable)
- Single self-contained HTML file, canvas rendering, no assets, no network

## License

MIT — see [LICENSE](LICENSE).
