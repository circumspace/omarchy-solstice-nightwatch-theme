# Solstice — Nightwatch

A dark violet desktop inspired by [NsCDE](https://github.com/NsCDE/NsCDE). Rose marks the focused window. Sage marks additions in a diff, so you can distinguish them from both deletions and highlights.

![Solstice Nightwatch with Neovim, btop, a terminal and Folio on the violet and shaded sage Solyaris wallpaper](preview.png)

## Install

```bash
omarchy theme install https://github.com/circumspace/omarchy-solstice-nightwatch-theme
```

Select **Solstice Nightwatch** in the theme picker. For a manual install, clone the repository instead:

```bash
git clone https://github.com/circumspace/omarchy-solstice-nightwatch-theme ~/.config/omarchy/themes/solstice-nightwatch
omarchy theme set solstice-nightwatch
```

## Palette

| Role | Color |
| --- | --- |
| Canvas | `#23223A` |
| Body text | `#EDEBE7` |
| Focused window and terminal selection | `#DC7D9D` |
| Selected terminal text | `#1A1A2E` |
| Inactive window | `#363450` |
| Prompts and btop selected text | `#F497B5` |
| btop selected row | `#503951` |

Omarchy generates the terminal, editor and shell palettes from [`colors.toml`](colors.toml). The six standard terminal hues and their six bright variants use lighter ink for emphasis. The lowest contrast among these twelve colors is 4.77:1 on the canvas. Selected text in btop has 4.86:1 contrast against its row.

## Wallpapers and bar

The preview shows **Solyaris** with the transparent top bar and four equally sized, undimmed windows. The theme leaves your bar layout, fonts, window corners and opacity settings alone.

The [eleven 6K wallpapers](backgrounds/) use [NsCDE](https://github.com/NsCDE/NsCDE) tile patterns at 8× scale. All eleven wallpapers use the same two-color pair: violet `#2D2B44` and shaded sage `#405148`. Their colors keep the clock, logo and workspace indicators visible through a clear bar. Cycle wallpapers with `omarchy theme bg next`. For a busy personal photo, try `omarchy bar background glassy` or `omarchy bar background opaque`. Use `omarchy bar background none` to return to a clear bar.

Captured with [Omarchy Theme Photograph](https://github.com/andreas-bylund/omarchy-theme-photograph).

## Other Solstice themes

[Crimson](https://github.com/circumspace/omarchy-solstice-crimson-theme) · [Tundra](https://github.com/circumspace/omarchy-solstice-tundra-theme) · [Reef](https://github.com/circumspace/omarchy-solstice-reef-theme) · [Duskwatch](https://github.com/circumspace/omarchy-solstice-duskwatch-theme)

## License

MIT — see [LICENSE](LICENSE).
