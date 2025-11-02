# Recipe Keeper PWA

A beautiful, iPhone-installable Progressive Web App for capturing, organizing, and cooking with your favorite recipes. Features a full-screen cook mode with timer, photo uploads, offline support, and a cooking-friendly dark theme.

## Features

- 🍳 **Cook Mode** - Full-screen cooking interface with step-by-step navigation, ingredient checklists, and built-in timer
- 📸 **Photo Upload** - Capture or upload photos that are automatically resized for storage
- 🏠 **Install to iPhone** - Add to home screen for a native app-like experience
- 📱 **Offline Support** - Works completely offline using service workers
- 🔍 **Smart Search** - Search by title, category, tags, or ingredients
- ⭐ **Favorites** - Mark and sort your most-loved recipes
- 💾 **Export/Import** - Backup and restore your recipe collection
- 🎨 **Dark Theme** - Beautiful cooking-friendly interface

## Quick Start

### Installation

1. **Clone the repository:**
   ```bash
   git clone <your-repo-url>
   cd "recipe book app"
   ```

2. **Open in a web browser:**
   - Simply open `index.html` in any modern browser
   - Or use a local server:
     ```bash
     # Python 3
     python3 -m http.server 8000
     
     # Node.js
     npx serve
     ```

### Install on iPhone

1. Open the app in Safari on your iPhone
2. Tap the Share button
3. Select "Add to Home Screen"
4. Tap "Add"
5. Find the app on your home screen and start cooking!

### Install on Desktop

1. Open the app in Chrome, Edge, or Safari
2. Click the install icon in the address bar
3. Confirm installation

## Usage

### Adding Recipes

1. Fill in the recipe details (title, category, prep/cook time, servings)
2. Upload a photo (optional) - automatically resized for storage
3. Add tags (comma-separated)
4. Enter ingredients (one per line)
5. Add cooking steps (one per line)
6. Add notes (tips, substitutions, allergens)
7. Click "Save"

### Cook Mode

1. Browse your recipes
2. Click the "Cook" button on any recipe
3. Use the full-screen cooking interface:
   - Check off ingredients as you gather them
   - Navigate steps with Next/Prev buttons
   - Watch step progress with the dot indicator
   - Start a 1-minute timer (customizable) for any step
   - Timer vibrates when complete

### Export & Backup

- Click "Export" to download a JSON backup of all recipes
- Use "Import" to restore from a backup
- Use "Clear All" to delete all recipes (with confirmation)

## Technical Details

- **Storage:** Browser localStorage with automatic compression
- **Photos:** Base64-encoded JPEGs, resized to max 1280x1280
- **Offline:** Service Worker caches app for offline use
- **Framework:** Pure HTML/CSS/JavaScript, no dependencies
- **PWA:** Full Progressive Web App with manifest and service worker

## File Structure

```
recipe book app/
├── index.html              # Main app (HTML, CSS, JS)
├── sw.js                   # Service Worker for offline support
├── manifest.webmanifest    # PWA manifest for installation
├── README.md               # This file
└── icon-192.png           # App icon (192x192, optional)
└── icon-512.png           # App icon (512x512, optional)
```

## Browser Support

- ✅ Safari (iOS & macOS)
- ✅ Chrome/Edge (Android, desktop)
- ✅ Firefox
- ✅ Any modern browser with localStorage support

## License

MIT License - feel free to use and modify for your own cooking adventures!

## Contributing

Feel free to submit issues, fork, and create pull requests!

---

Made with ❤️ for food lovers everywhere. Enjoy cooking! 👨‍🍳
