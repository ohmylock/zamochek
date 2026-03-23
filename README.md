# GitHub Pages Deploy Instructions

This directory contains the files for hosting the privacy policy on GitHub Pages.

## Deploy Steps

1. **Create GitHub repository**
   - Go to https://github.com/new
   - Repository name: `zamochek`
   - Owner: `ohmylock` (or your GitHub username)
   - Make it **Public**
   - Create repository

2. **Clone and configure (one-time setup)**
   ```bash
   git clone https://github.com/ohmylock/zamochek.git
   cd zamochek
   ```

3. **Copy GitHub Pages files**
   - Copy all files from this directory (`docs/github-pages/`) to the root of the `zamochek` repository
   - Alternatively: `cp -r docs/github-pages/* path/to/zamochek/`

4. **Push to GitHub**
   ```bash
   git add .
   git commit -m "docs: add privacy policy for GitHub Pages"
   git push origin main
   ```

5. **Enable GitHub Pages**
   - Go to Repository Settings → Pages
   - Source: Branch → **main**
   - Root folder: **/ (root)**
   - Click Save

6. **Verify deployment**
   - Wait 1-2 minutes for GitHub Pages to build
   - Visit: https://ohmylock.github.io/zamochek/privacy/
   - Should see the privacy policy page

## File Structure

```
zamochek/ (GitHub repository root)
├── index.html                    (redirect to /privacy/)
└── privacy/
    └── index.html               (privacy policy page)
```

## Maintenance

To update the privacy policy in the future:
- Edit `privacy/index.html` in the `zamochek` repository
- Update the "Последнее обновление" (Last updated) date in the HTML
- Commit and push to main branch

GitHub Pages will automatically rebuild within 1-2 minutes.

## Notes

- The redirect in `index.html` automatically sends visitors to the privacy policy page
- The privacy policy is accessible at: https://ohmylock.github.io/zamochek/privacy/
- No additional configuration or Jekyll settings needed
