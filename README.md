# Glowline Theme

The Home Assistant theme for [Glowline](https://github.com/NathanBland/glowline-dashboard):
a warm, low-contrast backdrop with light and dark modes, rounded borderless
cards and Inter (or your system font).

The Glowline cards work with any theme, because they take their colors from
it. This theme is the one they were designed on.

![The Glowline dashboard on this theme, dark mode](docs/screenshots/home-dark.png)

<details>
<summary>Light mode</summary>

![The Glowline dashboard on this theme, light mode](docs/screenshots/home-light.png)

</details>

Screenshots show the [Glowline dashboard](https://github.com/NathanBland/glowline-dashboard)
with a made-up home.

## Install

### HACS (custom repository)

[![Open your Home Assistant instance and add this repository to HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=NathanBland&repository=glowline-theme&category=theme)

Or by hand:

1. In HACS, open the menu (⋮) → **Custom repositories**, add
   `https://github.com/NathanBland/glowline-theme` with the type **Theme**.
2. Find **Glowline Theme** and download it.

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
