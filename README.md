# ASCII Designs

Eleven animated scenes drawn entirely with text characters, using WebGL2 shaders. Each one is a single HTML file.

![ASCII ocean waves washing onto a beach](./Images/ocean.png)

![ASCII northern lights over a dark shoreline and water](./Images/Aurora.png)

![ASCII golden autumn tree standing in a dark lake at night, with leaves falling onto the water](./Images/Autumn.png)

![ASCII snow-capped Mount Fuji reflected in a lake](./Images/Mountfuji.png)

![ASCII shrine stairway through a cedar forest](./Images/Shrine.png)

![ASCII Milky Way over a dark landscape](./Images/Milky%20Way.png)

![ASCII stag glowing in a moonlit forest](./Images/Stage.png)

![ASCII gibbous moon among dark blue night clouds](./Images/Moon.png)

![ASCII floating standing stones in a misty mountain valley](./Images/Stone.png)

![ASCII rocky pool and stream in an autumn pine forest](./Images/Pool.png)

![ASCII glowing portal in a forest gorge](./Images/Forest.png)

## Scenes

### Ocean Surf (`ascii_surf.html`)

Waves run up a sandy beach and drain back.

- A 2-minute day cycle: night, sunrise, noon and sunset
- Moonlight shimmering on the water
- Glowing blue foam at night
- Crabs and shells on the sand
- Wave sounds that rise and fall with each wave

### Aurora (`ascii-aurora.html`)

The northern lights drift over a dark shoreline.

- Slowly moving, colour-shifting ribbons of light
- Twinkling stars
- A subtle reflection on the rippling water
- Small warm lights flickering on the shore
- A sailing boat with a lantern that passes by now and then

### Floating Stones (`ascii-floating-stones.html`)

Standing stones float above a misty mountain valley.

- Animated mist, water and falling droplets
- Click or tap to pause or resume
- Double-click to enter or exit fullscreen

### Forest Pool (`ascii-forest-pool.html`)

A rocky pool and stream wind through an autumn pine forest.

- Animated stream, ripples and falling leaves
- Click or tap to pause or resume
- Double-click to enter or exit fullscreen

### Forest Portal (`ascii-forest-portal.html`)

A glowing ring portal illuminates a forest gorge, bridge and pond.

- Pulsing portal light and animated water
- Torches, boat and drifting atmospheric particles
- Click or tap to pause or resume
- Double-click to enter or exit fullscreen

### Autumn Lake (`ascii_autumn_lake.html`)

A golden autumn tree stands beside a dark lake at night.

- Swaying branches and drifting golden leaves
- Falling leaves that land on the water
- Ripples spreading across the lake
- A text-character reflection shimmering beneath the tree

### Mountain Lake (`ascii-mountain-lake.html`)

Snow-capped Mount Fuji rises above a calm lake in ASCII art.

- A detailed mountain and shoreline reflection
- Animated water and atmospheric shading
- Click or tap to pause or resume
- Double-click to enter or exit fullscreen

### Shrine Stairway (`ascii_shrine_stairs.html`)

A mossy stone torii and shrine stairway climb through a dark cedar forest.

- Swaying cedar branches and drifting atmospheric particles
- Stone lanterns and a sacred rope around the torii
- Animated light and shadow across the stairway
- Click or tap to pause or resume
- Press `F` to enter or exit fullscreen

### Milky Way (`ascii-milky-way.html`)

A star-filled Milky Way arches over a quiet nighttime landscape.

- Animated stars, nebulae and atmospheric haze
- Slowly revolving dust clouds with subtle spiral-arm detail
- A softly pulsing glow at the galactic core
- A shimmering reflection across the water
- Click or tap to pause or resume

### Stag (`ascii_stag.html`)

A luminous stag moves through a dark, misty forest.

- Subtle breathing, head, ear and antler motion
- Firefly-like light drifting from the stag
- Animated stream, grass, roots and foreground foliage
- Click or tap to pause or resume

### Moon (`ascii_moon.html`)

A gibbous moon hangs among dark blue night clouds.

- Animated cloud layers and moon shading
- Text-character rendering with a soft atmospheric glow

## Run it

No install or build step is needed. Download the project and open any of the HTML files in a recent version of Chrome, Edge, Firefox or Safari.

## Controls

| Action | Effect |
| --- | --- |
| **Unmute sound** button (Ocean Surf) | Turns the audio on or off (it starts muted) |
| `Space` | Pauses or resumes the animation |
| Click or tap (Aurora) | Pauses or resumes the animation |
| Click or tap (Autumn Lake) | Pauses or resumes the animation |
| Click or tap (Mountain Lake) | Pauses or resumes the animation |
| Double-click (Mountain Lake) | Enters or exits fullscreen |
| Click or tap (Shrine Stairway) | Pauses or resumes the animation |
| `F` (Shrine Stairway) | Enters or exits fullscreen |
| Click or tap (Milky Way, Stag, Floating Stones, Forest Pool, Forest Portal) | Pauses or resumes the animation |
| Double-click (Floating Stones, Forest Pool, Forest Portal) | Enters or exits fullscreen |

If your system is set to reduce motion, the scenes start paused. Press `Space` to play them.

## Customize

In `ascii_surf.html`, change `const DAY = 120` to set how many seconds one full day lasts.

## Project structure

```
Ascii Designs/
├── README.md
├── ascii_surf.html
├── ascii-aurora.html
├── ascii-floating-stones.html
├── ascii-forest-pool.html
├── ascii-forest-portal.html
├── ascii_autumn_lake.html
├── ascii-mountain-lake.html
├── ascii_shrine_stairs.html
├── ascii-milky-way.html
├── ascii_moon.html
├── ascii_stag.html
└── Images/
    ├── ocean.png
    ├── Aurora.png
    ├── Autumn.png
    ├── Mountfuji.png
    ├── Shrine.png
    ├── Milky Way.png
    ├── Stage.png
    ├── Moon.png
    ├── Forest.png
    ├── Pool.png
    └── Stone.png
```

## Built with

HTML, JavaScript, WebGL2 and the Web Audio API, with no external libraries.
