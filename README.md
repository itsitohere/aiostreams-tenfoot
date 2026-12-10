# tvOS Style

A custom CSS theme for the [AIOStreams](https://github.com/Viren070/AIOStreams) app, loosely based on the Apple TV app: black pages, white as the only accent, big artwork and a small floating top bar. It works on desktop (browser and the Windows app), phones and Android TV.

Made with Claude (Anthropic's AI), with me testing and picking what stays. So far it's only been tested properly on desktop (the Windows app); phones and Android TV are next, and fixes will land here as they come up. Issues and suggestions are welcome.

## Install

1. In AIOStreams, go to **Settings → Theme → CSS from the community or an address**.
2. Paste this, apply it and press **Keep**:

```
https://cdn.jsdelivr.net/gh/itsitohere/aiostreams-tvos-style@main/tvos-style.css
```

jsDelivr can take up to about 12 hours to pick up a change at `@main`. Put a commit hash in place of `main` to get a specific version straight away.

## Settings I use with it

| Setting | Value |
|---|---|
| Theme → Accent | `#ffffff` |
| Theme → Background | `#000000` |
| Theme → Background from artwork | Title pages (the colour of each title's artwork behind its page) |
| Theme → Glass surface | Frosted glass |
| Interface → On wide screens | Top tabs |
| Interface → Top bar | Floating pills |
| Interface → Tab names | Hidden (icons only) |
| Browsing → Hero | Either mode works |

## What it changes

- **Top bar:** one small capsule in the middle with icons: your profile, Home, Search, Library, a "+" that opens Calendar and Activity, and Settings. In the Windows app the window buttons sit at the end of it. The back button only shows when there's somewhere to go back to.
- **Home:** the banner fills most of the screen with the first row underneath. No slide dots on desktop. If the banner is set to follow the selected card, one row fits under it.
- **Cards:** rounded, no outlines, and they lift a bit when you point at or select them. Titles sit inside landscape cards.
- **Title pages:** the artwork fills the first screen and the details sit bottom-left. No poster, up to four genres, five cast faces with arrows for the rest. Download buttons are gone.
- **Actor pages:** round portrait, big name, and All / Movies / Shows as a switch.
- **Player:** a slim glass bar on desktop. On phones it's closer to the iPhone player.
- **Settings:** rounded grouped lists and iPhone-style switches, like the Settings app.
- **Search and calendar:** a big centred search field, and a full-screen month on desktop.
- **Also:** Favourites is renamed Library; Discover, Watch together, Downloads and Playlists are hidden; some player buttons are trimmed. These are my preferences, so remove them from the CSS if you want them back.

## Devices

- **Desktop:** everything above.
- **Phone:** same look, adjusted for touch, with extra shading so text stays readable on bright artwork.
- **Android TV:** keeps the app's own TV sizes and layout, in the theme's colours, without blur. Focused cards lift with a white edge.

## Tweaking

The `:root` block at the top of `velvet.css` has the main knobs: page colour, card lift, corner radius, glass and blur, animation speed, font, and the switch colour (`--vt-switch-on`).

## Credits

- [Viren070](https://github.com/Viren070/AIOStreams) for AIOStreams.
- [Slokker](https://community.aiostreams.org/u/slokker)'s [HTPC Style](https://community.aiostreams.org/i/ax7025fm99/htpc-style), which the centred top bar and the one-row-under-the-hero home take after.
- Look inspired by the Apple TV app. Not affiliated with Apple.
- Written with Claude.
