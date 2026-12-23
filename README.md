# TrendFlix — GitHub Pages build (single file)

`index.html` is a complete, self-contained app: CSS and JavaScript are inlined, there is no build step, and no server is required. It works on GitHub Pages, Netlify, Vercel, Cloudflare Pages, or any static host — and it also opens by double-clicking the file.

## Publish on GitHub Pages

1. Create a new repository (for example `trendflix`).
2. Put `index.html` in the **repository root** — GitHub Pages serves `index.html` as the site landing page.
3. Commit and push:

   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin <your-repo-url>
   git push -u origin main
   ```

4. In the repository: **Settings → Pages → Source: Deploy from a branch → Branch: `main` → Folder: `/ (root)` → Save.**
5. Wait a minute or two; the site goes live at `https://<your-username>.github.io/<repo-name>/`.

## Add your TMDB API key

A static site has no server, so the key cannot live in an `.env` file. Instead the page asks for it and stores it in your browser's `localStorage` — it is never committed to the repository.

1. Open the site.
2. Click **API key** (or click **Add API key** in the first-time prompt).
3. Paste your TMDB **API Key (v3 auth)** and click **Save key**.

Get a free key at <https://www.themoviedb.org/settings/api> (Developer → API Key v3 auth). Full steps are in the dialog.

## Features

- Trending movies this week from TMDB (`/trending/movie/week`).
- Responsive dark grid: 2 columns on mobile, 3–5 on desktop.
- 3D cursor-following tilt on cards, poster zoom, play badge.
- Instant client-side title search.
- In-page player overlay with poster, title, overview, rating and release year.
- Quality selector (defaults to 360p).
- Deep links: `#movie/550` opens a title directly and survives refresh.
- Loading spinner and clear error states (missing key, rejected key, unreachable stream).
- All DOM built with `document.createElement` — no `innerHTML`.

## ⚠️ Legal notice

This project **does not** scrape, embed, proxy, or link to pirated movie or anime streams. Do not add pirate sources such as MovieBox, Goojara, FTMovies, or similar.

The only video source used is Google's public sample clip:

```
https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/BigBuckBunny.mp4
```

If you replace `STREAM_URL` in the inline `<script>`, use legal, licensed, public-domain, or Creative-Commons content that you are allowed to distribute. The commented constant is marked in the script.

Metadata and artwork come from TMDB. This product uses the TMDB API but is not endorsed or certified by TMDB.

## Notes

- The player labels the sample clip as `360p (source quality)` because the sample clip has no separate 360p variant. Add real quality variants in the `startStream()` function if you have licensed sources for them.
- Nothing secrets-related is in the repository: the only credential is typed by the visitor at runtime and stays in their browser.
- Change the `STREAM_URL` constant to point at your own licensed clip if you want a different title playing.
