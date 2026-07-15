# 🚀 Velocity - Roblox Script Library

A modern, responsive GitHub Pages website for sharing, discovering, and copying open-source Lua scripts for Roblox games.

## Features

✨ **Homepage** - Clean dashboard with search, categories, trending & recent scripts
✨ **Script Cards** - Grid layout showing title, author, date, likes, and quick copy
✨ **Detail Page** - Full script view with syntax-highlighted code, comments, and interactions
✨ **Dark Mode** - Beautiful slate/charcoal theme with vibrant accents (purple & cyan)
✨ **Responsive Design** - Optimized for desktop, tablet, and mobile
✨ **Fast & Lightweight** - Pure HTML/CSS/JS (no heavy frameworks)

## Project Structure

```
velocity.net/
├── index.html              # Homepage
├── script.html             # Script detail template
├── css/
│   ├── styles.css          # Main stylesheet
│   └── prism.css           # Code syntax highlighting
├── js/
│   ├── main.js             # Core functionality
│   ├── api.js              # API handlers
│   ├── components.js       # Reusable components
│   └── prism.js            # Syntax highlighting library
├── data/
│   └── scripts.json        # Sample scripts database
└── assets/
    └── images/
```

## Quick Start

### Local Development

```bash
# Clone the repository
git clone https://github.com/legoboy2014lol-bit/velocity.net.git
cd velocity.net

# Install dependencies
npm install

# Start local server
npm start

# Open http://localhost:8000
```

### Deploy to GitHub Pages

1. Enable GitHub Pages in repository settings
2. Set source to `main` branch and `/docs` folder (or use gh-pages branch)
3. Push your changes to main

```bash
npm run deploy
```

Your site will be live at: `https://legoboy2014lol-bit.github.io/velocity.net`

## Tech Stack

- **HTML5** - Semantic markup
- **CSS3** - Tailwind-inspired utility classes + custom styles
- **Vanilla JavaScript** - No frameworks, pure ES6+
- **Prism.js** - Code syntax highlighting
- **Axios** - HTTP requests (future API integration)

## Features Overview

### Homepage
- Hero section with call-to-action
- Category filter buttons (Admin, UI, Gameplay, Visuals, Utility)
- Responsive script grid
- Search functionality
- Sticky navigation bar

### Script Detail Page
- Full script code with syntax highlighting
- Author information and metadata
- Copy-to-clipboard functionality
- Like/favorite buttons
- Comment section

## Customization

### Change Colors
Edit `css/styles.css` and update CSS variables:
```css
:root {
  --primary: #a855f7;      /* Purple */
  --secondary: #06b6d4;    /* Cyan */
  --bg-dark: #0f172a;
  --bg-darker: #020617;
}
```

### Add More Scripts
Edit `data/scripts.json` with your script data:
```json
{
  "id": "unique-id",
  "title": "Script Name",
  "description": "Brief description",
  "code": "-- Lua code here",
  "category": "Admin",
  "author": "Author Name",
  "avatar": "avatar-url",
  "likes": 0,
  "views": 0,
  "date": "2026-07-15"
}
```

## Browser Support

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers (iOS Safari, Chrome Mobile)

## License

MIT License - See LICENSE file for details

## Contributing

Contributions are welcome! Feel free to open issues and pull requests.

---

**Built with ❤️ for the Roblox developer community**
