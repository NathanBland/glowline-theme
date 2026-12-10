# Glowline Theme

The Home Assistant theme for [Glowline](https://github.com/NathanBland/glowline-dashboard):
a warm, low-contrast backdrop with light and dark modes, rounded borderless
cards and Inter (or your system font).

The Glowline cards work with any theme, because they take their colors from
it. This theme is the one they were designed on.

## Install

### HACS (custom repository)

1. In HACS, open the menu (⋮) → **Custom repositories**, add
   `https://github.com/NathanBland/glowline-theme` with the type **Theme**.
2. Find **Glowline Theme** and download it.

> HACS can only download from repositories it can see. While this repository
> is private, use the manual install.

### Manual

Copy `themes/glowline.yaml` to `/config/themes/`. Make sure
`configuration.yaml` loads themes:

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

### Use it

1. Run **Developer tools → Actions → `frontend.reload_themes`** (or restart).
2. Open your profile, set **Theme** to **Glowline** and leave **Mode** on
   **Auto** to follow your device's light or dark setting.

To use it for one dashboard only, set `theme: Glowline` on its views.

## Requirements

Home Assistant 2025.5 or newer, and a browser that supports `color-mix()`:
Chrome or Edge 111+, Safari 16.4+, Firefox 113+.

## License

[MIT](LICENSE)
