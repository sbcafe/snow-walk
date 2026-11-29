# Snow Walk

Pixel-style first-person night walk through snowy streets and alleys (Three.js, single file). The walk is endless: new blocks spawn ahead and old ones are freed. Music on the street rotates through a playlist.

## Run (must work over the LAN)
    python3 -m http.server 5210 --bind 0.0.0.0
Then open http://<this-PC-LAN-IP>:5210/ from a phone. Never bind to localhost only.

On-page controls (top right; tap or click, saved in localStorage):

- `- SPEED 0.9 +` — walk speed, 0.4–1.6 m/s, eases in; random stops and slowdowns stay relative to the chosen speed
- `PIXEL 270` / `MEDIUM 360` / `SHARP 540` — cycles the low-res render height (nearest upscale, no reload)
- `DITHER ON/OFF` — Bayer dither
- `QUIT` — fades sound and the screen out, then returns to the start overlay (Esc on a keyboard)

Tap or click the scene (or Space) to pause and resume. Pause eases to a halt; snow and music keep going. Seeded slowdowns still happen while you walk, but they do not override a user pause.

`?speed=`, `?res=` and `?nodither` still override those prefs on load.

## Flags
- `?res=270` — internal render height (landscape width scales with aspect); overrides the PIXEL/MEDIUM/SHARP preference
- `?nodither` — disable Bayer dither (overrides the DITHER preference)
- `?pal=8` — colour levels per channel
- `?flakes=1500` — snowflake count (default 700 on a phone; `?flakes=0` is a real zero)
- `?t=SECONDS` — start this many seconds into the walk (builds the path up to that point)
- `?speed=0.9` — walk speed in metres per second (overrides the in-page SPEED preference)
- `?seed=7` — world variety seed (reproducible; also seeds occasional slowdowns and stops)
- `?lookdown` — camera looks down at the footprints (debug)
- `?nobob` — disable head bob (flicker / screenshot hook)
- `?debug` — expose the path texture and log extra audio/walk info
- `?loops=2` — playlist loops of each track before a crossfade (test hook)
- `?xf=4` — playlist crossfade length in seconds (test hook)
