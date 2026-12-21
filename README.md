# images.zip Download Page

A simple static website for sharing `images.zip`.

## Important (1.78 GB file)

GitHub does **not** allow pushing files larger than 100 MB to a normal repository, so `images.zip` is **not** included in this repo.  
Host the zip somewhere else, then point this website to that download link.

## Best option: GitHub Release (recommended)

1. Open this repo on GitHub: `https://github.com/Powerisvansh/final`
2. Go to **Releases** → **Create a new release**
3. Create a tag like `v1.0` and upload `images.zip` as a release asset
4. Copy the asset URL (it will look like):
   `https://github.com/Powerisvansh/final/releases/download/v1.0/images.zip`
5. Open `index.html` and replace:
   ```js
   var DOWNLOAD_URL = "PASTE_YOUR_DOWNLOAD_LINK_HERE";
   ```
   with your release asset URL.
6. Commit and push the change.

## Enable the website link (GitHub Pages)

1. Go to **Settings** → **Pages**
2. Under **Build and deployment**, select:
   - Source: **Deploy from a branch**
   - Branch: **main** / **(root)**
3. Save. Your site will be available at:
   `https://powerisvansh.github.io/final/`

## Quick option (no code change)

You can also pass the download link as a URL parameter:

`https://powerisvansh.github.io/final/?url=YOUR_DIRECT_DOWNLOAD_LINK`

(Use a direct download link, e.g. a GitHub Release asset URL or a Google Drive direct link.)

## Files

- `index.html` - download page
- `style.css` - styles
