# GitHub Setup Instructions

Your local repository is ready! Follow these steps to push to GitHub:

## Step 1: Create Repository on GitHub

1. Go to https://github.com/new
2. Repository name: `recipe-keeper-pwa` (or any name you like)
3. Description: "A beautiful iPhone-installable PWA for recipes with cook mode, photo upload, and offline support"
4. Choose **Public** or **Private**
5. **DO NOT** check any boxes (no README, no .gitignore, no license)
6. Click "Create repository"

## Step 2: Add Remote and Push

Copy the commands below and run them in your terminal, replacing `<your-username>` with your GitHub username:

```bash
# Add GitHub as remote
git remote add origin https://github.com/<your-username>/recipe-keeper-pwa.git

# Push your code
git push -u origin main
```

## Step 3: Verify

Go to your repository on GitHub. You should see:
- ✅ index.html
- ✅ sw.js
- ✅ manifest.webmanifest
- ✅ README.md
- ✅ .gitignore

## Optional: Enable GitHub Pages

To host your PWA on GitHub Pages:

1. Go to your repository settings
2. Click "Pages" in the left sidebar
3. Under "Source", select "Deploy from a branch"
4. Choose "main" branch and "/ (root)" folder
5. Click "Save"
6. Your app will be live at: `https://<your-username>.github.io/recipe-keeper-pwa/`

## Optional: Add Icons

If you want custom icons for iPhone home screen:

1. Create two PNG images:
   - `icon-192.png` (192x192 pixels)
   - `icon-512.png` (512x512 pixels)
2. Add them to your repository
3. Commit and push

Done! Your Recipe Keeper app is now on GitHub! 🎉
