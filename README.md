# River

A minimal theme for [Obsidian](https://obsidian.md): warm paper, charcoal ink and a muted river blue, with very few dividing lines.

![River in light mode](screenshots/light.png)

![River in dark mode](screenshots/dark.png)

## Features

- Light and dark modes
- The note sits on a rounded, outlined sheet, set against shaded sidebars
- No dividers between panes, ribbon, tabs and headers
- Flat tabs: with several open, the active title is shown in the accent colour
- Soft rounded highlights in the file explorer
- Large, tight headings and roomy line spacing
- Tables with horizontal rules only
- Uses the Inter font bundled with Obsidian, with no remote assets

## Installation

River is not yet listed in Obsidian's community themes, so install it manually:

1. In your vault, create the folder `.obsidian/themes/River/`. The `.obsidian` folder is hidden by default in most file managers.
2. Download [`manifest.json`](manifest.json) and [`theme.css`](theme.css) into that folder.
3. In Obsidian, open **Settings → Appearance** and choose **River** under **Themes**. Restart Obsidian if it is not listed.

Or clone it directly, from your vault's root folder:

```sh
git clone https://github.com/jpavelich/obsidian-river.git .obsidian/themes/River
```

To update a cloned copy:

```sh
git -C .obsidian/themes/River pull
```

## Palette

| Role | Light | Dark |
| --- | --- | --- |
| Note background | `#f7f4ee` | `#222427` |
| Sidebars | `#eeeae1` | `#1a1c1e` |
| Text | `#2e3237` | `#e6e1d8` |
| Accent | `#5f7c8f` | `#7c9bb0` |
| Lines | `#ddd5c8` | `#3a3c40` |

## Customization

Override any colour with a [CSS snippet](https://help.obsidian.md/snippets). For example, to change the accent in light mode:

```css
.theme-light {
  --river-water: #7a6a8f;
  --river-water-deep: #62547a;
}
```

The colour variables are `--river-paper`, `--river-shade`, `--river-raised`, `--river-ink`, `--river-soft`, `--river-faint`, `--river-line`, `--river-water`, `--river-water-deep`, `--river-hover` and `--river-active`.

## Compatibility

- Designed for desktop. Mobile has not been tested.
- The [Terminal](https://github.com/polyipseity/obsidian-terminal) plugin's background matches the sidebar. A terminal opened in the main pane keeps that shade.
- Colours printed by programs running inside a terminal are set by those programs, not by this theme.

## Contributing

Bug reports and suggestions are welcome in [Issues](https://github.com/jpavelich/obsidian-river/issues). Please include your Obsidian version, operating system, light or dark mode, and a screenshot with no private content.

## License

[MIT](LICENSE)
