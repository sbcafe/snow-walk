# Snow Walk

Pixel-style first-person night walk through snowy streets and alleys (Three.js, single file). The walk is endless: new blocks spawn ahead and old ones are freed. Music on the street rotates through a playlist.

## Run (must work over the LAN)
    python3 -m http.server 5210 --bind 0.0.0.0
Then open http://<this-PC-LAN-IP>:5210/ from a phone. Never bind to localhost only.

On-page controls (top right; tap or click, saved in localStorage):

- `- SPEED 0.9 +` — walk speed, 0.4–1.6 m/s, eases in; random stops and slowdowns stay relative to the chosen speed
- `PIXEL 270` / `MEDIUM 360` / `SHARP 540` — cycles the low-res render height (nearest upscale, no reload)
- `QUIT` — fades sound and the screen out, then returns to the start overlay (Esc on a keyboard)

On the scene (not the HUD), drag to look around: yaw is unclamped (a full 360°), pitch about ±75°. Walking stays on the path; on release the view eases back to the path heading the short way, over about 3 seconds. A quick vertical flick (short, mostly vertical, more than 60 px) down stops (same 0.6 s ease; steps, head bob, and new footprints freeze; a `FLICK UP TO WALK` hint appears). Flick up to go. Slow or sustained drags, including vertical ones, only look. The start overlay still begins on a tap. A first-run hint, `DRAG TO LOOK · FLICK DOWN TO STOP`, fades after about 4 seconds (once, in localStorage).

On a keyboard: S stops, W goes, Space toggles, arrow keys look in all four directions (A/D look left/right too), Esc quits. Seeded slowdowns still happen while you walk, but they do not override a user pause.

Footprints stamp onto the path as each step lands, alternating left and right, and only behind the walker. They fade out far behind (bounded count). No new prints while stopped.

`?speed=` and `?res=` still override those prefs on load.

## Flags
- `?res=270` — internal render height (landscape width scales with aspect); overrides the PIXEL/MEDIUM/SHARP preference
- `?nodither` — disable Bayer dither (hidden debug flag; dither is on otherwise)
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
