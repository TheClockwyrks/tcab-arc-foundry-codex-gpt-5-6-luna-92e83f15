# Arc Foundry

Arc Foundry is a self-contained electro-industrial tower-defense game. Place free scrap rocks, keep one rolled component per build phase, and turn the yard into a maze while the Load crawls toward the collector.

## Run

```sh
npm ci
npm run dev       # development server
npm run build     # static output in dist/
```

Open the served page in a browser. Choose SALVAGE, a yard, and a difficulty. In a run, click STAMP or press **B**, place the ghost on the yard, and KEEP a candidate to launch a wave. **K** keeps, **F** refines the press, **Space** changes speed, **P** pauses, **M** mutes, and **Esc** opens the pause menu. Backtick toggles the read-only debug overlay.

The deterministic automation surface is available as `window.__foundry`; see `specs/instrumentation.md` for its snapshot, stepping, setup, and input operations.
