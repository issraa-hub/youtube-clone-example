# YouTube Clone

A responsive YouTube-inspired interface built with HTML, CSS and JavaScript.

## Overview

YouTube Clone recreates the visual experience of YouTube and demonstrates core front-end concepts: responsive layouts, DOM manipulation, filtering, event handling and component styling.

## Features

- Fixed YouTube-style header
- Collapsible navigation sidebar
- Search bar with real-time filtering
- Category-based video filtering
- Responsive 1, 2 or 3-column video grid
- Active states for sidebar and category buttons
- No-results state
- Video cards that open matching YouTube searches
- Mobile-friendly layout

## Technologies

- **HTML5** — semantic structure
- **CSS3** — layout, animations and responsive design
- **JavaScript** — search, categories and sidebar interactions
- **Google Fonts** — Roboto typography
- **Unsplash** — video thumbnails

## How It Works

### Search

The search input converts its value to lowercase and compares it with each video's `data-title` attribute. Pressing the search button or Enter also triggers filtering.

### Category Filtering

Each category button updates the current category. The project then displays only cards whose `data-category` matches the selected category.

### Sidebar

The menu button toggles the sidebar's collapsed state and adjusts the main content margin. Sidebar items also update their active visual state when clicked.

### Video Links

When a video card is clicked, its title is encoded and added to a YouTube search URL. The search opens in a new browser tab.

## Project Structure

```text
youtube-clone-example/
├── index.html
├── style.css
└── README.md
```

## Getting Started

### Run directly

Open `index.html` in a browser.

### Run with a local server

From the project directory:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Responsive Breakpoints

- **Under 1100px:** 2-column video grid
- **Under 750px:** compact sidebar and 2-column grid
- **Under 480px:** single-column grid

## Possible Improvements

- Add real video playback
- Connect to the YouTube Data API
- Implement infinite scrolling
- Add authentication and user profiles
- Add loading and error states
- Support a light theme

## Author

**Israa**

## License

Created for educational and learning purposes.
