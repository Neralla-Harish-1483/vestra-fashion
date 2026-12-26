# VESTRA — Fashion Platform (Vercel-ready)

Static, build-free deployment package of the VESTRA fashion commerce platform.
`index.html` is a self-contained app; all 245 images are served locally from
`images/` (no external CDN dependencies for images).

```
vestra-vercel/
├── index.html      # the entire app (HTML + CSS + JS in one file)
├── images/         # 245 optimized local images (52.8 MB total)
├── vercel.json     # caching headers for images
├── package.json    # only used for a local dev server (optional)
└── README.md
```

## Deploy to Vercel — pick one of these three ways

### Option 1 · Vercel CLI (fastest, no GitHub needed)
```bash
npm i -g vercel
cd vestra-vercel
vercel          # first time: answer a few prompts, accept defaults
vercel --prod   # push to production
```

### Option 2 · GitHub → Vercel (recommended for updates)
1. Create a new GitHub repository and upload this folder's contents.
2. Go to https://vercel.com/new → **Import** the repo.
3. Vercel auto-detects "Other" / static. Leave all build settings **empty**.
4. Click **Deploy**. Every future `git push` redeploys automatically.

### Option 3 · Drag & drop
1. Go to https://vercel.com/new.
2. Drag the whole `vestra-vercel` folder onto the drop zone.
3. Click **Deploy**. Done.

> Tip: for Option 3 make sure you zip the folder's *contents* if zipping —
> Vercel's upload expects `index.html` at the top level of the upload.

## Local preview
```bash
cd vestra-vercel
npm run dev     # serves on http://localhost:3000
```
(or just open `index.html` directly in a browser — everything works from file:// too)

## Notes
- **No build step.** Framework preset: *Other* (static). Leave "Build Command" and
  "Output Directory" empty/default when importing.
- The only remaining external references are Google Fonts and GSAP from
  jsDelivr (standard CDNs, allowed by default). All *images* are local.
- Images were optimized (max 1600 px, recompressed) to keep the bundle small
  and load fast; original CDN URLs are no longer referenced.
