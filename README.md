# Quick Draw for Omalauncher

A full-page, KISS Launcher–inspired face for [Omalauncher](https://github.com/SimonSchubert/omalauncher) with history-first search, fuzzy letter highlighting, inline calculator, direct URL opening, app & web search shortcuts, system toggles, editable tags, and two-way KISS Launcher JSON import/export.

## Screenshots

These launcher previews use sample apps, icons, tags, events, contacts, notifications and searches. Turn on **Always show source tabs** in Settings to keep the filters visible when search is empty.

| KISS Home & Tag Dock | Unified Search & Toggles | Web Search | Direct URL & Quick Chips |
| :---: | :---: | :---: | :---: |
| ![KISS Home & Tag Dock](screenshots/home.png) | ![Unified Search & Toggles](screenshots/unified-search.png) | ![Web Search](screenshots/search-tab.png) | ![Direct URL & Quick Chips](screenshots/direct-url.png) |

| Inline Calculator | App Actions & Tag Editor | Single-Scroll Settings |
| :---: | :---: | :---: |
| ![Inline Calculator](screenshots/calculator.png) | ![App Actions & Tag Editor](screenshots/app-editor.png) | ![Single-Scroll Settings](screenshots/settings.png) |

| People | Matching favourites | Empty state |
| :---: | :---: | :---: |
| ![People](screenshots/people.png) | ![Contact matches](screenshots/matches.png) | ![Empty People list](screenshots/empty.png) |

| Notification actions | Inline reply |
| :---: | :---: |
| ![Notification actions](screenshots/notifs.png) | ![Inline reply](screenshots/reply.png) |

## Features

- **People:** Browse contacts with phone numbers (up to 5,000 from Omalauncher). Tap ☆ to pin someone or ★ to unpin them. Quick Draw starts with Android stars and saves overrides by contact ID without editing your address book. Matching favourites come first in People and get priority in All, which includes up to 15 contact matches.
- **Notification actions:** Notifs and All show the buttons supplied by each app. Tap a button to run its action. Reply opens a field under the notification. Tap Send or submit from the keyboard to reply, or Cancel to discard the draft. Switching to a different reply or filtering out the notification clears the draft.
- **Unified cross-source search:** Search apps, contacts, calendar events, active notifications, and system toggles from one bottom-anchored search bar with accent-color fuzzy letter highlighting, or filter by tab (`All`, `Apps`, `Notifs`, `Events`, `People`, `Search`).
- **Search tab & customizable `@` shortcuts:** Query enabled search providers and installed searchable apps with their real Android app icons, or jump straight to any provider with a customizable trigger symbol (`omarchy @x`, `@y lo-fi`, `headphones @a`).
- **Direct URL opening:** Typing a domain or URL (`youtube.com`, `omarchy.org`, `localhost:3000`) promotes an **Open** card and launches it directly on Enter instead of searching a search engine. Add a shortcut like `@d` to search for a URL explicitly.
- **Inline calculator & phone actions:** Evaluate math expressions (`15% of 240`, `+ - * / ^ %`, `sqrt`) with tap/Enter to copy, or type a phone number to call, message, or add as a contact.
- **History & favorites dock:** History list with Frecency, Recent, Most Used, and Time-of-Day sorting, plus a pinned favorites & tag dock supporting emoji and text tags, local app renaming, custom search aliases, Android app shortcuts, hide app, and exclude from history.
- **Appearance:** Choose app icons from 24 to 48 dp, adjust row spacing and switch between Theme, Soft and Round corners. Auto follows the compact row setting.
- **Home header:** Show the clock and date, turn the header off or choose **+ Next event** in Settings → Appearance. With Calendar enabled and permission granted, the next upcoming event title and time appear on the idle screen. Tap it to open the event. The clock and date stay visible in All Apps and search, with a compact layout above the keyboard. Open **Clock & date style** to preview fonts, sizes, alignment, colour and formats. Auto flow puts history at the top. Choose Bottom-up to keep favourites near the search field.
- **Configurable layout & Omarchy themes:** Reorder sections (`Results`, `Sources`, `Search`, `Dock`), toggle wallpaper glass, compact rows, hide-history-on-idle, and dropdown vs. tab-strip source picker. Follows your active Omarchy theme automatically.
- **Two-way KISS Launcher JSON compatibility:** Import your tags, favorites dock, hidden apps, history exclusions, history mode, and search providers from KISS Launcher JSON via clipboard, paste box, or an optional `~/.config/omalauncher/quick-draw-kiss.json` file — and export back to KISS JSON anytime.

## Installation

1. Copy [`quick-draw.owl`](quick-draw.owl) into `~/.config/omalauncher/widgets/`.
2. On first boot, either import your KISS Launcher JSON backup (from clipboard, paste box, or `~/.config/omalauncher/quick-draw-kiss.json`) or tap **Start fresh**.
3. Open **Settings** (gear icon) anytime to customize layout, search providers, tags, and KISS import/export.

## Privacy & Requirements

- Zero shell commands and no Arch packages required — works on Android with or without Linux installed.
- All tags, favorites, history, and preferences stay locally on your device.

## License

MIT — see [LICENSE](LICENSE).
