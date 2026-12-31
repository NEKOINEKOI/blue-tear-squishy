# Blue Tear Crispy Squishy (Web Prototype)

<!-- TOMOAI:LANG:BEGIN -->
[中文](README.md) · **English**
<!-- TOMOAI:LANG:END -->

A bag of blue-tear squishy toys in a dark scene. Pale blue water holds a bunch of star- and moon-shaped white crispy pieces. Tap one and it bursts on the spot: a crisp crack, the body shatters into drifting fragments, and the water around the burst point lights up, then quickly dims back to a faint residual glow with fine sparkles.

**Play online:** <https://nekoinekoi.github.io/blue-tear-squishy/>

Each burst raises the bag's base brightness a little; the more you burst, the brighter the bag, slowly fading over time. Press and drag on empty water and you hear a muffled water sound while the glow smears slightly under your finger.

## How to play

- Tap a star or moon: it bursts instantly, fragments drift, nearby water lights up and fades.
- Press and drag on empty spots: stir the water; fragments and stars follow the flow.
- Double-tap Reset: restore the bag and clear the brightness accumulator.
- There are only two sounds: pressing into water, and the crisp crack of shattering.

## Run

Pure static page. No build step, no dependencies, no external requests.

```bash
# Any static server works, e.g.
python -m http.server 8000
# Open http://localhost:8000
```

You can also open `index.html` directly. Sound effects are embedded in `sounds.js` as base64, so it works offline.

## Files

```
index.html   Page structure and copy
app.js       All rendering and physics logic (three.js bundled into this file)
sounds.js    Sound data (embedded base64)
```

## Technical notes

- three.js rendering: bag film, water back wall, and star shells sorted across transparent layers, shaded with custom shaders.
- Fluid: a simplified particle model with roughly 700 particles. Dye concentration is transported with the particles, diffuses along neighbors, and decays in stages to reproduce the bright-burst, fast-falloff, faint-residue curve.
- Stars: spring-ring physics coupled two-way with the water. On burst the shell disappears and fragment sprites take over the drifting debris.
- Pearl effect: two layers of grid-hash glitter (back wall and inner film), each grain with its own phase, mostly white pearls with a few pink ones, visible only where dye has dissolved.
- Sound: crisp shatter samples sliced into grains and reassembled randomly; the press sound is filtered low-frequency noise.

## Disclaimer

This project is for personal study and use only, provided as-is with no guarantee of any kind.

<!-- TOMOAI:FOOTER:BEGIN -->
---

## About the Author & License

I'm Zhijing (TOMOAI), an AI content creator behind the WeChat Official Account and WeChat Channels account "智井AI", covering hands-on AI tool reviews and practical workflows.

This project and all other TOMOAI open projects are **for personal learning and self-use only. No commercial use** (including but not limited to selling, renting, integrating into paid products, offering paid services, or using in a commercial environment). Third-party dependencies, tools and assets keep their own licenses. See [LICENSE](LICENSE.txt) for details.

<div align="center">

| WeChat Official Account · 智井AI | WeChat Channels · 智井AI |
| :---: | :---: |
| <img src="assets/brand/wechat-public-account.png" alt="智井AI WeChat Official Account" width="220" /> | <img src="assets/brand/video-channel.png" alt="智井AI WeChat Channels" width="220" /> |

Scan to follow for AI tool reviews and practical updates. Star the repo if it helps.

[@NEKOINEKOI](https://github.com/NEKOINEKOI) · 智井AI · TOMOAI

</div>
<!-- TOMOAI:FOOTER:END -->
