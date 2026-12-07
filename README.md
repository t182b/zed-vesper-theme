# Vesper for Zed

A dark theme for [Zed](https://zed.dev) that matches the colors of the
[Vesper](https://github.com/raunofreiberg/vesper) theme for VS Code, with
slightly brighter secondary text for better readability.

## Install

Copy `vesper.json` into your Zed themes directory:

| Platform | Directory |
| --- | --- |
| macOS / Linux | `~/.config/zed/themes/` |
| Windows | `%APPDATA%\Zed\themes\` |

Then open the theme selector (`theme selector: toggle` in the command palette)
and choose **Vesper**.

### Install from the command line

```sh
mkdir -p ~/.config/zed/themes
curl -L https://raw.githubusercontent.com/t182b/zed-vesper-theme/main/vesper.json \
  -o ~/.config/zed/themes/vesper.json
```

## What's included

- Vesper's `#101010` background, `#161616` active tab, `#FFFFFF25` selection,
  and `#101010` title bar / status bar.
- Vesper syntax colors: `#FFC799` functions, constants, numbers, and HTML
  attributes; `#99FFE4` strings; `#A0A0A0` keywords, operators, and
  punctuation; muted translucent comments.
- Brighter grays than the VS Code theme for inactive tabs, muted UI text,
  line numbers, comments, and terminal text.
- The terminal ANSI palette and Vesper's diff, search, and hint colors.

## Customize

The theme is a single JSON file. Copy it into your own themes directory and
edit the `style` block — colors are plain hex values. Zed reloads theme files
automatically when they change.

## Credits

- Original Vesper for VS Code: [Rauno Freiberg](https://github.com/raunofreiberg/vesper)
- Modern Vesper for Zed (base theme): [Caio Landgraf](https://github.com/caiolandgraf/modern-vesper-zed)

## License

MIT — see [LICENSE](LICENSE).
