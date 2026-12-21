<p align="center">
  <img src=".github/previews/hero.jpg" alt="a strip of six wallpapers from this repo: black hole, porsche 918 under cherry blossoms, moonlit samurai shrine, no man's sky portal, glowing deer, pixel skull" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/wallpapers-207-0d0d0f?style=flat-square">
  <img src="https://img.shields.io/badge/forza%20screenshots-34-0d0d0f?style=flat-square">
  <img src="https://img.shields.io/badge/night%20shots-43-0d0d0f?style=flat-square">
  <img src="https://img.shields.io/badge/actually%20stock%20AE86s-0-8b0000?style=flat-square">
</p>

every file here got looked at by an actual pair of eyes (sort of) and renamed after what's in it. no more `1004017-colorized.png`, no more `random_wallpaper.jpg` that was secretly anime girls in a flower field.

## contents

- [finding stuff](#finding-stuff)
- [the folders](#the-folders)
  - [car](#car) · [anime](#anime) · [live](#live) · [nature](#nature) · [abstract](#abstract) · [minimal](#minimal) · [space](#space) · [no-mans-sky](#no-mans-sky) · [surface-level](#surface-level) · [city](#city) · [photo](#photo) · [game](#game)
- [for the monochrome people](#for-the-monochrome-people)
- [hall of fame](#hall-of-fame)
- [known broken](#known-broken)
- [using these](#using-these)

## finding stuff

names are `<folder>-<what-it-actually-is>.<ext>`, so most of the time a glob is enough:

```sh
ls */*night*
ls */*porsche*
```

[`00-tags.txt`](00-tags.txt) has one line per file with every word from the name, the folder, some synonyms, and a few measured tags:

| tag | means |
|---|---|
| `dark` / `light` | average brightness, measured |
| `mono` | basically no colour |
| `4k` / `1440p` / `1080p` / `lowres` | long edge of the file |
| `ultrawide` / `portrait` | aspect ratio |

```sh
grep -w mono 00-tags.txt | grep -w 4k        # black and white, big enough for anything
grep -w dark 00-tags.txt | grep -w space     # for 3am
```

the full old name → new name map lives in [`_manifest.json`](_manifest.json), the sorting history in [`README-sort.md`](README-sort.md).

## the folders

### car
57 · it's mostly forza. 34 of them are forza. ten of those are the same porsche 918, because when you find the car you find the car.

<img src=".github/previews/car.jpg" width="100%">

### anime
42 · chainsaw man, evangelion, lain, a lot of girls standing in fields looking at clouds.

<img src=".github/previews/anime.jpg" width="100%">

### live
24 mp4s for wallpaper engine / lively / mpvpaper. four of them don't make windows thumbnails, so they're missing from the grid but they're in the folder.

<img src=".github/previews/live.jpg" width="100%">

### nature
19 · mountains, fog, one deer that is on fire and seems fine with it.

<img src=".github/previews/nature.jpg" width="100%">

### abstract
14 · includes the whole "mainstream" set in dark and light.

<img src=".github/previews/abstract.jpg" width="100%">

### minimal
13 · for when the desktop should mostly be black.

<img src=".github/previews/minimal.jpg" width="100%">

### space
13

<img src=".github/previews/space.jpg" width="100%">

### no-mans-sky
13 · used to be 13 files called things like `864302.jpg`.

<img src=".github/previews/no-mans-sky.jpg" width="100%">

### surface-level
6 · the windows 11 bloom in blue, green and red, dark and light. the one microsoft thing that gets to stay.

<img src=".github/previews/surface-level.jpg" width="100%">

### city · photo · game
3, 2 and 1. small folders, still count.

<img src=".github/previews/city.jpg" width="49%"> <img src=".github/previews/photo.jpg" width="49%">
<img src=".github/previews/game.jpg" width="49%">

## for the monochrome people

everything tagged `mono`, for the black-hole themes and the e-ink crowd:

<img src=".github/previews/_mono.jpg" width="100%">

## hall of fame

- [`car-forza-toyota-ae86-stock-rice-field-dusk.png`](car/car-forza-toyota-ae86-stock-rice-field-dusk.png): the car literally has "I swear its stock" written on the side. it is not stock.
- [`live-backrooms-liminal-empty-office-yellow.mp4`](live/live-backrooms-liminal-empty-office-yellow.mp4): a wallpaper you can noclip into.
- [`minimal-gameboy-papercraft-template-lineart.png`](minimal/minimal-gameboy-papercraft-template-lineart.png): print it, cut it out, play nothing on it.
- [`anime-bus-stop-girl-shadow-monster-night.jpg`](anime/anime-bus-stop-girl-shadow-monster-night.jpg): the bus is late and that's the least of her problems.
- `the perfect reason.png` turned out to be a car parked under a cross on a mountain. it's [`car-cross-peak-car-wet-mountain-moon-night.png`](car/car-cross-peak-car-wet-mountain-moon-night.png) now, and the perfect reason is still unknown.

## known broken

these downloaded badly and the bottom half decodes as flat grey. if you have the source, replace them:

- `anime/anime-flower-girl-purple-hair-poster.jpg`
- `anime/anime-girl-hillside-grassland-rainbow.jpg`
- `anime/anime-kids-tandem-bike-seaside-fuji-day.jpg`

`live/live-space-solar-eclipse-corona-stars.mp4` and `live/live-nature-white-pampas-grass-field-sun-pink-clouds.mp4` start glitching after the first few frames.

## using these

clone with `--depth 1` unless you want the history too, the repo is about a gigabyte:

```sh
git clone --depth 1 https://github.com/snouwe6/wallpapers ~/Pictures/wallpapers
```

on nixos / hyprland, point `swww`, `hyprpaper` or `mpvpaper` at the folder and grep the tags for whatever mood you're in. on windows, lively and wallpaper engine take the mp4s directly.
