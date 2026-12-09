# Tenfoot

An Apple TV-inspired theme for the AIOStreams web app. It uses black pages, with white as the only accent colour. The tabs are words in a glass capsule, the artwork runs edge to edge, and cards lift toward you when you point at them.

It covers the home page, title pages, the player, search and the calendar. The rest of the app keeps its own look, with the white accent.

## Install

1. In AIOStreams, open **Settings → Theme → CSS from the community or an address**.
2. Paste this address, apply it and press **Keep**:

```
https://cdn.jsdelivr.net/gh/itsitohere/aiostreams-tenfoot@main/tenfoot.css
```

jsDelivr can take up to about 12 hours to serve a new version at `@main`. To get a change straight away, put the commit's hash in place of `main`.

## Recommended app settings

| Setting | Value |
|---|---|
| Theme → Accent | `#ffffff` |
| Theme → Background | `#000000` |
| Theme → Background from artwork | Off, for Apple's plain black pages (on still works) |
| Theme → Glass surface | Frosted glass |
| Interface → On wide screens | Top tabs |
| Interface → Top bar | Floating pills |
| Interface → Tab names | Shown (the tabs are words, like Apple TV; hidden keeps the icons) |
| Browsing → Hero | Rotates through featured titles |

## What it changes

- **Tabs:** words, not icons, in a frosted capsule, with the page you're on in a white pill.
- **Home:** the hero runs edge to edge and fills most of the screen. The logo, details and buttons sit bottom-left, and the first row comes up to meet the hero.
- **Buttons:** Play is a white pill, and the other buttons are glass. Anything you point at or select turns white and grows a little.
- **Cards:** rounded with no outline. A card grows about 6%, lifts with a shadow and catches a light sheen when you point at it or select it with a remote, as Apple's guidelines describe. Progress is a thin white line inside the picture.
- **Title page:** the artwork fills the first screen and the title sits at the bottom left. There's no poster, and genres are plain words between dots. Only the first four genres show. Seasons are text tabs, with the chosen one in white.
- **Top bar:** no server logo; a slim capsule of page names, with settings and your profile as two glass circles.
- **Player:** on desktop, one floating glass bar holds play and skip, the times, a white scrubber that swells under the pointer, and the other buttons. On phones it's a glass panel in two rows, with glass circles in the middle. The title is bold at the top-left.
- **Search:** a big rounded field centred at the top. People show as round headshots.
- **Calendar:** on desktop the month fills the screen. Days have rounded corners, lift when you point at them, and today has a white outline.
- **Also included:** "Favourites" is renamed Library, with folder icons; Discover, Watch together, Downloads and Playlists are hidden; some menu and player buttons are trimmed.

## Tunables

The `:root` block at the top of `tenfoot.css` sets:

- the page colour
- how much cards grow (`--tf-lift`)
- the corner radius
- the glass fill and blur
- the animation speed
- the fonts

## Devices

- **Desktop:** everything.
- **Phone:** the colours, buttons, cards and title page. Hover effects need a mouse.
- **Android TV:** the same shapes and colours, but with no glass blur and no animated shadows. A selected card grows and gets a white edge, so it reads across a room.

## Fonts

On a Mac, iPhone or iPad the theme uses Apple's own system font. Elsewhere it uses Inter, which the app already includes.

## Credits

- [Viren070](https://github.com/Viren070/AIOStreams) for AIOStreams.
- Inspired by the Apple TV app and Apple's Human Interface Guidelines. This theme isn't affiliated with Apple.
