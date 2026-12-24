# Roman Telescope

A dark [Omarchy](https://omarchy.org) theme built from the first images of NASA's
**Nancy Grace Roman Space Telescope**, released on 7 December 2026.

![Roman Telescope preview](preview.png)

Roman's Wide Field Instrument sees a patch of sky about 200 times larger than
Hubble's infrared camera at similar sharpness, so its first images are
gigapixel mosaics. Instead of shrinking each one to a wallpaper, this theme cuts
segments out of them, the most striking regions, at close to their original
detail.

## Install

```bash
omarchy theme install https://github.com/Mauricio-xx/omarchy-roman-telescope-theme
omarchy theme set roman-telescope
```

Omarchy strips the `omarchy-` prefix and `-theme` suffix from the repository
name, so the theme installs as `roman-telescope`. On an Android phone with
[Omalauncher](https://github.com/SimonSchubert/omalauncher), put the folder in
`~/.config/omarchy/themes/` and set `theme = "roman-telescope"` in
`~/.config/omalauncher/style/style.toml`.

## Wallpapers for foldables

All twelve wallpapers are **3840 × 3840**. A square image fits every screen of a
foldable such as the Galaxy Z Fold: the unfolded inner screen (close to
square, either way up), the tall cover screen (a centred crop) and a 16:9
desktop, all without upscaling and with room for parallax as home's pages turn.

### Sharper on Omalauncher: `fold/`

Omalauncher scales a wallpaper so its short side is 3/4 of the screen's long
side, then stretches it to fill the screen
([#603](https://github.com/SimonSchubert/omalauncher/issues/603)). On a Galaxy
Z Fold's inner screen (2448 × 1848) that turns any large image soft.

`fold/` has the same twelve views at exactly **2448 × 1836**, cut straight from
NASA's originals. The launcher then shows them about 1:1 on the unfolded inner
screen. Copy them to `~/.config/omarchy/backgrounds/roman-telescope/` and
pick one, for example `background = "fold-01-carina-cosmic-cliffs.jpg"`.

| # | File | Source image | Segment |
|---|------|--------------|---------|
| 1 | `01-carina-cosmic-cliffs.jpg` | Carina Nebula Complex | The glowing cavity of the Gum 31 bubble |
| 2 | `02-carina-blue-veil.jpg` | Carina Nebula Complex | Blue gas filaments in the upper left |
| 3 | `03-carina-ember-clouds.jpg` | Carina Nebula Complex | Red star-forming knots on the right |
| 4 | `04-orion-nebula.jpg` | Orion Nebula | The whole nebula |
| 5 | `05-orion-heart.jpg` | Orion Nebula | The Trapezium core and its dust lanes |
| 6 | `06-orion-running-man.jpg` | Orion Nebula | The blue Running Man cavity to the north |
| 7 | `07-galactic-core.jpg` | Milky Way Core | The amber glow around Sagittarius A* |
| 8 | `08-galactic-dust.jpg` | Milky Way Core | Dark dust clouds against 300 million stars |
| 9 | `09-fornax-a.jpg` | Ghostly Galaxy Fornax A | NGC 1316 and its merger shells |
| 10 | `10-fornax-ngc1317.jpg` | Ghostly Galaxy Fornax A | The ringed spiral NGC 1317 |
| 11 | `11-abell-3128.jpg` | Abell 3128 Galaxy Cluster | The cluster's crowded centre |
| 12 | `12-lmc-bubbles.jpg` | Large Magellanic Cloud Core | Violet gas bubbles in the bar |

## Palette

Sampled from the images: deep space for the backgrounds, Carina's ionised blue
for the accent, starlight for text, and the amber dust of the galactic core for
the warm colours. Every text colour clears 4.5:1 contrast on the background.

| Role | Colour |
| --- | --- |
| Background | `#0a0d18` |
| Foreground | `#d9e2f2` |
| Accent | `#8ab4ff` |
| Orange | `#f0a35e` |
| Yellow | `#f2c26b` |
| Red | `#e8735f` |
| Green | `#8fcf9a` |
| Cyan | `#6fd0e0` |
| Magenta | `#c39cf0` |

The active window border fades from the accent blue into the galactic-core amber.

## Credits

Images: NASA, STScI, Caltech/IPAC. Image processing: Joseph DePasquale (STScI),
Alyssa Pagan (STScI), Robert Hurt (Caltech/IPAC), Dario Fadda (STScI), Vihang
Mehta (Caltech/IPAC) and Maxime Rizzo (NASA Goddard). From the
[Roman first images](https://science.nasa.gov/mission/roman-space-telescope/first-images/)
release. NASA images are generally not copyrighted; see
[NASA's media usage guidelines](https://www.nasa.gov/nasa-brand-center/images-and-media/).
This theme is not affiliated with or endorsed by NASA.

The wallpapers were cropped from NASA's 12.5 %, 25 %, 50 % and 100 % releases
and resized in linear light with a Lanczos filter and light sharpening. Colours
were not changed. `crops.txt` lists each segment's position.
