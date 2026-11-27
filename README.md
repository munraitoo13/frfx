# frfx

Minimalist Firefox `userChrome.css` focused on a clean, spacious layout and smooth Apple-curve transitions (`cubic-bezier(0.16, 1, 0.3, 1)`).

> **Required Extension:** [**Adaptive Tab Bar Color**](https://addons.mozilla.org/firefox/addon/adaptive-tab-bar-color/) is **essential** for this theme. Without it, the seamless toolbar and color transitions will not look right.

## Features

- **Clean tabs:** rounded tab pills (`0.75rem`), balanced padding, no selected shadow, and animated close button on hover.
- **Minimal URL bar:** centered text when unfocused, no blue focus ring, smooth popover entry animation, and site/page-action icons revealed only on hover or focus.
- **Seamless toolbars:** removes the divider below `#navigator-toolbox` and aligns spacing across tabs, `#nav-bar`, and window edges.
- **Clean sidebar & findbar:** hides `#sidebar-header` and `#sidebar-splitter` border, with smooth transitions on sidebar, findbar, toolbar buttons, and tab groups.
- **Cross-platform:** Windows titlebar buttons styled cleanly under `@media (-moz-platform: windows)` without affecting Linux.

## Installation

1. Install [**Adaptive Tab Bar Color**](https://addons.mozilla.org/firefox/addon/adaptive-tab-bar-color/).
2. Open `about:config` in Firefox and set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.
3. Open `about:support`, click **Open Directory** next to **Profile Directory**, and create a `chrome` folder if it doesn't exist.
4. Copy or symlink `userChrome.css` into `<profile>/chrome/userChrome.css`:

   ```bash
   ln -s /path/to/frfx/userChrome.css /path/to/firefox-profile/chrome/userChrome.css
   ```

5. Restart Firefox.
