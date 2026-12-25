# Wallpapers — sorted 2026-12-09

Every picture was viewed (contact sheets of all 193 unique images/videos)
and renamed from what it actually shows. Duplicates (same picture as
PNG/JPG/WebP, in the top level and/or a subfolder) were collapsed to the
highest-resolution copy: 187 unique files kept, 157 duplicate/empty copies
(710 MiB) moved to ~/Pictures/Wallpapers-duplicates-backup/ (delete that
folder when happy, or move files back). Full old->new map: _manifest.json

## Finding a picture with one word
- By folder (primary subject): anime/ car/ nature/ space/ city/ abstract/ minimal/ live/ game/ photo/
- By any word in the filename:  `ls */*night*`  `ls */*porsche*`  `ls */*samurai*`
- By tags incl. aliases/synonyms:  `grep -w sunset 00-tags.txt`

Filenames are `<folder>-<descriptive-slug>.<ext>`, e.g.
`car/car-forza-porsche-918-tunnel-night-rear-lights.png`

## Misnomers fixed after viewing
- `solid-gray-blank-placeholder.jpg` / `random_wallpaper.jpg` -> anime/girls in a flower meadow (idx 113)
- `night 8.png` -> car/forza night mountain road, moon, wet (idx 72)
- `default.webp` -> minimal skull with horns on black (idx 38)
- `2.png` -> anime girl on grass hill under huge clouds (idx 3)
- `imagesgood.webp` was a small copy of `Grainy Midnight Expressway Drift.png` (quarantined)
- `the perfect reason.png` -> car + cross on mountain peak (idx 121); cf. minimal cross pictures idx 99, 153

## Notes
- live/live-space-solar-eclipse-corona-stars.mp4 (ex motionbgs-9453) and
  live-space... grass field (ex motionbgs-9632) decode with errors after the
  first frames — partly corrupt downloads, re-download if they glitch.
- 5 zero-byte mp4s from livewalls/broken/ are in the duplicates backup.

## Retag 2026-12-18
- `No Mans SKy/` -> `no-mans-sky/` and `Surface-level/` -> `surface-level/` (lowercase, like every other folder).
- Every file now follows `<folder>-<descriptive-slug>.<ext>`: the 13 numeric No Man's Sky files,
  the 6 Surface "bloom" wallpapers and `blackhole-mono.png` were viewed and renamed.
- Name fixes after viewing: Overwatch (not Metal Gear) soldier, Ferrari F40 Marlboro (x2),
  Jaguar C-X75, NFSU2 "Power Techniques" magazine cover.
- All new names are in 00-tags.txt; the old->new map is under "renames_2026-12-18" in _manifest.json.
- Damaged downloads (bottom part grey when decoded): anime/anime-flower-girl-purple-hair-poster.jpg,
  anime/anime-girl-hillside-grassland-rainbow.jpg, anime/anime-kids-tandem-bike-seaside-fuji-day.jpg.
  Re-download them if you have the source.

## Added 2026-12-25
- `Luminous Starfall Over Cloud Seas.png` -> `anime/anime-starfall-comet-night-sky-cloud-sea-blue.png` (viewed: a falling star over a sea of clouds).
