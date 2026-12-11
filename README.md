# Free_Wallpapers

Static page hosting a small collection of phone wallpapers for download.
Keeps the HS intro animation (logo hero → header slot) as the page's entrance,
then reveals the wallpaper gallery.

## Status

- **Live:** https://terminaldataboi.github.io/Free_Wallpapers/
- **Repo:** https://github.com/terminaldataboi/Free_Wallpapers (public, GitHub Pages from `main` root)
- **Stage:** folder-driven gallery; deploy with one command (see below)

## Layout

Vault project lives at `00_Life/Projects/HS_Webpage/` (per vault topology rules):

```
HS_Webpage/
├── README.md
├── code/
│   ├── index.html          # page: intro animation + gallery (single file)
│   ├── sync.sh             # deploy script (one command: clone-if-missing,
│   │                       #   regenerate manifest, mirror, commit, push)
│   ├── wallpapers.js       # auto-generated manifest — do not edit
│   └── wallpapers/         # wallpaper images (jpg/jpeg/png/webp)
└── references/
    └── HS.png              # logo source asset
```

The deploy repo clone lives at **`~/free-wallpapers-repo`** — deliberately
*outside* the vault (no nested git inside a Syncthing-synced folder).
`sync.sh` auto-clones it on first run, so there is zero setup:

```bash
code/sync.sh            # clones if missing, then sync + commit + push
```

The vault copy (`code/`) is the source of truth; the GitHub repo is a deploy
mirror with `index.html` + assets at the root (Pages requirement).

## Adding a wallpaper

1. Drop the image (JPEG/PNG/WebP, phone aspect ~9:19.5) into `code/wallpapers/`.
   That's it — `sync.sh` scans the folder and regenerates `wallpapers.js`
   automatically. Display name = filename minus extension (`_`/`-` become
   spaces), so name the file what you want shown.
2. Run `code/sync.sh`.

The grid adapts to the count: ≤4 wallpapers render as larger centered cards;
>12 switch to a denser grid.

## Notes

- `index.html` references the logo as `src="HS.png"` (relative) — sync.sh
  copies it from `references/` automatically; keep it beside the HTML or the
  logo 404s.
- Download buttons use the `download` attribute (same-origin), so files save
  with their original names.
- Vault git policy applies: no remote on the vault repo itself; the Pages repo
  is a separate standalone repo.

## Next ideas

- Replace placeholder gradients with real wallpapers
- Resolution/size labels per wallpaper
- Custom domain if wanted