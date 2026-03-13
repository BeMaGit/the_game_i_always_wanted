# The Game I Always Wanted

A procedural 2D solar system exploration game built with Three.js and vanilla HTML/CSS/JS. Every session generates a new solar system to explore.

## How to Play

Open `tgiaw_05.html` in a browser. No build step or server required.

## Game Loop

1. **Explore** — fly your spacecraft through the solar system, using gravity assists and thrusters to navigate between planets.
2. **Scan** — enter orbit around a planet to trigger the radar scanner mini-game. Lock on to anomalies to reveal its resources.
3. **Land** — after scanning, launch a landing shuttle and touch down on the pad to collect fuel and warp crystals.
4. **Escape** — collect 5 warp crystals, then fly to the wormhole and survive the transit tunnel to jump to a new system.

## Controls

| Key | Action |
|-----|--------|
| `↑` | Thrust forward |
| `↓` | (free flight) |
| `←` / `→` | Rotate ship / aim scanner beam |
| `Enter` | Enter orbit · Launch shuttle · Lock anomaly · Enter wormhole |
| Scroll wheel | Zoom |

## Mini-Games

### Radar Scanner
Triggered when entering orbit around an unscanned planet. A sweep line rotates around the radar circle, revealing anomaly blips one by one. Rotate your cyan lock beam (`←`/`→`) to align with a blip, then hold `Enter` to lock it. Lock 4 of 5 anomalies within 20 seconds for a full scan — partial scans reduce resource yield.

### Lander
A top-down descent mini-game. Use `↑` to thrust, `←`/`→` to drift horizontally, and land on the green pad at low speed. Crashing forfeits the resources.

### Wormhole Transit
A tunnel-dodging game. Steer left/right to stay inside the shifting corridor for 12 seconds. The tunnel narrows and speeds up over time.

## Files

| File | Description |
|------|-------------|
| `tgiaw_05.html` | All game logic (Three.js scene, physics, mini-games) |
| `tgiaw_05.css` | Styles for HUD, overlays, and lander UI |
| `tgiaw_05.importmap.json` | Import map for Three.js (used by some local servers) |
