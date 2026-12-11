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

> **Beta.** Glowline is in beta; please report problems in
> [Issues](https://github.com/NathanBland/glowline-theme/issues).

## Requirements

- Home Assistant 2025.5 or newer.
- A browser that supports `color-mix()`: Chrome or Edge 111+, Safari 16.4+
  (iOS 16.4+), Firefox 113+. The Companion apps follow the system web view.
- `configuration.yaml` must load themes (see [Manual](#manual)); the Marketplace
  (HACS) installs into `/config/themes/` but does not turn theme loading on.
- Optional: the [Inter](https://github.com/rsms/inter) font. The theme asks for Inter
  first and falls back to your system font; it does not download the font.
- This theme does not install the cards. For the dashboard, install
  [Glowline](https://github.com/NathanBland/glowline-dashboard) too.

## Install

### Marketplace (HACS custom repository)

[![Open your Home Assistant instance and add this repository to the Marketplace (HACS).](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=NathanBland&repository=glowline-theme&category=theme)

Or by hand:

1. In the Marketplace (HACS), open the menu (⋮) → **Custom repositories**, add
   `https://github.com/NathanBland/glowline-theme` with the type **Theme**.
2. Find **Glowline Theme** and download it. While it is in beta, turn on
   **Show beta versions** in the download dialog.
3. Make sure `configuration.yaml` loads themes, as below, then restart once.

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

## Troubleshooting

- **Glowline isn't in the theme list:** check that `configuration.yaml` has
  the `frontend: themes:` line, restart, then run `frontend.reload_themes`.
- **The font looks different from the screenshots:** Inter isn't installed on
  that device, so your system font is used. That's expected.

## License

[MIT](LICENSE)
