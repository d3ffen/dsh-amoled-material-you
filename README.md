# AMOLED Material You 3

A dark Material You 3 theme for the DeepSeek Harness Web UI, built on DSH's own theme API. It does not patch another plugin's DOM or stylesheet, and it does not require a network connection at runtime.

## What it changes

- **AMOLED canvas** — true-black base and sidebar surfaces (#000000), with elevated Material 3 surfaces tinted a deep lavender instead of grey.
- **Material 3 color** — the seed `#6750A4` tonal scheme: lavender primary (#D0BCFF), violet/pink secondary and tertiary roles, tonal state and component colors, rounded shapes, and layered elevation. A set of standard Material 3 `--md-sys-color-*` roles is also published for custom styling.
- **Google fonts, self-hosted** — Google Sans Flex for interface and brand text, Roboto Flex as the fallback family for scripts Google Sans Flex does not cover, and Roboto Mono for code text. The fonts are embedded in the bundle, so they work offline.
- **Material Symbols Rounded icons** — all 118 product-icon glyphs exposed by DSH 0.3.0-rc.4 (236 regular/medium symbol entries) are replaced through the theme icon API. Regular symbols use Material Symbols Rounded outline/fill artwork; medium symbols add a little weight.

## Installation

```sh
dsh plugin --profile web add github:d3ffen/dsh-amoled-material-you
```

You can also use **Plugins → Add plugin** in the DSH GUI with the repository URL (or with this directory for local development). The theme activates itself and stays active while the plugin is enabled.

DSH's built-in **Settings → Appearance** row still exposes only *Light / Dark / System*. This plugin registers a custom theme, so that row has no matching entry and the plugin re-asserts the Material You theme while it is enabled. **To switch back to the built-in appearance, disable the plugin in Plugins.** Disabling it restores the appearance preference that was active before the plugin took over (or the last Light / Dark / System choice attempted while it was active).

## Compatibility and limits

- Targets DSH `^0.3.0-rc.4`.
- Other enabled theme plugins that override the same design tokens (for example a monochrome theme layer) must be disabled; two full token layers cannot both own the interface.
- Font family and size fields in Appearance remain functional. The text and code families default to the Google fonts when those fields are empty; a family list you choose is prepended and takes priority. The sidebar terminal uses DSH's terminal font setting (and its built-in monospace stack when empty).
- Google Sans Flex is embedded for Latin, Latin Extended, and Vietnamese; CJK and other uncovered scripts fall back through the font stack to system fonts. Code text uses Roboto Mono for Latin/Latin Extended.
- The icon mapping follows DSH's current product-icon list. If a future DSH release adds a new glyph, that glyph keeps its built-in artwork until the mapping is extended; all current product glyphs are covered. The two non-square structural glyphs (the workspace tree corner and drag dots) are fitted to their original aspect boxes.
- DSH's theme icon API replaces the shared product-icon sprite only. Inline component artwork — for example the composer send arrow and stop square, the context-meter ring, file-type icons, plugin illustration artwork, and favicons/brand images — is not part of that API and is left as shipped by DSH.
- The custom theme is intentionally not listed in the built-in Appearance row, because that row only contains the three built-in preferences. The plugin owns activation while enabled.

## Files

| Path | Purpose |
| --- | --- |
| `index.js` | Host no-op; the feature is browser-only. |
| `client.js` | Theme registration, icons, embedded fonts, and activation/cleanup logic. |
| `cordis.patch.yml` | Bundle entry that inserts the plugin row. |
| `locale/en.json` | Plugin Manager title and description. |
| `icon.svg` | Original plugin artwork. |
| `assets/` | Plugin-market storefront tile and its SVG source. |
| `LICENSES/` | Apache-2.0 and SIL OFL 1.1 texts for third-party assets. |
| `THIRD_PARTY_NOTICES.md` | Attribution and license summary. |

## Credits

Theme colors and icon selection follow Google's Material 3 and Material Symbols guidance. Fonts are Google Sans Flex, Roboto Flex, and Roboto Mono, licensed under the SIL Open Font License 1.1. Material Symbols path data is licensed under Apache-2.0. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and [LICENSES](LICENSES).

Google, Google Sans, Roboto, and Material Symbols are trademarks of Google LLC. This plugin is an independent customization and is not affiliated with or endorsed by Google.
