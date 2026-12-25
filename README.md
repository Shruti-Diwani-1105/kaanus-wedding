# Henshi & Dhrumil's Wedding Invitation

A responsive, single-page wedding invitation website for **Henshi & Dhrumil** (November 24, 2026), built with HTML, CSS, and vanilla JavaScript and configured via `config.js`.

**Live Site:** [https://kaanus-wedding.vercel.app/](https://kaanus-wedding.vercel.app/)

## Features

- **Splash Screen Intro**: Interactive welcome overlay that reveals the invitation and starts background instrumental music (`music/instrumental.mp3`).
- **Hero Banner**: Full-width header displaying the couple's names, wedding date (`24.11.2026`), and smooth scroll navigation.
- **Bride & Groom Profiles**: Dedicated cards with portraits, parents' names, and personal messages.
- **Live Countdown Timer**: Real-time countdown (days, hours, minutes, and seconds) alongside a couple portrait and quote.
- **Wedding Events Schedule**: Dynamically rendered cards for **Mandva Ropan**, **Mameru**, and **Hastmelap** with custom icons, dates, times, venue details, and map links.
- **Pre-Wedding Gallery & Lightbox**: Responsive photo grid with an interactive lightbox modal (supports close button, backdrop click, and `Escape` key).

## Project Structure

```text
├── index.html   # Main HTML layout
├── style.css    # Custom styling, floral background wrapper, and responsive rules
├── config.js    # Centralized WEDDING_CONFIG data (couple, date, music, events, gallery)
├── script.js    # Dynamic DOM rendering, countdown timer, splash screen, and lightbox logic
├── images/      # Portraits, event icons, backgrounds, and gallery photos
└── music/       # Background instrumental audio
```

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/Shruti-Diwani-1105/kaanus-wedding.git
   ```
2. Open `index.html` directly in a browser, or serve the folder with a local static server (e.g., VS Code Live Server).
3. Update `config.js` to customize couple details, dates, events, music, or gallery images.
