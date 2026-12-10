# Notes for contributors and coding agents

One file matters: `themes/glowline.yaml`, with `light` and `dark` modes. Keep
the colors in step with the Glowline cards' design tokens. US English.

Use made-up values only in docs and examples; `scripts/check_sanitized.py`
enforces it in CI and as a pre-commit hook (see the Glowline repository's
AGENTS.md for the rules). CI also runs gitleaks over the git history.

```bash
python3 scripts/check_sanitized.py
```

## Keep the theme name stable

Users select the theme by name (`Glowline`) in their profile and in
`frontend.set_theme` automations. Renaming the top-level key in
`themes/glowline.yaml`, or the file itself, silently breaks their setups.
Add a new theme instead of renaming this one.
