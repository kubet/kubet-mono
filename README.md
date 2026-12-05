<p align="center">
  <img src="docs/kubet-mono.gif" width="600" alt="Code in nvim set in Kubet Mono, then the hill climb: 62 variants across six parameters, and the shipping font it kept.">
</p>

<h1 align="center">Kubet Mono</h1>

<p align="center">A monospace drawn entirely by code.<br>
879 characters · 271 languages · box drawing, braille, Powerline</p>

<p align="center">
  <a href="https://github.com/kubet/kubet-mono/releases/latest">Download</a> ·
  <a href="https://dropthetable.com/kubet-mono">Specimen</a> ·
  <a href="OFL.txt">License (OFL 1.1)</a>
</p>

## Install

```sh
# macOS
curl -L -o ~/Library/Fonts/KubetMono-Regular.ttf \
  https://github.com/kubet/kubet-mono/releases/latest/download/KubetMono-Regular.ttf

# Linux
curl -L --create-dirs -o ~/.local/share/fonts/KubetMono-Regular.ttf \
  https://github.com/kubet/kubet-mono/releases/latest/download/KubetMono-Regular.ttf && fc-cache -f
```

Windows: download the TTF, right-click, Install.

```jsonc
// VS Code
"editor.fontFamily": "Kubet Mono"
```

```ini
# Ghostty
font-family = Kubet Mono
# zero with a vertical bar
font-feature = ss01
# l with slabs on both sides
font-feature = ss02
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/plates/pairs-dark.svg">
  <img alt="Look-alike pairs: 0O 1lI| rn m cl d vv w 5S 2Z 8B 6b g9q" src="docs/plates/pairs-light.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/plates/languages-dark.svg">
  <img alt="271 languages, each named in its own language" src="docs/plates/languages-light.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/plates/water-dark.png">
  <img alt="Waterfall from 9 to 24 px, each size at its real size" src="docs/plates/water-light.png" width="880">
</picture>

## Measured

Average rank over ten legibility measures against 16 monospaces, FreeType at 9–16 px. Lower is better.

| Font | Rank |
| --- | ---: |
| **Kubet Mono** | **4.1** |
| JetBrains Mono | 6.6 |
| Cascadia Code | 6.8 |
| Go Mono | 7.4 |
| DejaVu Sans Mono | 7.8 |
| Hack | 8.0 |
| Fira Code | 8.2 |

<details>
<summary>Datasheet</summary>

| | |
| --- | --- |
| Version | 0.002 · 2026-10-28 |
| Advance | 600 of 1000 units, fixed |
| Cap height · x-height | 700 · 524 |
| Line height | 1.332 em |
| Features | `ss01` vertical-bar zero, `ss02` slab l, `locl` Serbian upright б (Macedonian keeps the default) |
| Coverage | Latin-1, Latin Extended-A, Cyrillic U+0400–045F, box drawing, block elements, braille, Powerline |
| Languages | 271 by [hyperglot](https://github.com/rosettatype/hyperglot) (base characters) |

| File | SHA-256 |
| --- | --- |
| `fonts/ttf/KubetMono-Regular.ttf` | `f7ed150ee585e6158db302a5053b6ffa06a23c17796df3e9b23b53d39fdedf0f` |
| `fonts/otf/KubetMono-Regular.otf` | `aa7c4f0f09a61b2284bbcf0203e41337600fc8d068f3be3d8ce7ec60196d3abf` |
| `fonts/web/KubetMono-Regular.woff2` | `5d4f4c944b53430c247b6162d85e7f6e82d415ca882f3fe7ea3a275ab5ded36c` |

</details>

## License

[SIL Open Font License 1.1](OFL.txt). Use it, ship it in your apps, sites and packages, and modify it. Don't sell the font by itself, keep the license with it, and keep modified versions under the OFL.

Kubet Mono was measured against open fonts while it was made. [FONTLOG.txt](FONTLOG.txt) credits them and explains why that makes the OFL the right license. Until November 2026 it was under its own license (KML-1.2); every release, earlier ones included, is now under the OFL.

© 2026 Vukašin Kubet · [drop.table](https://dropthetable.com)
