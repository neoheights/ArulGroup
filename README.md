# Arul Group Website

Static website export prepared for GitHub and Vercel.

## Deploy on Vercel
1. Create a new repository on GitHub and upload/push the contents of this folder (the `index.html` file must be at the repository root).
2. In Vercel, choose **Add New → Project** and import that GitHub repository.
3. Framework Preset: **Other**.
4. Build Command: leave empty. Output Directory: `.` (or leave the default if Vercel detects the static site).
5. Click **Deploy**.

No build step is required. Keep `support.js`, all HTML pages, and all image assets in the repository; the pages depend on them.

## Local preview
Run a static server from this directory, for example:
`python3 -m http.server 8000`
Then open `http://localhost:8000`.

## Notes
- `index.html` is the homepage.
- The original `.dc.html` page filenames are preserved so existing internal links continue to work.
- `_headers` and `robots.txt` are retained from the original export.
